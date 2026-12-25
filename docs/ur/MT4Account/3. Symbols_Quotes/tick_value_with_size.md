# ٹک ویلیو اور سائز

> فی سمبل ٹک ویلیو، ٹک سائز اور کنٹریکٹ سائز — P/L اور رسک پر مبنی پوزیشن سائزنگ کے ان پٹس۔

**API معلومات:**

* **لو لیول API:** `MT4Account.tick_value_with_size(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **Payload:** `TickValueWithSizeData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** ہر مطلوبہ سمبل کے لیے: ایک ٹک کی مالی قدر، ایک ٹک کا قیمتی سائز، اور کنٹریکٹ سائز (فی لاٹ یونٹس)۔
* **اس کی ضرورت کیوں ہے۔** pips کو رقم میں بدلنے کے لیے — فی pip رقم، P/L تخمینے، اور رسک پر مبنی لاٹ سائزنگ۔
* **کب استعمال کریں۔** ڈالر/فیصد رسک سے پوزیشن سائز نکالتے وقت، یا کسی حرکت کی قدر لگاتے وقت۔

---

## 🎯 مقصد

* ٹک ویلیو (1 لاٹ کے لیے فی ٹک رقم)
* ٹک سائز (ایک ٹک کی قیمت میں تبدیلی)
* کنٹریکٹ سائز (فی لاٹ یونٹس)
* ہلکا پھلکا — صرف سائزنگ کے لیے درکار اعداد

---

## طریقے کا دستخط

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**Payload پیغام:**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // فی ٹک رقم، 1 لاٹ
  double TradeTickSize = 4;       // فی ٹک قیمت میں تبدیلی
  double TradeContractSize = 5;   // فی لاٹ یونٹس
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | پوچھے جانے والے سمبلز، مثلاً `["EURUSD", "XAUUSD"]`۔ |
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست روکنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `TickValueWithSizeData`

`infos` — `SymbolTickValueWithSizeInfo` کی فہرست:

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `symbolName` | `str` | سمبل (camelCase نوٹ کریں) |
| `TradeTickValue` | `float` | ایک ٹک کی مالی قدر، 1 لاٹ کے لیے (ڈپازٹ کرنسی میں) |
| `TradeTickSize` | `float` | ایک ٹک کی قیمت میں تبدیلی |
| `TradeContractSize` | `float` | فی لاٹ یونٹس |
| `index` | `int` | درخواست میں پوزیشن |

---

## 🧩 نوٹس اور تجاویز

* **یہ [symbol_params_many](symbol_params_many.md) کا وہ ذیلی سیٹ ہے** جو سائزنگ کے لیے درکار ہے — جب کئی سمبلز کے لیے صرف ٹک/کنٹریکٹ اعداد ایک ساتھ چاہییں تو یہ استعمال کریں۔
* **فی pip رقم** = `TradeTickValue × (pip_size / TradeTickSize)`، جہاں 5/3 ڈِجٹ FX پر `pip_size` پوائنٹ کا 10 گنا ہے (`Point`/`Digits` [symbol_params_many](symbol_params_many.md) سے لیں)۔
* **فیلڈ نام مخلوط کیس ہیں۔** `symbolName` camelCase ہے؛ `TradeTickValue` / `TradeTickSize` / `TradeContractSize` PascalCase ہیں۔
* **قدریں فی 1 لاٹ ہیں** اکاؤنٹ کی ڈپازٹ کرنسی میں — اپنے لاٹ سائز سے ضرب دیں۔
* **MT4Sugar اس پر بنتا ہے** `calc_lot_by_risk` / `calc_cash_risk` کے لیے۔

---

## 🔗 استعمال کی مثالیں

### 1) ٹوکری کے لیے ٹک ویلیو

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} tick_value={i.TradeTickValue:.5f} "
              f"tick_size={i.TradeTickSize:.5f} contract={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) فی pip رقم

ٹک ویلیو کو فی pip قدر میں تبدیل کریں (سمبل کا pip سائز درکار ہے)۔

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {lots} لاٹ کے لیے فی pip {value:.2f}")
    return value
```

### 3) رسک پر مبنی لاٹ سائز

پوزیشن کا سائز اس طرح رکھیں کہ اسٹاپ لاس لگنے پر مقررہ رقم خرچ ہو۔

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # 1 لاٹ کے لیے فی pip
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # بروکر کے والیوم اسٹیپ پر راؤنڈ کریں
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"رسک {risk_amount:.2f} @ {sl_pips} pip SL -> {lots:.2f} لاٹ")
    return round(lots, 2)
```

---

## ⚠️ عام غلطیاں

* **مخلوط کیس فیلڈز۔** `symbolName` (camelCase) لیکن `TradeTickValue` (PascalCase) — انہیں بالکل ویسا ہی ملائیں۔
* **فی 1 لاٹ۔** لاٹ سائز سے پیمانہ یاد رکھیں؛ خام قدریں ایک لاٹ فرض کرتی ہیں۔
* **Pip بمقابلہ ٹک۔** ٹک ≠ pip۔ سمبل کے pip سائز سے تبدیل کریں (`Point`/`Digits` [symbol_params_many](symbol_params_many.md) سے)۔
* **ڈپازٹ کرنسی۔** `TradeTickValue` پہلے ہی آپ کی اکاؤنٹ کرنسی میں ہے — FX تبدیلی کی ضرورت نہیں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **معلوم سمبل۔** USD اکاؤنٹ پر EURUSD کے لیے، 0.00001 ٹک سائز پر 1 لاٹ کا `TradeTickValue` تقریباً 1.0 ہو۔
* **بیچ۔** 3 سمبلز مانگنے پر زیادہ سے زیادہ 3 `infos` واپس آئیں؛ `symbolName` سے ملائیں۔
* **سائزنگ کی معقولیت۔** EURUSD پر `lot_for_risk(risk=50, sl_pips=50)` تقریباً 0.10 لاٹ واپس کرے (تقریباً $1/pip) — اصل ٹک ویلیو کے مطابق ایڈجسٹ کریں۔

---

## 📚 یہ بھی دیکھیں

* [سمبل پیرامیٹرز](symbol_params_many.md)
* [سمبلز](symbols.md)
* [اکاؤنٹ خلاصہ](../1. Account_Information/account_summary.md)

* **واپس:** [سمبلز اور کوٹس — جائزہ](Symbols_Quotes.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
