# MT4 غلطی / واپسی کے کوڈز کا حوالہ - Python

## 🛡️ MT4 غلطیاں کیسے رپورٹ کرتا ہے

MT5 ہر ٹریڈ نتیجے پر عددی `returned_code` / `TRADE_RETCODE_*` واپس کرتا ہے، جبکہ **MT4 ناکامیوں کو Python استثنا کے طور پر رپورٹ کرتا ہے**۔ ایک ٹریڈنگ کال یا تو:

- **کامیاب ہوتی ہے** — اور اپنا ڈیٹا واپس کرتی ہے (مثلاً `order_send` ایک ٹکٹ واپس کرتا ہے)، یا
- **ناکام ہوتی ہے** — اور ساختہ غلطی لے کر استثنا اٹھاتی ہے۔

> PyMT4 میں **کوئی** `returned_code` فیلڈ **نہیں** اور **کوئی** `TRADE_RETCODE_*` مستقل **نہیں**۔
> کلاسیکی MQL4 غلطی کوڈز `MqlErrorCode` enum میں رہتے ہیں (نیچے دیکھیں)۔

### فوری مثال

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ آرڈر کھل گیا: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error ساختہ protobuf Error ہے
    print(f"✗ ٹریڈ ناکام: {e.error.mql_error_description} "
          f"(کوڈ {e.error.mql_error_int_code})")
```

**اہم نکتہ:** استثنا نہ ہونا = ٹریڈ گزر گیا؛ استثنا بتاتا ہے کہ یہ *کیوں*
نہیں ہوا۔

---

## کوڈز کہاں سے آتے ہیں؟

غلطی کوڈز معیاری **MQL4 غلطی کوڈز** ہیں، جو protobuf enum
`MqlErrorCode` میں `package/MetaRpcMT4/mrpc_mt4_error_pb2.py` کے اندر تعریف شدہ ہیں۔ انہیں
ٹریڈنگ سرور واپس کرتا ہے اور یہ ان کوڈز کی عکاسی کرتے ہیں جو MQL4 EA کے اندر `GetLastError()` واپس کرتا ہے۔

---

## API میں غلطیاں کیسے ظاہر ہوتی ہیں

### لو لیول — `MT4Account`

`MT4Account` دو استثنا اقسام اٹھاتا ہے (تعریف `MetaRpcMT4.mt4_account` میں):

| استثنا | کب |
|-----------|------|
| `ConnectExceptionMT4` | `connect_by_server_name` / `connect_by_host_port` سے پہلے کوئی طریقہ کال کیا گیا |
| `ApiExceptionMT4` | سرور نے درخواست کے لیے غلطی واپس کی |

`ApiExceptionMT4.error` ایک protobuf `Error` پیغام ہے جس میں یہ فیلڈز ہیں:

| فیلڈ | قسم | معنی |
|-------|------|---------|
| `type` | `ErrorType` | اعلیٰ سطح کی قسم: `MRPC`، `MRPC_VALIDATION`، `MRPC_TIMEOUT`، `TERMINAL_API_TIMEOUT`، … |
| `error_code` | `string` | گیٹ وے غلطی کوڈ (مثلاً `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | انسان کے پڑھنے کے قابل گیٹ وے پیغام |
| `mql_error_code` | `MqlErrorCode` | علامتی MQL4 غلطی (مثلاً `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | عددی MQL4 غلطی (مثلاً `134`) |
| `mql_error_description` | `string` | MQL4 غلطی کی تفصیل |
| `stack_trace` | `string` | سرور سائیڈ اسٹیک ٹریس (تشخیص) |
| `command_type_name` | `string` | کس RPC نے غلطی پیدا کی |

### ہائی لیول — `MT4Service` / `MT4Sugar`

Sugar تہہ بیک اینڈ غلطیوں کو `app/Helper/errors.py` سے ڈومین استثنا میں ترجمہ کرتی ہے:

| استثنا | کس کے لیے اٹھایا جاتا ہے (سیاق کے مطابق) |
|-----------|-------------------------|
| `OrderRejected` | `order_send` / `place_order` کی ناکامیاں |
| `ModifyRejected` | `order_modify` / `order_close_delete` / `order_close_by` کی ناکامیاں |
| `ConnectivityError` | دوبارہ کنکشن / سیشن / ہینڈ شیک کے مسائل |
| `RateLimitExceeded` | کلائنٹ سائیڈ ریٹ لمٹ گارڈ ٹرپ ہوا |
| `MT4Error` | بنیادی کلاس / کوئی اور چیز |

ہر `MT4Error` کے اختیاری `.code` اور `.details` صفات ہیں، اور اس کا پیغام
اصل لو لیول غلطی کو لپیٹتا ہے۔

---

## MQL4 غلطی کوڈز (`MqlErrorCode`)

### ٹریڈ سرور اور عام کوڈز

| کوڈ | مستقل | معنی |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | کوئی غلطی نہیں (کامیابی) |
| **1** | `ERR_NO_RESULT` | کوئی غلطی نہیں، لیکن نتیجہ نامعلوم |
| **2** | `ERR_COMMON_ERROR` | عام غلطی |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | غلط ٹریڈ پیرامیٹرز |
| **4** | `ERR_SERVER_BUSY` | ٹریڈ سرور مصروف ہے |
| **5** | `ERR_OLD_VERSION` | پرانا ٹرمینل ورژن |
| **6** | `ERR_NO_CONNECTION` | ٹریڈ سرور سے کنکشن نہیں |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | کافی حقوق نہیں |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | بہت بار بار درخواستیں |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | خراب ٹریڈ آپریشن |
| **64** | `ERR_ACCOUNT_DISABLED` | اکاؤنٹ غیر فعال |
| **65** | `ERR_INVALID_ACCOUNT` | غلط اکاؤنٹ |
| **128** | `ERR_TRADE_TIMEOUT` | ٹریڈ ٹائم آؤٹ |
| **129** | `ERR_INVALID_PRICE` | غلط قیمت |
| **130** | `ERR_INVALID_STOPS` | غلط اسٹاپس (SL/TP قیمت کے بہت قریب) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | غلط ٹریڈ حجم |
| **132** | `ERR_MARKET_CLOSED` | مارکیٹ بند ہے |
| **133** | `ERR_TRADE_DISABLED` | ٹریڈنگ غیر فعال ہے |
| **134** | `ERR_NOT_ENOUGH_MONEY` | کافی رقم نہیں |
| **135** | `ERR_PRICE_CHANGED` | قیمت بدل گئی |
| **136** | `ERR_OFF_QUOTES` | کوٹس دستیاب نہیں (کوئی قیمتیں نہیں) |
| **137** | `ERR_BROKER_BUSY` | بروکر مصروف ہے |
| **138** | `ERR_REQUOTE` | دوبارہ کوٹ |
| **139** | `ERR_ORDER_LOCKED` | آرڈر لاک ہے |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | صرف لانگ پوزیشنز کی اجازت |
| **141** | `ERR_TOO_MANY_REQUESTS` | بہت زیادہ درخواستیں |
| **145** | `ERR_TRADE_MODIFY_DENIED` | ترمیم مسترد (آرڈر مارکیٹ کے بہت قریب) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | ٹریڈ کانٹیکسٹ مصروف ہے |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | بروکر نے میعاد کی ترتیب مسترد کر دی |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | بہت زیادہ کھلے آرڈرز / پینڈنگ آرڈرز |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | ہیجنگ ممنوع |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | FIFO قاعدے سے ممنوع |

> کوڈز **4000+** (`ERR_NO_MQLERROR`، `ERR_ZERO_DIVIDE`، …) MQL4 *رن ٹائم* غلطیاں ہیں
> اور API ٹریڈنگ میں شاذ و نادر نظر آتی ہیں۔ مکمل enum میں 112 اندراجات ہیں — مکمل فہرست کے لیے
> `mrpc_mt4_error_pb2` میں `MqlErrorCode` کا معائنہ کریں۔

---

## غلطیوں کا معائنہ

### لو لیول (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ آرڈر #{result.ticket} @ {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("کافی رقم نہیں — حجم کم کریں یا مارجن شامل کریں")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("مارکیٹ بند ہے — ٹریڈنگ کے اوقات میں کوشش کریں")
    else:
        print(f"ٹریڈ ناکام: {e.error.mql_error_description} (کوڈ {code})")
```

### ہائی لیول (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ آرڈر #{ticket} کھل گیا")
except OrderRejected as e:
    print(f"آرڈر مسترد: {e}")      # پیغام سرور کی غلطی کو لپیٹتا ہے
    print(f"تفصیلات: {e.details}")     # پے لوڈ (سمبل، لاٹس، …)
except MT4Error as e:
    print(f"SDK غلطی: {e}")
```

---

## عارضی غلطیوں کی دوبارہ کوشش

کچھ کوڈز **عارضی** ہیں اور دوبارہ کوشش کے لیے محفوظ ہیں (بہتر ہے مختصر بیک آف کے ساتھ):

`ERR_SERVER_BUSY` (4)، `ERR_NO_CONNECTION` (6)، `ERR_TOO_FREQUENT_REQUESTS` (8)،
`ERR_TRADE_TIMEOUT` (128)، `ERR_PRICE_CHANGED` (135)، `ERR_OFF_QUOTES` (136)،
`ERR_BROKER_BUSY` (137)، `ERR_REQUOTE` (138)، `ERR_TRADE_CONTEXT_BUSY` (146)،
`ERR_TOO_MANY_REQUESTS` (141)۔

```python
import asyncio
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

RETRYABLE = {
    err_pb2.MqlErrorCode.ERR_SERVER_BUSY,
    err_pb2.MqlErrorCode.ERR_NO_CONNECTION,
    err_pb2.MqlErrorCode.ERR_TOO_FREQUENT_REQUESTS,
    err_pb2.MqlErrorCode.ERR_TRADE_TIMEOUT,
    err_pb2.MqlErrorCode.ERR_PRICE_CHANGED,
    err_pb2.MqlErrorCode.ERR_OFF_QUOTES,
    err_pb2.MqlErrorCode.ERR_BROKER_BUSY,
    err_pb2.MqlErrorCode.ERR_REQUOTE,
    err_pb2.MqlErrorCode.ERR_TRADE_CONTEXT_BUSY,
}

async def buy_with_retry(sugar, symbol, lots, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return await sugar.buy_market(symbol, lots=lots)
        except ApiExceptionMT4 as e:
            if e.error.mql_error_int_code in RETRYABLE and attempt < max_retries:
                await asyncio.sleep(attempt)   # 1s، 2s، …
                continue
            raise
    raise RuntimeError(f"{max_retries} کوششوں کے بعد ناکام")
```

**مستقل** غلطیاں (دوبارہ کوشش نہ کریں): `ERR_NOT_ENOUGH_MONEY` (134)،
`ERR_INVALID_STOPS` (130)، `ERR_INVALID_TRADE_VOLUME` (131)،
`ERR_MARKET_CLOSED` (132)، `ERR_TRADE_DISABLED` (133)۔ درخواست یا حالات درست کریں۔

---

## بہترین طریقے

### ✅ کریں

1. **ٹریڈنگ کالز کو `try/except` میں لپیٹیں** — MT4 ناکامیاں اسی طرح رپورٹ کرتا ہے۔
2. **`e.error.mql_error_int_code` کا معائنہ کریں** تاکہ عین وجہ پر شاخ بنائیں۔
3. **`MqlErrorCode` enum استعمال کریں** جادوئی اعداد کی بجائے (`ERR_NOT_ENOUGH_MONEY`، `134` نہیں)۔
4. **صرف عارضی کوڈز کی دوبارہ کوشش کریں** مختصر بیک آف کے ساتھ۔

### ❌ نہ کریں

1. **`returned_code` کو پول نہ کریں** — MT4 میں یہ نہیں؛ واپس آیا ٹکٹ پہلے ہی کامیابی کا مطلب ہے۔
2. **مستقل غلطیوں کی دوبارہ کوشش نہ کریں** (ناکافی رقم، غلط اسٹاپس، مارکیٹ بند)۔
3. **استثنا کو خاموشی سے نگل نہ لیں** — `e.error.mql_error_description` لاگ کریں۔

---

## فوری حوالہ جدول

| قسم | کوڈز | عمل |
|----------|-------|--------|
| **کامیابی** | 0 (`ERR_NO_ERROR`) + واپس آیا ٹکٹ | جاری رکھیں |
| **عارضی** | 4، 6، 8، 128، 135، 136، 137، 138، 141، 146 | تاخیر کے ساتھ دوبارہ کوشش |
| **غلط درخواست** | 3، 129، 130، 131 | پیرامیٹرز درست کریں |
| **پابندیاں** | 132، 133، 140، 149، 150 | ٹریڈنگ حالات چیک کریں |
| **حدود** | 134، 148 | حجم کم کریں / آرڈرز بند کریں |
| **اکاؤنٹ / حقوق** | 7، 64، 65 | اکاؤنٹ اور اجازتیں چیک کریں |

---

## یہ بھی دیکھیں

- [ENUM استعمال کا حوالہ](ENUMS_USAGE_REFERENCE.md) - تمام protobuf enum
- [MT4Account API حوالہ](../MT4Account/MT4Account.Master.Overview.md) - لو لیول API
- [صارف کوڈ سینڈ باکس گائیڈ](USERCODE_SANDBOX_GUIDE.md) - عملی طور پر غلطی سنبھالنے کے نمونے
