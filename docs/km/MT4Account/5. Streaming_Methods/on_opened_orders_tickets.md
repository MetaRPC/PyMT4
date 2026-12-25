# ស្ទ្រីម Ticket នៃ Order ដែលបើក

> ស្ទ្រីមតាមកាលកំណត់នៃបញ្ជី ticket ផ្ទាល់ដែលបើក — position និង pending order។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.on_opened_orders_tickets(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.SubscriptionService`
* **RPC៖** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **Payload៖** `OnOpenedOrdersTicketsData`

## 💬 ចំណុចសំខាន់

* **វាជាអ្វី។** heartbeat ស្រាល៖ រាល់ `pull_interval_milliseconds` វាផ្តល់បញ្ជីបច្ចុប្បន្ននៃ ticket នៃ position បើក និង pending order។
* **ហេតុអ្វីត្រូវការ។** ការតាមដានថោក «អ្វីកំពុងបើកឥឡូវ?» ដោយមិនទាញព័ត៌មានលម្អិតពេញនៃ order។
* **ពេលណាត្រូវប្រើ។** ការរកឃើញការផ្លាស់ប្តូរ និងភាពរស់។ សម្រាប់ព័ត៌មានលម្អិតពេញ ទាញ [opened_orders](../2. Orders_History/opened_orders.md) ពេលមានអ្វីផ្លាស់ប្តូរ។

---

## 🎯 គោលបំណង

* បញ្ជី ticket នៃ position និង pending ដាច់ដោយឡែក
* ចន្លោះពេលគំរូខាងម៉ាស៊ីនមេ
* Payload អប្បបរមាសម្រាប់រង្វិលជុំតាមដាន

---

## ទម្រង់ហៅ Method

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារសំណើ៖**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**សារ Payload៖**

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

## 🔽 ធាតុចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | ភាពញឹកញាប់ដែលម៉ាស៊ីនមេគំរូបញ្ជី ticket។ លំនាំដើម 500។ |
| `cancellation_event` | asyncio.Event, ស្រេចចិត្ត | កំណត់ដើម្បីបញ្ឈប់ stream។ |

---

## ⬆️ ធាតុចេញ — async generator នៃ `OnOpenedOrdersTicketsData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | ticket នៃ position បើក (market order) |
| `pending_order_tickets` | `list[int]` | ticket នៃ pending order |
| `server_time` / `server_time_utc` | `datetime` | ពេលវេលាគំរូ (ម៉ាស៊ីនមេ / UTC) |

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **position និង pending ត្រូវបានបំបែកនៅទីនេះ** — ខុសពីការហៅម្តង [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) ដែលត្រឡប់បញ្ជីរាបស្មើតែមួយ។
* **កែ `pull_interval_milliseconds`។** 500 ms ឆ្លើយតបលឿន; បង្កើនវា (ឧ. 2000) ដើម្បីកាត់បន្ថយការជជែកសម្រាប់ strategy យឺត។
* **ទាញព័ត៌មានលម្អិតពេលផ្លាស់ប្តូរ។** ពេលសំណុំ ticket ផ្លាស់ប្តូរ ហៅ [opened_orders](../2. Orders_History/opened_orders.md) ម្តង — កុំស្ទ្រីមព័ត៌មានលម្អិតពេញ។
* **តែងតែបញ្ជូន `cancellation_event`** ហើយហៅ `.set()` ដើម្បីបញ្ឈប់ — មើល [ការគ្រប់គ្រង gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)។
* **heartbeat នេះដំណើរការសូម្បីនៅទីផ្សារបិទ** (វាគំរូស្ថានភាពបច្ចុប្បន្ន មិនមែន tick)។

---

## 🔗 ឧទាហរណ៍ការប្រើ

### 1) សញ្ញាជីវិតនៃ ticket ដែលបើក

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"position បើក={list(ev.position_tickets)} pending={list(ev.pending_order_tickets)}")
```

### 2) រកឃើញ position ដែលបើក / បិទ

ប្រៀបធៀបគំរូបន្តបន្ទាប់ ហើយធ្វើសកម្មភាពតែពេលផ្លាស់ប្តូរ។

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
                print("បើក៖", now - prev, "បិទ៖", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3) ឆ្លើយតបពេល pending order លេចឡើង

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

## ⚠️ ចំណុចគ្រោះថ្នាក់

* **មានតែ id។** គ្មានតម្លៃ/ចំណេញនៅទីនេះ — ទាញ [opened_orders](../2. Orders_History/opened_orders.md) សម្រាប់ព័ត៌មានលម្អិត។
* **គ្មានការលុបចោល = លេចធ្លាយ។** បញ្ឈប់ដោយ `cancellation_event` ដែលអ្នកហៅ `.set()`។
* **ការដោះដូរចន្លោះពេល។** `pull_interval_milliseconds` តូចពេកជជែកច្រើន; ធំពេកយឺត — កែតាមតម្រូវការ។

---

## 🧪 ការណែនាំសាកល្បង

* **order ដែលមានស្រាប់។** ជាមួយ order បើក `position_tickets` ត្រូវនឹងការហៅម្តង [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md)។
* **ការរកឃើញការផ្លាស់ប្តូរ។** បើករួចបិទ order មួយ ហើយអះអាងថាភាពខុសគ្នារាយការណ៍ម្តងពេលបើក ម្តងពេលបិទ។
* **បញ្ឈប់ស្អាត។** `cancellation_event.set()` បញ្ចប់រង្វិលជុំដោយមិនទុក task លេចធ្លាយ។

---

## 📚 មើលផងដែរ

* [Ticket នៃ Order ដែលបើក](../2. Orders_History/opened_orders_tickets.md)
* [ស្ទ្រីមចំណេញនៃ Order ដែលបើក](on_opened_orders_profit.md)
* [ការគ្រប់គ្រង gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ត្រឡប់ទៅ៖** [Method ស្ទ្រីម — ទិដ្ឋភាពទូទៅ](Streaming_Methods.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
