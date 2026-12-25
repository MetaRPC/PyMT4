# ဖွင့်ထားသော Order များ

> လက်ရှိ ဖွင့်ထားသော order တိုင်း (market **နှင့်** pending) ကို အသေးစိတ် အပြည့်အစုံဖြင့်၊ သင်ရွေးချယ်သော စီစဉ်ပုံအတိုင်း ရယူသည်။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.opened_orders(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload:** `OpenedOrdersData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** account ပေါ်ရှိ live order အားလုံး၏ စာရင်းအပြည့် — market position များနှင့် စောင့်ဆိုင်းနေသော pending order များ — တစ်ခုချင်းစီတွင် ဈေးနှုန်း၊ SL/TP၊ အမြတ်၊ magic နှင့် အချိန်များ ပါဝင်သည်။
* **ဘာကြောင့် လိုအပ်သလဲ။** လက်ရှိ exposure ကို စစ်ဆေးရန်၊ စီမံရန် သို့မဟုတ် ပိတ်ရန်။
* **မည်သည့်အခါ သုံးမလဲ။** order အသေးစိတ် လိုအပ်သည့်အခါတိုင်း။ ticket နံပါတ်များသာ လိုအပ်ပါက [opened_orders_tickets](opened_orders_tickets.md) ကို သုံးပါ (ပိုပေါ့သည်)။

---

## 🎯 ရည်ရွယ်ချက်

* ခေါ်ဆိုမှု တစ်ကြိမ်တည်းဖြင့် ဖွင့်ထားသော market နှင့် pending order အားလုံး
* order တစ်ခုချင်းစီ၏ အသေးစိတ် အပြည့်အစုံ (ဈေးနှုန်း၊ SL/TP၊ အမြတ်၊ swap၊ magic)
* စီစဉ်ပုံကို ရွေးချယ်နိုင်ခြင်း
* ကိုယ်ပိုင် code တွင် symbol / magic / ဘက်အလိုက် စစ်ထုတ်နိုင်ခြင်း

---

## Method Signature

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**Payload message:**

```protobuf
message OpenedOrdersData {
  repeated OpenedOrderInfo order_infos = 1;
}

message OpenedOrderInfo {
  string comment = 1;
  double commision = 2;
  Timestamp expiration_time = 3;
  double lots = 4;
  int32 magic_number = 5;
  double open_price = 6;
  double profit = 7;
  double stop_loss = 8;
  double swap = 9;
  string symbol = 10;
  double take_profit = 11;
  int32 ticket = 12;
  int32 position_index = 13;
  OpenedOrderType order_type = 14;
  int32 sort_index = 15;
  Timestamp open_time = 16;
  int64 account_login = 17;
  Timestamp expiration_time_utc = 18;
  Timestamp open_time_utc = 19;
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | စီစဉ်ပုံ၊ မူရင်းမှာ `SORT_BY_OPEN_TIME_ASC`။ |
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် အကြွင်းမဲ့ UTC deadline။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | request ကို ရပ်ဆိုင်းရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `OpenedOrdersData`

`order_infos` — `OpenedOrderInfo` စာရင်း:

| Field | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `ticket` | `int` | Order ticket |
| `symbol` | `str` | Symbol |
| `order_type` | `OpenedOrderType` (`int`) | လုပ်ဆောင်ချက် (`OO_OP_*`) |
| `lots` | `float` | ပမာဏ |
| `open_price` | `float` | ဖွင့်ဈေး / pending ဈေး |
| `stop_loss` / `take_profit` | `float` | SL / TP ဈေးနှုန်း (မသတ်မှတ်ထားလျှင် 0) |
| `profit` | `float` | လက်ရှိ မျောနေသော အမြတ် |
| `swap` / `commision` | `float` | Swap / commission (proto စာလုံးပေါင်း `commision` ကို သတိပြုပါ) |
| `magic_number` | `int` | Expert/magic id |
| `comment` | `str` | Order comment |
| `open_time` / `_utc` | `datetime` | ဖွင့်ချိန် (server / UTC) |
| `expiration_time` / `_utc` | `datetime` | Pending-order သက်တမ်းကုန်ချိန် |

---

## 🧱 ဆက်စပ် enum များ (proto မှ)

### `EnumOpenedOrderSortType` — ထည့်သွင်းချက် `sort_mode`

| Constant | တန်ဖိုး | အဓိပ္ပာယ် |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | ဖွင့်ချိန်အလိုက် တက်စဉ် |
| `SORT_BY_OPEN_TIME_DESC` | 1 | ဖွင့်ချိန်အလိုက် ဆင်းစဉ် |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | ticket id အလိုက် တက်စဉ် |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | ticket id အလိုက် ဆင်းစဉ် |

### `OpenedOrderType` — field `order_type`

| Constant | တန်ဖိုး | အဓိပ္ပာယ် |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | Market ဝယ် |
| `OO_OP_SELL` | 1 | Market ရောင်း |
| `OO_OP_BUYLIMIT` | 2 | Buy limit (pending) |
| `OO_OP_SELLLIMIT` | 3 | Sell limit (pending) |
| `OO_OP_BUYSTOP` | 4 | Buy stop (pending) |
| `OO_OP_SELLSTOP` | 5 | Sell stop (pending) |
| `OO_OP_BALANCE` | 6 | Balance မှတ်တမ်း (ရောင်းဝယ်၍မရ) |
| `OO_OP_CREDIT` | 7 | Credit မှတ်တမ်း (ရောင်းဝယ်၍မရ) |

> Python တွင် တန်ဖိုးများကို `account_helper_pb2.OpenedOrderType.OO_OP_BUY` ဖြင့် ရယူပါ။

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **Market နှင့် pending ကို စာရင်းတစ်ခုတည်းတွင်။** `order_type` က ခွဲခြားပေးသည်: `OO_OP_BUY`/`OO_OP_SELL` သည် ဖြစ်မြောက်ပြီးသော market order များဖြစ်ပြီး `*LIMIT`/`*STOP` အမျိုးအစားများသည် စောင့်ဆိုင်းနေသော pending order များဖြစ်သည်။
* **ဝယ်ဘက်နှင့် ရောင်းဘက်။** ဝယ်ဘက် = `OO_OP_BUY`၊ `OO_OP_BUYLIMIT`၊ `OO_OP_BUYSTOP`၊ မကိန်းတန်ဖိုးများ (1,3,5) သည် ရောင်းဘက်ဖြစ်သည်။
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** သည် စာရင်းမှတ်တမ်းများဖြစ်ပြီး ရောင်းဝယ်နိုင်သော order များ မဟုတ်ပါ — exposure ပေါင်းသည့်အခါ ကျော်ပါ။
* **`profit` သည် မျောနေသော အမြတ်ဖြစ်ပြီး** `swap`/`commision` မပါဝင်ပါ၊ အမှန်တကယ် ကုန်ကျစရိတ်အတွက် ၎င်းတို့ကို ပေါင်းပါ။
* **Proto စာလုံးပေါင်း:** commission field သည် `commision` (s တစ်လုံး) ဖြစ်သည် — ရှိသည့်အတိုင်း သုံးပါ။
* **ပေါ့ပါးသော အစားထိုး:** [opened_orders_tickets](opened_orders_tickets.md) သည် ticket နံပါတ်များသာ ပြန်ပေးပြီး မြန်မြန် poll လုပ်ရန် သင့်လျော်သည်။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) ဖွင့်ထားသော order ဇယား

လက်ရှိ ဖွင့်ထားသမျှကို ဖတ်ရလွယ်သော snapshot အဖြစ် print လုပ်သည်။

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "BUY",   ah.OpenedOrderType.OO_OP_SELL: "SELL",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "BUY LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "SELL LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "BUY STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "SELL STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'Ticket':>10} {'Symbol':<8} {'အမျိုးအစား':<10} {'Lots':>6} {'ဈေး':>10} {'အမြတ်':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"မျောနေသော အမြတ် စုစုပေါင်း: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) ကျွန်ုပ်၏ bot order များသာ

ပေးထားသော strategy က ဖွင့်ထားသော order များကို ခွဲထုတ်ရန် `magic_number` ဖြင့် စစ်ထုတ်သည်။

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}: order {len(mine)} ခု၊ အသားတင် {floating:+.2f}")
    return mine
```

### 3) Symbol တစ်ခုချင်းစီ၏ အသားတင် exposure

အမှန်တကယ် ဦးတည်ချက် exposure ကို ကြည့်ရန် symbol တစ်ခုချင်းစီတွင် လက္ခဏာပါသော lots များကို ပေါင်းသည် (market order များသာ)။

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah
from collections import defaultdict

BUY  = {ah.OpenedOrderType.OO_OP_BUY}
SELL = {ah.OpenedOrderType.OO_OP_SELL}

async def net_exposure(account):
    data = await account.opened_orders()
    net = defaultdict(float)
    for o in data.order_infos:
        if o.order_type in BUY:
            net[o.symbol] += o.lots
        elif o.order_type in SELL:
            net[o.symbol] -= o.lots
    for sym, lots in sorted(net.items()):
        side = "ဝယ်ဘက်" if lots > 0 else "ရောင်းဘက်" if lots < 0 else "ညီမျှ"
        print(f"{sym:<8} {lots:+.2f} lots ({side})")
    return dict(net)
```

---

## ⚠️ သတိထားရမည့် အချက်များ

* **Pending order များတွင် အမြတ် မရှိသေးပါ။** `*LIMIT`/`*STOP` order သည် မဖြစ်မြောက်သေးပါ — ၎င်း၏ `profit` သည် 0 ဖြစ်သည်၊ exposure အဖြစ် မရေတွက်ပါနှင့်။
* **Balance/credit အတန်းများကို ကျော်ပါ။** `OO_OP_BALANCE` / `OO_OP_CREDIT` သည် ဤနေရာတွင် ပေါ်လာနိုင်သော်လည်း trade မဟုတ်ပါ — lot/exposure တွက်ချက်မှုမှ ဖယ်ထုတ်ပါ။
* **SL/TP ၏ 0 သည် "မသတ်မှတ်ထား"** ဟု ဆိုလိုပြီး ဈေးနှုန်း သုည မဟုတ်ပါ။
* **Snapshot။** စာရင်းသည် ခေါ်ဆိုသည့် အချိန်ကို ပြသည်၊ ပြောင်းလဲမှုများကို live တုံ့ပြန်ရန် [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) ကို သုံးပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **Order မရှိသော account။** `order_infos` သည် ဗလာဖြစ်သည်၊ ဇယားသည် အမှားမရှိဘဲ စုစုပေါင်း သုညကို print လုပ်သည်။
* **Market order ဖွင့်ထားသည့်အခါ။** ticket အသစ်သည် `order_type == OO_OP_BUY`/`OO_OP_SELL` နှင့် သင့်လျော်သော `open_price` ဖြင့် ပေါ်လာသည်။
* **Magic စစ်ထုတ်မှု။** magic မတူသော order နှစ်ခု ဖွင့်ပြီး `my_orders()` က ကိုက်ညီသော တစ်ခုသာ ပြန်ပေးကြောင်း အတည်ပြုပါ။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [ဖွင့်ထားသော Order Ticket များ](opened_orders_tickets.md)
* [Order မှတ်တမ်း](orders_history.md)
* [Order ပို့ခြင်း](../4. Trading_Operations/order_send.md)

* **ပြန်သွားရန်:** [Order နှင့် History — အကျဉ်းချုပ်](Orders_History.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
