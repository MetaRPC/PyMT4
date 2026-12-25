# قيمة التيك وحجمه

> قيمة التيك وحجم التيك وحجم العقد لكل رمز — المدخلات لحسابات الربح/الخسارة وتحديد حجم المركز وفق المخاطر.

**معلومات API:**

* **واجهة API (مستوى منخفض):** `MT4Account.tick_value_with_size(...)` (معرّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **الحمولة:** `TickValueWithSizeData`

## 💬 الأساسيات فقط

* **ما هو.** لكل رمز مطلوب: القيمة النقدية لتيك واحد، وحجم السعر لتيك واحد، وحجم العقد (الوحدات لكل لوت).
* **لماذا تحتاجه.** لتحويل البيب إلى مال — المال لكل بيب، وتقديرات الربح/الخسارة، وتحديد حجم اللوت وفق المخاطر.
* **متى تستخدمه.** عند حساب حجم المركز من مخاطرة بالدولار/النسبة، أو عند تقييم حركة سعرية.

---

## 🎯 الغرض

* قيمة التيك (المال لكل تيك للوت واحد)
* حجم التيك (تغيّر السعر لتيك واحد)
* حجم العقد (الوحدات لكل لوت)
* خفيف — الأرقام اللازمة لتحديد الحجم فقط

---

## توقيع الطريقة

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**رسالة الحمولة:**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // المال لكل تيك، لوت واحد
  double TradeTickSize = 4;       // تغيّر السعر لكل تيك
  double TradeContractSize = 5;   // الوحدات لكل لوت
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | الرموز المطلوب الاستعلام عنها، مثل `["EURUSD", "XAUUSD"]`. |
| `deadline` | datetime، اختياري | الموعد النهائي المطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `TickValueWithSizeData`

`infos` — قائمة من `SymbolTickValueWithSizeInfo`:

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `symbolName` | `str` | الرمز (لاحظ camelCase) |
| `TradeTickValue` | `float` | القيمة النقدية لتيك واحد، للوت واحد (بعملة الإيداع) |
| `TradeTickSize` | `float` | تغيّر السعر لتيك واحد |
| `TradeContractSize` | `float` | الوحدات لكل لوت |
| `index` | `int` | الموضع في الطلب |

---

## 🧩 ملاحظات ونصائح

* **هذا هو الجزء الفرعي من [symbol_params_many](symbol_params_many.md)** اللازم لتحديد الحجم — استخدمه عندما تحتاج فقط أرقام التيك/العقد لعدة رموز دفعة واحدة.
* **المال لكل بيب** = `TradeTickValue × (pip_size / TradeTickSize)`، حيث `pip_size` هو 10 × النقطة على فوركس 5/3 أرقام عشرية (احصل على `Point`/`Digits` من [symbol_params_many](symbol_params_many.md)).
* **أسماء الحقول مختلطة الحالة.** `symbolName` بصيغة camelCase؛ و`TradeTickValue` / `TradeTickSize` / `TradeContractSize` بصيغة PascalCase.
* **القيم لكل لوت واحد** بعملة إيداع الحساب — اضربها في حجم اللوت لديك.
* **يبني MT4Sugar على هذا** من أجل `calc_lot_by_risk` / `calc_cash_risk`.

---

## 🔗 أمثلة الاستخدام

### 1) قيمة التيك لسلة

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} tick_value={i.TradeTickValue:.5f} "
              f"tick_size={i.TradeTickSize:.5f} contract={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) المال لكل بيب

حوّل قيمة التيك إلى قيمة لكل بيب (تحتاج حجم البيب للرمز).

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {value:.2f} لكل بيب مقابل {lots} لوت")
    return value
```

### 3) حجم اللوت وفق المخاطر

حدّد حجم المركز بحيث يكلّف ضرب وقف الخسارة مبلغًا ثابتًا.

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # لكل بيب للوت واحد
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # التقريب إلى خطوة الحجم لدى الوسيط
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"المخاطر {risk_amount:.2f} @ {sl_pips} بيب SL -> {lots:.2f} لوت")
    return round(lots, 2)
```

---

## ⚠️ المزالق

* **حقول مختلطة الحالة.** `symbolName` (camelCase) لكن `TradeTickValue` (PascalCase) — طابقها بدقة.
* **لكل لوت واحد.** تذكّر التحجيم حسب حجم اللوت؛ القيم الخام تفترض لوتًا واحدًا.
* **البيب مقابل التيك.** التيك ≠ البيب. حوّل عبر حجم البيب للرمز (`Point`/`Digits` من [symbol_params_many](symbol_params_many.md)).
* **عملة الإيداع.** `TradeTickValue` أصلًا بعملة حسابك — لا حاجة لتحويل عملات.

---

## 🧪 اقتراحات الاختبار

* **رمز معروف.** لـ EURUSD على حساب USD، `TradeTickValue` ≈ 1.0 للوت واحد عند حجم تيك 0.00001.
* **الدفعة.** طلب 3 رموز يعيد حتى 3 `infos`؛ طابق حسب `symbolName`.
* **سلامة تحديد الحجم.** `lot_for_risk(risk=50, sl_pips=50)` على EURUSD يعيد ~0.10 لوت (≈ $1/بيب) — عدّل حسب قيمة التيك الفعلية.

---

## 📚 انظر أيضًا

* [معاملات الرمز](symbol_params_many.md)
* [الرموز](symbols.md)
* [ملخص الحساب](../1. Account_Information/account_summary.md)

* **العودة إلى:** [الرموز والأسعار — نظرة عامة](Symbols_Quotes.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
