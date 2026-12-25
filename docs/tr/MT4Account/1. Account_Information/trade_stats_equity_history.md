# İstatistik + Özsermaye + İşlemler

> İstatistikler, özsermaye eğrisi **ve** işlem listesi — bir performans raporunun ihtiyaç duyduğu her şey, tek gidiş-dönüşte.

**API Bilgileri:**

* **Düşük seviye API:** `MT4Account.trade_stats_equity_history(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **Payload:** `StatsWithChartsData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Birleşik bir payload: [trade_stats](trade_stats.md) ile aynı `StatsData`, özsermaye `charts` ([equity_history](equity_history.md) ile aynı noktalar) ve kapanmış ile açık işlem listeleri.
* **Neden gerekir.** Üç ayrı çağrı olmadan tam bir rapor (sayılar + eğri + işlemler) oluşturmak.
* **Ne zaman kullanılır.** Her şeyin tutarlı ve tek seferde gelmesini istediğiniz rapor/dışa aktarma ekranları.

---

## 🎯 Amaç

* Başlık istatistikleri (`stats`)
* Özsermaye eğrisi noktaları (`charts`)
* Kapanmış işlemler (`trades`) ve şu anda açık işlemler (`open_trades`)
* Tam bir rapor için tek gidiş-dönüş

---

## Metot İmzası

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // ISO-8601 başlangıç; boş = tam geçmiş
  string from_utc = 2;          // UTC cinsinden ISO-8601 başlangıç
  bool exclude_same_bars = 3;   // ardışık eşit özsermaye noktalarını birleştir
}
```

**Payload mesajı:**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // bkz. trade_stats
  repeated EquityPointData charts = 2;         // bkz. equity_history
  repeated TradeHistoryItemData trades = 3;    // kapanmış işlemler
  repeated TradeHistoryItemData open_trades = 4;
}

message TradeHistoryItemData {
  int64 ticket = 1;
  string symbol = 2;
  bool is_buy = 3;
  double lots = 4;
  double open_price = 5;
  double close_price = 6;
  Timestamp open_time = 7;
  Timestamp open_time_utc = 8;
  Timestamp close_time = 9;
  Timestamp close_time_utc = 10;
  double profit = 11;
  double commission = 12;
  double swap = 13;
  string comment = 14;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `from_time` | datetime, isteğe bağlı | Pencerenin başlangıcı; ISO-8601 dizesine serileştirilir. Tam geçmiş için atlayın. |
| `exclude_same_bars` | bool, isteğe bağlı | `charts` değerini küçültmek için ardışık eşit özsermaye noktalarını birleştirin. |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `StatsWithChartsData`

| Alan | Python Türü | Açıklama |
|-------|-------------|-------------|
| `stats` | `StatsData` | Başlık istatistikleri — bkz. [trade_stats](trade_stats.md) |
| `charts` | `list[EquityPointData]` | Özsermaye eğrisi noktaları — bkz. [equity_history](equity_history.md) |
| `trades` | `list[TradeHistoryItemData]` | Kapanmış işlemler |
| `open_trades` | `list[TradeHistoryItemData]` | Şu anda açık işlemler |

Her `TradeHistoryItemData`:

| Alan | Python Türü | Açıklama |
|-------|-------------|-------------|
| `ticket` | `int` | İşlem bileti |
| `symbol` | `str` | Sembol |
| `is_buy` | `bool` | True = alış, False = satış |
| `lots` | `float` | Hacim |
| `open_price` / `close_price` | `float` | Giriş / çıkış fiyatı |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | Giriş / çıkış zamanı |
| `profit` | `float` | İşlem kârı (komisyon/swap hariç) |
| `commission` / `swap` | `float` | Maliyetler |
| `comment` | `str` | Emir yorumu |

---

## 🧩 Notlar ve İpuçları

* **Tek çağrı, üç görünüm.** `stats` özettir, `charts` eğridir, `trades`/`open_trades` ham satırlardır — tek bir anlık görüntü olduğu için her şey tutarlı kalır.
* **İşlem başına net sonuç** `profit + commission + swap` değeridir (komisyon ve swap genellikle negatiftir). Toplarken maliyetleri unutmayın.
* **`is_buy` yöndür** — burada ayrı bir emir türü enum'u yoktur; `True` = uzun, `False` = kısa.
* **Büyük olabilir.** `charts` ve `trades` hesap yaşıyla büyür — eğri için `from_time` ve `exclude_same_bars=True` ile sınırlayın.
* **Üçüne birden ihtiyaç duyduğunuzda bunu üç çağrıya tercih edin**; yalnızca birine ihtiyacınız olduğunda tekil metotları kullanın.

---

## 🔗 Kullanım Örnekleri

### 1) Tek gidiş-dönüşte tam rapor

Her şeyi çekin ve kompakt bir rapor başlığı yazdırın.

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── Rapor ───────────────────────────────────")
    print(f" Kâr faktörü   : {s.profit_factor:.2f}")
    print(f" İşlemler      : {s.trades}  (şu an açık: {len(r.open_trades)})")
    print(f" Büyüme        : {s.growth_percent:+.2f}%")
    print(f" Özsermaye noktaları : {len(r.charts)}")
    print(f" Kapanmış işlemler : {len(r.trades)}")
```

### 2) Son kapanmış işlemler tablosu

Son birkaç kapanmış işlemi yön, boyut ve net sonuçla gösterin.

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'Bilet':>10} {'Semb':<8} {'Yön':<5} {'Lot':>6} {'Net':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "ALIŞ" if t.is_buy else "SATIŞ"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) Şu andaki açık maruziyet

Geçerli açık işlemleri (sayı, lot, yüzen P/L) doğrudan `open_trades` üzerinden özetleyin.

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"açık işlemler: {len(r.open_trades)} | lot: {lots:.2f} | yüzen: {floating:+.2f}")
```

---

## ⚠️ Tuzaklar

* **Gruptaki en ağır çağrı.** İstatistik + eğri + her işlemi döndürür — sınırlayın (`from_time`, `exclude_same_bars`) ve tüm satırları dökmek yerine özetleyin.
* **Maliyetler ayrıdır.** `profit`, `commission` ve `swap` değerlerini hariç tutar; gerçek net için bunları ekleyin.
* **Boş hesap.** `trades`, `open_trades` ve `charts` hepsi boş olabilir — indekslemeden önce koruma koyun.

---

## 🧪 Test Önerileri

* **Mutlu yol (geçmişi olan demo).** Aynı pencere için `stats.trades`, `len(r.trades)` değerine eşittir; `charts` boş değildir.
* **Açık ve kapanmış.** `len(open_trades)`, [opened_orders](../2. Orders_History/opened_orders.md) tarafından bildirilenle eşleşir.
* **Tutarlılık.** Buradaki `stats`, aynı `from_time` ile ayrı bir [trade_stats](trade_stats.md) çağrısına eşittir.

---

## 📚 Ayrıca bakınız

* [Hesap Özeti](account_summary.md)
* [İşlem İstatistikleri](trade_stats.md)
* [Gerçekleşmemiş P/L Uç Değerleri](trade_unrealized_pl.md)
* [Özsermaye Eğrisi](equity_history.md)

* **Geri:** [Hesap Bilgileri — Genel Bakış](Account_Information.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
