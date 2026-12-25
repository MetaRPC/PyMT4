# ស្ទ្រីមព្រឹត្តិការណ៍ជួញដូរ

> ស្ទ្រីម async ផ្ទាល់នៃព្រឹត្តិការណ៍ជួញដូរ — order បើក, អាប់ដេត និងដកចេញ។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.on_trade(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.SubscriptionService`
* **RPC៖** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **Payload៖** `OnTradeData`

## 💬 ចំណុចសំខាន់

* **វាជាអ្វី។** async generator ដែលបាញ់រាល់ពេលវដ្តជីវិតរបស់ order ផ្លាស់ប្តូរ — ថ្មី, កែ, បិទ/ដកចេញ។
* **ហេតុអ្វីត្រូវការ។** ដើម្បីឆ្លើយតបភ្លាមៗនឹងសកម្មភាព order (ការតាមដាន, អ្នកចម្លង, ផ្ទាំងគ្រប់គ្រង) ជំនួសការស្ទង់មើល។
* **ពេលណាត្រូវប្រើ។** តក្កវិជ្ជាដែលជំរុញដោយព្រឹត្តិការណ៍ជុំវិញ order។ គ្រប់គ្រងវាដោយ `cancellation_event`។

---

## 🎯 គោលបំណង

* ព្រឹត្តិការណ៍ order ថ្មី / អាប់ដេត / ដកចេញ
* ប្រភេទប្រតិបត្តិការតាម order (`SUB_OP_*`)
* ប្រភេទក្រុមព្រឹត្តិការណ៍ (ចំណេញ ឬអាប់ដេត)
* រូបថតគណនីជាមួយព្រឹត្តិការណ៍នីមួយៗ

---

## ទម្រង់ហៅ Method

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារសំណើ៖**

```protobuf
message OnTradeRequest {}
```

**សារ Payload៖**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // នីមួយៗមាន previous / current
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

## 🔽 ធាតុចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event, ស្រេចចិត្ត | កំណត់ដើម្បីបញ្ឈប់ stream។ |

---

## ⬆️ ធាតុចេញ — async generator នៃ `OnTradeData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | ក្រុមព្រឹត្តិការណ៍ (ចំណេញ ឬអាប់ដេត) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | order ដែលទើបបើក/ដាក់ |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | order ដែលបានផ្លាស់ប្តូរ (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | order ដែលបានបិទ / លុប |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | order ដែលបានផ្លាស់ទៅប្រវត្តិ |

`OnTradeOrderInfo` នីមួយៗផ្ទុក `ticket`, `symbol`, `lots`, `open_price`, `stop_loss`, `take_profit`, `order_profit` និង `type` (`SUB_ORDER_OPERATION_TYPE`)។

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate`។

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **ធុងបួនក្នុងព្រឹត្តិការណ៍នីមួយៗ។** `event_data` បំបែកការផ្លាស់ប្តូរជា `new_orders`, `updated_orders`, `removed_orders`, `new_history_orders` — ធ្វើឡើងវិញលើអ្វីដែលអ្នកខ្វល់។
* **ការអាប់ដេតផ្ទុកមុន/ក្រោយ។** ធាតុ `updated_orders` នីមួយៗមាន `.previous` និង `.current` (ទាំងពីរជា `OnTradeOrderInfo`) — ប្រៀបធៀបដើម្បីឃើញអ្វីដែលផ្លាស់ប្តូរពិតប្រាកដ (ឧ. SL/TP)។
* **enum ប្រតិបត្តិការ order ខុសពីការជួញដូរ។** ស្ទ្រីមប្រើ `SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`) មិនមែន `OC_OP_*` ដែល [order_send](../4. Trading_Operations/order_send.md) ប្រើ — ប្រតិបត្តិការដូចគ្នា enum ខុសគ្នា។
* **តែងតែបញ្ជូន `cancellation_event`** ហើយហៅ `.set()` ដើម្បីបញ្ឈប់ — មើល [ការគ្រប់គ្រង gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)។
* **គ្មានព្រឹត្តិការណ៍បើគ្មានសកម្មភាព។** បើគ្មានការជួញដូរ គ្មានអ្វីត្រូវបានផ្តល់ — ប្រើ timeout ពេលអ្នករំពឹងថានឹងស្ងាត់។

---

## 🔗 ឧទាហរណ៍ការប្រើ

### 1) កត់ត្រា order ថ្មី

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "ទិញ",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "លក់",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "ទិញ LIMIT",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "លក់ LIMIT",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "ទិញ STOP",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "លក់ STOP",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[ថ្មី] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### 2) តាមដានការផ្លាស់ប្តូរ SL/TP

ប្រើគូ `previous`/`current` ដើម្បីរាយការណ៍អ្វីដែលផ្លាស់ប្តូរពិតប្រាកដ។

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[កែ] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### 3) ហៅ callback ពេលមានការបិទណាមួយ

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

## ⚠️ ចំណុចគ្រោះថ្នាក់

* **enum ខុស។** ប្រតិបត្តិការ order នៅទីនេះគឺ `SUB_OP_*` មិនមែន `OC_OP_*` — ការលាយពួកវាធ្វើឱ្យមិនត្រូវគ្នាដោយស្ងៀមស្ងាត់។
* **គ្មានការលុបចោល = លេចធ្លាយ។** តែងតែបញ្ឈប់ stream ដោយ `cancellation_event` ដែលអ្នកហៅ `.set()`។
* **រយៈពេលស្ងាត់។** គ្មានសកម្មភាពជួញដូរ → គ្មានព្រឹត្តិការណ៍; កុំរាំងជារៀងរហូត ប្រើ timeout។
* **ការអាប់ដេតត្រូវការមុន/ក្រោយ។** ប្រៀបធៀប `previous` និង `current` ជំនួសការសន្មតថាអ្វីបានផ្លាស់ប្តូរ។

---

## 🧪 ការណែនាំសាកល្បង

* **ទីផ្សារបើក។** បើករួចបិទ order 0.01 ខណៈកំពុងជាវ — អ្នកឃើញវាក្នុង `new_orders` រួច `removed_orders`។
* **ការកែ។** ប្តូរ SL របស់ order ហើយអះអាងថាវាលេចក្នុង `updated_orders` ជាមួយ `previous`/`current` ខុសគ្នា។
* **បញ្ឈប់ស្អាត។** `cancellation_event.set()` បញ្ចប់ `async for` ដោយមិនទុក task លេចធ្លាយ។

---

## 📚 មើលផងដែរ

* [ស្ទ្រីម Tick នៃ Symbol](on_symbol_tick.md)
* [ស្ទ្រីមចំណេញនៃ Order ដែលបើក](on_opened_orders_profit.md)
* [ផ្ញើ Order](../4. Trading_Operations/order_send.md)
* [ការគ្រប់គ្រង gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ត្រឡប់ទៅ៖** [Method ស្ទ្រីម — ទិដ្ឋភាពទូទៅ](Streaming_Methods.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
