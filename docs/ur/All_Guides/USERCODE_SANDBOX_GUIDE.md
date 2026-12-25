# یوزر کوڈ سینڈ باکس رہنما

## یہ کیا ہے؟

یہ Python میں حسبِ ضرورت MT4 ٹریڈنگ کوڈ لکھنے کے لیے **آپ کا سینڈ باکس** ہے۔ کنکشن سیٹ اپ پہلے سے مکمل ہے — آپ کو صرف اپنی ٹریڈنگ منطق شامل کرنی ہے!

## 🏁 فوری آغاز

1. **پہلے سے main.py میں جڑا ہوا**
   - `examples/main.py` کھولیں
   - اندراج **17** ("آپ کا سینڈ باکس") استعمال کے لیے تیار ہے

2. **`examples/5_usercode/17_usercode.py` کھولیں**
   - اپنا کوڈ لکھیں یا `run_user_code(account, service, sugar)` کے اندر موجود مثالوں کا کمنٹ ہٹائیں

3. **چلائیں:**
   ```bash
   cd examples
   python main.py usercode
   ```

بس اتنا ہی! آپ کا کوڈ پہلے سے قائم لائیو MT4 کنکشن کے ساتھ چلتا ہے۔

## استعمال کا طریقہ

سینڈ باکس `run_user_code(account, service, sugar)` کے اندر تین تیار اشیاء دیتا ہے:

- `account` - لو لیول gRPC کلائنٹ (`MT4Account`)
- `service` - ٹائپڈ facade (`MT4Service`)
- `sugar` - ہائی لیول ہیلپرز (`MT4Sugar`)

### اختیار 1: کسی مثال کا کمنٹ ہٹائیں

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

فعال کرنے کے لیے صرف `#` ہٹا دیں۔

### اختیار 2: اپنا کوڈ لکھیں

```python
# =================================================================
# یہاں آپ کا کوڈ
# =================================================================

# یہاں آپ کی ٹریڈنگ حکمتِ عملی...

# =================================================================
```

## دستیاب کمانڈز

```bash
# examples ڈائریکٹری سے
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## پہلے سے کیا ترتیب شدہ ہے

+ **کنکشن** - MT4 ٹرمینل gRPC کے ذریعے منسلک
+ **کنفیگریشن** - `examples/0_common/settings.json` سے لوڈ
+ **account** - لو لیول gRPC کلائنٹ (`MT4Account`)
+ **service** - ٹائپڈ facade (`MT4Service`)
+ **sugar** - ہائی لیول Sugar API (`MT4Sugar`)
+ **async/await** - تمام طریقے غیر ہم وقت ہیں

## 🧩 کیا میں API کی سطحیں ملا سکتا ہوں؟

**ہاں!** تینوں اشیاء ایک ہی کنکشن سے بات کرتی ہیں:

```python
# لو لیول (براہِ راست gRPC protobuf)
summary = await account.account_summary()
balance_pb = summary.account_balance

# مڈ لیول (MT4Service) - وہی protobuf آبجیکٹ، facade کے ذریعے
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# ہائی لیول (MT4Sugar) - سہولت والے ہیلپرز
q = await sugar.last_quote("EURUSD")
```

- `account` - مکمل اختیار کے لیے (gRPC protobuf)
- `service` - MT4Account پر ٹائپڈ facade
- `sugar` - سب سے سادہ ایک سطری کالز کے لیے

## فوری حوالہ

### اکاؤنٹ کی معلومات حاصل کریں

```python
# اکاؤنٹ کی حالت account_summary() سے آتی ہے (protobuf آبجیکٹ)
summary = await service.account_summary()
print(f"بیلنس: {summary.account_balance:.2f} {summary.account_currency}")
print(f"ایکویٹی:  {summary.account_equity:.2f}")
print(f"دستیاب مارجن: {summary.account_margin_free:.2f}")
```

### موجودہ قیمت حاصل کریں

```python
# Sugar API
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# Service API
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### مارکیٹ آرڈر کھولیں

```python
# Sugar API (lots صرف keyword کے طور پر)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"آرڈر کھل گیا: #{ticket}")
except Exception as e:
    print(f"آرڈر ناکام: {e}")

# pips میں SL/TP کے ساتھ
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# رسک کی بنیاد پر لاٹ سائز (50-pip SL کے ساتھ 2%)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### پینڈنگ آرڈر رکھیں

```python
# مطلق قیمت اور pips میں SL/TP کے ساتھ Buy Limit
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# مطلق قیمت کے ساتھ Buy Stop
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# SL/TP کی مطلق قیمتوں کے ساتھ Sell Limit
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### کھلے آرڈرز کی فہرست

```python
# Sugar API - dicts کی فہرست واپس کرتا ہے
orders = await sugar.find_orders(symbol="EURUSD")
print(f"کھلے آرڈرز: {len(orders)}")
for o in orders:
    print(o)

# Service API - لو لیول protobuf
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} لاٹ، منافع: {o.profit:.2f}")
```

### آرڈرز بند کریں

```python
# مخصوص آرڈر بند کریں (مارکیٹ) یا پینڈنگ آرڈر حذف کریں
await sugar.close(ticket)

# کسی symbol کے تمام آرڈرز بند کریں
await sugar.close_all(symbol="EURUSD")

# تمام آرڈرز بند کریں (تمام symbols)
await sugar.close_all()

# صرف پینڈنگ آرڈرز منسوخ کریں
await sugar.cancel_pendings(symbol="EURUSD")
```

### آرڈر میں ترمیم

```python
# مطلق قیمتوں سے SL/TP میں ترمیم
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# داخلے کے مقابل pips سے SL/TP میں ترمیم
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### لاٹ سائز کا حساب

```python
# رسک کی بنیاد پر لاٹ سائز
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"20-pip SL کے ساتھ 2% رسک کے لیے لاٹس: {lots:.2f}")

# پھر اسے استعمال کریں
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ خرابیوں کا انتظام

PyMT4 ناکامیوں کو **Python exceptions** کے طور پر دکھاتا ہے (پول کرنے کے لیے MT5 طرز کا
`returned_code` موجود نہیں)۔ آرڈر ہیلپرز کامیابی پر **ٹکٹ نمبر** واپس کرتے ہیں۔

- سرور کی خرابیوں پر `MT4Account` `ApiExceptionMT4` اٹھاتا ہے؛ کنکشن سے پہلے
  کوئی طریقہ کال کرنے پر `ConnectExceptionMT4` اٹھاتا ہے۔
- `MT4Sugar` `MT4Error` کی ذیلی کلاسیں اٹھاتا ہے (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`)۔

### تجویز کردہ نمونہ

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] آرڈر کھل گیا: #{ticket}")
except OrderRejected as e:
    print(f"[X] آرڈر مسترد: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] خرابی: {e}")
```

## 📝 دستاویزات

- [MT4Account API حوالہ](../MT4Account/MT4Account.Master.Overview.md) - لو لیول API (18 بنیادی طریقے)
- [MT4Service جائزہ](../MT4Service/MT4Service.Overview.md) - ٹائپڈ facade + ٹریڈ ہیلپرز
- [MT4Sugar حوالہ](../MT4Sugar/MT4Sugar.Master.Overview.md) - ہائی لیول Sugar API (~60 طریقے)
- [ENUMS استعمال کا حوالہ](ENUMS_USAGE_REFERENCE.md) - تمام ENUMs ایک جگہ
- [واپسی کوڈز کا حوالہ](RETURN_CODES_REFERENCE.md) - خرابی / واپسی کوڈز

## 🔑 کنفیگریشن

### settings.json

`examples/0_common/settings.json` میں ترمیم کریں:

```json
{
  "user": 591129415,
  "password": "YourPassword",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

### ماحول کی اووررائیڈز

`examples/0_common/demo_helpers.py` دو ماحولیاتی متغیرات کو سیٹ ہونے پر
فائل کی قدروں پر فوقیت دیتا ہے (CI کے لیے، یا JSON میں ترمیم کیے بغیر سرور بدلنے کے لیے مفید):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## تجاویز

1. **سادہ سے شروع کریں** - ایک وقت میں ایک مثال کا کمنٹ ہٹائیں
2. **Sugar API استعمال کریں** - `buy_market(..., sl_pips=, tp_pips=)` اور `calc_lot_by_risk()` لو لیول کالز سے آسان ہیں
3. **exceptions سنبھالیں** - ٹریڈنگ کالز کو `try/except` میں لپیٹیں
4. **ڈیمو پر آزمائیں** - پہلے یقینی بنائیں کہ آپ ڈیمو اکاؤنٹ پر ہیں
5. **دستاویزات پڑھیں** - [واپسی کوڈز کا حوالہ](RETURN_CODES_REFERENCE.md) خرابی کے کوڈز سمجھاتا ہے
6. **async/await استعمال کریں** - تمام طریقے غیر ہم وقت ہیں
7. **ٹائپ ہنٹس** - IDE آٹو کمپلیٹ پر انحصار کریں
8. **مثالیں دیکھیں** - `examples/` فولڈر میں کام کرنے والی مثالوں کا مکمل سیٹ ہے

## عام غلطیاں

[X] **await استعمال کرنا بھول گئے**
```python
q = sugar.last_quote("EURUSD")  # await مت بھولیں!
```

[+] **ہمیشہ await استعمال کریں**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **lots کو پوزیشنل طور پر دینا**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots صرف keyword ہے!
```

[+] **lots کو keyword کے طور پر دیں**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **exceptions نہ سنبھالنا**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # try/except نہیں!
```

[+] **ہمیشہ exceptions سنبھالیں**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"آرڈر کھل گیا: #{ticket}")
except Exception as e:
    print(f"خرابی: {e}")
```

## مدد حاصل کرنا

- **Protobuf اقسام**: تمام protobuf تعریفوں کے لیے `package/MetaRpcMT4/` فولڈر دیکھیں
- **خرابی کے کوڈز**: [واپسی کوڈز کا حوالہ](RETURN_CODES_REFERENCE.md) دیکھیں
- **مثالیں**: کام کرنے والے کوڈ کے لیے `examples/` فولڈر دیکھیں
- **API دستاویزات**: API حوالہ سیکشن دیکھیں

## مثال: مکمل سینڈ باکس فنکشن

یہ `examples/5_usercode/17_usercode.py` میں اصل
`run_user_code(account, service, sugar)` کی عکاسی کرتا ہے — کنکشن آپ کے لیے پہلے سے ہو چکا ہے، اس لیے
آپ کو صرف منطق شامل کرنی ہے:

```python
async def run_user_code(account, service, sugar):
    """آپ کا سینڈ باکس۔ `account`, `service`, `sugar` منسلک اور تیار ہیں۔"""

    # اکاؤنٹ کی حالت
    try:
        summary = await service.account_summary()
        print(f"بیلنس: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"بیلنس کی خرابی: {e}")
        return

    # رسک کی بنیاد پر لاٹ سائز (50-pip SL کے ساتھ 1%)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"لاٹ سائز کی خرابی: {e}")
        return

    # pips میں SL/TP کے ساتھ مارکیٹ آرڈر کھولیں
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] آرڈر کھل گیا: #{ticket}، {lots:.2f} لاٹ کے ساتھ")
    except Exception as e:
        print(f"آرڈر کی خرابی: {e}")
        return

    print("حکمتِ عملی کا نفاذ مکمل!")
```

**خوشگوار ٹریڈنگ!**
