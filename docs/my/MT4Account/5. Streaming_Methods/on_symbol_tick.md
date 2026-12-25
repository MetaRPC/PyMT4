# Symbol Tick စီးကြောင်း

> Symbol တစ်ခု သို့မဟုတ် အများအတွက် tick (bid/ask) အပ်ဒိတ်များ၏ live async stream။

**API အချက်အလက်:**

* **အောက်ခြေအလွှာ API:** `MT4Account.on_symbol_tick(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC service:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **Payload:** `OnSymbolTickData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** စာရင်းသွင်းထားသော symbol ၏ ဈေးနှုန်း ပြောင်းလဲသည့်အခါတိုင်း tick တစ်ခု ထုတ်ပေးသော async generator။
* **ဘာကြောင့် လိုအပ်သလဲ။** [quote](../3. Symbols_Quotes/quote.md) ကို poll လုပ်မည့်အစား ဈေးနှုန်းကို အချိန်နှင့်တစ်ပြေးညီ တုံ့ပြန်ရန်။
* **ဘယ်အချိန် သုံးရမလဲ။** Live strategy များ၊ dashboard များ၊ spread/ဈေးနှုန်း စောင့်ကြည့်မှုများ။ `cancellation_event` ဖြင့် အမြဲ မောင်းနှင်ပါ။

---

## 🎯 ရည်ရွယ်ချက်

* Symbol တစ်ခုချင်း live bid/ask
* Stream တစ်ခုတွင် symbol အများအပြား စာရင်းသွင်းခြင်း
* Cancellation event ဖြင့် သန့်ရှင်းစွာ ရပ်ခြင်း

---

## Method လက်မှတ်

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request မက်ဆေ့ချ်:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**Payload မက်ဆေ့ချ်:**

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

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `symbols` | `list[str]` | စာရင်းသွင်းရမည့် symbol များ။ |
| `cancellation_event` | asyncio.Event, ရွေးချယ်နိုင် | Stream ကို ရပ်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `OnSymbolTickData` ၏ async generator

အရာတစ်ခုချင်းတွင် `symbol_tick` (`OnSymbolMqlTickInfo`) ပါသည်:

| Field | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `symbol` | `str` | Symbol |
| `bid` / `ask` | `float` | လက်ရှိ bid / ask |
| `last` | `float` | နောက်ဆုံးဈေးနှုန်း (ပေးထားလျှင်) |
| `volume` | `int` | Tick volume |
| `time` / `time_utc` | `datetime` | Tick အချိန် (server / UTC) |

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **`async for` ဖြင့် စားသုံးပါ။** Iteration တစ်ခုချင်းသည် စာရင်းသွင်းထားသော symbol တစ်ခုအတွက် tick တစ်ခုဖြစ်သည် — ခွဲခြားရန် `tick.symbol` ကို စစ်ပါ။
* **`cancellation_event` ကို အမြဲ ပေးပြီး** သန့်ရှင်းစွာ ရပ်ရန် `.set()` လုပ်ပါ၊ မဟုတ်ပါက stream (နှင့် ၎င်း၏ ပြန်ချိတ်ဆက် loop) ဆက်လည်ပတ်နေမည် — [gRPC Stream စီမံခန့်ခွဲမှု](../../All_Guides/GRPC_STREAM_MANAGEMENT.md) ကို ကြည့်ပါ။
* **အလိုအလျောက် ပြန်ချိတ်ဆက်ခြင်း။** ယာယီ gRPC ပြတ်တောက်မှုများကို အတွင်းပိုင်းတွင် ပြန်ကြိုးစားသည်; ပြန်ချိတ်ဆက်ပြီးနောက် သင့် `async for` ဆက်လက် ထုတ်ပေးသည်။
* **ဈေးကွက်ပိတ်နေချိန်တွင် tick မရှိ။** စနေ/တနင်္ဂနွေ/အားလပ်ရက်များတွင် stream ဖွင့်ထားသော်လည်း ဘာမှ မထုတ်ပေးပါ — အဆုံးမရှိ မပိတ်ဆို့စေရန် timeout သုံးပါ။
* **တစ်ကြိမ်တည်း ဈေးနှုန်းအတွက်** [quote](../3. Symbols_Quotes/quote.md) ကို သုံးပါ; တစ်ပြိုင်နက် အများအတွက် [quote_many](../3. Symbols_Quotes/quote_many.md) ကို သုံးပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) Tick N ခု stream လုပ်ပြီး ရပ်ခြင်း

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

### 2) Symbol တစ်ခုချင်း နောက်ဆုံးဈေးနှုန်း ထားရှိခြင်း

အခြားနေရာမှ ဖတ်နိုင်သော live snapshot dict ကို ထိန်းသိမ်းပါ။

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
    await stop.wait()          # ခေါ်သူက ရပ်ရန် အချက်ပြသည်အထိ လည်ပတ်ပါ
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) ဈေးနှုန်းအဆင့်တွင် သတိပေးခြင်း

ပစ်မှတ် ရောက်သည်နှင့် stream ကို ရပ်ပါ။

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} {target} သို့ ရောက် (bid={bid:.5f})")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **ပယ်ဖျက်မှု မရှိလျှင် = ယိုစိမ့်မှု။** သင် သတ်မှတ်သော `cancellation_event` မရှိလျှင် stream နှင့် ၎င်း၏ ပြန်ချိတ်ဆက် loop သည် အဆုံးမရှိ လည်ပတ်သည်။
* **တိတ်ဆိတ်သော ဈေးကွက်တွင် ပိတ်ဆို့ခြင်း။** ပိတ်ထားသော session များသည် tick မထုတ်ပေးပါ — စားသုံးမှုကို `asyncio.wait_for`/`asyncio.timeout` ဖြင့် ပတ်ပါ။
* **Tick တစ်ခုချင်း အလုပ် မြန်ရမည်။** Loop အတွင်း လေးလံသော လုပ်ဆောင်မှုသည် stream ကို စုပုံစေသည် — queue/task သို့ လွှဲပါ။
* **Symbol များကို ခွဲခြားပါ။** Symbol အများရှိလျှင် `tick.symbol` ပေါ်တွင် အမြဲ ခွဲပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **ဈေးကွက်ဖွင့်ချိန်။** အရည်အသွေးကောင်းသော symbol ကို စာရင်းသွင်းလျှင် တစ်စက္ကန့်အတွင်း tick များ ရရှိသည်; `ask >= bid`။
* **သန့်ရှင်းစွာ ရပ်ခြင်း။** `cancellation_event.set()` ပြီးနောက် `async for` သည် task များ မကျန်ရစ်ဘဲ ချက်ချင်း ထွက်သည်။
* **Timeout လမ်းကြောင်း။** ဈေးကွက်ပိတ်ချိန်တွင် `wait_for(..., timeout=5)` သည် ချိတ်မနေဘဲ ပြန်ပေး/raise လုပ်သည်။

---

## 📚 ဆက်စပ်ကြည့်ရန်

* [နောက်ဆုံး Quote](../3. Symbols_Quotes/quote.md)
* [Trade ဖြစ်ရပ် Stream](on_trade.md)
* [gRPC Stream စီမံခန့်ခွဲမှု](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ပြန်သွားရန်:** [Streaming Method များ — အကျဉ်းချုပ်](Streaming_Methods.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
