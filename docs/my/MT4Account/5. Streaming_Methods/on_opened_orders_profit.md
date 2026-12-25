# ဖွင့်ထားသော Order အမြတ် Stream

> Timer ပေါ်တွင် ထုတ်ပေးသော ဖွင့်ထားသော order များ၏ live P/L ticker — နှင့် အကောင့် snapshot။

**API အချက်အလက်:**

* **အောက်ခြေအလွှာ API:** `MT4Account.on_opened_orders_profit(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC service:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **Payload:** `OnOpenedOrdersProfitData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** `timer_period_milliseconds` တိုင်းတွင် ဖွင့်ထားသော order တစ်ခုချင်း၏ လက်ရှိ floating P/L ကို ထုတ်ပေးသည်။
* **ဘာကြောင့် လိုအပ်သလဲ။** Poll မလုပ်ဘဲ အချိန်နှင့်တစ်ပြေးညီ floating P/L — risk dashboard များ၊ trailing/exit logic။
* **ဘယ်အချိန် သုံးရမလဲ။** Live P/L စောင့်ကြည့်ခြင်းနှင့် အမြတ်ပစ်မှတ် အလိုအလျောက်လုပ်ခြင်း။ `cancellation_event` ဖြင့် မောင်းနှင်ပါ။

---

## 🎯 ရည်ရွယ်ချက်

* Order တစ်ခုချင်း live အမြတ်
* ထုတ်ပေးမှု ကြားကာလ ထိန်းချုပ်ခြင်း
* အပ်ဒိတ်တိုင်းနှင့်အတူ အကောင့် snapshot

---

## Method လက်မှတ်

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request မက်ဆေ့ချ်:**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**Payload မက်ဆေ့ချ်:**

```protobuf
message OnOpenedOrdersProfitData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  repeated OnOpenedOrdersProfitOrderInfo opened_orders_with_profit_updated = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnOpenedOrdersProfitOrderInfo {
  int32 ticket = 2;
  double lots = 6;
  double open_price = 8;
  double order_profit = 10;
  double stop_loss = 11;
  string symbol = 13;
  double take_profit = 14;
  SUB_ORDER_OPERATION_TYPE type = 15;
  // ... index, comment, commission, expiration, magic_number, open_time, swap
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | အပ်ဒိတ်များ မည်မျှကြာကြာ ထုတ်ပေးသည်။ မူရင်း 1000။ |
| `cancellation_event` | asyncio.Event, ရွေးချယ်နိုင် | Stream ကို ရပ်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `OnOpenedOrdersProfitData` ၏ async generator

| Field | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | ဖြစ်ရပ်အုပ်စု |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | Live P/L ပါသော ဖွင့်ထားသော order များ |

`OnOpenedOrdersProfitOrderInfo` တစ်ခုချင်းတွင် `ticket`, `symbol`, `order_profit`, `lots`, `open_price`, `stop_loss`, `take_profit` နှင့် `type` (`SUB_ORDER_OPERATION_TYPE`) ပါသည်။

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit` မှတစ်ဆင့် ဝင်ရောက်ပါ။

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **အမြတ် field သည် `order_profit` ဖြစ်သည်** (ဤအရာများတွင် `profit` မဟုတ်ပါ)။
* **Timer ဖြင့် မောင်းနှင်သည်။** အပ်ဒိတ်များသည် tick နှင့် မသက်ဆိုင်ဘဲ `timer_period_milliseconds` ပေါ်တွင် ရောက်လာသည် — ထို့ကြောင့် ဈေးနှုန်းပြောင်းလဲမှုများကြားတွင်ပင် P/L အပ်ဒိတ်များ ရရှိသည်။
* **[on_trade](on_trade.md) နှင့် တူညီသော operation enum။** Order `type` သည် `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) ဖြစ်သည်။
* **ဈေးကွက်ပိတ်နေချိန်တွင် အလုပ်လုပ်သည်** (လက်ရှိ order များကို timer ပေါ်တွင် ပြန်လည်တွက်ချက်သည်)၊ သို့သော် ဈေးနှုန်းမပြောင်းလျှင် P/L မရွေ့ပါ။
* **`cancellation_event` ကို အမြဲ ပေးပြီး** ရပ်ရန် `.set()` လုပ်ပါ — [gRPC Stream စီမံခန့်ခွဲမှု](../../All_Guides/GRPC_STREAM_MANAGEMENT.md) ကို ကြည့်ပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) Order တစ်ခုချင်း live P/L

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) စုစုပေါင်း floating အရှုံးတွင် သတိပေးခြင်း

စုစုပေါင်း floating P/L သည် ကန့်သတ်ချက်ကို ကျော်လွန်သောအခါ ရပ်ပြီး သတိပေးပါ။

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"floating: {total:+.2f}")
        if total <= max_loss:
            print(f"[သတိပေးချက်] floating {total:.2f} <= {max_loss} — risk လျှော့ပါ!")
            cancel.set()
            break
```

### 3) အမြတ်ပစ်မှတ် ရောက်လျှင် order ပိတ်ခြင်း

Stream ကို စောင့်ကြည့်ပြီး အမြတ်သည် ပစ်မှတ်သို့ ရောက်သောအခါ ticket ကို ပိတ်ပါ။

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} {target:.2f} သို့ ရောက် -> ပိတ်ပြီး")
                cancel.set()
                return
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **Field သည် `order_profit` ဖြစ်သည်။** `profit` မဟုတ်ပါ — အဖြစ်များသော `AttributeError`။
* **ပယ်ဖျက်မှု မရှိလျှင် = ယိုစိမ့်မှု။** သင် `.set()` လုပ်သော `cancellation_event` ဖြင့် ရပ်ပါ။
* **Loop အတွင်း လုပ်ဆောင်ခြင်း။** Stream အတွင်းမှ ပိတ်ခြင်း/ပြင်ခြင်းသည် အဆင်ပြေသော်လည်း tick တစ်ခုချင်း အလုပ်ကို ပေါ့ပါးစွာ ထားပါ။
* **ဗလာအကောင့်။** ဘာမှ မဖွင့်ထားလျှင် `opened_orders_with_profit_updated` သည် ဗလာဖြစ်သည်။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **ဖွင့်ထားသော order များရှိလျှင်။** အပ်ဒိတ်တိုင်းတွင် သင့်ဖွင့်ထားသော ticket များ စာရင်းပါသည်; `order_profit` သည် ဈေးနှုန်းနှင့်အတူ ရွေ့သည်။
* **စုစုပေါင်း။** ပေါင်းထားသော `order_profit` သည် [account_summary](../1. Account_Information/account_summary.md) မှ `equity − balance` နှင့် ခန့်မှန်းခြေ ကိုက်ညီသည်။
* **သန့်ရှင်းစွာ ရပ်ခြင်း။** `cancellation_event.set()` သည် task များ မကျန်ရစ်ဘဲ loop ကို အဆုံးသတ်သည်။

---

## 📚 ဆက်စပ်ကြည့်ရန်

* [ဖွင့်ထားသော Order Ticket Stream](on_opened_orders_tickets.md)
* [Trade ဖြစ်ရပ် Stream](on_trade.md)
* [အကောင့်အနှစ်ချုပ်](../1. Account_Information/account_summary.md)
* [gRPC Stream စီမံခန့်ခွဲမှု](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ပြန်သွားရန်:** [Streaming Method များ — အကျဉ်းချုပ်](Streaming_Methods.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
