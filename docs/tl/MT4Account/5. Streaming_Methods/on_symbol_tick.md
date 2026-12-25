# Stream ng Symbol Tick

> Live async stream ng tick (bid/ask) updates para sa isa o higit pang symbol.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.on_symbol_tick(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **Payload:** `OnSymbolTickData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Isang async generator na naglalabas ng tick tuwing nagbabago ang presyo ng naka-subscribe na symbol.
* **Bakit kailangan mo ito.** Para tumugon sa presyo nang real time sa halip na mag-poll ng [quote](../3. Symbols_Quotes/quote.md).
* **Kailan gagamitin.** Live strategies, dashboards, spread/price monitors. Laging patakbuhin ito gamit ang `cancellation_event`.

---

## 🎯 Layunin

* Live bid/ask bawat symbol
* Mag-subscribe sa ilang symbol sa iisang stream
* Malinis na paghinto sa pamamagitan ng cancellation event

---

## Lagda ng method

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**Payload message:**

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

## 🔽 Input

| Parameter | Uri | Paglalarawan |
|-----------|------|-------------|
| `symbols` | `list[str]` | Mga symbol na ise-subscribe. |
| `cancellation_event` | asyncio.Event, opsyonal | I-set para ihinto ang stream. |

---

## ⬆️ Output — async generator ng `OnSymbolTickData`

Bawat item ay may `symbol_tick` (`OnSymbolMqlTickInfo`):

| Field | Uri sa Python | Paglalarawan |
|-------|-------------|-------------|
| `symbol` | `str` | Symbol |
| `bid` / `ask` | `float` | Kasalukuyang bid / ask |
| `last` | `float` | Huling presyo (kung ibinigay) |
| `volume` | `int` | Tick volume |
| `time` / `time_utc` | `datetime` | Oras ng tick (server / UTC) |

---

## 🧩 Mga Tala at Tip

* **Konsumuhin gamit ang `async for`.** Bawat iteration ay isang tick para sa isa sa mga naka-subscribe na symbol — suriin ang `tick.symbol` para makilala sila.
* **Laging magpasa ng `cancellation_event`** at i-`.set()` ito para malinis na huminto, kung hindi ay patuloy na tatakbo ang stream (at ang reconnect loop nito) — tingnan ang [Pamamahala ng gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **Auto-reconnect.** Ang pansamantalang pagkaputol ng gRPC ay nire-retry sa ilalim; patuloy na naglalabas ang iyong `async for` pagkatapos ng reconnect.
* **Walang ticks sa closed market.** Sa weekends/holidays ay nananatiling bukas ang stream pero walang inilalabas — gumamit ng timeout para hindi ka mag-block magpakailanman.
* **Para sa one-shot na presyo** gamitin ang [quote](../3. Symbols_Quotes/quote.md); para sa ilan nang sabay-sabay, ang [quote_many](../3. Symbols_Quotes/quote_many.md).

---

## 🔗 Mga Halimbawa ng Paggamit

### 1) Mag-stream ng N ticks tapos huminto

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

### 2) Panatilihin ang pinakabagong presyo bawat symbol

Magpanatili ng live snapshot dict na mababasa mo mula sa ibang bahagi.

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
    await stop.wait()          # tumakbo hanggang mag-signal ng stop ang caller
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) Mag-alerto sa isang antas ng presyo

Ihinto ang stream sa sandaling maabot ang target.

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} umabot sa {target} (bid={bid:.5f})")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ Mga Dapat Iwasan

* **Walang cancellation = leak.** Kung walang `cancellation_event` na iyong ise-set, tatakbo magpakailanman ang stream at ang reconnect loop nito.
* **Pag-block sa tahimik na market.** Walang ticks ang closed sessions — balutin ang pagkonsumo sa `asyncio.wait_for`/`asyncio.timeout`.
* **Dapat mabilis ang trabaho bawat tick.** Ang mabigat na processing sa loob ng loop ay nagpapabagal sa stream — ilipat sa queue/task.
* **Kilalanin ang mga symbol.** Kapag maraming symbol, laging mag-branch ayon sa `tick.symbol`.

---

## 🧪 Mga Mungkahi sa Pag-test

* **Bukas ang market.** Ang pag-subscribe sa liquid na symbol ay naglalabas ng ticks sa loob ng isang segundo; `ask >= bid`.
* **Malinis na paghinto.** Pagkatapos ng `cancellation_event.set()` ay agad na lumalabas ang `async for` nang walang naiiwang task.
* **Landas ng timeout.** Sa closed market, ang `wait_for(..., timeout=5)` ay nagbabalik o nagtataas ng exception sa halip na mag-hang.

---

## 📚 Tingnan din

* [Quote](../3. Symbols_Quotes/quote.md)
* [Stream ng Trade Event](on_trade.md)
* [Pamamahala ng gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Bumalik sa:** [Mga Streaming Method — Pangkalahatang-ideya](Streaming_Methods.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
