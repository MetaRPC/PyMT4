# Özsermaye Eğrisi

> Süregelen düşüşlerle bakiye/özsermaye noktalarının zaman serisi — grafiğe dökmeye veya dışa aktarmaya hazır özsermaye eğriniz.

**API Bilgileri:**

* **Düşük seviye API:** `MT4Account.equity_history(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **Payload:** `EquityHistoryData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Her biri bakiye, özsermaye, süregelen düşüşler ve o andaki nakit akışını içeren kronolojik bir nokta listesi.
* **Neden gerekir.** Özsermaye eğrisini çizmek, maksimum düşüşü ölçmek veya performansı bir elektronik tabloya aktarmak için.
* **Ne zaman kullanılır.** Raporlama, grafik, düşüş analizi.

---

## 🎯 Amaç

* Zaman içinde bakiye ve özsermaye (eğri)
* Süregelen bakiye/özsermaye düşüşleri (para ve %)
* Nokta başına gerçekleşmiş / gerçekleşmemiş P/L ve nakit akışı
* Grafikleri, CSV dışa aktarımlarını ve risk raporlarını beslemek

---

## Metot İmzası

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // ISO-8601 başlangıç; boş = tam geçmiş
  string from_utc = 2;          // UTC cinsinden ISO-8601 başlangıç
  bool exclude_same_bars = 3;   // ardışık eşit noktaları birleştir
}
```

**Payload mesajı:**

```protobuf
message EquityHistoryData {
  repeated EquityPointData points = 1;
}

message EquityPointData {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double balance = 3;
  double equity = 4;
  double balance_drawdown_raw = 5;
  double balance_drawdown_relative = 6;   // yüzde
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // yüzde
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // bu noktadaki para yatırma/çekme
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `from_time` | datetime, isteğe bağlı | Pencerenin başlangıcı; ISO-8601 dizesine serileştirilir. Tam geçmiş için atlayın. |
| `exclude_same_bars` | bool, isteğe bağlı | Payload'ı küçültmek için ardışık eşit noktaları birleştirin. |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `EquityHistoryData`

| Alan | Python Türü | Açıklama |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | Zaman sırasındaki özsermaye eğrisi noktaları |

Her `EquityPointData`:

| Alan | Python Türü | Açıklama |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | Nokta zaman damgası (sunucu / UTC) |
| `balance` | `float` | Bu noktadaki bakiye |
| `equity` | `float` | Bu noktadaki özsermaye |
| `balance_drawdown_raw` / `_relative` | `float` | Bakiye düşüşü (para / %) |
| `equity_drawdown_raw` / `_relative` | `float` | Özsermaye düşüşü (para / %) |
| `realized_pl` | `float` | Bu noktaya kadar gerçekleşmiş P/L |
| `unrealized_pl` | `float` | Bu noktadaki yüzen P/L |
| `cash_flow` | `float` | Bu noktada uygulanan para yatırma/çekme |

---

## 🧩 Notlar ve İpuçları

* **Düşüşler önceden hesaplanır.** Süregelen zirveyi kendiniz türetmeniz gerekmez — `equity_drawdown_relative` her noktada en yüksek seviyenin yüzde kaç altında olunduğunu zaten verir.
* **`cash_flow` para yatırmayı işlemden ayırır.** Eşleşen bir `cash_flow` ile `balance` sıçraması para yatırma/çekmedir, işlem değildir — işlem performansını ölçerken bunu hariç tutun.
* **Bu payload büyük olabilir.** Uzun ömürlü bir hesapta çok sayıda nokta vardır; pencereyi sınırlamak için `from_time` ve/veya düz bölümleri atmak için `exclude_same_bars=True` geçirin.
* **Zaman damgaları protobuf Timestamp değerleridir** — `.ToDatetime()` ile dönüştürün.
* **[trade_stats](trade_stats.md) ile eşleşir.** Özet oranlar için `trade_stats`, eğri için `equity_history` kullanın veya ikisini birden almak için [trade_stats_equity_history](trade_stats_equity_history.md) kullanın.

---

## 🔗 Kullanım Örnekleri

### 1) Eğriyi CSV'ye aktarın

Özsermaye eğrisini dökün; böylece bir elektronik tabloda veya defterde çizebilirsiniz.

```python
import csv

async def export_equity_csv(account, path: str = "equity.csv"):
    data = await account.equity_history(exclude_same_bars=True)
    with open(path, "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["time_utc", "balance", "equity", "equity_dd_%"])
        for p in data.points:
            w.writerow([p.time_utc.ToDatetime().isoformat(),
                        f"{p.balance:.2f}", f"{p.equity:.2f}",
                        f"{p.equity_drawdown_relative:.2f}"])
    print(f"{len(data.points)} nokta yazıldı -> {path}")
```

### 2) Eğriden maksimum düşüş

En derin özsermaye düşüşünü ve ne zaman olduğunu bulun.

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("özsermaye geçmişi yok")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"Maks. özsermaye düşüşü: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}), {when:%Y-%m-%d %H:%M} UTC")
```

### 3) Yalnızca işlem sonucu (para yatırmaları ayıklayın)

`cash_flow` kullanarak işlem performansını para yatırma/çekmelerden ayırın.

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"bakiye {start:,.2f} -> {end:,.2f} | para yatırma/çekme {net_cash:+,.2f} "
          f"| işlem P/L {trading:+,.2f}")
    return trading
```

---

## ⚠️ Tuzaklar

* **Büyük payload'lar.** Tam geçmiş büyük olabilir — `from_time` ve/veya `exclude_same_bars=True` ile sınırlayın; her noktayı değil sayıları yazdırın.
* **Para yatırmalar ham bakiye farklarını çarpıtır.** İşlem P/L değerini hesap fonlamasından ayırmak için `cash_flow` kullanın.
* **Boş geçmiş.** Yeni bir hesap boş bir `points` listesi döndürür — `points[0]` / `points[-1]` indekslemeden önce koruma koyun.

---

## 🧪 Test Önerileri

* **Mutlu yol (geçmişi olan demo).** `points` boş değildir ve zamana göre sıralıdır; her nokta için `equity_drawdown_relative >= 0`.
* **`exclude_same_bars`.** Birleştirilmiş çağrı, tam çağrıdan daha fazla nokta döndürmez.
* **Pencereleme.** Yakın bir `from_time`, tam geçmişten daha az nokta döndürür.

---

## 📚 Ayrıca bakınız

* [Hesap Özeti](account_summary.md)
* [İşlem İstatistikleri](trade_stats.md)
* [Gerçekleşmemiş P/L Uç Değerleri](trade_unrealized_pl.md)
* [İstatistik + Özsermaye + İşlemler](trade_stats_equity_history.md)

* **Geri:** [Hesap Bilgileri — Genel Bakış](Account_Information.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
