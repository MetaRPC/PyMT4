# ប្រវត្តិ Order

> Order ដែលបានបិទ (ប្រវត្តិ) ក្នុងចន្លោះពេល ជាមួយការបែងចែកទំព័រ និងរបៀបតម្រៀប — កំណត់ហេតុជួញដូររបស់អ្នក។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.orders_history(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.AccountHelper`
* **RPC៖** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload៖** `OrdersHistoryData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** បញ្ជី order ដែលបានបិទក្នុងបង្អួចពេល នីមួយៗមានតម្លៃ/ពេលបើក-បិទ និងចំណេញដែលបានសម្រេច។
* **ហេតុអ្វីត្រូវការ។** របាយការណ៍ វិភាគ P/L ស្ថិតិអត្រាឈ្នះ និងការផ្ទៀងផ្ទាត់ strategy។
* **ពេលណាត្រូវប្រើ។** បន្ទាប់ពីវគ្គ ឬពេលណាដែលអ្នកពិនិត្យអ្វីដែលបានកើតឡើងពិត។

---

## 🎯 គោលបំណង

* Order ដែលបានបិទក្នុងចន្លោះកាលបរិច្ឆេទ
* តម្លៃបើក/បិទ ពេលបើក/បិទ និងចំណេញដែលបានសម្រេចតាម order នីមួយៗ
* ការបែងចែកទំព័រសម្រាប់ប្រវត្តិធំ (`total_count`, `next_page_token`)
* ជ្រើសលំដាប់តម្រៀប

---

## ហត្ថលេខា Method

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

**សារ Request (វាលសំខាន់)៖**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // ចំណុចចាប់ផ្តើមនៃបង្អួច
  Timestamp input_to = 3;          // ចំណុចបញ្ចប់នៃបង្អួច
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**សារ Payload៖**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // អក្ខរាវិរុទ្ធ proto (s តែមួយ)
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

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | លំដាប់តម្រៀប; លំនាំដើម `HISTORY_SORT_BY_CLOSE_TIME_DESC`។ |
| `from_time` | datetime, ស្រេចចិត្ត | ចំណុចចាប់ផ្តើមនៃបង្អួច (UTC)។ |
| `to_time` | datetime, ស្រេចចិត្ត | ចំណុចបញ្ចប់នៃបង្អួច (UTC)។ |
| `page_number` | int, ស្រេចចិត្ត | សន្ទស្សន៍ទំព័រចាប់ពីសូន្យ។ |
| `items_per_page` | int, ស្រេចចិត្ត | ទំហំទំព័រ។ |
| `deadline` | datetime, ស្រេចចិត្ត | ពេលផុតកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ស្រេចចិត្ត | កំណត់ដើម្បីបោះបង់ request។ |

---

## ⬆️ ទិន្នន័យចេញ — `OrdersHistoryData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | Order ដែលបានបិទសម្រាប់ទំព័រនេះ |
| `total_count` | `int` | ចំនួន order សរុបដែលត្រូវនឹងសំណួរ (គ្រប់ទំព័រ) |
| `next_page_token` | `str` | Token/cursor សម្រាប់ទំព័របន្ទាប់ (បើបែងចែកទំព័រតាម token) |

`HistoryOrderInfo` នីមួយៗ (បន្ថែមវាលបិទទៅលើទម្រង់ order បើក)៖

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket នៃ order |
| `symbol` | `str` | ឈ្មោះ symbol |
| `order_type` | `OpenedOrderType` (`int`) | ប្រតិបត្តិការ (`OO_OP_*`) |
| `lots` | `float` | បរិមាណ |
| `open_price` / `close_price` | `float` | តម្លៃចូល / ចេញ |
| `stop_loss` / `take_profit` | `float` | តម្លៃ SL / TP (0 បើមិនបានកំណត់) |
| `profit` | `float` | ចំណេញដែលបានសម្រេច (មិនរាប់ swap/commission) |
| `swap` / `commision` | `float` | ថ្លៃដើម (ចំណាំអក្ខរាវិរុទ្ធ proto `commision`) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | ពេលចូល / ចេញ |
| `magic_number` | `int` | លេខ Expert/magic |
| `comment` | `str` | Comment នៃ order |

---

## 🧱 enum ពាក់ព័ន្ធ (ពី proto)

### `EnumOrderHistorySortType` — ទិន្នន័យចូល `sort_mode`

| ថេរ | តម្លៃ | អត្ថន័យ |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | តាមពេលបើក ឡើង |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | តាមពេលបើក ចុះ |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | តាមពេលបិទ ឡើង |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | តាមពេលបិទ ចុះ (លំនាំដើម) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | តាមលេខ ticket ឡើង |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | តាមលេខ ticket ចុះ |

> `order_type` ប្រើ enum `OpenedOrderType` (`OO_OP_*`) ដូច [opened_orders](opened_orders.md)។

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **កំណត់បង្អួច។** បញ្ជូនទាំង `from_time` និង `to_time`; បើលុបចោល វាត្រឡប់ទំព័រលំនាំដើមនៃប្រវត្តិទាំងអស់។
* **`total_count` គ្រប់គ្រងការបែងចែកទំព័រ។** វាជាចំនួនត្រូវគ្នាពេញលេញ — រង្វិលទំព័រខណៈ `page_number * items_per_page < total_count`។
* **លទ្ធផលសុទ្ធតាមការជួញដូរ** គឺ `profit + swap + commision` (ថ្លៃដើមជាទូទៅអវិជ្ជមាន)។
* **ជួរ balance/credit។** ដូច order បើក `OO_OP_BALANCE`/`OO_OP_CREDIT` អាចលេច — រំលងពួកវាសម្រាប់ស្ថិតិជួញដូរ។
* **ចូលចិត្ត [trade_stats](../1. Account_Information/trade_stats.md) សម្រាប់សមាមាត្រ។** វាគណនា profit factor អត្រាឈ្នះ និង drawdown ឱ្យអ្នក; ប្រើ `orders_history` ពេលអ្នកត្រូវការជួរដើម។

---

## 🔗 ឧទាហរណ៍ប្រើប្រាស់

### 1) ៣០ ថ្ងៃចុងក្រោយ — តារាងការជួញដូរដែលបានបិទ

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"{hist.total_count} order បានបិទក្នុង {days} ថ្ងៃ")
    for o in hist.orders_info[:20]:
        side = "ទិញ" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "លក់"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f}->{o.close_price:.5f}  សុទ្ធ={net:+.2f}")
```

### 2) P/L ដែលបានសម្រេច និងអត្រាឈ្នះសម្រាប់បង្អួចមួយ

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)} ការជួញដូរ | បានសម្រេច {realized:+.2f} | អត្រាឈ្នះ {wr:.1f}%")
    return realized
```

### 3) ដើរតាមប្រវត្តិវែង

ប្រើ `total_count` + `items_per_page` ដើម្បីដើរគ្រប់ទំព័រ។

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
    print(f"បានប្រមូល {len(out)} / {res.total_count} order")
    return out
```

---

## ⚠️ ចំណុចប្រុងប្រយ័ត្ន

* **ថ្លៃដើមដាច់ដោយឡែក។** `profit` មិនរាប់ `swap`/`commision` — បូកពួកវាដើម្បីបានសុទ្ធពិត។
* **ត្រូវការបង្អួចដើម្បីបានលទ្ធផលមានន័យ។** បើគ្មាន `from_time`/`to_time` អ្នកបានទំព័រលំនាំដើម មិនមែន «ទាំងអស់»។
* **ព្រំដែនទំព័រ។** ឈប់ពេលអ្នកបានប្រមូល `total_count` (ឬទំព័រត្រឡប់ទទេ) ដើម្បីជៀសវាងរង្វិលគ្មានទីបញ្ចប់។
* **អក្ខរាវិរុទ្ធ Proto៖** `commision` (s តែមួយ)។

---

## 🧪 ការណែនាំសាកល្បង

* **បង្អួចដែលស្គាល់។** លើគណនី demo ដែលមានប្រវត្តិ `len(orders_info) <= total_count` ហើយ timestamp ស្ថិតក្នុង `[from_time, to_time]`។
* **ជុំពេញ។** បើក រួចបិទ order រួចសួរបង្អួចដែលគ្របដណ្តប់ឥឡូវ — ticket លេចជាមួយ `close_time` និង `profit` ដែលបានសម្រេច។
* **ការបែងចែកទំព័រ។** ពេល `items_per_page` តូចជាង `total_count` ទំព័រដែលភ្ជាប់គ្នាស្មើសំណុំពេញលេញដោយគ្មានស្ទួន។

---

## 📚 មើលផងដែរ

* [Order ដែលកំពុងបើក](opened_orders.md)
* [Ticket នៃ Order ដែលកំពុងបើក](opened_orders_tickets.md)
* [ស្ថិតិជួញដូរ](../1. Account_Information/trade_stats.md)

* **ត្រឡប់ទៅ៖** [Order និងប្រវត្តិ — ទិដ្ឋភាពទូទៅ](Orders_History.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
