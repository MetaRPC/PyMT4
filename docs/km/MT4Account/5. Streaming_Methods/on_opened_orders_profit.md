# ស្ទ្រីមចំណេញនៃ Order ដែលបើក

> បន្ទះ P/L ផ្ទាល់សម្រាប់ order ដែលបើក បញ្ចេញតាមកម្មវិធីកំណត់ម៉ោង — ព្រមទាំងរូបថតគណនី។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.on_opened_orders_profit(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.SubscriptionService`
* **RPC៖** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **Payload៖** `OnOpenedOrdersProfitData`

## 💬 ចំណុចសំខាន់

* **វាជាអ្វី។** រាល់ `timer_period_milliseconds` វាផ្តល់ P/L អណ្តែតបច្ចុប្បន្ននៃ order បើកនីមួយៗ។
* **ហេតុអ្វីត្រូវការ។** P/L អណ្តែតពេលវេលាពិតដោយមិនស្ទង់មើល — ផ្ទាំងហានិភ័យ, តក្កវិជ្ជា trailing/ចេញ។
* **ពេលណាត្រូវប្រើ។** ការតាមដាន P/L ផ្ទាល់ និងស្វ័យប្រវត្តិកម្មគោលដៅចំណេញ។ គ្រប់គ្រងវាដោយ `cancellation_event`។

---

## 🎯 គោលបំណង

* ចំណេញផ្ទាល់តាម order
* ការគ្រប់គ្រងចន្លោះពេលបញ្ចេញ
* រូបថតគណនីជាមួយការអាប់ដេតនីមួយៗ

---

## ទម្រង់ហៅ Method

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារសំណើ៖**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**សារ Payload៖**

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

## 🔽 ធាតុចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | ភាពញឹកញាប់ដែលការអាប់ដេតត្រូវបានបញ្ចេញ។ លំនាំដើម 1000។ |
| `cancellation_event` | asyncio.Event, ស្រេចចិត្ត | កំណត់ដើម្បីបញ្ឈប់ stream។ |

---

## ⬆️ ធាតុចេញ — async generator នៃ `OnOpenedOrdersProfitData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | ក្រុមព្រឹត្តិការណ៍ |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | order បើកជាមួយ P/L ផ្ទាល់ |

`OnOpenedOrdersProfitOrderInfo` នីមួយៗផ្ទុក `ticket`, `symbol`, `order_profit`, `lots`, `open_price`, `stop_loss`, `take_profit` និង `type` (`SUB_ORDER_OPERATION_TYPE`)។

---

## 🧱 enum ពាក់ព័ន្ធ (ពី proto)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — វាល `type`

| ថេរ | តម្លៃ | អត្ថន័យ |
|----------|-------|---------|
| `OrderProfit` | 0 | ក្រុមអាប់ដេតចំណេញ |
| `OrderUpdate` | 1 | ការផ្លាស់ប្តូរវដ្តជីវិត order |

### `SUB_ORDER_OPERATION_TYPE` — `type` នៃ order

| ថេរ | តម្លៃ | អត្ថន័យ |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | ទិញ market |
| `SUB_OP_SELL` | 1 | លក់ market |
| `SUB_OP_BUYLIMIT` | 2 | ទិញ limit |
| `SUB_OP_SELLLIMIT` | 3 | លក់ limit |
| `SUB_OP_BUYSTOP` | 4 | ទិញ stop |
| `SUB_OP_SELLSTOP` | 5 | លក់ stop |

> ចូលប្រើតាម `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` និង
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit`។

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **វាលចំណេញគឺ `order_profit`** (មិនមែន `profit`) លើធាតុទាំងនេះ។
* **ដំណើរការតាមកម្មវិធីកំណត់ម៉ោង។** ការអាប់ដេតមកតាម `timer_period_milliseconds` ដោយឯករាជ្យពី tick — ដូច្នេះអ្នកទទួលការអាប់ដេត P/L សូម្បីរវាងការផ្លាស់ប្តូរតម្លៃ។
* **enum ប្រតិបត្តិការដូច [on_trade](on_trade.md)។** `type` នៃ order គឺ `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`)។
* **ដំណើរការនៅទីផ្សារបិទ** (វាវាយតម្លៃ order បច្ចុប្បន្នឡើងវិញតាមកម្មវិធីកំណត់ម៉ោង) ទោះ P/L មិនផ្លាស់ប្តូរបើគ្មានការផ្លាស់ប្តូរតម្លៃ។
* **តែងតែបញ្ជូន `cancellation_event`** ហើយហៅ `.set()` ដើម្បីបញ្ឈប់ — មើល [ការគ្រប់គ្រង gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)។

---

## 🔗 ឧទាហរណ៍ការប្រើ

### 1) P/L ផ្ទាល់តាម order

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) ជូនដំណឹងពេលខាតអណ្តែតសរុប

បញ្ឈប់ និងជូនដំណឹងពេល P/L អណ្តែតសរុបឆ្លងកាត់ដែនកំណត់។

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"អណ្តែត៖ {total:+.2f}")
        if total <= max_loss:
            print(f"[ព្រមាន] អណ្តែត {total:.2f} <= {max_loss} — កាត់បន្ថយហានិភ័យ!")
            cancel.set()
            break
```

### 3) បិទ order ពេលឈានដល់គោលដៅចំណេញ

តាមដាន stream ហើយបិទ ticket ពេលចំណេញរបស់វាឈានដល់គោលដៅ។

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} ឈានដល់ {target:.2f} -> បានបិទ")
                cancel.set()
                return
```

---

## ⚠️ ចំណុចគ្រោះថ្នាក់

* **វាលគឺ `order_profit`។** មិនមែន `profit` — `AttributeError` ទូទៅ។
* **គ្មានការលុបចោល = លេចធ្លាយ។** បញ្ឈប់ដោយ `cancellation_event` ដែលអ្នកហៅ `.set()`។
* **ធ្វើសកម្មភាពក្នុងរង្វិលជុំ។** ការបិទ/កែពីក្នុង stream អាចធ្វើបាន ប៉ុន្តែរក្សាការងារតាម tick ឱ្យស្រាល។
* **គណនីទទេ។** បើគ្មានអ្វីបើក `opened_orders_with_profit_updated` ទទេ។

---

## 🧪 ការណែនាំសាកល្បង

* **ជាមួយ order បើក។** ការអាប់ដេតនីមួយៗរាយ ticket បើករបស់អ្នក; `order_profit` ផ្លាស់ប្តូរតាមតម្លៃ។
* **សរុប។** ផលបូក `order_profit` ប្រហាក់ប្រហែលនឹង `equity − balance` ពី [account_summary](../1. Account_Information/account_summary.md)។
* **បញ្ឈប់ស្អាត។** `cancellation_event.set()` បញ្ចប់រង្វិលជុំដោយមិនទុក task លេចធ្លាយ។

---

## 📚 មើលផងដែរ

* [ស្ទ្រីម Ticket នៃ Order ដែលបើក](on_opened_orders_tickets.md)
* [ស្ទ្រីមព្រឹត្តិការណ៍ជួញដូរ](on_trade.md)
* [សង្ខេបគណនី](../1. Account_Information/account_summary.md)
* [ការគ្រប់គ្រង gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ត្រឡប់ទៅ៖** [Method ស្ទ្រីម — ទិដ្ឋភាពទូទៅ](Streaming_Methods.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
