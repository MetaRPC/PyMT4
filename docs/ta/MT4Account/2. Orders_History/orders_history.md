# Order வரலாறு

> கால வரம்பில் மூடப்பட்ட (வரலாற்று) order-கள், பக்கமிடல் மற்றும் வரிசைப்படுத்தும் முறையுடன் — உங்கள் வர்த்தகப் பதிவு.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.orders_history(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload:** `OrdersHistoryData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** ஒரு கால சாளரத்தில் மூடப்பட்ட order-களின் பட்டியல், ஒவ்வொன்றும் திறப்பு/மூடல் விலை & நேரம் மற்றும் உணரப்பட்ட லாபத்துடன்.
* **இது ஏன் தேவை.** அறிக்கை, P/L பகுப்பாய்வு, வெற்றி விகித புள்ளிவிவரங்கள், strategy சரிபார்ப்பு.
* **எப்போது பயன்படுத்த வேண்டும்.** Session-களுக்குப் பிறகு, அல்லது உண்மையில் என்ன நடந்தது எனத் தணிக்கை செய்யும் எந்த நேரத்திலும்.

---

## 🎯 நோக்கம்

* தேதி வரம்பில் மூடப்பட்ட order-கள்
* ஒவ்வொரு order-க்கும் திறப்பு/மூடல் விலை, திறப்பு/மூடல் நேரம், உணரப்பட்ட லாபம்
* பெரிய வரலாறுகளுக்கான பக்கமிடல் (`total_count`, `next_page_token`)
* வரிசைப்படுத்தும் முறையைத் தேர்ந்தெடுத்தல்

---

## Method கையொப்பம்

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

**Request செய்தி (முக்கிய புலங்கள்):**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // கால வரம்பின் தொடக்கம்
  Timestamp input_to = 3;          // கால வரம்பின் முடிவு
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**Payload செய்தி:**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // proto எழுத்து (ஒற்றை s)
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

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | வரிசைப்படுத்தும் முறை; இயல்புநிலை `HISTORY_SORT_BY_CLOSE_TIME_DESC`. |
| `from_time` | datetime, விருப்பமானது | கால வரம்பின் தொடக்கம் (UTC). |
| `to_time` | datetime, விருப்பமானது | கால வரம்பின் முடிவு (UTC). |
| `page_number` | int, விருப்பமானது | பூஜ்யத்திலிருந்து தொடங்கும் பக்கக் குறியீடு. |
| `items_per_page` | int, விருப்பமானது | பக்க அளவு. |
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `OrdersHistoryData`

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | இந்தப் பக்கத்திற்கான மூடப்பட்ட order-கள் |
| `total_count` | `int` | வினவலுடன் பொருந்தும் மொத்த order-கள் (பக்கங்கள் முழுவதும்) |
| `next_page_token` | `str` | அடுத்த பக்கத்திற்கான token/cursor (token மூலம் பக்கமிடும்போது) |

ஒவ்வொரு `HistoryOrderInfo`-ம் (திறந்த-order வடிவத்தில் மூடல் புலங்களைச் சேர்க்கிறது):

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `ticket` | `int` | Order ticket |
| `symbol` | `str` | Symbol |
| `order_type` | `OpenedOrderType` (`int`) | செயல்பாடு (`OO_OP_*`) |
| `lots` | `float` | அளவு |
| `open_price` / `close_price` | `float` | நுழைவு / வெளியேறும் விலை |
| `stop_loss` / `take_profit` | `float` | SL / TP விலை (அமைக்கப்படாவிட்டால் 0) |
| `profit` | `float` | உணரப்பட்ட லாபம் (swap/commission நீங்கலாக) |
| `swap` / `commision` | `float` | செலவுகள் (proto எழுத்து `commision` என்பதைக் கவனியுங்கள்) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | நுழைவு / வெளியேறும் நேரம் |
| `magic_number` | `int` | Expert/magic id |
| `comment` | `str` | Order comment |

---

## 🧱 தொடர்புடைய enum-கள் (proto-இலிருந்து)

### `EnumOrderHistorySortType` — உள்ளீடு `sort_mode`

| மாறிலி | மதிப்பு | பொருள் |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | திறப்பு நேரப்படி, ஏறுவரிசை |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | திறப்பு நேரப்படி, இறங்குவரிசை |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | மூடல் நேரப்படி, ஏறுவரிசை |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | மூடல் நேரப்படி, இறங்குவரிசை (இயல்புநிலை) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | Ticket id-படி, ஏறுவரிசை |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | Ticket id-படி, இறங்குவரிசை |

> `order_type` [opened_orders](opened_orders.md)-இல் உள்ள அதே `OpenedOrderType` (`OO_OP_*`) enum-ஐப் பயன்படுத்துகிறது.

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **கால வரம்பை வரையறுங்கள்.** `from_time` மற்றும் `to_time` இரண்டையும் அனுப்புங்கள்; அவற்றை விட்டால் முழு வரலாற்றின் இயல்புநிலை பக்கம் திரும்பும்.
* **`total_count` பக்கமிடலை இயக்குகிறது.** இது முழுப் பொருத்த எண்ணிக்கை — `page_number * items_per_page < total_count` ஆக இருக்கும்போது பக்கங்களை loop செய்யுங்கள்.
* **ஒவ்வொரு வர்த்தகத்தின் நிகர முடிவு** `profit + swap + commision` (செலவுகள் பொதுவாக எதிர்மறை).
* **Balance/credit வரிசைகள்.** திறந்த order-களைப் போலவே, `OO_OP_BALANCE`/`OO_OP_CREDIT` தோன்றலாம் — வர்த்தக புள்ளிவிவரங்களுக்கு அவற்றைத் தவிர்க்கவும்.
* **விகிதங்களுக்கு [trade_stats](../1. Account_Information/trade_stats.md)-ஐ விரும்புங்கள்.** அது profit factor, வெற்றி விகிதம், drawdown-களை உங்களுக்காகக் கணக்கிடும்; மூல வரிசைகள் தேவைப்படும்போது `orders_history`-ஐப் பயன்படுத்துங்கள்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) கடந்த 30 நாட்கள் — மூடப்பட்ட வர்த்தக அட்டவணை

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"{days} நாட்களில் {hist.total_count} மூடப்பட்ட order(கள்)")
    for o in hist.orders_info[:20]:
        side = "BUY" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "SELL"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f}->{o.close_price:.5f}  நிகர={net:+.2f}")
```

### 2) ஒரு கால வரம்புக்கான உணரப்பட்ட P/L மற்றும் வெற்றி விகிதம்

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)} வர்த்தகங்கள் | உணரப்பட்ட {realized:+.2f} | வெற்றி விகிதம் {wr:.1f}%")
    return realized
```

### 3) நீண்ட வரலாற்றைப் பக்கமிடுங்கள்

ஒவ்வொரு பக்கத்தையும் நடக்க `total_count` + `items_per_page`-ஐப் பயன்படுத்துங்கள்.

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
    print(f"சேகரிக்கப்பட்டது {len(out)} / {res.total_count} order-கள்")
    return out
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **செலவுகள் தனியானவை.** `profit` `swap`/`commision`-ஐ உள்ளடக்காது — உண்மையான நிகரத்திற்கு அவற்றைச் சேர்க்கவும்.
* **பொருளுள்ள முடிவுகளுக்கு கால வரம்பு தேவை.** `from_time`/`to_time` இல்லாமல் நீங்கள் இயல்புநிலை பக்கத்தைப் பெறுவீர்கள், "அனைத்தும்" அல்ல.
* **பக்க எல்லைகள்.** `total_count`-ஐச் சேகரித்ததும் (அல்லது ஒரு பக்கம் காலியாக வந்ததும்) முடிவில்லா loop-ஐத் தவிர்க்க நிறுத்துங்கள்.
* **Proto எழுத்து:** `commision` (ஒற்றை s).

---

## 🧪 சோதனை பரிந்துரைகள்

* **அறியப்பட்ட கால வரம்பு.** வரலாறு உள்ள demo கணக்கில், `len(orders_info) <= total_count` மற்றும் timestamp-கள் `[from_time, to_time]`-க்குள் விழும்.
* **முழுச் சுற்று.** ஒரு order-ஐத் திறந்து பின் மூடி, இப்போதை உள்ளடக்கிய கால வரம்பை வினவுங்கள் — ticket ஒரு `close_time` மற்றும் உணரப்பட்ட `profit`-உடன் தோன்றும்.
* **பக்கமிடல்.** `items_per_page` `total_count`-ஐ விடச் சிறியதாக இருக்கும்போது, இணைக்கப்பட்ட பக்கங்கள் நகல்கள் இல்லாமல் முழுத் தொகுப்பிற்குச் சமம்.

---

## 📚 மேலும் பார்க்க

* [திறந்த Order-கள்](opened_orders.md)
* [திறந்த Order Ticket-கள்](opened_orders_tickets.md)
* [வர்த்தக புள்ளிவிவரங்கள்](../1. Account_Information/trade_stats.md)

* **திரும்ப:** [Order-கள் மற்றும் வரலாறு — மேலோட்டம்](Orders_History.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
