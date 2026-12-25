# آرڈر بھیجنا

> مارکیٹ یا پینڈنگ آرڈر بھیجیں — ٹریڈ کھولنے کا لو لیول داخلی نقطہ۔

**API معلومات:**

* **لو لیول API:** `MT4Account.order_send(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **پے لوڈ:** `OrderSendData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** اختیاری SL/TP، تبصرہ اور magic کے ساتھ مارکیٹ آرڈر کھولتا ہے یا پینڈنگ آرڈر رکھتا ہے۔
* **آپ کو اس کی ضرورت کیوں ہے۔** سب سے نچلی سطح پر آرڈر کے ہر فیلڈ پر مکمل اختیار۔
* **کب استعمال کریں۔** جب خام اختیار درکار ہو۔ pips پر مبنی SL/TP، نارملائزیشن اور رسک سائزنگ کے لیے MT4Sugar (`buy_market`، `buy_limit`، …) کو ترجیح دیں جو اسے لپیٹتا ہے۔

---

## 🎯 مقصد

* مارکیٹ آرڈرز کھولنا (BUY / SELL)
* پینڈنگ آرڈرز رکھنا (LIMIT / STOP)
* SL / TP، تبصرہ اور magic number جوڑنا
* سلیپج اور پینڈنگ آرڈر کی میعاد سیٹ کرنا

---

## میتھڈ دستخط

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

**درخواست کا پیغام:**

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
  Timestamp expiration = 10;      // (+ expiration_utc بھی)
}
```

**پے لوڈ پیغام:**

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

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `symbol` | `str` | سمبل کا نام۔ |
| `operation_type` | `OrderSendOperationType` | خرید/فروخت، مارکیٹ یا پینڈنگ (enum دیکھیں)۔ |
| `volume` | `float` | لاٹس۔ |
| `price` | float، اختیاری | داخلے کی قیمت — **پینڈنگ آرڈرز کے لیے لازمی**؛ مارکیٹ آرڈرز میں اسے چھوڑا جا سکتا ہے۔ |
| `slippage` | int، اختیاری | پوائنٹس میں زیادہ سے زیادہ سلیپج (مارکیٹ آرڈرز)۔ |
| `stoploss` | float، اختیاری | اسٹاپ لاس قیمت (نہ ہو تو 0 / چھوڑ دیں)۔ |
| `takeprofit` | float، اختیاری | ٹیک پرافٹ قیمت (نہ ہو تو 0 / چھوڑ دیں)۔ |
| `comment` | str، اختیاری | آرڈر کا تبصرہ۔ |
| `magic_number` | int، اختیاری | آرڈر نشان زد کرنے کے لیے Expert/magic شناخت۔ |
| `expiration` | datetime، اختیاری | پینڈنگ آرڈرز کی میعاد۔ |
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست منسوخ کرنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `OrderSendData`

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `ticket` | `int` | نئے آرڈر کا ticket |
| `volume` | `float` | بھرا / رکھا گیا حجم |
| `price` | `float` | بھرنے کی قیمت (مارکیٹ) یا پینڈنگ قیمت |
| `open_time` / `open_time_utc` | `datetime` | کھلنے / رکھنے کا وقت (سرور / UTC) |

> ناکامی پر کال `ApiExceptionMT4` اٹھاتی ہے — `e.error.mql_error_int_code` / `e.error.mql_error_description` دیکھیں ([واپسی کوڈز کا حوالہ](../../All_Guides/RETURN_CODES_REFERENCE.md))۔

---

## 🧱 متعلقہ enums (proto سے)

### `OrderSendOperationType` — ان پٹ `operation_type`

| مستقل | قدر | معنی |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | مارکیٹ خرید |
| `OC_OP_SELL` | 1 | مارکیٹ فروخت |
| `OC_OP_BUYLIMIT` | 2 | خرید لمٹ (پینڈنگ، قیمت سے نیچے) |
| `OC_OP_SELLLIMIT` | 3 | فروخت لمٹ (پینڈنگ، قیمت سے اوپر) |
| `OC_OP_BUYSTOP` | 4 | خرید اسٹاپ (پینڈنگ، قیمت سے اوپر) |
| `OC_OP_SELLSTOP` | 5 | فروخت اسٹاپ (پینڈنگ، قیمت سے نیچے) |

> `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY` کے ذریعے حاصل کریں۔

---

## 🧩 نوٹس اور تجاویز

* **مارکیٹ بمقابلہ پینڈنگ۔** `OC_OP_BUY`/`OC_OP_SELL` فوراً بھرتے ہیں (`price` اختیاری)؛ `*LIMIT`/`*STOP` اقسام پینڈنگ ہیں اور **`price` لازمی** ہے۔
* **مطلق SL/TP قیمتیں۔** `stoploss`/`takeprofit` قیمتیں ہیں، pip فاصلے نہیں۔ سمبل کے `TradeStopsLevel` کا خیال رکھیں ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)) ورنہ `ERR_INVALID_STOPS` (130) ملے گا۔
* **پہلے نارملائز کریں۔** `volume` کو `VolumeStep` پر اور قیمتوں کو `Digits` پر راؤنڈ کریں؛ MT4Sugar یہ خودکار طور پر کرتا ہے۔
* **`magic_number` سے نشان زد کریں۔** بعد میں [opened_orders](../2. Orders_History/opened_orders.md) میں "میرے" آرڈرز پہچاننے کا یہی طریقہ ہے۔
* **کامیابی پر ticket واپس کرتا ہے** — کوئی عددی `returned_code` نہیں (وہ MT5 ہے)؛ خرابیاں exceptions کی صورت میں آتی ہیں۔

---

## 🔗 استعمال کی مثالیں

> ⚠️ یہ **منسلک (ڈیمو) اکاؤنٹ پر حقیقی آرڈرز** رکھتی ہیں۔ 0.01 لاٹ استعمال کریں اور صفائی کریں۔

### 1) مارکیٹ BUY کھولنا

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"کھلا #{res.ticket} {res.volume} لاٹ @ {res.price:.5f}")
    return res.ticket
```

### 2) SL/TP، تبصرہ اور magic کے ساتھ مارکیٹ SELL

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # شارٹ کے لیے 20 pips اوپر
    tp = round(q.bid - 0.0030, 5)   # 30 pips نیچے
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="ڈیمو فروخت", magic_number=777,
    )
    print(f"کھلا #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) مارکیٹ سے نیچے BUY LIMIT رکھنا

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # موجودہ ask سے 30 pips نیچے
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"BUY LIMIT رکھا گیا #{res.ticket} @ {price}")
    return res.ticket
```

### 4) خرابی سنبھالنے کے ساتھ مضبوط بھیجنا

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
            print("رقم کافی نہیں")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP قیمت کے بہت قریب")
        else:
            print(f"مسترد: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ عام غلطیاں

* **پینڈنگ آرڈرز کو `price` چاہیے۔** `*LIMIT`/`*STOP` آرڈر میں اسے چھوڑنا ناکام ہوتا ہے۔
* **SL/TP قیمتیں ہیں۔** اور `TradeStopsLevel` کا خیال رکھنا ضروری ہے — بہت قریب اسٹاپ `ERR_INVALID_STOPS` (130) اٹھاتے ہیں۔
* **غیر نارملائز حجم/قیمت۔** بروکر کے step/digits سے ہٹی قدریں مسترد ہوتی ہیں (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129)۔
* **مستردی exceptions ہیں**، واپسی کوڈ نہیں — ٹریڈنگ کالز ہمیشہ `try/except ApiExceptionMT4` میں لپیٹیں۔
* **ڈیمو صاف کریں۔** جو کھولیں اسے [order_close_delete](order_close_delete.md) سے بند کریں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **خوشگوار راستہ (ڈیمو)۔** 0.01 مارکیٹ BUY مثبت `ticket` واپس کرتا ہے؛ ticket [opened_orders](../2. Orders_History/opened_orders.md) میں نظر آتا ہے۔
* **راؤنڈ ٹرپ۔** کھولیں پھر ticket کو [order_close_delete](order_close_delete.md) کریں؛ یہ `opened_orders` سے نکل جاتا ہے۔
* **ناکامی کا راستہ۔** حد سے بڑا حجم بھیجیں اور معقول `mql_error_int_code` کے ساتھ `ApiExceptionMT4` کی تصدیق کریں۔

---

## 📚 یہ بھی دیکھیں

* [آرڈر میں ترمیم](order_modify.md)
* [آرڈر بند / حذف](order_close_delete.md)
* [مخالف آرڈر سے بند کرنا](order_close_by.md)
* [کھلے آرڈرز](../2. Orders_History/opened_orders.md)

* **واپس جائیں:** [ٹریڈنگ آپریشنز — جائزہ](Trading_Operations.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
