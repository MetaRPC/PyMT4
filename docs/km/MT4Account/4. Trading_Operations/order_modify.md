# កែ Order

> ផ្លាស់ប្តូរ SL TP តម្លៃ pending ឬពេលផុតកំណត់របស់ order ដែលមានស្រាប់។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.order_modify(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.TradingHelper`
* **RPC៖** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **Payload៖** `OrderModifyData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** ធ្វើបច្ចុប្បន្នភាព SL/TP (និងសម្រាប់ order pending តម្លៃចូល / ពេលផុតកំណត់) នៃ order ដែលមានស្រាប់។
* **ហេតុអ្វីត្រូវការ។** ដើម្បីគ្រប់គ្រង order ដែលនៅរស់ដោយមិនបិទ — trailing stop breakeven និងការកំណត់តម្លៃ pending ឡើងវិញ។
* **ពេលណាត្រូវប្រើ។** ពេលណាដែលអ្នកកែការការពារ ឬតម្លៃ pending។ `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` របស់ MT4Sugar រុំ method នេះ។

---

## 🎯 គោលបំណង

* ផ្លាស់ប្តូរ SL / TP លើ order ដែលនៅរស់
* កំណត់តម្លៃ order pending ឡើងវិញ
* ធ្វើបច្ចុប្បន្នភាពពេលផុតកំណត់នៃ order pending

---

## ហត្ថលេខា Method

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ Request៖**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // តម្លៃ order pending
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (+ new_expiration_utc)
}
```

**សារ Payload៖**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `order_ticket` | `int` | Ticket ដែលត្រូវកែ។ |
| `new_price` | float, ស្រេចចិត្ត | តម្លៃ order pending ថ្មី (មិនអើពើសម្រាប់ order market ដែលបានបំពេញ)។ |
| `new_stop_loss` | float, ស្រេចចិត្ត | តម្លៃ SL ថ្មី។ |
| `new_take_profit` | float, ស្រេចចិត្ត | តម្លៃ TP ថ្មី។ |
| `new_expiration` | datetime, ស្រេចចិត្ត | ពេលផុតកំណត់ថ្មី (order pending)។ |
| `deadline` | datetime, ស្រេចចិត្ត | ពេលផុតកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ស្រេចចិត្ត | កំណត់ដើម្បីបោះបង់ request។ |

---

## ⬆️ ទិន្នន័យចេញ — `OrderModifyData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | True បើការផ្លាស់ប្តូរត្រូវបានអនុវត្ត |

> ពេលបរាជ័យ ការហៅបង្កើត `ApiExceptionMT4` — ឧ. `ERR_INVALID_STOPS` (130) ពេល SL/TP ជិតពេក ឬ `ERR_NO_RESULT`/`ERR_TRADE_MODIFY_DENIED` (145) ពេលគ្មានអ្វីផ្លាស់ប្តូរ ឬ order ជិតទីផ្សារពេក។

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **តម្លៃ មិនមែន pip។** `new_stop_loss` / `new_take_profit` គឺជាតម្លៃដាច់ខាត — បម្លែងពី pip ដោយខ្លួនឯង (ឬប្រើ `modify_sl_tp_by_pips` របស់ MT4Sugar)។
* **បញ្ជូនតែអ្វីដែលផ្លាស់ប្តូរ។** ផ្តល់តែវាលដែលអ្នកចង់ធ្វើបច្ចុប្បន្នភាព; ទុកនៅសល់ជា `None`។
* **គោរពកម្រិត stops។** SL/TP ថ្មីត្រូវនៅយ៉ាងហោចណាស់ `TradeStopsLevel` points ពីតម្លៃ ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md))។
* **Pending និង market។** `new_price`/`new_expiration` មានន័យតែសម្រាប់ order pending; សម្រាប់ order market ដែលបានបំពេញ កែ SL/TP។
* **ការហៅដែលគ្មានការផ្លាស់ប្តូរជាកំហុសលើ broker ខ្លះ។** ការដាក់តម្លៃដដែលអាចបង្កើត exception ជំនួសឱ្យជោគជ័យស្ងាត់ — ហៅតែពេលមានអ្វីផ្លាស់ប្តូរពិត។

---

## 🔗 ឧទាហរណ៍ប្រើប្រាស់

### 1) កំណត់ SL និង TP លើ order

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("បានកែ" if res.order_was_modified else "គ្មានការផ្លាស់ប្តូរ")
    return res.order_was_modified
```

### 2) តាមដាន stop (ផ្លាស់តែ SL)

លើក stop លើការទិញពេលតម្លៃឡើង — ជំហាន trailing មួយ។

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # សម្រាប់ BUY
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) កំណត់តម្លៃ order pending ឡើងវិញ

ផ្លាស់ BUY LIMIT ដែលកំពុងរង់ចាំទៅកម្រិតថ្មី។

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ ចំណុចប្រុងប្រយ័ត្ន

* **តម្លៃដាច់ខាត។** SL/TP/price គឺជាតម្លៃ មិនមែនចម្ងាយ — គណនាពួកវាមុនហៅ។
* **Stop ជិតពេក។** ការរំលោភ `TradeStopsLevel` បង្កើត `ERR_INVALID_STOPS` (130)។
* **ការហៅដែលគ្មានការផ្លាស់ប្តូរ។** ការដាក់តម្លៃដដែលឡើងវិញអាចបង្កើត exception (`ERR_TRADE_MODIFY_DENIED` 145 / គ្មានលទ្ធផល) — ការពារវា។
* **Exception មិនមែន code។** ការបរាជ័យបង្កើត `ApiExceptionMT4`; រុំក្នុង `try/except`។

---

## 🧪 ការណែនាំសាកល្បង

* **ផ្លូវជោគជ័យ (ទីផ្សារបើក)។** ការកែ SL/TP នៃ order បើកត្រឡប់ `order_was_modified == True` ហើយតម្លៃថ្មីលេចក្នុង [opened_orders](../2. Orders_History/opened_orders.md)។
* **SL ជិតពេក។** Stop ក្នុង `TradeStopsLevel` បង្កើត `ERR_INVALID_STOPS` (130)។
* **គ្មានការផ្លាស់ប្តូរ។** ការអនុវត្ត SL/TP ដដែលឡើងវិញត្រឡប់ False ឬបង្កើត exception — បញ្ជាក់ថាកូដរបស់អ្នកទទួលបានទាំងពីរ។

---

## 📚 មើលផងដែរ

* [ផ្ញើ Order](order_send.md)
* [បិទ / លុប Order](order_close_delete.md)
* [Order ដែលកំពុងបើក](../2. Orders_History/opened_orders.md)

* **ត្រឡប់ទៅ៖** [ប្រតិបត្តិការជួញដូរ — ទិដ្ឋភាពទូទៅ](Trading_Operations.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
