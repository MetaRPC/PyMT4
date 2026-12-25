# Order ដែលកំពុងបើក

> Order ដែលកំពុងបើកគ្រប់មួយ (market **និង** pending) ជាមួយព័ត៌មានលម្អិតពេញលេញ តាមលំដាប់តម្រៀបដែលអ្នកជ្រើស។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.opened_orders(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.AccountHelper`
* **RPC៖** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload៖** `OpenedOrdersData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** បញ្ជីពេញលេញនៃ order ដែលនៅរស់លើគណនី — ទីតាំង market និង order pending ដែលកំពុងរង់ចាំ — នីមួយៗមានតម្លៃ SL/TP ចំណេញ magic និងពេលវេលា។
* **ហេតុអ្វីត្រូវការ។** ដើម្បីពិនិត្យ គ្រប់គ្រង ឬបិទ exposure បច្ចុប្បន្ន។
* **ពេលណាត្រូវប្រើ។** ពេលណាដែលអ្នកត្រូវការព័ត៌មានលម្អិតនៃ order។ បើអ្នកត្រូវការតែលេខ ticket សូមប្រើ [opened_orders_tickets](opened_orders_tickets.md) (ថោកជាង)។

---

## 🎯 គោលបំណង

* Order market និង pending ដែលកំពុងបើកទាំងអស់ក្នុងការហៅម្តង
* ព័ត៌មានលម្អិតពេញលេញតាម order នីមួយៗ (តម្លៃ SL/TP ចំណេញ swap magic)
* ជ្រើសលំដាប់តម្រៀប
* ត្រងក្នុងកូដរបស់អ្នកតាម symbol / magic / ទិស

---

## ហត្ថលេខា Method

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ Request៖**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**សារ Payload៖**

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

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | លំដាប់តម្រៀប; លំនាំដើម `SORT_BY_OPEN_TIME_ASC`។ |
| `deadline` | datetime, ស្រេចចិត្ត | ពេលផុតកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ស្រេចចិត្ត | កំណត់ដើម្បីបោះបង់ request។ |

---

## ⬆️ ទិន្នន័យចេញ — `OpenedOrdersData`

`order_infos` — បញ្ជីនៃ `OpenedOrderInfo`៖

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket នៃ order |
| `symbol` | `str` | ឈ្មោះ symbol |
| `order_type` | `OpenedOrderType` (`int`) | ប្រតិបត្តិការ (`OO_OP_*`) |
| `lots` | `float` | បរិមាណ |
| `open_price` | `float` | តម្លៃបើក / pending |
| `stop_loss` / `take_profit` | `float` | តម្លៃ SL / TP (0 បើមិនបានកំណត់) |
| `profit` | `float` | ចំណេញអណ្តែតបច្ចុប្បន្ន |
| `swap` / `commision` | `float` | Swap / commission (ចំណាំអក្ខរាវិរុទ្ធ proto `commision`) |
| `magic_number` | `int` | លេខ Expert/magic |
| `comment` | `str` | Comment នៃ order |
| `open_time` / `_utc` | `datetime` | ពេលបើក (ម៉ាស៊ីនមេ / UTC) |
| `expiration_time` / `_utc` | `datetime` | ពេលផុតកំណត់នៃ order pending |

---

## 🧱 enum ពាក់ព័ន្ធ (ពី proto)

### `EnumOpenedOrderSortType` — ទិន្នន័យចូល `sort_mode`

| ថេរ | តម្លៃ | អត្ថន័យ |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | តាមពេលបើក ឡើង |
| `SORT_BY_OPEN_TIME_DESC` | 1 | តាមពេលបើក ចុះ |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | តាមលេខ ticket ឡើង |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | តាមលេខ ticket ចុះ |

### `OpenedOrderType` — វាល `order_type`

| ថេរ | តម្លៃ | អត្ថន័យ |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | ទិញ market |
| `OO_OP_SELL` | 1 | លក់ market |
| `OO_OP_BUYLIMIT` | 2 | Buy limit (pending) |
| `OO_OP_SELLLIMIT` | 3 | Sell limit (pending) |
| `OO_OP_BUYSTOP` | 4 | Buy stop (pending) |
| `OO_OP_SELLSTOP` | 5 | Sell stop (pending) |
| `OO_OP_BALANCE` | 6 | កំណត់ត្រា balance (មិនអាចជួញដូរ) |
| `OO_OP_CREDIT` | 7 | កំណត់ត្រា credit (មិនអាចជួញដូរ) |

> ក្នុង Python ចូលប្រើតម្លៃតាម `account_helper_pb2.OpenedOrderType.OO_OP_BUY`។

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **Market និង pending ក្នុងបញ្ជីតែមួយ។** `order_type` បែងចែកពួកវា៖ `OO_OP_BUY`/`OO_OP_SELL` គឺជា order market ដែលបានបំពេញ; ប្រភេទ `*LIMIT`/`*STOP` គឺជា order pending ដែលកំពុងរង់ចាំ។
* **ទិសទិញ និងទិសលក់។** ទិសទិញ = `OO_OP_BUY`, `OO_OP_BUYLIMIT`, `OO_OP_BUYSTOP`; តម្លៃសេស (1,3,5) គឺជាទិសលក់។
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** គឺជាកំណត់ត្រាគណនេយ្យ មិនមែន order ដែលអាចជួញដូរ — រំលងពួកវាពេលបូក exposure។
* **`profit` ជាចំណេញអណ្តែត** ហើយមិនរាប់ `swap`/`commision`; បូកពួកវាដើម្បីបានថ្លៃដើមពិតនៃការកាន់ទីតាំង។
* **អក្ខរាវិរុទ្ធ Proto៖** វាល commission គឺ `commision` (s តែមួយ) — ប្រើតាមឈ្មោះនេះ។
* **ជម្រើសស្រាល៖** [opened_orders_tickets](opened_orders_tickets.md) ត្រឡប់តែលេខ ticket សម្រាប់ការស្ទង់រហ័ស។

---

## 🔗 ឧទាហរណ៍ប្រើប្រាស់

### 1) តារាង order ដែលកំពុងបើក

បោះពុម្ពរូបភាពអានបាននៃអ្វីៗដែលកំពុងបើក។

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "ទិញ",   ah.OpenedOrderType.OO_OP_SELL: "លក់",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "ទិញ LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "លក់ LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "ទិញ STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "លក់ STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'Ticket':>10} {'ឈ្មោះ':<8} {'ប្រភេទ':<10} {'Lots':>6} {'តម្លៃ':>10} {'ចំណេញ':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"ចំណេញអណ្តែតសរុប៖ {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) តែ order របស់ bot ខ្ញុំ

ត្រងតាម `magic_number` ដើម្បីញែក order ដែល strategy មួយបានបើក។

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}៖ {len(mine)} order, សុទ្ធ {floating:+.2f}")
    return mine
```

### 3) Exposure សុទ្ធតាម symbol

បូក lots មានសញ្ញាតាម symbol ដើម្បីឃើញ exposure ទិសពិតរបស់អ្នក (តែ order market)។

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
        side = "ទិញ" if lots > 0 else "លក់" if lots < 0 else "គ្មាន"
        print(f"{sym:<8} {lots:+.2f} lots ({side})")
    return dict(net)
```

---

## ⚠️ ចំណុចប្រុងប្រយ័ត្ន

* **Order pending មិនទាន់មានចំណេញ។** Order `*LIMIT`/`*STOP` មិនទាន់បានបំពេញ — `profit` របស់វាគឺ 0; កុំរាប់វាជា exposure។
* **រំលងជួរ balance/credit។** `OO_OP_BALANCE` / `OO_OP_CREDIT` លេចនៅទីនេះ ប៉ុន្តែមិនមែនជាការជួញដូរ — ដកពួកវាចេញពីការគណនា lots/exposure។
* **SL/TP ស្មើ 0 មានន័យថា «មិនបានកំណត់»** មិនមែនតម្លៃសូន្យទេ។
* **រូបភាពភ្លាមៗ។** បញ្ជីឆ្លុះបញ្ចាំងពេលហៅ; ប្រើ [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) ដើម្បីឆ្លើយតបនឹងការផ្លាស់ប្តូរផ្ទាល់។

---

## 🧪 ការណែនាំសាកល្បង

* **គណនីគ្មានទីតាំង។** `order_infos` ទទេ; តារាងបោះពុម្ពសរុបសូន្យដោយគ្មានកំហុស។
* **មាន order market កំពុងបើក។** Ticket ថ្មីលេចជាមួយ `order_type == OO_OP_BUY`/`OO_OP_SELL` និង `open_price` សមហេតុផល។
* **តម្រង Magic។** បើក order ពីរដែលមាន magic ខុសគ្នា ហើយបញ្ជាក់ថា `my_orders()` ត្រឡប់តែមួយដែលត្រូវគ្នា។

---

## 📚 មើលផងដែរ

* [Ticket នៃ Order ដែលកំពុងបើក](opened_orders_tickets.md)
* [ប្រវត្តិ Order](orders_history.md)
* [ផ្ញើ Order](../4. Trading_Operations/order_send.md)

* **ត្រឡប់ទៅ៖** [Order និងប្រវត្តិ — ទិដ្ឋភាពទូទៅ](Orders_History.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
