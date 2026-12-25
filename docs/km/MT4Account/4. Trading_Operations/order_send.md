# ផ្ញើ Order

> ផ្ញើ order market ឬ pending — ចំណុចចូលកម្រិតទាបសម្រាប់បើកការជួញដូរ។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.order_send(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.TradingHelper`
* **RPC៖** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **Payload៖** `OrderSendData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** បើក order market ឬដាក់ order pending ជាមួយ SL/TP comment និង magic ស្រេចចិត្ត។
* **ហេតុអ្វីត្រូវការ។** គ្រប់គ្រងពេញលេញលើវាល order នីមួយៗនៅកម្រិតទាបបំផុត។
* **ពេលណាត្រូវប្រើ។** ពេលអ្នកត្រូវការគ្រប់គ្រងផ្ទាល់។ សម្រាប់ SL/TP តាម pip ការធ្វើឱ្យធម្មតា និងទំហំតាមហានិភ័យ ចូលចិត្ត MT4Sugar (`buy_market`, `buy_limit`, …) ដែលរុំ method នេះ។

---

## 🎯 គោលបំណង

* បើក order market (BUY / SELL)
* ដាក់ order pending (LIMIT / STOP)
* ភ្ជាប់ SL / TP comment និង magic number
* កំណត់ slippage និងពេលផុតកំណត់នៃ order pending

---

## ហត្ថលេខា Method

```python
async def order_send(
    self,
    symbol: str,
    operation_type: OrderSendOperationType,
    volume: float,
    price: Optional[float] = None,
    slippage: Optional[int] = None,
    stoploss: Optional[float] = None,
    takeprofit: Optional[float] = None,
    comment: Optional[str] = None,
    magic_number: Optional[int] = None,
    expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ Request៖**

```protobuf
message OrderSendRequest {
  string symbol = 1;
  OrderSendOperationType operation_type = 2;
  double volume = 3;
  double price = 4;
  int32 slippage = 5;
  double stoploss = 6;
  double takeprofit = 7;
  string comment = 8;
  int32 magic_number = 9;
  Timestamp expiration = 10;      // (+ expiration_utc)
}
```

**សារ Payload៖**

```protobuf
message OrderSendData {
  int32 ticket = 1;
  double volume = 2;
  double price = 3;
  Timestamp open_time = 4;
  Timestamp open_time_utc = 5;
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `symbol` | `str` | ឈ្មោះ symbol។ |
| `operation_type` | `OrderSendOperationType` | ទិញ/លក់ market ឬ pending (មើល enum)។ |
| `volume` | `float` | បរិមាណ lots។ |
| `price` | float, ស្រេចចិត្ត | តម្លៃចូល — **ត្រូវការសម្រាប់ order pending**; សម្រាប់ order market អាចលុបចោល។ |
| `slippage` | int, ស្រេចចិត្ត | Slippage អតិបរមាជា points (order market)។ |
| `stoploss` | float, ស្រេចចិត្ត | តម្លៃ stop-loss (0 / លុបចោលបើគ្មាន)។ |
| `takeprofit` | float, ស្រេចចិត្ត | តម្លៃ take-profit (0 / លុបចោលបើគ្មាន)។ |
| `comment` | str, ស្រេចចិត្ត | Comment នៃ order។ |
| `magic_number` | int, ស្រេចចិត្ត | លេខ Expert/magic ដើម្បីសម្គាល់ order។ |
| `expiration` | datetime, ស្រេចចិត្ត | ពេលផុតកំណត់សម្រាប់ order pending។ |
| `deadline` | datetime, ស្រេចចិត្ត | ពេលផុតកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ស្រេចចិត្ត | កំណត់ដើម្បីបោះបង់ request។ |

---

## ⬆️ ទិន្នន័យចេញ — `OrderSendData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket នៃ order ថ្មី |
| `volume` | `float` | បរិមាណដែលបានបំពេញ / ដាក់ |
| `price` | `float` | តម្លៃបំពេញ (market) ឬតម្លៃ pending |
| `open_time` / `open_time_utc` | `datetime` | ពេលបើក / ដាក់ (ម៉ាស៊ីនមេ / UTC) |

> ពេលបរាជ័យ ការហៅបង្កើត `ApiExceptionMT4` — ពិនិត្យ `e.error.mql_error_int_code` / `e.error.mql_error_description` (មើល [ឯកសារយោង Return Code](../../All_Guides/RETURN_CODES_REFERENCE.md))។

---

## 🧱 enum ពាក់ព័ន្ធ (ពី proto)

### `OrderSendOperationType` — ទិន្នន័យចូល `operation_type`

| ថេរ | តម្លៃ | អត្ថន័យ |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | ទិញ market |
| `OC_OP_SELL` | 1 | លក់ market |
| `OC_OP_BUYLIMIT` | 2 | Buy limit (pending ក្រោមតម្លៃ) |
| `OC_OP_SELLLIMIT` | 3 | Sell limit (pending លើតម្លៃ) |
| `OC_OP_BUYSTOP` | 4 | Buy stop (pending លើតម្លៃ) |
| `OC_OP_SELLSTOP` | 5 | Sell stop (pending ក្រោមតម្លៃ) |

> ចូលប្រើតាម `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY`។

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **Market និង pending។** `OC_OP_BUY`/`OC_OP_SELL` បំពេញភ្លាម (price ស្រេចចិត្ត); ប្រភេទ `*LIMIT`/`*STOP` គឺ pending ហើយ **ត្រូវការ** `price`។
* **តម្លៃ SL/TP ដាច់ខាត។** `stoploss`/`takeprofit` គឺជាតម្លៃ មិនមែនចម្ងាយ pip។ គោរព `TradeStopsLevel` របស់ symbol ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)) បើមិនដូច្នោះអ្នកនឹងបាន `ERR_INVALID_STOPS` (130)។
* **ធ្វើឱ្យធម្មតាមុន។** បង្គត់ `volume` តាម `VolumeStep` និងតម្លៃតាម `Digits`; MT4Sugar ធ្វើនេះដោយស្វ័យប្រវត្តិ។
* **សម្គាល់ដោយ `magic_number`។** នេះជារបៀបដែលអ្នកសម្គាល់ order «របស់ខ្ញុំ» ក្រោយមកក្នុង [opened_orders](../2. Orders_History/opened_orders.md)។
* **ត្រឡប់ ticket** ពេលជោគជ័យ — គ្មាន `returned_code` ជាលេខ (នោះជា MT5); កំហុសគឺជា exception។

---

## 🔗 ឧទាហរណ៍ប្រើប្រាស់

> ⚠️ ឧទាហរណ៍ទាំងនេះដាក់ **order ពិតលើគណនី (demo) ដែលបានភ្ជាប់**។ ប្រើ 0.01 lots ហើយសម្អាត។

### 1) បើក BUY market

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"បានបើក #{res.ticket} {res.volume} lot @ {res.price:.5f}")
    return res.ticket
```

### 2) SELL market ជាមួយ SL/TP comment និង magic

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # ២០ pip លើសម្រាប់ការលក់
    tp = round(q.bid - 0.0030, 5)   # ៣០ pip ក្រោម
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="លក់ demo", magic_number=777,
    )
    print(f"បានបើក #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) ដាក់ BUY LIMIT ក្រោមទីផ្សារ

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # ៣០ pip ក្រោម ask បច្ចុប្បន្ន
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"បានដាក់ BUY LIMIT #{res.ticket} @ {price}")
    return res.ticket
```

### 4) ផ្ញើរឹងមាំជាមួយការគ្រប់គ្រងកំហុស

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err

async def safe_buy(account, symbol="EURUSD", lots=0.01):
    try:
        res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
        return res.ticket
    except ApiExceptionMT4 as e:
        code = e.error.mql_error_int_code
        if code == err.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:      # 134
            print("ប្រាក់មិនគ្រប់គ្រាន់")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP ជិតតម្លៃពេក")
        else:
            print(f"បានបដិសេធ៖ {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ ចំណុចប្រុងប្រយ័ត្ន

* **Order pending ត្រូវការ `price`។** ការលុបចោលសម្រាប់ order `*LIMIT`/`*STOP` នឹងបរាជ័យ។
* **SL/TP គឺជាតម្លៃ។** ហើយត្រូវគោរព `TradeStopsLevel` — stop ជិតពេកបង្កើត `ERR_INVALID_STOPS` (130)។
* **Volume/price មិនបានធ្វើឱ្យធម្មតា។** តម្លៃដែលមិនត្រូវនឹង step/digits របស់ broker ត្រូវបានបដិសេធ (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129)។
* **ការបដិសេធគឺជា exception** មិនមែន return code — រុំការហៅជួញដូរក្នុង `try/except ApiExceptionMT4` ជានិច្ច។
* **សម្អាត demo។** បិទអ្វីដែលអ្នកបើកដោយ [order_close_delete](order_close_delete.md)។

---

## 🧪 ការណែនាំសាកល្បង

* **ផ្លូវជោគជ័យ (demo)។** BUY market 0.01 ត្រឡប់ `ticket` វិជ្ជមាន; ticket លេចក្នុង [opened_orders](../2. Orders_History/opened_orders.md)។
* **ជុំពេញ។** បើក រួច [order_close_delete](order_close_delete.md) ticket; វាចាកចេញពី `opened_orders`។
* **ផ្លូវបរាជ័យ។** ផ្ញើ volume ធំពេក ហើយបញ្ជាក់ `ApiExceptionMT4` ជាមួយ `mql_error_int_code` សមហេតុផល។

---

## 📚 មើលផងដែរ

* [កែ Order](order_modify.md)
* [បិទ / លុប Order](order_close_delete.md)
* [បិទ Order ដោយ Order ផ្ទុយ](order_close_by.md)
* [Order ដែលកំពុងបើក](../2. Orders_History/opened_orders.md)

* **ត្រឡប់ទៅ៖** [ប្រតិបត្តិការជួញដូរ — ទិដ្ឋភាពទូទៅ](Trading_Operations.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
