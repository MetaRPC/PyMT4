# Order မှတ်တမ်း

> အချိန်အပိုင်းအခြားအတွင်း ပိတ်ပြီးသော (history) order များ၊ paging နှင့် စီစဉ်ပုံပါ — သင်၏ trade မှတ်တမ်း။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.orders_history(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload:** `OrdersHistoryData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** အချိန်ကာလတစ်ခုအတွင်း ပိတ်ပြီးသော order စာရင်း၊ တစ်ခုချင်းစီတွင် ဖွင့်/ပိတ် ဈေးနှုန်းနှင့် အချိန်၊ ရရှိပြီးသော အမြတ် ပါဝင်သည်။
* **ဘာကြောင့် လိုအပ်သလဲ။** အစီရင်ခံခြင်း၊ P/L ခွဲခြမ်းစိတ်ဖြာခြင်း၊ အနိုင်ရနှုန်း စာရင်းအင်း၊ strategy အတည်ပြုခြင်း။
* **မည်သည့်အခါ သုံးမလဲ။** session များပြီးနောက်၊ သို့မဟုတ် အမှန်တကယ် ဖြစ်ပျက်ခဲ့သည်ကို စစ်ဆေးသည့်အခါတိုင်း။

---

## 🎯 ရည်ရွယ်ချက်

* ရက်စွဲအပိုင်းအခြားအတွင်း ပိတ်ပြီးသော order များ
* order တစ်ခုချင်းစီ၏ ဖွင့်/ပိတ် ဈေးနှုန်း၊ ဖွင့်/ပိတ် အချိန်၊ ရရှိပြီးသော အမြတ်
* history ကြီးများအတွက် စာမျက်နှာခွဲခြင်း (`total_count`၊ `next_page_token`)
* စီစဉ်ပုံကို ရွေးချယ်နိုင်ခြင်း

---

## Method Signature

```python
async def orders_history(
    self,
    sort_mode: EnumOrderHistorySortType = EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time: Optional[datetime] = None,
    to_time: Optional[datetime] = None,
    page_number: Optional[int] = None,
    items_per_page: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message (အဓိက field များ):**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // ကာလ၏ အစ
  Timestamp input_to = 3;          // ကာလ၏ အဆုံး
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**Payload message:**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // proto စာလုံးပေါင်း (s တစ်လုံး)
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
  Timestamp close_time = 17;
  double close_price = 18;
  int64 account_login = 19;
  Timestamp expiration_time_utc = 20;
  Timestamp open_time_utc = 21;
  Timestamp close_time_utc = 22;
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | စီစဉ်ပုံ၊ မူရင်းမှာ `HISTORY_SORT_BY_CLOSE_TIME_DESC`။ |
| `from_time` | datetime၊ ရွေးချယ်နိုင် | ကာလ၏ အစ (UTC)။ |
| `to_time` | datetime၊ ရွေးချယ်နိုင် | ကာလ၏ အဆုံး (UTC)။ |
| `page_number` | int၊ ရွေးချယ်နိုင် | 0 မှ စသော စာမျက်နှာ အညွှန်း။ |
| `items_per_page` | int၊ ရွေးချယ်နိုင် | စာမျက်နှာ အရွယ်အစား။ |
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် အကြွင်းမဲ့ UTC deadline။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | request ကို ရပ်ဆိုင်းရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `OrdersHistoryData`

| Field | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | ဤစာမျက်နှာအတွက် ပိတ်ပြီးသော order များ |
| `total_count` | `int` | query နှင့် ကိုက်ညီသော order စုစုပေါင်း (စာမျက်နှာအားလုံး) |
| `next_page_token` | `str` | နောက်စာမျက်နှာအတွက် token/cursor (token ဖြင့် စာမျက်နှာခွဲလျှင်) |

`HistoryOrderInfo` တစ်ခုချင်းစီ (ဖွင့်ထားသော order ပုံစံပေါ်တွင် ပိတ်ခြင်း field များ ထပ်ထည့်သည်):

| Field | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `ticket` | `int` | Order ticket |
| `symbol` | `str` | Symbol |
| `order_type` | `OpenedOrderType` (`int`) | လုပ်ဆောင်ချက် (`OO_OP_*`) |
| `lots` | `float` | ပမာဏ |
| `open_price` / `close_price` | `float` | ဝင်ဈေး / ထွက်ဈေး |
| `stop_loss` / `take_profit` | `float` | SL / TP ဈေးနှုန်း (မသတ်မှတ်ထားလျှင် 0) |
| `profit` | `float` | ရရှိပြီးသော အမြတ် (swap/commission မပါ) |
| `swap` / `commision` | `float` | ကုန်ကျစရိတ် (proto စာလုံးပေါင်း `commision` ကို သတိပြုပါ) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | ဝင်ချိန် / ထွက်ချိန် |
| `magic_number` | `int` | Expert/magic id |
| `comment` | `str` | Order comment |

---

## 🧱 ဆက်စပ် enum များ (proto မှ)

### `EnumOrderHistorySortType` — ထည့်သွင်းချက် `sort_mode`

| Constant | တန်ဖိုး | အဓိပ္ပာယ် |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | ဖွင့်ချိန်အလိုက် တက်စဉ် |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | ဖွင့်ချိန်အလိုက် ဆင်းစဉ် |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | ပိတ်ချိန်အလိုက် တက်စဉ် |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | ပိတ်ချိန်အလိုက် ဆင်းစဉ် (မူရင်း) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | ticket id အလိုက် တက်စဉ် |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | ticket id အလိုက် ဆင်းစဉ် |

> `order_type` သည် [opened_orders](opened_orders.md) နှင့် တူညီသော `OpenedOrderType` (`OO_OP_*`) enum ကို သုံးသည်။

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **ကာလကို ကန့်သတ်ပါ။** `from_time` နှင့် `to_time` နှစ်ခုလုံး ပို့ပါ၊ ချန်ထားလျှင် history အားလုံး၏ မူရင်း စာမျက်နှာကို ပြန်ပေးသည်။
* **`total_count` က စာမျက်နှာခွဲခြင်းကို မောင်းနှင်သည်။** ၎င်းသည် ကိုက်ညီမှု အရေအတွက် အပြည့်ဖြစ်သည် — `page_number * items_per_page < total_count` ဖြစ်နေသရွေ့ စာမျက်နှာများကို လှည့်ပါ။
* **Trade တစ်ခုချင်းစီ၏ အသားတင် ရလဒ်** သည် `profit + swap + commision` ဖြစ်သည် (ကုန်ကျစရိတ်များသည် ပုံမှန်အားဖြင့် အနုတ်ဖြစ်သည်)။
* **Balance/credit အတန်းများ။** ဖွင့်ထားသော order များကဲ့သို့ `OO_OP_BALANCE`/`OO_OP_CREDIT` ပေါ်လာနိုင်သည် — trade စာရင်းအင်းအတွက် ကျော်ပါ။
* **အချိုးများအတွက် [trade_stats](../1. Account_Information/trade_stats.md) ကို ဦးစားပေးပါ။** ၎င်းက profit factor၊ အနိုင်ရနှုန်း၊ drawdown များကို သင့်အတွက် တွက်ပေးသည်၊ အကြမ်း အတန်းများ လိုအပ်သည့်အခါ `orders_history` ကို သုံးပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) နောက်ဆုံး ၃၀ ရက် — ပိတ်ပြီးသော trade ဇယား

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"{days} ရက်အတွင်း ပိတ်ပြီးသော order {hist.total_count} ခု")
    for o in hist.orders_info[:20]:
        side = "BUY" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "SELL"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f}->{o.close_price:.5f}  အသားတင်={net:+.2f}")
```

### 2) ကာလတစ်ခုအတွက် ရရှိပြီးသော P/L နှင့် အနိုင်ရနှုန်း

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"trade {len(trades)} ခု | ရရှိပြီးသော အမြတ် {realized:+.2f} | အနိုင်ရနှုန်း {wr:.1f}%")
    return realized
```

### 3) History ရှည်ကို စာမျက်နှာအလိုက် လှည့်ခြင်း

စာမျက်နှာတိုင်းကို လျှောက်ရန် `total_count` + `items_per_page` ကို သုံးပါ။

```python
from datetime import datetime, timedelta, timezone

async def all_history(account, days: int = 365, page_size: int = 100):
    end = datetime.now(timezone.utc)
    start = end - timedelta(days=days)
    out, page = [], 0
    while True:
        res = await account.orders_history(
            from_time=start, to_time=end,
            page_number=page, items_per_page=page_size,
        )
        out.extend(res.orders_info)
        if (page + 1) * page_size >= res.total_count or not res.orders_info:
            break
        page += 1
    print(f"စုဆောင်းပြီး {len(out)} / {res.total_count} order")
    return out
```

---

## ⚠️ သတိထားရမည့် အချက်များ

* **ကုန်ကျစရိတ်များ သီးခြားဖြစ်သည်။** `profit` တွင် `swap`/`commision` မပါပါ — အမှန်တကယ် အသားတင်အတွက် ၎င်းတို့ကို ပေါင်းပါ။
* **အဓိပ္ပာယ်ရှိသော ရလဒ်အတွက် ကာလ လိုအပ်သည်။** `from_time`/`to_time` မပါလျှင် "အားလုံး" မဟုတ်ဘဲ မူရင်း စာမျက်နှာကို ရရှိသည်။
* **စာမျက်နှာ အကန့်အသတ်။** အဆုံးမရှိ loop ကို ရှောင်ရန် `total_count` စုဆောင်းပြီးသည့်အခါ (သို့မဟုတ် စာမျက်နှာ ဗလာ ပြန်လာသည့်အခါ) ရပ်ပါ။
* **Proto စာလုံးပေါင်း:** `commision` (s တစ်လုံး)။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **သိထားသော ကာလ။** history ရှိသော demo account တွင် `len(orders_info) <= total_count` ဖြစ်ပြီး timestamp များသည် `[from_time, to_time]` အတွင်း ကျရောက်သည်။
* **အပြန်အလှန်။** order တစ်ခု ဖွင့်ပြီး ပိတ်ကာ ယခုအချိန်ကို လွှမ်းသော ကာလကို query လုပ်ပါ — ticket သည် `close_time` နှင့် ရရှိပြီးသော `profit` ဖြင့် ပေါ်လာသည်။
* **စာမျက်နှာခွဲခြင်း။** `items_per_page` သည် `total_count` ထက် ငယ်သည့်အခါ ပေါင်းစပ်ထားသော စာမျက်နှာများသည် ထပ်နေမှုမရှိဘဲ အစုအပြည့်နှင့် ညီမျှသည်။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [ဖွင့်ထားသော Order များ](opened_orders.md)
* [ဖွင့်ထားသော Order Ticket များ](opened_orders_tickets.md)
* [Trade စာရင်းအင်း](../1. Account_Information/trade_stats.md)

* **ပြန်သွားရန်:** [Order နှင့် History — အကျဉ်းချုပ်](Orders_History.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
