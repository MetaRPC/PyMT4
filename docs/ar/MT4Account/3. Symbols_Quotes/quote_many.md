# أسعار متعددة

> أحدث الأسعار لعدة رموز في استدعاء واحد.

**معلومات API:**

* **واجهة API (مستوى منخفض):** `MT4Account.quote_many(...)` (معرّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **الحمولة:** `QuoteManyData`

## 💬 الأساسيات فقط

* **ما هو.** قراءة أسعار دفعة واحدة — استدعاء واحد يعيد `QuoteData` لكل رمز مطلوب.
* **لماذا تحتاجه.** استدعاء واحد لسلة بدلًا من N استدعاءات منفصلة لـ [quote](quote.md).
* **متى تستخدمه.** لوحات المعلومات، واستراتيجيات متعددة الرموز، ومسوحات الارتباط/السبريد.

---

## 🎯 الغرض

* أسعار لقائمة رموز دفعة واحدة
* استدعاءات أقل من تكرار [quote](quote.md)
* الحقول نفسها لكل رمز كما في السعر الواحد

---

## توقيع الطريقة

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**رسالة الحمولة:**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // QuoteData واحد لكل رمز
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `symbols` | `list[str]` | أسماء الرموز، مثل `["EURUSD", "GBPUSD"]`. |
| `deadline` | datetime، اختياري | الموعد النهائي المطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `QuoteManyData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | سعر واحد لكل رمز مطلوب |

كل `QuoteData` يحتوي على `symbol` و`bid` و`ask` و`high` و`low` و`date_time` / `date_time_utc` — انظر [quote](quote.md) لتفاصيل الحقول.

---

## 🧩 ملاحظات ونصائح

* **فضّل هذا على الحلقة.** لعدة رموز، استدعاء `quote_many` واحد أفضل من N استدعاءات `quote` — استدعاءات أقل ولقطة متسقة.
* **طابق حسب `symbol`، وليس الموضع.** فهرس النتيجة حسب `q.symbol` بدل افتراض أن ترتيب الاستجابة يطابق ترتيب طلبك.
* **الشكل نفسه للسعر الواحد** — السبريد هو `ask − bid`، والأوقات هي Timestamp من protobuf.
* **السلال الكبيرة.** طلب رموز كثيرة مقبول، لكن أبقِ القائمة على ما تستخدمه فعلًا.

---

## 🔗 أمثلة الاستخدام

### 1) تسعير سلة إلى dict

فهرس حسب الرمز حتى تكون عمليات البحث مستقلة عن الترتيب.

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} bid={bid} ask={ask}")
    return by_symbol
```

### 2) ترتيب الرموز حسب السبريد

اعرف أي الأدوات أرخص/أغلى للدخول الآن.

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} spread={sp:.5f}")
    return rows
```

### 3) تحديث لقطة قائمة المراقبة

اسحب قائمة المراقبة كاملة دفعة واحدة لتيك لوحة المعلومات.

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}  (bid {q.bid:.5f} / ask {q.ask:.5f})")
```

---

## ⚠️ المزالق

* **لا تفترض الترتيب.** عيّن النتائج حسب `q.symbol`؛ قد لا تعكس قائمة الاستجابة ترتيب الطلب، وقد تُحذف الرموز غير المعروفة.
* **لقطة، وليست تدفقًا.** للتحديثات المستمرة استخدم [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) مع قائمة رموز.
* **السبريد يختلف حسب الرمز.** قارن بالبيب (عبر [symbol_params_many](symbol_params_many.md)) عند الترتيب عبر أدوات ذات أحجام بيب مختلفة.

---

## 🧪 اقتراحات الاختبار

* **التغطية.** طلب 3 رموز صالحة يعيد حتى 3 أسعار؛ وكل `symbol` هو أحد المطلوبين.
* **الاستقلال عن الترتيب.** ابنِ الـ dict وتأكد أن البحث بالاسم ينجح بغض النظر عن ترتيب الاستجابة.
* **التكافؤ مع السعر الواحد.** إدخال `quote_many` لرمز يطابق استدعاء [quote](quote.md) منفصلًا أُخذ في اللحظة نفسها (ضمن ضوضاء التيك).

---

## 📚 انظر أيضًا

* [السعر](quote.md)
* [سجل الأسعار (OHLC)](quote_history.md)
* [تدفق تيك الرمز](../5. Streaming_Methods/on_symbol_tick.md)

* **العودة إلى:** [الرموز والأسعار — نظرة عامة](Symbols_Quotes.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
