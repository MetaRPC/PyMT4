# ဖွင့်ထားသော Order Ticket Stream

> Live ဖွင့်ထားသော ticket စာရင်းများ၏ အချိန်မှန် stream — position များနှင့် pending order များ။

**API အချက်အလက်:**

* **အောက်ခြေအလွှာ API:** `MT4Account.on_opened_orders_tickets(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC service:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **Payload:** `OnOpenedOrdersTicketsData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** ပေါ့ပါးသော heartbeat: `pull_interval_milliseconds` တိုင်းတွင် လက်ရှိ ဖွင့်ထားသော position နှင့် pending-order ticket စာရင်းများကို ထုတ်ပေးသည်။
* **ဘာကြောင့် လိုအပ်သလဲ။** Order အသေးစိတ် အပြည့် မဆွဲဘဲ "ယခု ဘာဖွင့်ထားသလဲ?" ကို ဈေးသက်သာစွာ စောင့်ကြည့်ရန်။
* **ဘယ်အချိန် သုံးရမလဲ။** ပြောင်းလဲမှု ရှာဖွေခြင်းနှင့် အသက်ရှင်မှု။ အသေးစိတ် အပြည့်အတွက် တစ်ခုခု ပြောင်းလဲသောအခါ [opened_orders](../2. Orders_History/opened_orders.md) ကို ရယူပါ။

---

## 🎯 ရည်ရွယ်ချက်

* Position နှင့် pending ticket စာရင်းများကို သီးခြားခွဲခြင်း
* Server ဘက် နမူနာယူ ကြားကာလ
* စောင့်ကြည့် loop များအတွက် အနည်းဆုံး payload

---

## Method လက်မှတ်

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request မက်ဆေ့ချ်:**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**Payload မက်ဆေ့ချ်:**

```protobuf
message OnOpenedOrdersTicketsData {
  repeated int32 position_tickets = 1;
  repeated int32 pending_order_tickets = 2;
  Timestamp server_time = 3;
  Timestamp server_time_utc = 4;
  string terminal_instance_guid_id = 5;
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | Server က ticket စာရင်းများကို မည်မျှကြာကြာ နမူနာယူသည်။ မူရင်း 500။ |
| `cancellation_event` | asyncio.Event, ရွေးချယ်နိုင် | Stream ကို ရပ်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `OnOpenedOrdersTicketsData` ၏ async generator

| Field | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | ဖွင့်ထားသော position (market order) ticket များ |
| `pending_order_tickets` | `list[int]` | Pending order ticket များ |
| `server_time` / `server_time_utc` | `datetime` | နမူနာအချိန် (server / UTC) |

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **ဤနေရာတွင် position နှင့် pending များကို ခွဲထားသည်** — တစ်ကြိမ်တည်း ခေါ်သော [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) သည် ပြားသော စာရင်းတစ်ခု ပြန်ပေးသည်နှင့် မတူပါ။
* **`pull_interval_milliseconds` ကို ချိန်ညှိပါ။** 500 ms သည် တုံ့ပြန်မှု မြန်သည်; နှေးသော strategy များအတွက် ဆူညံမှု လျှော့ရန် တိုးပါ (ဥပမာ 2000)။
* **ပြောင်းလဲမှုတွင် အသေးစိတ် ရယူပါ။** Ticket အစု ပြောင်းလဲသောအခါ [opened_orders](../2. Orders_History/opened_orders.md) ကို တစ်ကြိမ် ခေါ်ပါ — အသေးစိတ် အပြည့်ကို stream မလုပ်ပါနှင့်။
* **`cancellation_event` ကို အမြဲ ပေးပြီး** ရပ်ရန် `.set()` လုပ်ပါ — [gRPC Stream စီမံခန့်ခွဲမှု](../../All_Guides/GRPC_STREAM_MANAGEMENT.md) ကို ကြည့်ပါ။
* **ဈေးကွက်ပိတ်နေချိန်တွင်ပင် ဤ heartbeat အလုပ်လုပ်သည်** (tick မဟုတ်ဘဲ လက်ရှိအခြေအနေကို နမူနာယူသည်)။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) ဖွင့်ထားသော ticket များ၏ heartbeat

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"position={list(ev.position_tickets)} pending={list(ev.pending_order_tickets)}")
```

### 2) ဖွင့်/ပိတ် position များကို ရှာဖွေခြင်း

ဆက်တိုက် နမူနာများကို နှိုင်းယှဉ်ပြီး ပြောင်းလဲမှုတွင်သာ လုပ်ဆောင်ပါ။

```python
import asyncio

async def watch_positions(account, stop: asyncio.Event):
    prev = set()
    cancel = asyncio.Event()
    async def pump():
        nonlocal prev
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            now = set(ev.position_tickets)
            if now != prev:
                print("ဖွင့်:", now - prev, "ပိတ်:", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3) Pending order ပေါ်လာလျှင် တုံ့ပြန်ခြင်း

```python
import asyncio

async def wait_for_pending(account, timeout=30):
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            if ev.pending_order_tickets:
                return list(ev.pending_order_tickets)
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return []
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **Id များသာ။** ဤနေရာတွင် ဈေးနှုန်း/အမြတ် မပါ — အသေးစိတ်အတွက် [opened_orders](../2. Orders_History/opened_orders.md) ကို ရယူပါ။
* **ပယ်ဖျက်မှု မရှိလျှင် = ယိုစိမ့်မှု။** သင် `.set()` လုပ်သော `cancellation_event` ဖြင့် ရပ်ပါ။
* **ကြားကာလ အလဲအလှယ်။** `pull_interval_milliseconds` သေးလွန်းလျှင် ဆူညံသည်; ကြီးလွန်းလျှင် နှောင့်နှေးသည် — သင့်လိုအပ်ချက်အလိုက် ချိန်ညှိပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **ရှိပြီးသား order များ။** ဖွင့်ထားသော order များရှိလျှင် `position_tickets` သည် တစ်ကြိမ်တည်း ခေါ်သော [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) နှင့် ကိုက်ညီသည်။
* **ပြောင်းလဲမှု ရှာဖွေခြင်း။** Order တစ်ခု ဖွင့်ပြီး ပိတ်ကာ ကွာခြားချက်က ဖွင့်တစ်ကြိမ်၊ ပိတ်တစ်ကြိမ် အစီရင်ခံကြောင်း အတည်ပြုပါ။
* **သန့်ရှင်းစွာ ရပ်ခြင်း။** `cancellation_event.set()` သည် task များ မကျန်ရစ်ဘဲ loop ကို အဆုံးသတ်သည်။

---

## 📚 ဆက်စပ်ကြည့်ရန်

* [ဖွင့်ထားသော Order Ticket များ](../2. Orders_History/opened_orders_tickets.md)
* [ဖွင့်ထားသော Order အမြတ် Stream](on_opened_orders_profit.md)
* [gRPC Stream စီမံခန့်ခွဲမှု](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ပြန်သွားရန်:** [Streaming Method များ — အကျဉ်းချုပ်](Streaming_Methods.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
