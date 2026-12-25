# Gerçekleşmemiş P/L Uç Değerleri

> Her açık emir için ulaştığı **en iyi ve en kötü yüzen P/L** (zaman damgalarıyla) — klasik MFE / MAE sapma verisi.

**API Bilgileri:**

* **Düşük seviye API:** `MT4Account.trade_unrealized_pl(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **Payload:** `TradeUnrealizedPLData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Açık emir başına, açıldığından beri ulaşılan maksimum lehte (`max_unrealized_pl`) ve maksimum aleyhte (`min_unrealized_pl`) yüzen P/L; her biri bir zaman damgasıyla.
* **Neden gerekir.** MFE/MAE analizi — çıkmadan önce işlemlerin lehinize ne kadar gittiği ve toparlanmadan önce ne kadar derine indiği.
* **Ne zaman kullanılır.** Gerçek davranıştan zarar durdur / kâr al yerleşimini ve izleyen mantığı ayarlamak.

---

## 🎯 Amaç

* Her açık emrin ulaştığı zirve kârı görmek (MFE)
* Her açık emrin atlattığı en derin düşüşü görmek (MAE)
* Her iki uç değerin zaman damgaları (sunucu ve UTC)
* Veriye dayalı SL/TP ve izleyen kararları yönlendirmek

---

## Metot İmzası

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // ISO-8601 başlangıç; boş = tam geçmiş
  string from_utc = 2;   // UTC cinsinden ISO-8601 başlangıç
}
```

**Payload mesajı:**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // zirve kâra ulaşıldığı an
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — en iyi yüzen P/L
  Timestamp min_unrealized_time = 6;      // en derin zarara ulaşıldığı an
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — en kötü yüzen P/L
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `from_time` | datetime, isteğe bağlı | Pencerenin başlangıcı; ISO-8601 dizesine serileştirilir. Tam geçmiş için atlayın. |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `TradeUnrealizedPLData`

| Alan | Python Türü | Açıklama |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | Sapma verisi olan emir başına bir kayıt |

Her `TradeUnrealizedExtremaData`:

| Alan | Python Türü | Açıklama |
|-------|-------------|-------------|
| `ticket` | `int` | Emir bileti |
| `symbol` | `str` | Sembol |
| `max_unrealized_pl` | `float` | **MFE** — ulaşılan en yüksek yüzen P/L |
| `max_unrealized_time` / `_utc` | `datetime` | MFE'nin gerçekleştiği an (sunucu / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — ulaşılan en düşük yüzen P/L |
| `min_unrealized_time` / `_utc` | `datetime` | MAE'nin gerçekleştiği an (sunucu / UTC) |

---

## 🧩 Notlar ve İpuçları

* **MFE ile MAE.** `max_unrealized_pl` işlemin ne kadar iyi gittiğidir (Maximum Favorable Excursion); `min_unrealized_pl` ne kadar kötü gittiğidir (Maximum Adverse Excursion). İkisi de emir açıkken görülen *yüzen* değerlerdir, gerçekleşmiş sonuç değildir.
* **Stop boyutlandırmak için kullanın.** Kazananlar rutin olarak koşmadan önce −15 pip'e (MAE) iniyorsa, −10 pip'lik stop fazla dardı. MFE gerçek çıkışlarınızı çok aşıyorsa TP'niz masada para bırakıyor demektir.
* **İşaretler önemlidir.** `max_unrealized_pl` genellikle ≥ 0 ve `min_unrealized_pl` genellikle ≤ 0'dır; ancak hiç kârda olmayan bir işlemin MFE değeri negatif olabilir — pozitiflik varsaymayın.
* **Zaman damgaları protobuf Timestamp değerleridir** — `.ToDatetime()` ile dönüştürün.
* **`from_time` kümeyi sınırlar**; mevcut her şey için atlayın.

---

## 🔗 Kullanım Örnekleri

### 1) MFE / MAE tablosu

Emir başına lehinize ne kadar gittiğini ve ne kadar derine indiğini gösterin.

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'Bilet':>10} {'Sembol':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) Stoplarım fazla mı dardı?

Önce suyun altına inen kazananları bulun — MAE değerleri gerçekten ihtiyaç duydukları stop mesafesini söyler.

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # en derin önce
    print(f"{len(deep)} emir şu ana kadar {threshold:.2f} altına indi:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f}, {when:%Y-%m-%d %H:%M}")
```

### 3) Kâr geri verme algılayıcısı

Sağlam bir zirveye ulaşan emirleri vurgulayın — izleyen stop veya daha erken TP'nin daha fazlasını kilitleyeceği adaylar.

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: zirve {e.max_unrealized_pl:.2f} "
                  f"(en kötü {e.min_unrealized_pl:.2f}) — çıkış/izlemeyi gözden geçirin")
```

---

## ⚠️ Tuzaklar

* **Yalnızca açık emirler.** Bu uç değerler şu anda açık emirlerin şimdiye kadarki yolculuğunu anlatır; kapanmış işlem sonuçları için [orders_history](../2. Orders_History/orders_history.md) veya [trade_stats](trade_stats.md) kullanın.
* **Yüzen, gerçekleşmiş değil.** Yüksek bir MFE onu yakaladığınız anlamına gelmez — geri verme kontrolünün amacı tam olarak budur.
* **Düz hesapta boş.** Açık emir yokken `extrema` boştur — sıfır durumunu ele alın.

---

## 🧪 Test Önerileri

* **Açık emirlerle.** `extrema` boş değildir; her kayıt için `max_unrealized_pl >= min_unrealized_pl`.
* **Düz hesap.** Hata vermeden boş bir `extrema` listesi döndürür.
* **Zaman damgası doğruluk kontrolü.** `min_unrealized_time` / `max_unrealized_time`, emrin açılış zamanından sonra gelen datetime değerlerine dönüşür.

---

## 📚 Ayrıca bakınız

* [Hesap Özeti](account_summary.md)
* [İşlem İstatistikleri](trade_stats.md)
* [Özsermaye Eğrisi](equity_history.md)
* [İstatistik + Özsermaye + İşlemler](trade_stats_equity_history.md)

* **Geri:** [Hesap Bilgileri — Genel Bakış](Account_Information.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
