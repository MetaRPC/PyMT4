# បិទ / លុប Order

> បិទ order market (ទាំងមូល ឬផ្នែកខ្លះ) ឬលុប order pending — ការហៅមួយសម្រាប់ទាំងពីរ។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.order_close_delete(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.TradingHelper`
* **RPC៖** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **Payload៖** `OrderCloseDeleteData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** បិទ order market ដែលបានបំពេញ (ទាំងមូល ឬផ្នែកខ្លះ) ឬដក order pending ដែលកំពុងរង់ចាំ — ម៉ាស៊ីនមេជ្រើសសកម្មភាពត្រឹមត្រូវតាមប្រភេទ order។
* **ហេតុអ្វីត្រូវការ។** ដើម្បីចេញពីទីតាំង យកចំណេញផ្នែកខ្លះ ឬលុប pending។
* **ពេលណាត្រូវប្រើ។** យកចំណេញ/ខាត បិទជាដំណាក់ ឬសម្អាត។ `close` / `close_all` / `cancel_pendings` របស់ MT4Sugar រុំ method នេះ។

---

## 🎯 គោលបំណង

* បិទ order market ទាំងមូល
* បិទ order market ផ្នែកខ្លះ (បញ្ជូន `lots`)
* លុប order pending
* ដឹងថាសកម្មភាពណាបានកើតឡើងតាម `mode`

---

## ហត្ថលេខា Method

```python
async def order_close_delete(
    self,
    order_ticket: int,
    lots: Optional[float] = None,
    closing_price: Optional[float] = None,
    slippage: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ Request៖**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // បរិមាណបិទផ្នែកខ្លះ; លុបចោលសម្រាប់បិទទាំងមូល
  double closing_price = 3;   // តម្លៃបិទ market (ស្រេចចិត្ត)
  int32 slippage = 4;
}
```

**សារ Payload៖**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // សកម្មភាពណាបានកើតឡើង
  string history_order_comment = 2;
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `order_ticket` | `int` | Ticket ដែលត្រូវបិទ ឬលុប។ |
| `lots` | float, ស្រេចចិត្ត | Lots ដែលត្រូវបិទ (ផ្នែកខ្លះ); លុបចោលដើម្បីបិទទាំងមូល។ |
| `closing_price` | float, ស្រេចចិត្ត | តម្លៃបិទសម្រាប់ order market។ |
| `slippage` | int, ស្រេចចិត្ត | Slippage អតិបរមាជា points។ |
| `deadline` | datetime, ស្រេចចិត្ត | ពេលផុតកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ស្រេចចិត្ត | កំណត់ដើម្បីបោះបង់ request។ |

---

## ⬆️ ទិន្នន័យចេញ — `OrderCloseDeleteData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | ថាតើ order market ត្រូវបានបិទ ឬ pending ត្រូវបានលុប |
| `history_order_comment` | `str` | Comment ប្រវត្តិ/បិទដែលបានលទ្ធផល |

---

## 🧱 enum ពាក់ព័ន្ធ (ពី proto)

### `OrderCloseDeleteMode` — វាល `mode`

| ថេរ | តម្លៃ | អត្ថន័យ |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | Order market ត្រូវបានបិទ |
| `OCD_PENDING_ORDER` | 1 | Order pending ត្រូវបានលុប |

> ចូលប្រើតាម `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER`។

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **ការហៅមួយ សកម្មភាពទាំងពីរ។** អ្នកមិនជ្រើសបិទឬលុប — ម៉ាស៊ីនមេធ្វើតាមប្រភេទ order ហើយរាយការណ៍ក្នុង `mode`។
* **បិទផ្នែកខ្លះ។** បញ្ជូន `lots` តូចជាង volume របស់ order; នៅសល់នៅបើកជា ticket ដាច់ដោយឡែក។
* **ការលុប pending មិនអើពើ `lots`។** សម្រាប់ order pending ទាំងមូលត្រូវបានដក។
* **ទីផ្សារត្រូវបើក** ដើម្បីបិទ order market — ចុងសប្តាហ៍/ទីផ្សារបិទបង្កើត `ERR_MARKET_CLOSED` (132)។
* **ចេញជាក្រុម។** សម្រាប់បិទ order ច្រើន ប្រើ `close_all` / `cancel_pendings` របស់ MT4Sugar ជំនួសឱ្យរង្វិលដោយដៃ។

---

## 🔗 ឧទាហរណ៍ប្រើប្រាស់

### 1) បិទ order ទាំងមូល

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "បានបិទ market" if res.mode == 0 else "បានលុប pending"
    print(f"#{ticket}៖ {kind}")
    return res
```

### 2) បិទផ្នែកខ្លះ (ចេញជាដំណាក់)

បិទពាក់កណ្តាលនៃទីតាំង ទុកនៅសល់ឱ្យដំណើរការបន្ត។

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}៖ បានបិទ {half} lot នៅសល់ទុកបើក")
```

### 3) បិទអ្វីៗទាំងអស់លើ symbol មួយ

ទាញ order ដែលកំពុងបើក រួចបិទ ticket ដែលត្រូវគ្នានីមួយៗ។

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"បានបិទ #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} បរាជ័យ៖ {e}")
```

---

## ⚠️ ចំណុចប្រុងប្រយ័ត្ន

* **ទីផ្សារបិទ។** ការបិទ order market ពេលវគ្គបិទបង្កើត `ERR_MARKET_CLOSED` (132) — pending ជាទូទៅនៅតែលុបបាន។
* **ដែនកំណត់បិទផ្នែកខ្លះ។** `lots` ត្រូវគោរព volume step របស់ symbol និងត្រូវ ≤ volume របស់ order។
* **Exception មិនមែន code។** ការបរាជ័យបង្កើត `ApiExceptionMT4`; រុំក្នុង `try/except`។
* **បានបិទរួច។** ការបិទ ticket ដែលបាត់បង្កើត exception — ទទួលវាក្នុងរង្វិលសម្អាត។

---

## 🧪 ការណែនាំសាកល្បង

* **ជុំពេញ (ទីផ្សារបើក)។** [order_send](order_send.md) រួច `order_close_delete` → `mode == OCD_MARKET_ORDER`; ticket ចាកចេញពី [opened_orders](../2. Orders_History/opened_orders.md)។
* **លុប pending។** ដាក់ order pending ហើយលុបវា → `mode == OCD_PENDING_ORDER`។
* **ផ្នែកខ្លះ។** បិទផ្នែកនៃទីតាំង 0.02 ហើយបញ្ជាក់ថានៅសល់ 0.01 នៅបើក។

---

## 📚 មើលផងដែរ

* [ផ្ញើ Order](order_send.md)
* [កែ Order](order_modify.md)
* [បិទ Order ដោយ Order ផ្ទុយ](order_close_by.md)

* **ត្រឡប់ទៅ៖** [ប្រតិបត្តិការជួញដូរ — ទិដ្ឋភាពទូទៅ](Trading_Operations.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
