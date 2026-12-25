# បិទ Order ដោយ Order ផ្ទុយ

> បិទ order ដោយប្រើ order ទិសផ្ទុយលើ symbol ដូចគ្នា — ទូទាត់ hedge ក្នុងប្រតិបត្តិការមួយ។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.order_close_by(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.TradingHelper`
* **RPC៖** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **Payload៖** `OrderCloseByData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** បិទ order មួយដោយប្រើ order ទិសផ្ទុយលើ symbol ដូចគ្នា ដោយទូទាត់ពួកវាគ្នាទៅវិញទៅមក។
* **ហេតុអ្វីត្រូវការ។** ដើម្បីដោះ hedge (ការទិញ និងការលក់លើ symbol ដូចគ្នា) ក្នុងប្រតិបត្តិការតែមួយ ជំនួសឱ្យការបិទជើងនីមួយៗ។
* **ពេលណាត្រូវប្រើ។** ពេលអ្នកកាន់ order ផ្ទុយលើ symbol មួយ ហើយចង់ទូទាត់ពួកវា។

---

## 🎯 គោលបំណង

* បិទដោយ order ផ្ទុយរវាង ticket ផ្ទុយពីរ
* ទូទាត់ hedge ក្នុងការហៅមួយ
* ទទួលតម្លៃបិទ / ចំណេញដែលបានលទ្ធផល

---

## ហត្ថលេខា Method

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ Request៖**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**សារ Payload៖**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `ticket_to_close` | `int` | Ticket ដែលត្រូវបិទ។ |
| `opposite_ticket_closing_by` | `int` | Ticket ទិសផ្ទុយដែលប្រើដើម្បីបិទវា។ |
| `deadline` | datetime, ស្រេចចិត្ត | ពេលផុតកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ស្រេចចិត្ត | កំណត់ដើម្បីបោះបង់ request។ |

---

## ⬆️ ទិន្នន័យចេញ — `OrderCloseByData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `close_price` | `float` | តម្លៃដែលការបិទដោយ order ផ្ទុយបានសម្រេច |
| `profit` | `float` | ចំណេញដែលបានសម្រេចពីប្រតិបត្តិការ |
| `close_time` / `close_time_utc` | `datetime` | ពេលបិទ (ម៉ាស៊ីនមេ / UTC) |

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **ជើងទាំងពីរត្រូវផ្ទុយ និង symbol ដូចគ្នា។** BUY និង SELL លើឧបករណ៍ដូចគ្នា; ការបិទដោយ order ផ្ទុយទូទាត់ពួកវា។
* **លំដាប់ ticket មានសារៈសំខាន់។** `ticket_to_close` គឺជាមួយដែលកំពុងត្រូវបិទ; `opposite_ticket_closing_by` គឺជា order ប្រឆាំង។
* **ការគាំទ្ររបស់ broker ខុសគ្នា។** មិនមែន broker ទាំងអស់អនុញ្ញាតការបិទដោយ order ផ្ទុយ (ហើយ hedging ត្រូវបានអនុញ្ញាត); ការកំណត់ដែលមិនគាំទ្របង្កើត `ApiExceptionMT4`។
* **ជម្រើសផ្សេង៖** បិទជើងនីមួយៗដោយឯករាជ្យដោយ [order_close_delete](order_close_delete.md) បើការបិទដោយ order ផ្ទុយមិនមាន។
* **ទីផ្សារត្រូវបើក** — វគ្គបិទបង្កើត `ERR_MARKET_CLOSED` (132)។

---

## 🔗 ឧទាហរណ៍ប្រើប្រាស់

### 1) បិទ order មួយដោយ order មួយទៀត

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"បានបិទ #{ticket} ដោយ #{opposite}៖ ចំណេញ={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) ទូទាត់ hedge លើ symbol មួយ

រកការទិញ និងការលក់លើ symbol ដូចគ្នា ហើយបិទពួកវាគ្នាទៅវិញទៅមក។

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"បានទូទាត់ {symbol}៖ ចំណេញ={res.profit:+.2f}")
        return res
    print(f"គ្មានគូផ្ទុយលើ {symbol}")
```

---

## ⚠️ ចំណុចប្រុងប្រយ័ត្ន

* **ត្រូវជាគូផ្ទុយពិត។** Symbol ដូចគ្នា ទិសផ្ទុយ — បើមិនដូច្នោះការហៅត្រូវបានបដិសេធ។
* **Hedging អាចត្រូវបានបិទ។** Broker ដែលហាម hedging (ឬការបិទដោយ order ផ្ទុយ) បង្កើត `ApiExceptionMT4`; ត្រឡប់ទៅ [order_close_delete](order_close_delete.md)។
* **ទីផ្សារបិទ។** បង្កើត `ERR_MARKET_CLOSED` (132) លើវគ្គបិទ។
* **Exception មិនមែន code។** រុំក្នុង `try/except`។

---

## 🧪 ការណែនាំសាកល្បង

* **ផ្លូវជោគជ័យ (ទីផ្សារបើក hedging អនុញ្ញាត)។** បើក BUY និង SELL 0.01 លើ symbol មួយ រួច `order_close_by` → ទាំងពីរចាកចេញពី [opened_orders](../2. Orders_History/opened_orders.md)។
* **មិនគាំទ្រ។** លើ broker ដែលមិនអនុញ្ញាត hedging បញ្ជាក់ថាការហៅបង្កើត exception ជំនួសឱ្យគ្មានសកម្មភាពស្ងាត់។
* **វាលលទ្ធផល។** `close_price` និង `close_time` ត្រូវបានបំពេញពេលជោគជ័យ។

---

## 📚 មើលផងដែរ

* [ផ្ញើ Order](order_send.md)
* [បិទ / លុប Order](order_close_delete.md)
* [កែ Order](order_modify.md)

* **ត្រឡប់ទៅ៖** [ប្រតិបត្តិការជួញដូរ — ទិដ្ឋភាពទូទៅ](Trading_Operations.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
