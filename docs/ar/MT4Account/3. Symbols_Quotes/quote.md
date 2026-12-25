# السعر

> أحدث سعر لرمز واحد — bid وask وأعلى/أدنى اليوم والطابع الزمني.

**معلومات API:**

* **واجهة API (مستوى منخفض):** `MT4Account.quote(...)` (معرّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **الحمولة:** `QuoteData`

## 💬 الأساسيات فقط

* **ما هو.** قراءة سعر لمرة واحدة لرمز واحد: `bid`/`ask` الحاليان، و`high`/`low` الجلسة، ووقت السعر.
* **لماذا تحتاجه.** لقراءة السوق قبل وضع أمر أو إدارته.
* **متى تستخدمه.** القراءات الفردية. لتغذية مستمرة، استخدم [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).

---

## 🎯 الغرض

* bid / ask الحاليان لرمز
* أعلى / أدنى الجلسة
* الطابع الزمني للسعر (الخادم / UTC)
* حساب السبريد والتحقق من قابلية التداول

---

## توقيع الطريقة

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**رسالة الحمولة:**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // أعلى الجلسة
  double low = 6;       // أدنى الجلسة
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `symbol` | `str` | اسم الرمز، مثل `"EURUSD"`. |
| `deadline` | datetime، اختياري | الموعد النهائي المطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `QuoteData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `symbol` | `str` | الرمز |
| `bid` | `float` | bid الحالي (تبيع عند bid) |
| `ask` | `float` | ask الحالي (تشتري عند ask) |
| `high` / `low` | `float` | أعلى / أدنى الجلسة |
| `date_time` / `date_time_utc` | `datetime` | وقت السعر (الخادم / UTC) |

---

## 🧩 ملاحظات ونصائح

* **السبريد = `ask − bid`.** بوحدات السعر؛ اقسمه على حجم البيب للرمز للتعبير عنه بالبيب.
* **اشترِ عند ask، وبِع عند bid.** أمر الشراء بالسوق يُنفَّذ قرب `ask`، وأمر البيع بالسوق قرب `bid` — السبريد هو التكلفة الفورية للدخول.
* **حقل الوقت هو `date_time`** (وليس `time`). إنه Timestamp من protobuf — حوّله باستخدام `.ToDatetime()`.
* **رمز واحد لكل استدعاء.** لعدة رموز استخدم [quote_many](quote_many.md)؛ ولتدفق مباشر استخدم [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).
* **Market Watch.** إذا لم يُرجع الوسيط سعرًا، فقد يحتاج الرمز إلى الاختيار أولًا — انظر [symbol_select](symbol_select.md).

---

## 🔗 أمثلة الاستخدام

### 1) bid / ask / السبريد

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: bid={q.bid:.5f} ask={q.ask:.5f} spread={spread:.5f}")
    return q
```

### 2) التداول فقط عندما يكون السبريد ضيقًا

حارس تستدعيه قبل الدخول — تخطَّ الدخول عندما يكون السبريد واسعًا بشكل غير معتاد (أخبار، ساعات ضعف السيولة).

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: السبريد {spread:.5f} > {max_spread:.5f} — تخطَّ الدخول")
        return False
    return True

# الاستخدام: if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) أين السعر ضمن نطاق اليوم؟

حدّد موضع السعر المتوسط الحالي داخل أعلى/أدنى الجلسة (0% = الأدنى، 100% = الأعلى).

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: mid={mid:.5f} ضمن [{q.low:.5f}, {q.high:.5f}] -> {pct:.0f}% من النطاق")
    return pct
```

---

## ⚠️ المزالق

* **لقطة، وليست تدفقًا.** السعر هو السعر وقت الاستدعاء؛ لا تستطلعه في حلقة ضيقة — استخدم [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) للتحديثات المباشرة.
* **السبريد بوحدات السعر.** حوّله إلى بيب بحجم البيب للرمز (انظر [symbol_params_many](symbol_params_many.md)) قبل المقارنة عبر الرموز.
* **الرموز غير المختارة.** بعض الوسطاء يعيدون خطأ/سعرًا فارغًا حتى يكون الرمز في Market Watch.

---

## 🧪 اقتراحات الاختبار

* **المسار الناجح.** `ask >= bid`، وكلاهما موجب؛ `low <= bid <= high` (تقريبًا) أثناء الجلسة.
* **رمز غير معروف.** اسم وهمي يُظهر `ApiExceptionMT4`، وليس صفرًا صامتًا.
* **فحص السبريد.** `spread_ok()` يعيد False لـ `max_spread` صغير جدًا وTrue لقيمة سخية.

---

## 📚 انظر أيضًا

* [أسعار متعددة](quote_many.md)
* [سجل الأسعار (OHLC)](quote_history.md)
* [تدفق تيك الرمز](../5. Streaming_Methods/on_symbol_tick.md)

* **العودة إلى:** [الرموز والأسعار — نظرة عامة](Symbols_Quotes.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
