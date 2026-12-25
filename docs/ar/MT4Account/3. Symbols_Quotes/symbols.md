# الرموز

> القائمة الكاملة للرموز المتاحة على الحساب — الأسماء وفهرسها.

**معلومات API:**

* **واجهة API (مستوى منخفض):** `MT4Account.symbols(...)` (معرّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **الحمولة:** `SymbolsData`

## 💬 الأساسيات فقط

* **ما هو.** كل أداة يعرضها الوسيط على هذا الحساب، على شكل أزواج `(name, index)`.
* **لماذا تحتاجه.** لاكتشاف الرموز القابلة للتداول أثناء التشغيل والتحقق من إدخال المستخدم.
* **متى تستخدمه.** عند بدء التشغيل، أو عند بناء منتقي الرموز، أو قبل تسعير/تداول اسم غير معروف.

---

## 🎯 الغرض

* القائمة الكاملة للرموز من الوسيط
* التحقق من اسم الرمز قبل استخدامه
* بناء جداول بحث (الاسم → الفهرس) للاستدعاءات الأخرى

---

## توقيع الطريقة

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message SymbolsRequest {
}
```

**رسالة الحمولة:**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `deadline` | datetime، اختياري | الموعد النهائي المطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `SymbolsData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | جميع الرموز المتاحة |

كل `SymbolNameInfo`:

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `symbol_name` | `str` | اسم الرمز (مثل `"EURUSD"`) |
| `symbol_index` | `int` | الفهرس الذي عيّنه الوسيط |

---

## 🧩 ملاحظات ونصائح

* **انتبه لاسم الحقل.** الحقل المتكرر هو `SymbolNameInfos` (PascalCase) — `data.SymbolNameInfos`، وليس `symbol_name_infos`.
* **الأسماء ملك للوسيط.** قد تحمل الرموز لاحقات (`EURUSD.m`، `EURUSD-ECN`) — لا تفترض أبدًا أن `"EURUSD"` المجرد موجود؛ تحقق من القائمة.
* **هذا هو الكتالوج، وليس القواعد.** لحدود اللوت والأرقام العشرية ووضع التداول، استخدم [symbol_params_many](symbol_params_many.md)؛ وللأسعار استخدم [quote](quote.md).
* **Market Watch.** بعض الوسطاء يشترطون اختيار الرمز قبل تسعيره — انظر [symbol_select](symbol_select.md).

---

## 🔗 أمثلة الاستخدام

### 1) السرد والعدّ

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"{len(names)} رمزًا، مثل {names[:8]}")
    return names
```

### 2) هل الرمز موجود (مع السماح باللاحقات)؟

تحقق من الرمز المطلوب مع التسامح مع لاحقات الوسيط.

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # الرجوع إلى أول اسم يبدأ بالرمز الأساسي
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"'{wanted}' غير موجود؛ استخدام '{matches[0]}'")
        return matches[0]
    raise ValueError(f"لا يوجد رمز يطابق {wanted!r}")
```

### 3) خريطة الاسم → الفهرس

ابنِ جدول بحث يمكنك إعادة استخدامه في مكان آخر.

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ المزالق

* **اسم حقل خاطئ.** إنه `SymbolNameInfos` (حرف S كبير، جمع) — مصدر شائع لـ `AttributeError`.
* **اللاحقات.** لا تثبّت `"EURUSD"` في الشيفرة؛ حلّه مقابل القائمة الحقيقية لتبقى متوافقًا مع الوسطاء الذين يستخدمون لاحقات.
* **الكتالوج فقط.** لا توجد أسعار أو قواعد تداول هنا — اقرنه مع [quote](quote.md) / [symbol_params_many](symbol_params_many.md).

---

## 🧪 اقتراحات الاختبار

* **غير فارغ.** على حساب تجريبي متصل، يحتوي `SymbolNameInfos` على إدخالات كثيرة والأسماء فريدة.
* **الحل.** `resolve_symbol("EURUSD")` يعيد اسمًا حقيقيًا موجودًا في القائمة.
* **سلامة الخريطة.** خريطة الاسم→الفهرس لها الطول نفسه لقائمة الرموز (لا أسماء مكررة).

---

## 📚 انظر أيضًا

* [السعر](quote.md)
* [معاملات الرمز](symbol_params_many.md)
* [اختيار الرمز (Market Watch)](symbol_select.md)

* **العودة إلى:** [الرموز والأسعار — نظرة عامة](Symbols_Quotes.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
