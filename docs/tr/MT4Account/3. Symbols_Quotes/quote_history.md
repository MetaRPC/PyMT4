# Fiyat geçmişi (OHLC)

> Bir sembol ve zaman dilimi için belirli bir aralıktaki OHLC çubuk geçmişi — grafikler, göstergeler ve geriye dönük testler için mumlar.

**API bilgileri:**

* **Düşük seviye API:** `MT4Account.quote_history(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **Payload:** `QuoteHistoryData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Seçilen bir zaman diliminde, `from_time` ile `to_time` arasında tek bir sembol için OHLC çubuk listesi.
* **Neden gerekir.** Grafik, göstergeler (SMA/ATR/…) ve geriye dönük testler.
* **Ne zaman kullanılır.** Tek bir canlı fiyat yerine mumlara ihtiyaç duyan her analiz.

---

## 🎯 Amaç

* Bir zaman dilimi için OHLC çubukları (M1 … MN1)
* from/to zaman aralığıyla sınırlı
* Çubuk başına tick hacmi ve spread
* Göstergeleri, grafikleri ve geriye dönük testleri beslemek

---

## Metot imzası

```python
async def quote_history(
    self,
    symbol: str,
    timeframe: ENUM_QUOTE_HISTORY_TIMEFRAME,
    from_time: datetime,
    to_time: datetime,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // camelCase’e dikkat
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**Payload mesajı:**

```protobuf
message QuoteHistoryData {
  repeated HistoryQuote historical_quotes = 1;
}

message HistoryQuote {
  string symbol = 1;
  int32 index = 2;
  Timestamp time = 3;
  double open = 4;
  double close = 5;
  double high = 6;
  double low = 7;
  int64 real_volume = 8;
  int64 tick_volume = 9;
  int32 spread = 10;
  Timestamp time_utc = 11;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `symbol` | `str` | Sembol adı. |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | Çubuk zaman dilimi (`QH_PERIOD_*`). |
| `from_time` | datetime | Aralığın başlangıcı (UTC). |
| `to_time` | datetime | Aralığın sonu (UTC). |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `QuoteHistoryData`

`historical_quotes` — bir `HistoryQuote` çubuk listesi:

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | Çubuk açılış zamanı (sunucu / UTC) |
| `open` / `high` / `low` / `close` | `float` | OHLC fiyatları |
| `tick_volume` | `int` | Çubuktaki tick sayısı |
| `real_volume` | `int` | Gerçek hacim (aracı kurum sağlamıyorsa 0) |
| `spread` | `int` | Çubuktaki spread, point cinsinden |
| `symbol` | `str` | Sembol |
| `index` | `int` | Serideki çubuk indeksi |

---

## 🧱 İlgili enum’lar (proto’dan)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — girdi `timeframe`

| Sabit | Anlam |
|----------|---------|
| `QH_PERIOD_M1` | 1 dakika |
| `QH_PERIOD_M5` | 5 dakika |
| `QH_PERIOD_M15` | 15 dakika |
| `QH_PERIOD_M30` | 30 dakika |
| `QH_PERIOD_H1` | 1 saat |
| `QH_PERIOD_H4` | 4 saat |
| `QH_PERIOD_D1` | 1 gün |
| `QH_PERIOD_W1` | 1 hafta |
| `QH_PERIOD_MN1` | 1 ay |

> Erişim: `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1`. (Not: bu, metodun
> beklediği `market_info` enum’udur — bağımsız `quote_history` modülündeki benzer adlı
> `QHB_PERIOD_*` değildir.)

---

## 🧩 Notlar ve ipuçları

* **Doğru enum’u kullanın.** Metot `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`) bekler. Başka bir modülden geçirilen bir değer eşleşmez.
* **`from_time` / `to_time` zorunludur** ve datetime’dır (UTC) — aralık, geri aldığınız çubuk sayısını sınırlar.
* **`tick_volume` ile `real_volume`.** FX’te çoğu aracı kurum tick hacmi bildirir; `real_volume` çoğu zaman 0’dır.
* **Çubuklar zamana göre sıralıdır** (`time`); `index` serideki konumlarıdır.
* **Tek bir canlı fiyat için** [quote](quote.md); canlı akış için [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) kullanın.

---

## 🔗 Kullanım örnekleri

### 1) Son N saatlik çubuğu alın

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def recent_bars(account, symbol: str = "EURUSD", hours: int = 48):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=hours), end,
    )
    bars = data.historical_quotes
    print(f"{len(bars)} H1 çubuğu")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} vol={b.tick_volume}")
    return bars
```

### 2) Kapanışların basit hareketli ortalaması

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def sma(account, symbol: str, period: int = 20):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=period * 2), end,
    )
    closes = [b.close for b in data.historical_quotes][-period:]
    if len(closes) < period:
        return None
    value = sum(closes) / period
    print(f"SMA({period}) {symbol} = {value:.5f}")
    return value
```

### 3) Ortalama günlük aralık (son 14 gün)

Günlük çubuklardan hızlı bir ATR tarzı volatilite okuması.

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def avg_daily_range(account, symbol: str = "EURUSD", days: int = 14):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_D1,
        end - timedelta(days=days * 2), end,
    )
    ranges = [b.high - b.low for b in data.historical_quotes][-days:]
    adr = sum(ranges) / len(ranges) if ranges else 0.0
    print(f"ADR({days}) {symbol} = {adr:.5f}")
    return adr
```

---

## ⚠️ Tuzaklar

* **Yanlış zaman dilimi enum’u.** `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*` kullanın — diğer modüldeki `QHB_PERIOD_*` değil.
* **Aralık çok geniş.** Uzun bir aralıkta sıkı bir zaman dilimi çok sayıda çubuk döndürür — pencereyi ihtiyacınız olanla sınırlayın.
* **Kısmi son çubuk.** En son çubuk hâlâ oluşuyor olabilir; geçici kabul edin.
* **Boş sonuç.** Hafta sonları/tatiller veya seans dışı bir aralık az sayıda veya hiç çubuk vermeyebilir — indekslemeden önce koruma koyun.

---

## 🧪 Test önerileri

* **Mutlu yol.** Son 48 saatlik H1, `high >= low` ve `low <= close <= high` ile makul bir çubuk sayısı döndürür.
* **Sıralama.** Çubuklar `time` içinde artandır; son çubuğun zamanı şimdiye yakındır.
* **Zaman dilimi ölçeklemesi.** 14 günlük D1 yaklaşık 10–14 çubuk döndürür (işlem günleri), H1’den çok daha az.

---

## 📚 Ayrıca bakın

* [Fiyat](quote.md)
* [Birden fazla fiyat](quote_many.md)
* [Sembol tick akışı](../5. Streaming_Methods/on_symbol_tick.md)

* **Geri dön:** [Semboller ve Fiyatlar — Genel bakış](Symbols_Quotes.Overview.md) · [MT4Account — Ana genel bakış](../MT4Account.Master.Overview.md)
