# الإحصاءات + حقوق الملكية + الصفقات

> الإحصاءات، ومنحنى حقوق الملكية **و** قائمة الصفقات — كل ما يحتاجه تقرير الأداء، في استدعاء واحد.

**معلومات API:**

* **API منخفض المستوى:** `MT4Account.trade_stats_equity_history(...)` (معرَّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **الحمولة:** `StatsWithChartsData`

## 💬 الأساسيات فقط

* **ما هي.** حمولة مجمّعة: نفس `StatsData` كما في [trade_stats](trade_stats.md)، ومخططات حقوق الملكية `charts` (نفس النقاط كما في [equity_history](equity_history.md))، إضافة إلى قائمتي الصفقات المغلقة والمفتوحة.
* **لماذا تحتاجها.** ابنِ تقريرًا كاملًا (أرقام + منحنى + صفقات) دون ثلاثة استدعاءات منفصلة.
* **متى تستخدمها.** شاشات التقرير/التصدير عندما تريد كل شيء متسقًا وفي جلب واحد.

---

## 🎯 الغرض

* الإحصاءات الرئيسية (`stats`)
* نقاط منحنى حقوق الملكية (`charts`)
* الصفقات المغلقة (`trades`) والصفقات المفتوحة حاليًا (`open_trades`)
* استدعاء واحد لتقرير كامل

---

## توقيع الطريقة

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // بداية ISO-8601؛ فارغ = السجل الكامل
  string from_utc = 2;          // بداية ISO-8601 بتوقيت UTC
  bool exclude_same_bars = 3;   // دمج نقاط حقوق الملكية المتساوية المتتالية
}
```

**رسالة الحمولة:**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // انظر trade_stats
  repeated EquityPointData charts = 2;         // انظر equity_history
  repeated TradeHistoryItemData trades = 3;    // الصفقات المغلقة
  repeated TradeHistoryItemData open_trades = 4;
}

message TradeHistoryItemData {
  int64 ticket = 1;
  string symbol = 2;
  bool is_buy = 3;
  double lots = 4;
  double open_price = 5;
  double close_price = 6;
  Timestamp open_time = 7;
  Timestamp open_time_utc = 8;
  Timestamp close_time = 9;
  Timestamp close_time_utc = 10;
  double profit = 11;
  double commission = 12;
  double swap = 13;
  string comment = 14;
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `from_time` | datetime, اختياري | بداية النافذة؛ تُسلسَل إلى سلسلة ISO-8601. احذفها للسجل الكامل. |
| `exclude_same_bars` | bool, اختياري | ادمج نقاط حقوق الملكية المتساوية المتتالية لتقليص `charts`. |
| `deadline` | datetime, اختياري | الموعد النهائي المطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event, اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `StatsWithChartsData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `stats` | `StatsData` | الإحصاءات الرئيسية — انظر [trade_stats](trade_stats.md) |
| `charts` | `list[EquityPointData]` | نقاط منحنى حقوق الملكية — انظر [equity_history](equity_history.md) |
| `trades` | `list[TradeHistoryItemData]` | الصفقات المغلقة |
| `open_trades` | `list[TradeHistoryItemData]` | الصفقات المفتوحة حاليًا |

كل `TradeHistoryItemData`:

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `ticket` | `int` | تذكرة الصفقة |
| `symbol` | `str` | الرمز |
| `is_buy` | `bool` | True = شراء، False = بيع |
| `lots` | `float` | الحجم |
| `open_price` / `close_price` | `float` | سعر الدخول / الخروج |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | وقت الدخول / الخروج |
| `profit` | `float` | ربح الصفقة (باستثناء العمولة/المبادلة) |
| `commission` / `swap` | `float` | التكاليف |
| `comment` | `str` | تعليق الأمر |

---

## 🧩 ملاحظات ونصائح

* **استدعاء واحد، ثلاث طرق عرض.** `stats` هو الملخص، و`charts` هو المنحنى، و`trades`/`open_trades` هي الصفوف الخام — يبقى كل شيء متسقًا لأنها لقطة واحدة.
* **النتيجة الصافية لكل صفقة** هي `profit + commission + swap` (العمولة والمبادلة عادة سالبتان). لا تنسَ التكاليف عند الجمع.
* **`is_buy` هو الجانب** — لا يوجد تعداد منفصل لنوع الأمر هنا؛ `True` = شراء طويل، `False` = بيع قصير.
* **قد تكون كبيرة.** `charts` و`trades` تنموان مع عمر الحساب — حدّد بـ `from_time` و`exclude_same_bars=True` للمنحنى.
* **فضّل هذا على ثلاثة استدعاءات** عندما تحتاج الثلاثة معًا؛ استخدم الطرق الفردية عندما تحتاج واحدة فقط.

---

## 🔗 أمثلة الاستخدام

### 1) تقرير كامل في استدعاء واحد

اجلب كل شيء واطبع ترويسة تقرير مضغوطة.

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── التقرير ───────────────────────────────────")
    print(f" معامل الربح : {s.profit_factor:.2f}")
    print(f" الصفقات        : {s.trades}  (مفتوحة الآن: {len(r.open_trades)})")
    print(f" النمو        : {s.growth_percent:+.2f}%")
    print(f" نقاط حقوق الملكية : {len(r.charts)}")
    print(f" الصفقات المغلقة : {len(r.trades)}")
```

### 2) جدول الصفقات المغلقة الأخيرة

اعرض آخر الصفقات المغلقة مع الجانب والحجم والنتيجة الصافية.

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'التذكرة':>10} {'الرمز':<8} {'الجانب':<5} {'اللوتات':>6} {'الصافي':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) التعرّض المفتوح الآن

لخّص الصفقات المفتوحة الحالية (العدد، اللوتات، الربح/الخسارة العائمة) مباشرة من `open_trades`.

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"الصفقات المفتوحة: {len(r.open_trades)} | اللوتات: {lots:.2f} | العائم: {floating:+.2f}")
```

---

## ⚠️ المزالق

* **أثقل استدعاء في المجموعة.** يعيد الإحصاءات + المنحنى + كل صفقة — حدّده (`from_time`، `exclude_same_bars`) ولخّص بدل تفريغ كل الصفوف.
* **التكاليف منفصلة.** `profit` يستبعد `commission` و`swap`؛ أضفهما للحصول على الصافي الحقيقي.
* **حساب فارغ.** `trades` و`open_trades` و`charts` قد تكون كلها فارغة — ضع حماية قبل الفهرسة.

---

## 🧪 اقتراحات الاختبار

* **المسار الناجح (تجريبي مع سجل).** `stats.trades` يساوي `len(r.trades)` لنفس النافذة؛ `charts` غير فارغة.
* **المفتوح مقابل المغلق.** `len(open_trades)` يطابق ما يبلّغ عنه [opened_orders](../2. Orders_History/opened_orders.md).
* **الاتساق.** `stats` هنا يساوي استدعاء [trade_stats](trade_stats.md) منفصلًا على نفس `from_time`.

---

## 📚 انظر أيضًا

* [ملخص الحساب](account_summary.md)
* [إحصاءات التداول](trade_stats.md)
* [القيم القصوى للربح/الخسارة غير المحققة](trade_unrealized_pl.md)
* [منحنى حقوق الملكية](equity_history.md)

* **العودة إلى:** [معلومات الحساب — نظرة عامة](Account_Information.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
