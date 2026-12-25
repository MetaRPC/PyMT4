# Symbol-இன் Tick Stream

> ஒன்று அல்லது பல symbol-களுக்கான tick (bid/ask) புதுப்பிப்புகளின் நேரடி async stream.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.on_symbol_tick(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **Payload:** `OnSymbolTickData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** Subscribe செய்த symbol-இன் விலை மாறும் ஒவ்வொரு முறையும் ஒரு tick-ஐத் திருப்பி அளிக்கும் async generator.
* **இது ஏன் தேவை.** [quote](../3. Symbols_Quotes/quote.md)-ஐ poll செய்வதற்குப் பதிலாக விலைக்கு நேரடியாகப் பதிலளிக்க.
* **எப்போது பயன்படுத்த வேண்டும்.** நேரடி strategy-கள், dashboard-கள், spread/விலை கண்காணிப்புகள். எப்போதும் `cancellation_event` மூலம் இயக்குங்கள்.

---

## 🎯 நோக்கம்

* Symbol வாரியான நேரடி bid/ask
* ஒரே stream-இல் பல symbol-களுக்கு subscribe செய்தல்
* Cancellation event வழியாக சுத்தமான நிறுத்தம்

---

## Method கையொப்பம்

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**Payload செய்தி:**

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

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `symbols` | `list[str]` | Subscribe செய்ய வேண்டிய symbol-கள். |
| `cancellation_event` | asyncio.Event, விருப்பமானது | Stream-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `OnSymbolTickData`-இன் async generator

ஒவ்வொரு உருப்படியிலும் `symbol_tick` (`OnSymbolMqlTickInfo`) உள்ளது:

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `symbol` | `str` | Symbol |
| `bid` / `ask` | `float` | தற்போதைய bid / ask |
| `last` | `float` | கடைசி விலை (வழங்கப்பட்டால்) |
| `volume` | `int` | Tick volume |
| `time` / `time_utc` | `datetime` | Tick நேரம் (server / UTC) |

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **`async for` மூலம் நுகருங்கள்.** ஒவ்வொரு சுழற்சியும் subscribe செய்த symbol-களில் ஒன்றின் ஒரு tick — அவற்றை வேறுபடுத்த `tick.symbol`-ஐச் சரிபார்க்கவும்.
* **எப்போதும் `cancellation_event`-ஐ அனுப்பி**, சுத்தமாக நிறுத்த `.set()` செய்யுங்கள்; இல்லையெனில் stream (மற்றும் அதன் மறுஇணைப்பு loop) தொடர்ந்து இயங்கும் — [gRPC Stream மேலாண்மை](../../All_Guides/GRPC_STREAM_MANAGEMENT.md) பார்க்கவும்.
* **தானியங்கி மறுஇணைப்பு.** தற்காலிக gRPC துண்டிப்புகள் உள்ளுக்குள் மீண்டும் முயலப்படும்; மறுஇணைப்புக்குப் பிறகும் உங்கள் `async for` தொடர்ந்து திருப்பி அளிக்கும்.
* **மூடிய சந்தையில் tick இல்லை.** வார இறுதி/விடுமுறைகளில் stream திறந்தே இருக்கும் ஆனால் எதையும் திருப்பி அளிக்காது — எப்போதும் தடுக்கப்படாமல் இருக்க timeout பயன்படுத்துங்கள்.
* **ஒரே முறை விலைக்கு** [quote](../3. Symbols_Quotes/quote.md) பயன்படுத்துங்கள்; பலவற்றை ஒரே நேரத்தில் [quote_many](../3. Symbols_Quotes/quote_many.md).

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) N tick-களை stream செய்து பின் நிறுத்துங்கள்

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

### 2) Symbol வாரியான சமீபத்திய விலையை வைத்திருங்கள்

வேறு இடத்திலிருந்து படிக்கக்கூடிய நேரடி snapshot dict-ஐப் பராமரிக்கவும்.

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
    await stop.wait()          # அழைப்பாளர் நிறுத்தத்தைச் சமிக்ஞை செய்யும் வரை இயங்கவும்
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) விலை நிலையில் எச்சரிக்கை விடுங்கள்

இலக்கு அடையும் உடனே stream-ஐ நிறுத்துங்கள்.

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} {target}-ஐ அடைந்தது (bid={bid:.5f})")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **ரத்து இல்லாமல் = கசிவு.** நீங்கள் அமைக்கும் `cancellation_event` இல்லாமல், stream மற்றும் அதன் மறுஇணைப்பு loop எப்போதும் இயங்கும்.
* **அமைதியான சந்தையில் தடுத்தல்.** மூடிய session-கள் tick-களைத் திருப்பி அளிக்காது — நுகர்வை `asyncio.wait_for`/`asyncio.timeout`-இல் சுற்றுங்கள்.
* **ஒவ்வொரு tick வேலையும் வேகமாக இருக்க வேண்டும்.** Loop-க்குள் கனமான செயலாக்கம் stream-ஐத் தேக்கும் — queue/task-க்கு மாற்றுங்கள்.
* **Symbol-களை வேறுபடுத்துங்கள்.** பல symbol-களுடன், எப்போதும் `tick.symbol`-இல் கிளைபிரியுங்கள்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **சந்தை திறந்திருக்கும்போது.** திரவ symbol-க்கு subscribe செய்தால் ஒரு வினாடிக்குள் tick-கள் கிடைக்கும்; `ask >= bid`.
* **சுத்தமான நிறுத்தம்.** `cancellation_event.set()`-க்குப் பிறகு `async for` task-களைக் கசியவிடாமல் உடனடியாக வெளியேறும்.
* **Timeout பாதை.** மூடிய சந்தையில், `wait_for(..., timeout=5)` தொங்காமல் திரும்பும்/எழுப்பும்.

---

## 📚 மேலும் பார்க்க

* [சமீபத்திய Quote](../3. Symbols_Quotes/quote.md)
* [வர்த்தக நிகழ்வு Stream](on_trade.md)
* [gRPC Stream மேலாண்மை](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **திரும்ப:** [Streaming முறைகள் — மேலோட்டம்](Streaming_Methods.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
