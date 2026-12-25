# اختيار الرمز (Market Watch)

> إضافة رمز إلى Market Watch أو إزالته منه.

**معلومات API:**

* **واجهة API (مستوى منخفض):** `MT4Account.symbol_select(...)` (معرّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **الحمولة:** `SymbolSelectData`

## 💬 الأساسيات فقط

* **ما هو.** تبديل رمز في Market Watch للطرفية (الاختيار = إضافة، إلغاء الاختيار = إزالة).
* **لماذا تحتاجه.** بعض الوسطاء لن يسعّروا الرمز أو يسمحوا بتداوله حتى يتم اختياره.
* **متى تستخدمه.** قبل تسعير/تداول رمز قد لا يكون موجودًا بعد في Market Watch.

---

## 🎯 الغرض

* إضافة رمز إلى Market Watch
* إزالة رمز من Market Watch
* تأكيد العملية عبر `success`

---

## توقيع الطريقة

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = إضافة إلى Market Watch، False = إزالة
}
```

**رسالة الحمولة:**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `symbol` | `str` | اسم الرمز. |
| `select` | `bool` | `True` للإضافة إلى Market Watch، `False` للإزالة. الافتراضي `True`. |
| `deadline` | datetime، اختياري | الموعد النهائي المطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `SymbolSelectData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `success` | `bool` | True إذا طُبّق الاختيار/إلغاء الاختيار |

---

## 🧩 ملاحظات ونصائح

* **اختر قبل أن تسعّر/تتداول** الرموز غير الموجودة في Market Watch — بعض الوسطاء يرفضون البيانات/الأوامر للرموز غير المختارة.
* **ألغِ الاختيار للتنظيف** (`select=False`)، لكن لا تُزل رمزًا ما زالت له أوامر مفتوحة أو اشتراكات نشطة.
* **شبه متماثل.** اختيار رمز مختار مسبقًا يعيد فقط `success=True`.
* **تحقق من الاسم أولًا** باستخدام [symbols](symbols.md) — اختيار رمز غير موجود يفشل.

---

## 🔗 أمثلة الاستخدام

### 1) التأكد من جاهزية الرمز للاستخدام

مساعد تستدعيه قبل تسعير/تداول رمز غير مألوف.

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"تعذّر اختيار {symbol}")
    return res.success

# الاستخدام:
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2) الإضافة ثم الإزالة

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: bid={q.bid} ask={q.ask}")
    await account.symbol_select(symbol, False)   # تنظيف
```

### 3) تجهيز قائمة مراقبة

اختر كل ما تحتاجه الاستراتيجية مسبقًا.

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("فشل الاختيار:", missing)
    return ok
```

---

## ⚠️ المزالق

* **رمز غير صالح.** اختيار اسم غير موجود على الحساب يفشل (أو يرفع استثناءً) — حلّه مقابل [symbols](symbols.md) أولًا.
* **لا تلغِ اختيار الرموز النشطة.** إزالة رمز له أوامر مفتوحة أو تدفقات مباشرة قد تعطّلها.
* **الاختيار ≠ ضمان البيانات.** `success=True` يعني أنه في Market Watch؛ قد يتأخر السعر الأول لحظة ريثما يُملأ.

---

## 🧪 اقتراحات الاختبار

* **اختيار رمز صالح.** يعيد `success=True`؛ و[quote](quote.md) التالي يعمل.
* **إلغاء الاختيار.** `select=False` يعيد `success=True` لرمز مختار.
* **اسم غير صالح.** رمز وهمي يعيد `success=False` أو يرفع `ApiExceptionMT4`.

---

## 📚 انظر أيضًا

* [الرموز](symbols.md)
* [السعر](quote.md)
* [معاملات الرمز](symbol_params_many.md)

* **العودة إلى:** [الرموز والأسعار — نظرة عامة](Symbols_Quotes.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
