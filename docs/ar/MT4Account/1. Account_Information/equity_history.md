# منحنى حقوق الملكية

> سلسلة زمنية لنقاط الرصيد/حقوق الملكية مع التراجعات الجارية — منحنى حقوق الملكية لديك، جاهز للرسم أو التصدير.

**معلومات API:**

* **API منخفض المستوى:** `MT4Account.equity_history(...)` (معرَّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **الحمولة:** `EquityHistoryData`

## 💬 الأساسيات فقط

* **ما هي.** قائمة زمنية من النقاط، لكل منها الرصيد وحقوق الملكية والتراجعات الجارية والتدفق النقدي في تلك اللحظة.
* **لماذا تحتاجها.** لرسم منحنى حقوق الملكية، أو قياس أقصى تراجع، أو تصدير الأداء إلى جدول بيانات.
* **متى تستخدمها.** التقارير، والرسم البياني، وتحليل التراجع.

---

## 🎯 الغرض

* الرصيد وحقوق الملكية عبر الزمن (المنحنى)
* تراجعات الرصيد/حقوق الملكية الجارية (بالمال وبالنسبة المئوية)
* الربح/الخسارة المحققة / غير المحققة والتدفق النقدي لكل نقطة
* تغذية المخططات وتصدير CSV وتقارير المخاطر

---

## توقيع الطريقة

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // بداية ISO-8601؛ فارغ = السجل الكامل
  string from_utc = 2;          // بداية ISO-8601 بتوقيت UTC
  bool exclude_same_bars = 3;   // دمج النقاط المتساوية المتتالية
}
```

**رسالة الحمولة:**

```protobuf
message EquityHistoryData {
  repeated EquityPointData points = 1;
}

message EquityPointData {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double balance = 3;
  double equity = 4;
  double balance_drawdown_raw = 5;
  double balance_drawdown_relative = 6;   // نسبة مئوية
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // نسبة مئوية
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // الإيداعات/السحوبات عند هذه النقطة
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `from_time` | datetime, اختياري | بداية النافذة؛ تُسلسَل إلى سلسلة ISO-8601. احذفها للسجل الكامل. |
| `exclude_same_bars` | bool, اختياري | ادمج النقاط المتساوية المتتالية لتقليص الحمولة. |
| `deadline` | datetime, اختياري | الموعد النهائي المطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event, اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `EquityHistoryData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | نقاط منحنى حقوق الملكية، بترتيب زمني |

كل `EquityPointData`:

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | الطابع الزمني للنقطة (الخادم / UTC) |
| `balance` | `float` | الرصيد عند هذه النقطة |
| `equity` | `float` | حقوق الملكية عند هذه النقطة |
| `balance_drawdown_raw` / `_relative` | `float` | تراجع الرصيد (المال / %) |
| `equity_drawdown_raw` / `_relative` | `float` | تراجع حقوق الملكية (المال / %) |
| `realized_pl` | `float` | الربح/الخسارة المحققة حتى هذه النقطة |
| `unrealized_pl` | `float` | الربح/الخسارة العائمة عند هذه النقطة |
| `cash_flow` | `float` | الإيداع/السحب المطبق عند هذه النقطة |

---

## 🧩 ملاحظات ونصائح

* **التراجعات محسوبة مسبقًا.** لست مضطرًا لاشتقاق القمة الجارية بنفسك — `equity_drawdown_relative` هو أصلًا النسبة المئوية تحت أعلى مستوى عند كل نقطة.
* **`cash_flow` يفصل الإيداعات عن التداول.** قفزة في `balance` مع `cash_flow` مطابق هي إيداع/سحب وليست صفقة — استبعدها عند قياس أداء التداول.
* **قد تكون هذه الحمولة كبيرة.** الحساب طويل العمر فيه نقاط كثيرة؛ مرّر `from_time` لتحديد النافذة و/أو `exclude_same_bars=True` لإسقاط المقاطع المسطحة.
* **الطوابع الزمنية هي Timestamp في protobuf** — حوّلها باستخدام `.ToDatetime()`.
* **تقترن مع [trade_stats](trade_stats.md).** استخدم `trade_stats` للنسب الرئيسية و`equity_history` للمنحنى، أو [trade_stats_equity_history](trade_stats_equity_history.md) لجلب الاثنين معًا.

---

## 🔗 أمثلة الاستخدام

### 1) تصدير المنحنى إلى CSV

أخرج منحنى حقوق الملكية حتى تتمكن من رسمه في جدول بيانات أو دفتر ملاحظات.

```python
import csv

async def export_equity_csv(account, path: str = "equity.csv"):
    data = await account.equity_history(exclude_same_bars=True)
    with open(path, "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["time_utc", "balance", "equity", "equity_dd_%"])
        for p in data.points:
            w.writerow([p.time_utc.ToDatetime().isoformat(),
                        f"{p.balance:.2f}", f"{p.equity:.2f}",
                        f"{p.equity_drawdown_relative:.2f}"])
    print(f"كُتبت {len(data.points)} نقطة -> {path}")
```

### 2) أقصى تراجع من المنحنى

اعثر على أعمق تراجع لحقوق الملكية ومتى حدث.

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("لا يوجد سجل لحقوق الملكية")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"أقصى تراجع لحقوق الملكية: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}) عند {when:%Y-%m-%d %H:%M} UTC")
```

### 3) نتيجة التداول فقط (استبعاد الإيداعات)

افصل أداء التداول عن الإيداعات/السحوبات باستخدام `cash_flow`.

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"الرصيد {start:,.2f} -> {end:,.2f} | الإيداعات/السحوبات {net_cash:+,.2f} "
          f"| ربح/خسارة التداول {trading:+,.2f}")
    return trading
```

---

## ⚠️ المزالق

* **حمولات كبيرة.** السجل الكامل قد يكون ضخمًا — حدّده بـ `from_time` و/أو `exclude_same_bars=True`؛ اطبع الأعداد بدل كل نقطة.
* **الإيداعات تحرّف فروق الرصيد الخام.** استخدم `cash_flow` لعزل ربح/خسارة التداول عن تمويل الحساب.
* **سجل فارغ.** الحساب الجديد يعيد قائمة `points` فارغة — ضع حماية قبل فهرسة `points[0]` / `points[-1]`.

---

## 🧪 اقتراحات الاختبار

* **المسار الناجح (تجريبي مع سجل).** `points` غير فارغة ومرتبة زمنيًا؛ `equity_drawdown_relative >= 0` لكل نقطة.
* **`exclude_same_bars`.** الاستدعاء المدمج لا يعيد نقاطًا أكثر من الاستدعاء الكامل.
* **تحديد النافذة.** `from_time` حديث يعيد نقاطًا أقل من السجل الكامل.

---

## 📚 انظر أيضًا

* [ملخص الحساب](account_summary.md)
* [إحصاءات التداول](trade_stats.md)
* [القيم القصوى للربح/الخسارة غير المحققة](trade_unrealized_pl.md)
* [الإحصاءات + حقوق الملكية + الصفقات](trade_stats_equity_history.md)

* **العودة إلى:** [معلومات الحساب — نظرة عامة](Account_Information.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
