# ချိတ်ဆက်မှုအခြေအနေ Stream

> Terminal ချိတ်ဆက်မှုအခြေအနေ ပြောင်းလဲမှုများ၏ live async stream။

**API အချက်အလက်:**

* **အောက်ခြေအလွှာ API:** `MT4Account.on_connect_state(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC service:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **Payload:** `ConnectStateData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** Terminal ၏ ချိတ်ဆက်မှုအခြေအနေ — ချိတ်ဆက်/အသက်ရှင် flag များ၊ server နှင့် အကောင့်၊ timestamp နှင့်အတူ — ကို ထုတ်ပေးသော async generator။
* **ဘာကြောင့် လိုအပ်သလဲ။** ကျန်းမာရေး စောင့်ကြည့်ခြင်းနှင့် အလိုအလျောက် ပြန်လည်ရရှိခြင်းအတွက် ချိတ်ဆက်မှု ပြောင်းလဲမှုများ (ပြတ်တောက်ခြင်း၊ ပြန်လည်ရရှိခြင်း) ကို တုံ့ပြန်ရန်။
* **ဘယ်အချိန် သုံးရမလဲ။** ကြာရှည် လည်ပတ်သော bot ကို ကြီးကြပ်သည့်အခါ။ `cancellation_event` ဖြင့် မောင်းနှင်ပါ။

---

## 🎯 ရည်ရွယ်ချက်

* Terminal session အတွက် ချိတ်ဆက် / အသက်ရှင် flag များ
* Server နှင့် အကောင့် အကြောင်းအရာ
* ဖြစ်ရပ် timestamp များနှင့် အမှားစာသား (ရှိလျှင်)

---

## Method လက်မှတ်

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request မက်ဆေ့ချ်:**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // လက်ရှိ session အတွက် ချန်လှပ်ပါ
}
```

**Payload မက်ဆေ့ချ်:**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // ဥပမာ "Connected"
  bool is_connected = 3;
  bool is_alive = 4;
  bool api_is_alive = 5;
  string server = 6;
  uint64 account = 7;
  string error_message = 8;
  Timestamp timestamp = 9;
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `terminal_ids` | list[str], ရွေးချယ်နိုင် | သတ်မှတ်ထားသော terminal id များသို့ ကန့်သတ်ပါ; လက်ရှိ session အတွက် ချန်လှပ်ပါ။ |
| `cancellation_event` | asyncio.Event, ရွေးချယ်နိုင် | Stream ကို ရပ်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `ConnectStateData` ၏ async generator

| Field | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `state` | `str` | အခြေအနေ အညွှန်း (ဥပမာ `"Connected"`) |
| `is_connected` | `bool` | Session သည် server သို့ ချိတ်ဆက်ထားသည် |
| `is_alive` | `bool` | Terminal အသက်ရှင်နေသည် |
| `api_is_alive` | `bool` | API အလွှာ အသက်ရှင်နေသည် |
| `server` | `str` | Server အမည် |
| `account` | `int` | အကောင့် login |
| `error_message` | `str` | အမှားစာသား၊ ရှိလျှင် |
| `timestamp` | `datetime` | ဖြစ်ရပ်အချိန် |
| `id` | `str` | Terminal/session id |

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **`state` သည် string ဖြစ်သည်**၊ enum မဟုတ်ပါ — `"Connected"` ကဲ့သို့ အညွှန်းများနှင့် နှိုင်းယှဉ်ပါ၊ သို့မဟုတ် `is_connected` / `is_alive` boolean များကို အားကိုးပါ။
* **အသက်ရှင်မှု flag သုံးခု။** `is_connected` (broker သို့)၊ `is_alive` (terminal)၊ `api_is_alive` (gateway) — ကျန်းမာသော session တွင် သုံးခုလုံး true ဖြစ်သည်။
* **Flag တစ်ခု false ဖြစ်သွားလျှင် `error_message` ကို စစ်ပါ** — အကြောင်းရင်းကို သယ်ဆောင်သည်။
* **ဈေးကွက်အချိန်နှင့် မသက်ဆိုင်ဘဲ အလုပ်လုပ်သည်** — ဈေးနှုန်းမဟုတ်ဘဲ session ကျန်းမာရေးကို အစီရင်ခံသည်။
* **`cancellation_event` ကို အမြဲ ပေးပြီး** ရပ်ရန် `.set()` လုပ်ပါ — [gRPC Stream စီမံခန့်ခွဲမှု](../../All_Guides/GRPC_STREAM_MANAGEMENT.md) ကို ကြည့်ပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) ချိတ်ဆက်မှုအခြေအနေကို စောင့်ကြည့်ခြင်း

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} ချိတ်ဆက်={ev.is_connected} အသက်ရှင်={ev.is_alive} "
                  f"server={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) ချိတ်ဆက်သည်အထိ စောင့်ခြင်း

Session က ကျန်းမာသော အခြေအနေကို အစီရင်ခံသည်အထိ ပိတ်ဆို့စောင့်ပါ (timeout နှင့်အတူ)။

```python
import asyncio

async def wait_connected(account, timeout=30) -> bool:
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if ev.is_connected and ev.is_alive:
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

### 3) ချိတ်ဆက်မှု ပြတ်လျှင် သတိပေးခြင်း

ချိတ်ဆက်မှု ပြတ်သွားသည့်အခိုက် callback ကို ခေါ်ပါ။

```python
import asyncio

async def on_disconnect(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if not ev.is_connected or not ev.is_alive:
                callback(ev.state, ev.error_message)
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **`state` သည် လွတ်လပ်သော စာသားဖြစ်သည်။** ဖြစ်နိုင်သည့်နေရာတွင် string ကိုက်ညီမှုထက် boolean flag များကို ဦးစားပေးပါ။
* **ပယ်ဖျက်မှု မရှိလျှင် = ယိုစိမ့်မှု။** သင် `.set()` လုပ်သော `cancellation_event` ဖြင့် ရပ်ပါ။
* **ဖြစ်ရပ်များ ကျဲပါးသည်။** အခြေအနေကို ပြောင်းလဲမှု/heartbeat တွင် အစီရင်ခံသည် — တည်ငြိမ်သော stream ကို မမျှော်လင့်ပါနှင့်; စောင့်သည့်အခါ timeout သုံးပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **ကျန်းမာသော session။** ချိတ်ဆက်ပြီး မကြာမီ ဖြစ်ရပ်တစ်ခုတွင် `state == "Connected"` နှင့် အသက်ရှင်မှု flag သုံးခုလုံး true ဖြစ်ရမည်။
* **`wait_connected`။** Live demo session တွင် timeout အတွင်း True ပြန်ပေးသည်။
* **သန့်ရှင်းစွာ ရပ်ခြင်း။** `cancellation_event.set()` သည် task များ မကျန်ရစ်ဘဲ loop ကို အဆုံးသတ်သည်။

---

## 📚 ဆက်စပ်ကြည့်ရန်

* [Trade ဖြစ်ရပ် Stream](on_trade.md)
* [ဖွင့်ထားသော Order အမြတ် Stream](on_opened_orders_profit.md)
* [gRPC Stream စီမံခန့်ခွဲမှု](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ပြန်သွားရန်:** [Streaming Method များ — အကျဉ်းချုပ်](Streaming_Methods.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
