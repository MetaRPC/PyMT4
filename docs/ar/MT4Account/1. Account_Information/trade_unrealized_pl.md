# القيم القصوى للربح/الخسارة غير المحققة

> لكل أمر مفتوح، **أفضل وأسوأ ربح/خسارة عائمة** بلغها (مع الطوابع الزمنية) — بيانات الانحراف الكلاسيكية MFE / MAE.

**معلومات API:**

* **API منخفض المستوى:** `MT4Account.trade_unrealized_pl(...)` (معرَّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **الحمولة:** `TradeUnrealizedPLData`

## 💬 الأساسيات فقط

* **ما هي.** لكل أمر مفتوح، أقصى ربح/خسارة عائمة مواتية (`max_unrealized_pl`) وأقصى ربح/خسارة عائمة معاكسة (`min_unrealized_pl`) بلغهما منذ فتحه، وكل منهما مع طابع زمني.
* **لماذا تحتاجها.** تحليل MFE/MAE — إلى أي مدى تسير الصفقات لصالحك قبل الخروج، وإلى أي عمق تنخفض قبل التعافي.
* **متى تستخدمها.** ضبط موضع وقف الخسارة / جني الربح ومنطق التتبع من السلوك الحقيقي.

---

## 🎯 الغرض

* رؤية ذروة الربح التي بلغها كل أمر مفتوح (MFE)
* رؤية أعمق تراجع صمد أمامه كل أمر مفتوح (MAE)
* الطوابع الزمنية لكلا القيمتين القصويين (الخادم وUTC)
* توجيه قرارات SL/TP والتتبع المستندة إلى البيانات

---

## توقيع الطريقة

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // بداية ISO-8601؛ فارغ = السجل الكامل
  string from_utc = 2;   // بداية ISO-8601 بتوقيت UTC
}
```

**رسالة الحمولة:**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // متى بُلغت ذروة الربح
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — أفضل ربح/خسارة عائمة
  Timestamp min_unrealized_time = 6;      // متى بُلغت أعمق خسارة
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — أسوأ ربح/خسارة عائمة
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `from_time` | datetime, اختياري | بداية النافذة؛ تُسلسَل إلى سلسلة ISO-8601. احذفها للسجل الكامل. |
| `deadline` | datetime, اختياري | الموعد النهائي المطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event, اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `TradeUnrealizedPLData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | إدخال واحد لكل أمر مع بيانات الانحراف |

كل `TradeUnrealizedExtremaData`:

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `ticket` | `int` | تذكرة الأمر |
| `symbol` | `str` | الرمز |
| `max_unrealized_pl` | `float` | **MFE** — أعلى ربح/خسارة عائمة بُلغت |
| `max_unrealized_time` / `_utc` | `datetime` | متى حدث MFE (الخادم / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — أدنى ربح/خسارة عائمة بُلغت |
| `min_unrealized_time` / `_utc` | `datetime` | متى حدث MAE (الخادم / UTC) |

---

## 🧩 ملاحظات ونصائح

* **MFE مقابل MAE.** `max_unrealized_pl` هو مدى جودة الصفقة (Maximum Favorable Excursion)؛ و`min_unrealized_pl` هو مدى سوئها (Maximum Adverse Excursion). كلاهما قيم *عائمة* شوهدت بينما كان الأمر مفتوحًا، وليست النتيجة المحققة.
* **استخدمها لتحديد حجم الوقف.** إذا كان الرابحون ينخفضون عادة إلى −15 نقطة (MAE) قبل الانطلاق، فإن وقف −10 نقاط كان ضيقًا جدًا. إذا تجاوز MFE مخارجك الفعلية بكثير، فإن TP يترك مالًا على الطاولة.
* **الإشارات مهمة.** `max_unrealized_pl` عادة ≥ 0 و`min_unrealized_pl` عادة ≤ 0، لكن صفقة لم تكن في الربح قط قد يكون لها MFE سالب — لا تفترض الإيجابية.
* **الطوابع الزمنية هي Timestamp في protobuf** — حوّلها باستخدام `.ToDatetime()`.
* **`from_time` يحدد المجموعة**؛ احذفه لكل ما هو متاح.

---

## 🔗 أمثلة الاستخدام

### 1) جدول MFE / MAE

اعرض، لكل أمر، إلى أي مدى سار لصالحك وإلى أي عمق انخفض.

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'التذكرة':>10} {'الرمز':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) هل كانت وقوفي ضيقة جدًا؟

اعثر على الرابحين الذين دخلوا أولًا تحت الماء — يخبرك MAE بمسافة الوقف التي احتاجوها فعلًا.

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # الأعمق أولًا
    print(f"{len(deep)} أمر/أوامر انخفضت دون {threshold:.2f} قبل الآن:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f} عند {when:%Y-%m-%d %H:%M}")
```

### 3) كاشف إعادة الربح

أبرز الأوامر التي بلغت ذروة قوية — مرشحة لأن وقفًا متحركًا أو TP أبكر كان سيُثبّت المزيد.

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: بلغت الذروة عند {e.max_unrealized_pl:.2f} "
                  f"(الأسوأ {e.min_unrealized_pl:.2f}) — راجع الخروج/التتبع")
```

---

## ⚠️ المزالق

* **الأوامر المفتوحة فقط.** تصف هذه القيم القصوى رحلة الأوامر المفتوحة حاليًا حتى الآن؛ لنتائج الصفقات المغلقة استخدم [orders_history](../2. Orders_History/orders_history.md) أو [trade_stats](trade_stats.md).
* **عائمة وليست محققة.** MFE مرتفع لا يعني أنك التقطته — وهذا بالضبط غرض فحص إعادة الربح.
* **فارغة عندما لا توجد أوامر مفتوحة.** بلا أوامر مفتوحة تكون `extrema` فارغة — تعامل مع حالة الصفر.

---

## 🧪 اقتراحات الاختبار

* **مع أوامر مفتوحة.** `extrema` غير فارغة؛ ولكل إدخال `max_unrealized_pl >= min_unrealized_pl`.
* **حساب بلا أوامر مفتوحة.** يعيد قائمة `extrema` فارغة دون خطأ.
* **سلامة الطابع الزمني.** `min_unrealized_time` / `max_unrealized_time` تتحول إلى تواريخ تقع بعد وقت فتح الأمر.

---

## 📚 انظر أيضًا

* [ملخص الحساب](account_summary.md)
* [إحصاءات التداول](trade_stats.md)
* [منحنى حقوق الملكية](equity_history.md)
* [الإحصاءات + حقوق الملكية + الصفقات](trade_stats_equity_history.md)

* **العودة إلى:** [معلومات الحساب — نظرة عامة](Account_Information.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
