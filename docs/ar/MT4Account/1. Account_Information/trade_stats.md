# إحصاءات التداول

> إحصاءات تداول مجمّعة — معامل الربح، الربح/الخسارة، التراجعات، التوقع، وتفصيل حسب السوق، في استدعاء واحد.

**معلومات API:**

* **API منخفض المستوى:** `MT4Account.trade_stats(...)` (معرَّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **الحمولة:** `StatsData`

## 💬 الأساسيات فقط

* **ما هي.** ملخص لأداء تداولك: النسب الرئيسية، والتراجعات، وتفصيل حسب السوق.
* **لماذا تحتاجها.** الأرقام التي تحتاجها لوحة المعلومات أو المراجعة الأسبوعية — دون حسابها بنفسك من السجل الخام.
* **متى تستخدمها.** التقارير، وفحوصات الأداء الدورية، وشاشات «كيف يسير أدائي؟».

---

## 🎯 الغرض

* معامل الربح، والتوقع، ونسبة شارب، وGHPR، ودرجة Z
* أعداد الربح/الخسارة ونسبها المئوية
* تراجعات الرصيد وحقوق الملكية (مطلقة ونسبية)
* التفصيل حسب السوق (الصفقات، اللوتات، الربح، معدل الربح)
* إجماليات الحساب: الإيداعات، السحوبات، نسبة النمو %

---

## توقيع الطريقة

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message TradeStatsRequest {
  string from = 1;       // بداية ISO-8601؛ فارغ = السجل الكامل
  string from_utc = 2;   // بداية ISO-8601 بتوقيت UTC
}
```

**رسالة الحمولة (المستوى الأعلى):**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // ربح مفتوح/يوم/أسبوع/شهر/إجمالي
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // نسبة مئوية
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // نسبة مئوية
  repeated MarketTradeCountData markets = 6; // التفصيل حسب الرمز
  ProfitabilityData profitability = 7;       // أعداد ونسب الربح/الخسارة
  double pips = 8;
  double lots = 9;
  double comissions = 10;
  AveragePipsUsdData average_win = 11;
  AveragePipsUsdData average_lost = 12;
  WonData longs_won = 13;
  WonData shorts_won = 14;
  ProfitData best_trade = 15;
  ProfitData worst_trade = 16;
  ProfitData best_trade_pips = 17;
  ProfitData worst_trade_pips = 18;
  string average_trade_length = 19;
  double profit_factor = 20;
  double standard_deviation = 21;
  double sharpe_ratio = 22;
  ZScoreData z_score = 23;
  ExpectancyData expectancy = 24;            // النقاط والدولار
  double ghpr = 25;                          // العائد الهندسي لفترة الاحتفاظ
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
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

## ⬆️ المخرجات — `StatsData`

**القيم العددية** الرئيسية:

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `profit_factor` | `float` | إجمالي الربح ÷ إجمالي الخسارة (> 1 يعني مربحًا) |
| `expectancy` | `ExpectancyData` | النتيجة المتوقعة لكل صفقة (`.pips`، `.dollar`) |
| `sharpe_ratio` | `float` | العائد المعدّل حسب المخاطر |
| `ghpr` | `float` | العائد الهندسي لفترة الاحتفاظ |
| `standard_deviation` | `float` | الانحراف المعياري لنتائج الصفقات |
| `pips` / `lots` / `comissions` | `float` | إجمالي النقاط، واللوتات المتداولة، والعمولات |
| `trades` | `int` | إجمالي عدد الصفقات |
| `growth_percent` | `float` | نمو الحساب، % |
| `deposits` / `withdrawals` | `float` | الإجماليات بعملة الإيداع |
| `max_balance_drawdown_raw` | `float` | أسوأ تراجع للرصيد (بالمال) |
| `max_balance_drawdown_relative` | `float` | أسوأ تراجع للرصيد (%) |
| `max_equity_drawdown_raw` | `float` | أسوأ تراجع لحقوق الملكية (بالمال) |
| `max_equity_drawdown_relative` | `float` | أسوأ تراجع لحقوق الملكية (%) |
| `average_trade_length` | `str` | متوسط مدة الاحتفاظ |

**الرسائل الفرعية** المتداخلة:

| الحقل | الرسالة | الحقول الرئيسية |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 ملاحظات ونصائح

* **`summary` هو كتلة «اليوم / هذا الأسبوع / هذا الشهر»** — مناسب لودجة ربح/خسارة مضغوطة، ومنفصل عن النسب عبر كل التاريخ.
* **التراجعات تأتي بنوعين:** الرصيد مقابل حقوق الملكية، وكل منهما كمبلغ خام ونسبة مئوية نسبية. تراجع حقوق الملكية هو عادةً ما يهم للمخاطر.
* **`markets` هو إسنادك حسب الرمز** — كرّره لترى أي الأدوات تربح أو تخسر المال فعلًا.
* **انتبه لإملاء proto.** أسماء الحقول تحمل إملاء الخادم: `comissions`، `tiket`، `won_persent` — استخدمها كما هي.
* **`from_time` يقتطع النافذة.** احذفه لسجل الحساب الكامل؛ مرّره لتحديد الإحصاءات بفترة (مثلًا هذا الشهر) — ويُرسل كسلسلة ISO-8601.
* **تقترن مع [equity_history](equity_history.md).** استخدم `trade_stats` للأرقام و`equity_history` للمنحنى، أو [trade_stats_equity_history](trade_stats_equity_history.md) للحصول على الاثنين في استدعاء واحد.

---

## 🔗 أمثلة الاستخدام

### 1) تقرير الأداء الأسبوعي

حوّل الإحصاءات إلى سطر تقرير مقروء — من النوع الذي تسجّله أو تنشره في قناة.

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── الأداء ──────────────────────────────")
    print(f" الصفقات        : {s.trades}  (ربح {win_rate:.1f}%)")
    print(f" معامل الربح : {s.profit_factor:.2f}")
    print(f" التوقع    : {s.expectancy.dollar:+.2f} / صفقة")
    print(f" النمو        : {s.growth_percent:+.2f}%")
    print(f" أقصى تراجع (حقوق الملكية)   : {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" هذا الأسبوع     : {s.summary.week_profit:+,.2f}")
```

### 2) أي الأسواق تربح المال؟

رتّب التفصيل حسب السوق حتى تتمكن من قطع الخاسرين وزيادة حجم الرابحين.

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'الرمز':<10}{'الصفقات':>7}{'ربح%':>7}{'الربح':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"الأسوأ: {worst.market_name} ({worst.profit:,.2f}) — راجع أو عطّل")
```

### 3) فحص الحالة منذ بداية الشهر

حدّد الإحصاءات بالشهر الحالي وأشر إلى معامل ربح ضعيف.

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"منذ بداية الشهر: الصفقات={s.trades} معامل الربح={s.profit_factor:.2f} "
          f"النتيجة={s.summary.month_profit:+,.2f} -> {'جيد' if ok else 'ضعيف'}")
    return ok
```

---

## ⚠️ المزالق

* **سجل فارغ.** الحساب الجديد تمامًا بلا صفقات مغلقة يعيد إحصاءات صفرية — احمِ عمليات القسمة (مثلًا لا تثق بـ `profit_factor` عندما `trades == 0`).
* **قد تكون ثقيلة.** قائمة `markets` تنمو مع عدد الرموز المتداولة؛ من المناسب التلخيص بدل طباعة كل شيء.
* **شذوذات الإملاء.** `comissions` و`tiket` و`won_persent` هي أسماء الحقول الحقيقية — الوصول إلى خاصية تبدو كخطأ إملائي هو الصحيح.
* **الوعي بالنطاق.** الأرقام تعكس نافذة `from_time` (أو كل السجل إن حُذفت) — لا تقارن استدعاءً محددًا بشهر مع استدعاء لكل التاريخ.

---

## 🧪 اقتراحات الاختبار

* **المسار الناجح (تجريبي مع سجل).** `trades > 0`، و`profit_factor` منتهٍ، و`len(markets) >= 1`.
* **حساب جديد.** بلا صفقات مغلقة، تأكد أن الاستدعاء ما زال ينجح وأن تقريرك يتعامل مع الأصفار دون القسمة على صفر.
* **تحديد النافذة.** `from_time` لليوم مقابل قبل سنة يعيد أعداد `trades` مختلفة؛ تأكد أن العدد المحدد ≤ العدد الكامل.

---

## 📚 انظر أيضًا

* [ملخص الحساب](account_summary.md)
* [القيم القصوى للربح/الخسارة غير المحققة](trade_unrealized_pl.md)
* [منحنى حقوق الملكية](equity_history.md)
* [الإحصاءات + حقوق الملكية + الصفقات](trade_stats_equity_history.md)

* **العودة إلى:** [معلومات الحساب — نظرة عامة](Account_Information.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
