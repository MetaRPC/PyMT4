# معاملات الرمز

> كتاب قواعد كل رمز: الأرقام العشرية، وحدود اللوت، ومستوى الوقف، وقيمة التيك، ووضع التداول والمزيد — لرمز واحد أو لجميعها.

**معلومات API:**

* **واجهة API (مستوى منخفض):** `MT4Account.symbol_params_many(...)` (معرّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **الحمولة:** `SymbolParamsManyData`

## 💬 الأساسيات فقط

* **ما هو.** مواصفات التداول للرموز — الأرقام التي تحتاجها لتحديد الحجم والتقريب والتحقق من الأوامر.
* **لماذا تحتاجه.** لتطبيع الحجم/السعر، واحترام الحد الأدنى لمسافة الوقف لدى الوسيط، وحساب المال لكل بيب.
* **متى تستخدمه.** قبل تحديد الحجم أو إرسال الأوامر؛ خزّن النتيجة مؤقتًا وحدّثها من حين لآخر.

---

## 🎯 الغرض

* الحجم الأدنى / الأقصى / الخطوة / الحد
* الأرقام العشرية وحجم النقطة (الدقة)
* مستويات الوقف والتجميد (الحد الأدنى لمسافة SL/TP)
* قيمة التيك / حجم التيك / حجم العقد (حسابات الربح/الخسارة)
* وضع التداول، ووضع التنفيذ، ووضع حساب الهامش
* المبادلات، والهوامش، وعملات الأساس/الربح/الهامش

---

## توقيع الطريقة

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // رمز واحد؛ احذفه/اتركه فارغًا للجميع
}
```

**رسالة الحمولة:**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo` يحتوي على 67 حقلًا؛ الحقول ذات الصلة بالتداول أدناه.

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `symbol_name` | str، اختياري | الاقتصار على رمز واحد؛ احذفه لجميع الرموز. |
| `deadline` | datetime، اختياري | الموعد النهائي المطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `SymbolParamsManyData`

`symbol_infos` — قائمة من `SymbolParamsManyInfo`. الحقول الرئيسية (لاحظ أسماء PascalCase):

**الهوية والدقة**

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `SymbolName` | `str` | اسم الرمز |
| `Digits` | `int` | المنازل العشرية للسعر |
| `Point` | `float` | حجم النقطة (مثل 0.00001) |
| `SymDescription` | `str` | وصف مقروء |
| `Path` | `str` | مسار/فئة Market Watch |

**الحجم (اللوتات)**

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | الحد الأدنى / الأقصى للّوتات لكل أمر |
| `VolumeStep` | `float` | زيادة اللوت |
| `VolumeLimit` | `float` | الحد الأقصى للحجم الإجمالي لكل رمز (0 = بلا حد) |

**قواعد التداول**

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | الحد الأدنى للمسافة (بالنقاط) لـ SL/TP من السعر |
| `TradeFreezeLevel` | `int` | مسافة التجميد (بالنقاط) قرب السعر |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | ما هو مسموح (كامل / شراء فقط / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | نموذج التنفيذ |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | وضع حساب الهامش |

**حسابات الربح/الخسارة والتكلفة**

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | المال لكل تيك للوت واحد |
| `TradeTickSize` | `float` | تغيّر السعر لتيك واحد |
| `TradeContractSize` | `float` | الوحدات لكل لوت |
| `SwapLong` / `SwapShort` | `float` | معدلات المبادلة |
| `MarginInitial` | `float` | الهامش الأولي لكل لوت |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | عملات الرمز |

**الأسعار** (`Bid`، `BidHigh`، `BidLow`، `AskHigh`، `AskLow`، `SessionOpen`، `SessionClose`، …) موجودة أيضًا للتيسير.

---

## 🧱 التعدادات ذات الصلة (من proto)

### `SP_ENUM_SYMBOL_TRADE_MODE` — الحقل `TradeMode`

| الثابت | القيمة | المعنى |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | التداول معطّل |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | الشراء فقط |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | البيع فقط |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | الإغلاق فقط |
| `SYMBOL_TRADE_MODE_FULL` | 4 | وصول كامل |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — الحقل `TradeExeMode`

| الثابت | القيمة | المعنى |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | تنفيذ بالطلب |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | تنفيذ فوري |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | تنفيذ بالسوق |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | تنفيذ عبر البورصة |

### `SP_ENUM_TRADE_CALC_MODE` — الحقل `TradeCalcMode`

| الثابت | القيمة | المعنى |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | حساب هامش الفوركس |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | حساب هامش العقود الآجلة |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | حساب هامش CFD |

> الوصول عبر `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL`، وما شابه.

---

## 🧩 ملاحظات ونصائح

* **أسماء الحقول PascalCase.** معظم الحقول هي `Digits` و`Point` و`VolumeMin` و`TradeMode` — بأحرف كبيرة، بخلاف snake_case في مواضع أخرى من API.
* **مستوى الوقف بالنقاط، وليس بالبيب.** `TradeStopsLevel` هو الحد الأدنى لمسافة SL/TP بالنقاط — حوّله باستخدام `Point` (وتذكّر أن 1 بيب = 10 نقاط على الرموز ذات 5 أرقام عشرية).
* **هذا هو المصدر للتطبيع.** `VolumeMin/Max/Step` تقرّب اللوتات؛ و`Digits`/`Point` تقرّب الأسعار. دوال MT4Sugar `normalize_lot` / `normalize_price` مبنية على هذه.
* **اطلب رمزًا واحدًا أو الجميع.** مرّر `symbol_name` لرمز واحد؛ احذفه لجلب الجدول كاملًا (قد يكون كبيرًا).
* **خزّنه مؤقتًا.** نادرًا ما تتغير هذه خلال اليوم — اجلبها مرة واحدة وأعد استخدامها، وحدّثها من حين لآخر.

---

## 🔗 أمثلة الاستخدام

### 1) تطبيع اللوت وفق قواعد الوسيط

قرّب أي حجم مرغوب إلى النطاق المسموح `[min, max]` على الخطوة الصحيحة.

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) هل وقف الخسارة بعيد بما يكفي عن السعر؟

تحقق من مسافة الوقف مقابل `TradeStopsLevel` قبل إرسال أمر.

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"وقف الخسارة قريب جدًا: {sl_distance_price:.5f} < الحد الأدنى {min_distance:.5f}")
        return False
    return True
```

### 3) المال لكل بيب للوت واحد

احسب قيمة الربح/الخسارة لبيب واحد لتحديد الحجم وفق المخاطر.

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # البيب = 10 نقاط على الرموز ذات 5/3 أرقام عشرية، وإلا نقطة واحدة
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: ~{value:.2f} {info.CurrencyProfit} لكل بيب مقابل {lots} لوت")
    return value
```

---

## ⚠️ المزالق

* **PascalCase، وليس snake_case.** `info.VolumeMin`، وليس `info.volume_min` — خطأ `AttributeError` سهل الوقوع.
* **النقاط مقابل البيب.** `TradeStopsLevel` و`TradeFreezeLevel` و`Point` بالنقاط؛ حوّلها إلى بيب قبل المقارنة مع SL/TP المعتمدة على البيب.
* **قد يكون `TradeStopsLevel` صفرًا.** بعض الوسطاء يبلغون عن 0 (لا حد أدنى) — عندها يمكن أن يكون SL/TP في أي موضع، لكن طبّع مع ذلك إلى `Digits`.
* **حمولة كبيرة لـ «الجميع».** حذف `symbol_name` يعيد كل رمز — اطلب واحدًا عندما تحتاج واحدًا فقط.

---

## 🧪 اقتراحات الاختبار

* **رمز واحد.** `symbol_params_many("EURUSD").symbol_infos` يحتوي على إدخال واحد مع `SymbolName == "EURUSD"`.
* **التطبيع.** `normalize_lot(..., 0.0234)` يعيد مضاعفًا لـ `VolumeStep` ضمن `[VolumeMin, VolumeMax]`.
* **جميع الرموز.** حذف `symbol_name` يعيد إدخالات كثيرة؛ ولكل منها `Digits` و`VolumeStep` موجبان.

---

## 📚 انظر أيضًا

* [قيمة التيك وحجمه](tick_value_with_size.md)
* [الرموز](symbols.md)
* [السعر](quote.md)

* **العودة إلى:** [الرموز والأسعار — نظرة عامة](Symbols_Quotes.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
