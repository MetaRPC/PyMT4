# Trade ဖြစ်ရပ် Stream

> Trade ဖြစ်ရပ်များ၏ live async stream — order ဖွင့်ခြင်း၊ အပ်ဒိတ်ခြင်းနှင့် ဖယ်ရှားခြင်း။

**API အချက်အလက်:**

* **အောက်ခြေအလွှာ API:** `MT4Account.on_trade(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC service:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **Payload:** `OnTradeData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** Order ၏ သက်တမ်းစက်ဝန်း ပြောင်းလဲသည့်အခါတိုင်း — အသစ်၊ ပြင်ဆင်၊ ပိတ်/ဖယ်ရှား — ဖြစ်ပေါ်သော async generator။
* **ဘာကြောင့် လိုအပ်သလဲ။** Poll မလုပ်ဘဲ order လှုပ်ရှားမှုကို ချက်ချင်း တုံ့ပြန်ရန် (စောင့်ကြည့်မှုများ၊ copier များ၊ dashboard များ)။
* **ဘယ်အချိန် သုံးရမလဲ။** Order များပတ်လည် မည်သည့် ဖြစ်ရပ်အခြေခံ logic မဆို။ `cancellation_event` ဖြင့် မောင်းနှင်ပါ။

---

## 🎯 ရည်ရွယ်ချက်

* အသစ် / အပ်ဒိတ် / ဖယ်ရှားထားသော order ဖြစ်ရပ်များ
* Order တစ်ခုချင်း operation အမျိုးအစား (`SUB_OP_*`)
* ဖြစ်ရပ်အုပ်စု အမျိုးအစား (အမြတ်နှင့် အပ်ဒိတ်)
* ဖြစ်ရပ်တိုင်းနှင့်အတူ အကောင့် snapshot

---

## Method လက်မှတ်

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request မက်ဆေ့ချ်:**

```protobuf
message OnTradeRequest {}
```

**Payload မက်ဆေ့ချ်:**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // တစ်ခုချင်းတွင် previous / current ပါသည်
  repeated OnTradeOrderInfo removed_orders = 3;
  repeated OnTradeOrderInfo new_history_orders = 4;
}

message OnTradeOrderInfo {
  int32 ticket = 2;
  double lots = 7;
  double open_price = 9;
  double order_profit = 11;
  double stop_loss = 12;
  string symbol = 14;
  double take_profit = 15;
  SUB_ORDER_OPERATION_TYPE type = 16;
  // ... index, is_history, comment, commission, magic_number, open_time, swap, close_price, close_time, account_login
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event, ရွေးချယ်နိုင် | Stream ကို ရပ်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `OnTradeData` ၏ async generator

| Field | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | ဖြစ်ရပ်အုပ်စု (အမြတ်နှင့် အပ်ဒိတ်) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | အသစ် ဖွင့်/ထားသော order များ |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | ပြောင်းလဲသော order များ (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | ပိတ် / ဖျက်ထားသော order များ |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | မှတ်တမ်းသို့ ရွှေ့သွားသော order များ |

`OnTradeOrderInfo` တစ်ခုချင်းတွင် `ticket`, `symbol`, `lots`, `open_price`, `stop_loss`, `take_profit`, `order_profit` နှင့် `type` (`SUB_ORDER_OPERATION_TYPE`) ပါသည်။

---

## 🧱 ဆက်စပ် enum များ (proto မှ)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — အကွက် `type`

| ကိန်းသေ | တန်ဖိုး | အဓိပ္ပာယ် |
|----------|-------|---------|
| `OrderProfit` | 0 | အမြတ်အပ်ဒိတ် အုပ်စု |
| `OrderUpdate` | 1 | Order သက်တမ်းစက်ဝန်း ပြောင်းလဲမှု |

### `SUB_ORDER_OPERATION_TYPE` — order `type` အမျိုးအစား

| ကိန်းသေ | တန်ဖိုး | အဓိပ္ပာယ် |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | Market buy |
| `SUB_OP_SELL` | 1 | Market sell |
| `SUB_OP_BUYLIMIT` | 2 | Buy limit |
| `SUB_OP_SELLLIMIT` | 3 | Sell limit |
| `SUB_OP_BUYSTOP` | 4 | Buy stop |
| `SUB_OP_SELLSTOP` | 5 | Sell stop |

> `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` နှင့်
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate` မှတစ်ဆင့် ဝင်ရောက်ပါ။

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **ဖြစ်ရပ်တစ်ခုလျှင် ပုံး လေးခု။** `event_data` သည် ပြောင်းလဲမှုများကို `new_orders`, `updated_orders`, `removed_orders`, `new_history_orders` အဖြစ် ခွဲသည် — သင် စိတ်ဝင်စားသောအရာများကို iterate လုပ်ပါ။
* **အပ်ဒိတ်များတွင် မတိုင်မီ/ပြီးနောက် ပါသည်။** `updated_orders` အရာတစ်ခုချင်းတွင် `.previous` နှင့် `.current` (နှစ်ခုလုံး `OnTradeOrderInfo`) ရှိသည် — အတိအကျ ဘာပြောင်းလဲသည်ကို ကြည့်ရန် နှိုင်းယှဉ်ပါ (ဥပမာ SL/TP)။
* **Order operation enum သည် trading နှင့် ကွဲပြားသည်။** Streaming သည် `SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`) ကို သုံးပြီး [order_send](../4. Trading_Operations/order_send.md) က သုံးသော `OC_OP_*` မဟုတ်ပါ — operation တူသော်လည်း enum ကွဲသည်။
* **`cancellation_event` ကို အမြဲ ပေးပြီး** ရပ်ရန် `.set()` လုပ်ပါ — [gRPC Stream စီမံခန့်ခွဲမှု](../../All_Guides/GRPC_STREAM_MANAGEMENT.md) ကို ကြည့်ပါ။
* **လှုပ်ရှားမှု မရှိလျှင် ဖြစ်ရပ် မရှိ။** ဘာမှ မကုန်သွယ်လျှင် ဘာမှ မထုတ်ပေးပါ — တိတ်ဆိတ်မည်ဟု မျှော်လင့်သောအခါ timeout သုံးပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) အသစ် order များကို မှတ်တမ်းတင်ခြင်း

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "BUY",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "SELL",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "BUY LIMIT",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "SELL LIMIT",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "BUY STOP",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "SELL STOP",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[အသစ်] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### 2) SL/TP ပြောင်းလဲမှုများကို စောင့်ကြည့်ခြင်း

ဘာရွေ့သည်ကို အတိအကျ အစီရင်ခံရန် `previous`/`current` အတွဲကို သုံးပါ။

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[ပြင်] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### 3) ပိတ်သည့်အခါတိုင်း callback ခေါ်ခြင်း

```python
import asyncio

async def on_close(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_trade(cancellation_event=cancel):
            for o in ev.event_data.removed_orders:
                callback(o)
    task = asyncio.create_task(pump())
    await stop.wait()
    cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **မှားသော enum။** ဤနေရာရှိ order operation များသည် `SUB_OP_*` ဖြစ်ပြီး `OC_OP_*` မဟုတ်ပါ — ရောသုံးလျှင် တိတ်တဆိတ် မကိုက်ညီပါ။
* **ပယ်ဖျက်မှု မရှိလျှင် = ယိုစိမ့်မှု။** သင် `.set()` လုပ်သော `cancellation_event` ဖြင့် stream ကို အမြဲ ရပ်ပါ။
* **တိတ်ဆိတ်သော ကာလများ။** Trading လှုပ်ရှားမှု မရှိ → ဖြစ်ရပ် မရှိ; အဆုံးမရှိ မပိတ်ဆို့ပါနှင့်၊ timeout သုံးပါ။
* **အပ်ဒိတ်များတွင် မတိုင်မီ/ပြီးနောက် လိုအပ်သည်။** ဘာပြောင်းလဲသည်ကို ယူဆမည့်အစား `previous` နှင့် `current` ကို နှိုင်းယှဉ်ပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **ဈေးကွက်ဖွင့်ချိန်။** စာရင်းသွင်းနေစဉ် 0.01 order တစ်ခု ဖွင့်ပြီး ပိတ်ပါ — `new_orders` တွင် ဦးစွာ မြင်ပြီးနောက် `removed_orders` တွင် မြင်ရမည်။
* **ပြင်ဆင်မှု။** Order ၏ SL ကို ပြောင်းပြီး `updated_orders` တွင် ကွဲပြားသော `previous`/`current` နှင့် ပေါ်လာကြောင်း အတည်ပြုပါ။
* **သန့်ရှင်းစွာ ရပ်ခြင်း။** `cancellation_event.set()` သည် task များ မကျန်ရစ်ဘဲ `async for` ကို အဆုံးသတ်သည်။

---

## 📚 ဆက်စပ်ကြည့်ရန်

* [Symbol Tick စီးကြောင်း](on_symbol_tick.md)
* [ဖွင့်ထားသော Order အမြတ် Stream](on_opened_orders_profit.md)
* [Order ပို့ခြင်း](../4. Trading_Operations/order_send.md)
* [gRPC Stream စီမံခန့်ခွဲမှု](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ပြန်သွားရန်:** [Streaming Method များ — အကျဉ်းချုပ်](Streaming_Methods.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
