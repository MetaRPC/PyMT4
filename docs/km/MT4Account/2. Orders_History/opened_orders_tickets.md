# Ticket នៃ Order ដែលកំពុងបើក

> តែលេខ ticket នៃ order ដែលកំពុងបើក — វិធីថោកបំផុតដើម្បីស្ទង់ «អ្វីកំពុងបើកឥឡូវ»។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.opened_orders_tickets(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.AccountHelper`
* **RPC៖** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload៖** `OpenedOrdersTicketsData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** បញ្ជីរាបនៃលេខ ticket ដែលកំពុងបើក — គ្មានតម្លៃ គ្មានចំណេញ មានតែ id។
* **ហេតុអ្វីត្រូវការ។** Payload តូចបំផុតសម្រាប់ការពិនិត្យញឹកញាប់ «មានអ្វីកំពុងបើក / តើវាបានផ្លាស់ប្តូរ?»។
* **ពេលណាត្រូវប្រើ។** រង្វិលជុំស្ទង់។ ពេលអ្នកត្រូវការព័ត៌មានលម្អិតពិត សូមហៅ [opened_orders](opened_orders.md)។

---

## 🎯 គោលបំណង

* Payload តូចបំផុត — តែ id នៃ ticket
* ថោកក្នុងការហៅក្នុងរង្វិលជុំតឹង
* ផ្គូផ្គងជាមួយ [opened_orders](opened_orders.md) ដើម្បីទាញព័ត៌មានលម្អិតតែពេលមានការផ្លាស់ប្តូរ

---

## ហត្ថលេខា Method

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ Request៖**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**សារ Payload៖**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // ticket នៃ order ដែលកំពុងបើក (market + pending)
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `deadline` | datetime, ស្រេចចិត្ត | ពេលផុតកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ស្រេចចិត្ត | កំណត់ដើម្បីបោះបង់ request។ |

---

## ⬆️ ទិន្នន័យចេញ — `OpenedOrdersTicketsData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `tickets` | `list[int]` | លេខ ticket នៃ order ដែលកំពុងបើកទាំងអស់ (market + pending) |

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **បញ្ជីរាបតែមួយ។** ខុសពីការស្ទ្រីម [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) (ដែលបំបែកទីតាំងពី pending) នេះត្រឡប់បញ្ជី `tickets` តែមួយដែលគ្របដណ្តប់ទាំងពីរ។
* **គណិតវិទ្យា set ជួយអ្នក។** បម្លែងទៅ `set` ដើម្បីប្រៀបធៀបជាមួយការស្ទង់មុន ហើយរកឃើញអ្វីដែលបានបើក ឬបានបិទ។
* **ទាញព័ត៌មានលម្អិតតែពេលមានការផ្លាស់ប្តូរ។** ស្ទង់នេះ; ពេល set ផ្លាស់ប្តូរ ហៅ [opened_orders](opened_orders.md) ម្តងដើម្បីបានព័ត៌មានថ្មី — ថោកជាងការទាញព័ត៌មានពេញលេញរាល់ tick។

---

## 🔗 ឧទាហរណ៍ប្រើប្រាស់

### 1) មានអ្វីកំពុងបើកទេ?

ការពិនិត្យភាពរស់ / exposure មួយបន្ទាត់។

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) រកឃើញការបើក / បិទរវាងការស្ទង់

ប្រៀបធៀបរូបភាពពីរដើម្បីឆ្លើយតបតែពេលសំណុំ order ដែលកំពុងបើកផ្លាស់ប្តូរ។

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("បានបើក៖", sorted(opened))
        if closed:
            print("បានបិទ៖", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) ស្ទង់ថោក ទាញព័ត៌មានលម្អិតពេលមានការផ្លាស់ប្តូរ

ទាញព័ត៌មាន order ពេញលេញតែពេលសំណុំ ticket ពិតជាផ្លាស់ប្តូរ។

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # ហៅលម្អិតម្តង តែពេលត្រូវការ
        print(f"ឥឡូវមាន {len(details.order_infos)} order កំពុងបើក")
        return now, details
    return now, None
```

---

## ⚠️ ចំណុចប្រុងប្រយ័ត្ន

* **មានតែ id។** គ្មានតម្លៃ SL/TP ឬចំណេញនៅទីនេះ — កុំព្យាយាមសម្រេចចិត្តហានិភ័យពីការហៅនេះតែមួយ។
* **Market + pending លាយគ្នា។** បញ្ជីមិនប្រាប់ថា ticket ណាបានបំពេញ ឬនៅរង់ចាំ; ប្រើ [opened_orders](opened_orders.md) សម្រាប់នោះ។
* **ទទេពេលគ្មានទីតាំង។** គ្មាន order កំពុងបើក → បញ្ជី `tickets` ទទេ។

---

## 🧪 ការណែនាំសាកល្បង

* **គណនីគ្មានទីតាំង។** `tickets` ទទេ។
* **បន្ទាប់ពីបើក order។** Ticket ថ្មីលេចក្នុង `tickets` ហើយត្រូវនឹង ticket ដែល [order_send](../4. Trading_Operations/order_send.md) ត្រឡប់។
* **តក្កវិជ្ជាប្រៀបធៀប។** បើក រួចបិទ order ក្នុងការស្ទង់ពីរ ហើយបញ្ជាក់ថាឧបករណ៍រកការផ្លាស់ប្តូររាយការណ៍ម្តងថាបានបើក ម្តងថាបានបិទ។

---

## 📚 មើលផងដែរ

* [Order ដែលកំពុងបើក](opened_orders.md)
* [ប្រវត្តិ Order](orders_history.md)
* [Ticket នៃ Order ដែលកំពុងបើក (ស្ទ្រីម)](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **ត្រឡប់ទៅ៖** [Order និងប្រវត្តិ — ទិដ្ឋភាពទូទៅ](Orders_History.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
