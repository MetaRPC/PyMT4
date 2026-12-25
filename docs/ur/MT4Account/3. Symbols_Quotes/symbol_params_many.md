# سمبل پیرامیٹرز

> فی سمبل قواعد کی کتاب: ڈِجٹس، لاٹ کی حدیں، اسٹاپس لیول، ٹک ویلیو، ٹریڈ موڈ اور مزید — ایک سمبل یا سب کے لیے۔

**API معلومات:**

* **لو لیول API:** `MT4Account.symbol_params_many(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **Payload:** `SymbolParamsManyData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** سمبلز کی ٹریڈنگ تفصیل — وہ اعداد جو آرڈر کا سائز، راؤنڈنگ اور تصدیق کے لیے درکار ہیں۔
* **اس کی ضرورت کیوں ہے۔** والیوم/قیمت کو معمول پر لانے، بروکر کی کم از کم اسٹاپ دوری کا احترام کرنے، اور فی pip رقم نکالنے کے لیے۔
* **کب استعمال کریں۔** سائز یا آرڈر بھیجنے سے پہلے؛ نتیجہ کیش کریں اور کبھی کبھار تازہ کریں۔

---

## 🎯 مقصد

* والیوم min / max / step / limit
* ڈِجٹس اور پوائنٹ سائز (درستگی)
* اسٹاپس اور فریز لیولز (SL/TP کی کم از کم دوری)
* ٹک ویلیو / ٹک سائز / کنٹریکٹ سائز (P/L حساب)
* ٹریڈ موڈ، ایگزیکیوشن موڈ، مارجن کیلک موڈ
* سواپس، مارجنز، base/profit/margin کرنسیاں

---

## طریقے کا دستخط

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // ایک سمبل؛ سب کے لیے چھوڑ دیں/خالی رکھیں
}
```

**Payload پیغام:**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo` میں 67 فیلڈز ہیں؛ ٹریڈنگ سے متعلقہ نیچے ہیں۔

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `symbol_name` | str، اختیاری | ایک سمبل تک محدود کریں؛ تمام سمبلز کے لیے چھوڑ دیں۔ |
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست روکنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `SymbolParamsManyData`

`symbol_infos` — `SymbolParamsManyInfo` کی فہرست۔ اہم فیلڈز (PascalCase نام نوٹ کریں):

**شناخت اور درستگی**

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `SymbolName` | `str` | سمبل کا نام |
| `Digits` | `int` | قیمت کے اعشاری مقامات |
| `Point` | `float` | پوائنٹ سائز (مثلاً 0.00001) |
| `SymDescription` | `str` | انسانی وضاحت |
| `Path` | `str` | Market Watch کا راستہ/زمرہ |

**والیوم (لاٹس)**

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | فی آرڈر کم از کم / زیادہ سے زیادہ لاٹس |
| `VolumeStep` | `float` | لاٹ کا اضافہ |
| `VolumeLimit` | `float` | فی سمبل کل والیوم کی حد (0 = کوئی نہیں) |

**ٹریڈ قواعد**

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | قیمت سے SL/TP کی کم از کم دوری (پوائنٹس) |
| `TradeFreezeLevel` | `int` | قیمت کے قریب فریز دوری (پوائنٹس) |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | کیا اجازت ہے (مکمل / صرف لانگ / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | ایگزیکیوشن ماڈل |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | مارجن حساب کا موڈ |

**P/L اور لاگت کا حساب**

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | 1 لاٹ کے لیے فی ٹک رقم |
| `TradeTickSize` | `float` | ایک ٹک کی قیمت میں تبدیلی |
| `TradeContractSize` | `float` | فی لاٹ یونٹس |
| `SwapLong` / `SwapShort` | `float` | سواپ ریٹس |
| `MarginInitial` | `float` | فی لاٹ ابتدائی مارجن |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | سمبل کی کرنسیاں |

**قیمتیں** (`Bid`، `BidHigh`، `BidLow`، `AskHigh`، `AskLow`، `SessionOpen`، `SessionClose`، …) سہولت کے لیے بھی موجود ہیں۔

---

## 🧱 متعلقہ enums (proto سے)

### `SP_ENUM_SYMBOL_TRADE_MODE` — فیلڈ `TradeMode`

| مستقل | قدر | معنی |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | ٹریڈنگ بند |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | صرف لانگ |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | صرف شارٹ |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | صرف بند کرنا |
| `SYMBOL_TRADE_MODE_FULL` | 4 | مکمل رسائی |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — فیلڈ `TradeExeMode`

| مستقل | قدر | معنی |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | Request ایگزیکیوشن |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | فوری ایگزیکیوشن |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | مارکیٹ ایگزیکیوشن |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | ایکسچینج ایگزیکیوشن |

### `SP_ENUM_TRADE_CALC_MODE` — فیلڈ `TradeCalcMode`

| مستقل | قدر | معنی |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | Forex مارجن حساب |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | Futures مارجن حساب |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | CFD مارجن حساب |

> رسائی `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL` وغیرہ کے ذریعے۔

---

## 🧩 نوٹس اور تجاویز

* **PascalCase فیلڈ نام۔** زیادہ تر فیلڈز `Digits`، `Point`، `VolumeMin`، `TradeMode` ہیں — بڑے حروف سے، API کے باقی حصے کے snake_case سے مختلف۔
* **اسٹاپس لیول پوائنٹس میں ہے، pips میں نہیں۔** `TradeStopsLevel` پوائنٹس میں SL/TP کی کم از کم دوری ہے — `Point` سے تبدیل کریں (اور یاد رکھیں کہ 5 ڈِجٹ سمبلز پر 1 pip = 10 پوائنٹس)۔
* **یہ معمول پر لانے کا ماخذ ہے۔** `VolumeMin/Max/Step` لاٹس راؤنڈ کرتے ہیں؛ `Digits`/`Point` قیمتیں راؤنڈ کرتے ہیں۔ MT4Sugar کے `normalize_lot` / `normalize_price` انہی پر بنے ہیں۔
* **ایک یا سب مانگیں۔** ایک سمبل کے لیے `symbol_name` پاس کریں؛ پوری جدول کے لیے اسے چھوڑ دیں (بڑی ہو سکتی ہے)۔
* **کیش کریں۔** یہ دن کے اندر شاذ و نادر بدلتے ہیں — ایک بار حاصل کریں اور دوبارہ استعمال کریں، کبھی کبھار تازہ کریں۔

---

## 🔗 استعمال کی مثالیں

### 1) لاٹ کو بروکر کے قواعد کے مطابق معمول پر لائیں

کسی بھی مطلوبہ والیوم کو صحیح اسٹیپ پر اجازت یافتہ `[min, max]` حد میں راؤنڈ کریں۔

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) کیا میرا SL قیمت سے کافی دور ہے؟

آرڈر بھیجنے سے پہلے `TradeStopsLevel` کے خلاف اسٹاپ دوری کی تصدیق کریں۔

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL بہت قریب: {sl_distance_price:.5f} < کم از کم {min_distance:.5f}")
        return False
    return True
```

### 3) ایک لاٹ کے لیے فی pip رقم

رسک کے مطابق سائز کے لیے ایک pip کی P/L قدر نکالیں۔

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # 5/3 ڈِجٹ سمبلز پر pip = 10 پوائنٹس، ورنہ 1 پوائنٹ
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: {lots} لاٹ کے لیے فی pip تقریباً {value:.2f} {info.CurrencyProfit}")
    return value
```

---

## ⚠️ عام غلطیاں

* **PascalCase، snake_case نہیں۔** `info.VolumeMin`، `info.volume_min` نہیں — آسان `AttributeError`۔
* **پوائنٹس بمقابلہ pips۔** `TradeStopsLevel`، `TradeFreezeLevel` اور `Point` پوائنٹس میں ہیں؛ pip پر مبنی SL/TP سے موازنے سے پہلے pips میں تبدیل کریں۔
* **`TradeStopsLevel` 0 ہو سکتا ہے۔** کچھ بروکرز 0 رپورٹ کرتے ہیں (کوئی کم از کم نہیں) — تب آپ کا SL/TP کہیں بھی بیٹھ سکتا ہے، لیکن پھر بھی `Digits` کے مطابق معمول پر لائیں۔
* **"سب" کے لیے بڑا payload۔** `symbol_name` چھوڑنے سے ہر سمبل واپس آتا ہے — جب صرف ایک چاہیے تو ایک مانگیں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **ایک سمبل۔** `symbol_params_many("EURUSD").symbol_infos` میں ایک اندراج ہو جس میں `SymbolName == "EURUSD"` ہو۔
* **معمول پر لانا۔** `normalize_lot(..., 0.0234)` `[VolumeMin, VolumeMax]` کے اندر `VolumeStep` کا ضرب واپس کرے۔
* **تمام سمبلز۔** `symbol_name` چھوڑنے پر کئی اندراجات آئیں؛ ہر ایک میں مثبت `Digits` اور `VolumeStep` ہو۔

---

## 📚 یہ بھی دیکھیں

* [ٹک ویلیو اور سائز](tick_value_with_size.md)
* [سمبلز](symbols.md)
* [کوٹ](quote.md)

* **واپس:** [سمبلز اور کوٹس — جائزہ](Symbols_Quotes.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
