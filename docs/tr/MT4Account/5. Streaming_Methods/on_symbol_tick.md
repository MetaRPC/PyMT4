# Sembol Tick Akışı

> Bir veya daha fazla sembol için tick (bid/ask) güncellemelerinin canlı async akışı.

**API bilgileri:**

* **Düşük seviye API:** `MT4Account.on_symbol_tick(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **Yük:** `OnSymbolTickData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Abone olunan bir sembolün fiyatı her değiştiğinde bir tick üreten async generator.
* **Neden gerekir.** [quote](../3. Symbols_Quotes/quote.md) yoklamak yerine fiyata gerçek zamanlı tepki vermek.
* **Ne zaman kullanılır.** Canlı stratejiler, panolar, spread/fiyat izleyicileri. Her zaman bir `cancellation_event` ile yönetin.

---

## 🎯 Amaç

* Sembol başına canlı bid/ask
* Tek akışta birkaç sembole abone olma
* İptal olayıyla temiz durdurma

---

## Metot imzası

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**Yük mesajı:**

```protobuf
message OnSymbolTickData {
  OnSymbolMqlTickInfo symbol_tick = 1;
  string terminal_instance_guid_id = 2;
}

message OnSymbolMqlTickInfo {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double bid = 3;
  double ask = 4;
  double last = 5;
  uint64 volume = 6;
  int64 time_msc = 7;
  int64 time_msc_utc = 8;
  string symbol = 9;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `symbols` | `list[str]` | Abone olunacak semboller. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | Akışı durdurmak için ayarlayın. |

---

## ⬆️ Çıktı — `OnSymbolTickData` async generator'ı

Her öğede `symbol_tick` (`OnSymbolMqlTickInfo`) bulunur:

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `symbol` | `str` | Sembol |
| `bid` / `ask` | `float` | Güncel bid / ask |
| `last` | `float` | Son fiyat (sağlanmışsa) |
| `volume` | `int` | Tick hacmi |
| `time` / `time_utc` | `datetime` | Tick zamanı (sunucu / UTC) |

---

## 🧩 Notlar ve ipuçları

* **`async for` ile tüketin.** Her yineleme, abone olunan sembollerden birine ait bir tick'tir — ayırt etmek için `tick.symbol` kontrol edin.
* **Her zaman bir `cancellation_event` geçirin** ve temiz durdurmak için `.set()` çağırın; aksi halde akış (ve yeniden bağlanma döngüsü) çalışmaya devam eder — bkz. [gRPC Akış Yönetimi](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **Otomatik yeniden bağlanma.** Geçici gRPC kopmaları arka planda yeniden denenir; `async for` yeniden bağlanma boyunca üretmeye devam eder.
* **Kapalı piyasada tick yoktur.** Hafta sonları/tatillerde akış açık kalır ama hiçbir şey üretmez — sonsuza kadar beklememek için zaman aşımı kullanın.
* **Tek seferlik fiyat için** [quote](../3. Symbols_Quotes/quote.md) kullanın; birkaçını birden almak için [quote_many](../3. Symbols_Quotes/quote_many.md).

---

## 🔗 Kullanım örnekleri

### 1) N tick akıtın, sonra durun

```python
import asyncio

async def first_ticks(account, symbol="EURUSD", n=5):
    cancel = asyncio.Event()
    count = 0
    async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
        t = td.symbol_tick
        print(f"{t.symbol}: bid={t.bid:.5f} ask={t.ask:.5f}")
        count += 1
        if count >= n:
            cancel.set()
            break
```

### 2) Sembol başına en son fiyatı tutun

Başka yerden okuyabileceğiniz canlı bir anlık görüntü sözlüğü tutun.

```python
import asyncio

async def live_prices(account, symbols, stop: asyncio.Event):
    latest = {}
    cancel = asyncio.Event()
    async def pump():
        async for td in account.on_symbol_tick(symbols, cancellation_event=cancel):
            t = td.symbol_tick
            latest[t.symbol] = (t.bid, t.ask)
    task = asyncio.create_task(pump())
    await stop.wait()          # çağıran dur sinyali verene kadar çalış
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) Bir fiyat seviyesinde uyarı verin

Hedefe ulaşılır ulaşılmaz akışı durdurun.

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} hedefe ulaştı {target} (bid={bid:.5f})")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ Tuzaklar

* **İptal yoksa sızıntı olur.** Ayarladığınız bir `cancellation_event` olmadan akış ve yeniden bağlanma döngüsü sonsuza kadar çalışır.
* **Sessiz piyasada beklemek.** Kapalı oturumlar tick üretmez — tüketimi `asyncio.wait_for`/`asyncio.timeout` içine alın.
* **Tick başına iş hızlı olmalıdır.** Döngü içindeki ağır işleme akışı yedekler — bir kuyruğa/göreve aktarın.
* **Sembolleri ayırt edin.** Birden fazla sembolde her zaman `tick.symbol` üzerinden dallanın.

---

## 🧪 Test önerileri

* **Piyasa açık.** Likit bir sembole abone olmak bir saniye içinde tick üretir; `ask >= bid`.
* **Temiz durdurma.** `cancellation_event.set()` sonrasında `async for` görev sızdırmadan hemen çıkar.
* **Zaman aşımı yolu.** Kapalı piyasada `wait_for(..., timeout=5)` asılı kalmak yerine döner veya istisna fırlatır.

---

## 📚 Ayrıca bakınız

* [Fiyat](../3. Symbols_Quotes/quote.md)
* [İşlem Olayları Akışı](on_trade.md)
* [gRPC Akış Yönetimi](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Geri dön:** [Akış Metotları — Genel Bakış](Streaming_Methods.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
