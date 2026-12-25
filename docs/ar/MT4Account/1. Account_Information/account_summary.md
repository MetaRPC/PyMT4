# ملخص الحساب (موصى به)

> لقطة كاملة للحساب (الرصيد، حقوق الملكية، الهامش، الرافعة المالية، العملة، وقت الخادم) في استدعاء واحد.

**معلومات API:**

* **API منخفض المستوى:** `MT4Account.account_summary(...)` (معرَّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **الحمولة:** `AccountSummaryData`

## 💬 الأساسيات فقط

* **ما هي.** استدعاء واحد يعيد كل خاصية أساسية للحساب.
* **لماذا تحتاجها.** الطريقة الأكثر كفاءة لقراءة الرصيد/حقوق الملكية/الهامش دفعة واحدة — استدعاء واحد بدلًا من استدعاءات كثيرة لحقل واحد.
* **متى تستخدمها.** عند بدء الجلسة (لافتة / فحص سلامة)، وقبل أي قرار مخاطر أو أمر مباشرة.

---

## 🎯 الغرض

* الطريقة الموصى بها لقراءة حالة الحساب
* الرصيد وحقوق الملكية والائتمان في استدعاء واحد
* رقم الدخول والاسم والخادم والشركة
* الرافعة المالية ووضع التداول (DEMO/REAL)
* العملة ووقت الخادم

---

## توقيع الطريقة

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message AccountSummaryRequest {
}
```

**رسالة الحمولة:**

```protobuf
message AccountSummaryData {
  int64 account_login = 1;
  double account_balance = 2;
  double account_equity = 3;
  string account_user_name = 4;
  int64 account_leverage = 5;
  EnumAccountTradeMode account_trade_mode = 6;
  string account_company_name = 7;
  string account_currency = 8;
  Timestamp server_time = 9;
  Timestamp server_time_utc = 15;
  double account_credit = 10;
  bool is_investor = 11;
  int32 utc_server_time_shift_minutes = 12;
  int32 server_utc_offset_seconds = 14;
  double account_margin = 13;
  double account_margin_free = 16;
  double account_margin_level = 17;
  EnumAccountMarginMode account_margin_mode = 18;
  bool account_trade_allowed = 19;
  bool account_trade_expert = 20;
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `deadline` | datetime, اختياري | الموعد النهائي المطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event, اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `AccountSummaryData`

| الحقل | نوع Proto | نوع Python | الوصف |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | رقم الحساب |
| `account_balance` | double | `float` | الرصيد بعملة الإيداع (يستبعد الربح/الخسارة العائمة) |
| `account_equity` | double | `float` | حقوق الملكية = الرصيد + الربح/الخسارة العائمة للأوامر المفتوحة |
| `account_user_name` | string | `str` | مالك الحساب |
| `account_leverage` | int64 | `int` | الرافعة المالية (مثلًا 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | اسم الوسيط |
| `account_currency` | string | `str` | عملة الإيداع (مثلًا USD) |
| `server_time` | Timestamp | `datetime` | وقت الخادم الحالي |
| `server_time_utc` | Timestamp | `datetime` | وقت الخادم الحالي بتوقيت UTC |
| `account_credit` | double | `float` | الائتمان بعملة الإيداع |
| `is_investor` | bool | `bool` | True إذا تم الاتصال بكلمة مرور المستثمر (للقراءة فقط) |
| `utc_server_time_shift_minutes` | int32 | `int` | إزاحة وقت الخادم عن UTC، بالدقائق |
| `server_utc_offset_seconds` | int32 | `int` | إزاحة UTC للخادم، بالثواني |
| `account_margin` | double | `float` | الهامش المستخدم حاليًا بواسطة الأوامر المفتوحة |
| `account_margin_free` | double | `float` | الهامش المتاح للأوامر الجديدة |
| `account_margin_level` | double | `float` | مستوى الهامش % = حقوق الملكية / الهامش × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | وضع حساب الهامش |
| `account_trade_allowed` | bool | `bool` | التداول مسموح على الحساب |
| `account_trade_expert` | bool | `bool` | التداول الخبير/الآلي مسموح |

---

## 🧱 التعدادات ذات الصلة (من proto)

### `EnumAccountTradeMode`

| الثابت | القيمة | المعنى |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | حساب تجريبي / للتدريب |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | حساب مسابقة |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | حساب حقيقي (مباشر) |

### `EnumAccountMarginMode`

| الثابت | القيمة | المعنى |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | تجزئة، مقاصة |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | نموذج هامش البورصة |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | تجزئة، تحوط (المعتاد في MT4) |

> في Python، اقرأ القيم عبر وحدة pb2، مثلًا `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`.

---

## 🧩 ملاحظات ونصائح

* **استدعاء واحد أفضل من عدة استدعاءات.** `account_summary()` يعيد الرصيد وحقوق الملكية والهامش والهامش المتاح ومستوى الهامش معًا — لا تفرّع ذلك إلى عدة استدعاءات.
* **`balance` مقابل `equity`.** الرصيد يتجاهل الأوامر المفتوحة؛ وحقوق الملكية تشمل ربحها/خسارتها العائمة. في حساب بلا أوامر مفتوحة يتساويان؛ ومع أوامر مفتوحة يكون `equity − balance` هو الربح/الخسارة العائمة الحالية.
* **المبالغ بعملة الإيداع.** كل حقل مالي يكون في `account_currency`. لا تخلطه بعملة تسعير الأداة دون تحويل.
* **`margin_level` يساوي 0 عند عدم وجود أوامر مفتوحة** (القسمة على هامش صفري تُبلَّغ كـ 0)، لذا ضع حماية قبل مقارنته بعتبة الإيقاف الإجباري.
* **وقت الخادم.** `server_time` / `server_time_utc` هما Timestamp في protobuf — استخدم `.ToDatetime()`؛ ويخبرك `server_utc_offset_seconds` بإزاحة الوسيط.
* **جلسات القراءة فقط.** إذا كان `is_investor` صحيحًا (كلمة مرور المستثمر) أو كان `account_trade_allowed` خطأ، فستُرفض استدعاءات التداول — تحقق منهما قبل وضع الأوامر.

---

## 🔗 أمثلة الاستخدام

### 1) لافتة بدء الجلسة

اطبع لافتة حساب واضحة عندما يتصل روبوتك — مفيدة للسجلات وفحوصات السلامة.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

MODE = {
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_DEMO: "DEMO",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_CONTEST: "CONTEST",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL: "REAL",
}

async def print_banner(account):
    s = await account.account_summary()
    floating = s.account_equity - s.account_balance
    print("=" * 52)
    print(f" الحساب #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" الوسيط : {s.account_company_name}")
    print(f" الرصيد: {s.account_balance:,.2f} {s.account_currency}")
    print(f" حقوق الملكية : {s.account_equity:,.2f}  (عائم {floating:+,.2f})")
    print(f" الهامش : مستخدم {s.account_margin:,.2f} / متاح {s.account_margin_free:,.2f}")
    print(f" الرافعة المالية 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) فحص المخاطر قبل التداول

ارفض فتح أمر جديد ما لم يستطع الحساب تحمّله فعلًا — حماية تستدعيها قبل كل دخول.

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("التداول غير مسموح على هذا الحساب (للقراءة فقط / معطّل).")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"الهامش المتاح منخفض جدًا: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # margin_level يساوي 0 عندما لا يوجد شيء مفتوح — طبّقه فقط عندما يكون هناك هامش مستخدم
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"مستوى الهامش منخفض جدًا: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# الاستخدام:
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) مراقب حقوق الملكية / التراجع

استطلع حقوق الملكية على فترات ونبّه عندما يتجاوز التراجع من قمة الجلسة حدًا معيّنًا.

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"حقوق الملكية={eq:,.2f} القمة={peak:,.2f} التراجع={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[تنبيه] التراجع {dd:.2f}% ≥ {max_dd_percent}% — فكّر في تقليل المخاطر")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ المزالق

* **لقطة وليست تدفقًا.** حقوق الملكية/الهامش قراءة في لحظة زمنية — أعد الاستعلام قبل فحص المخاطر أو الأمر مباشرة، ولا تخزّنها عبر الزمن.
* **`margin_level` == 0 عندما لا يوجد شيء مفتوح.** احمِ الشرط `account_margin > 0` قبل مقارنة المستوى بعتبة الإيقاف الإجباري/الدخول.
* **عدم تطابق العملة.** كل الحقول المالية في `account_currency`؛ وتحويل ربح/خسارة الأداة إلى عملة الحساب يقع عليك.
* **حسابات للقراءة فقط / معطّلة.** `is_investor` أو `account_trade_allowed == False` يعني أن الأوامر ستُرفض حتى لو نجح هذا الاستدعاء.

---

## 🧪 اقتراحات الاختبار

* **المسار الناجح (تجريبي).** الحقول ممتلئة؛ `account_currency` غير فارغ؛ في حساب بلا أوامر مفتوحة `equity == balance` و`account_margin == 0`.
* **مع أوامر مفتوحة.** `equity != balance`، و`account_margin > 0`، و`account_margin_level` نسبة معقولة.
* **فحص المخاطر.** اختبر `can_open()` وحدويًا مقابل ملخصات اصطناعية (هامش متاح منخفض، جلسة مستثمر، تداول معطّل) وتأكد أنها ترفض.

---

## 📚 انظر أيضًا

* [إحصاءات التداول](trade_stats.md)
* [القيم القصوى للربح/الخسارة غير المحققة](trade_unrealized_pl.md)
* [منحنى حقوق الملكية](equity_history.md)
* [الإحصاءات + حقوق الملكية + الصفقات](trade_stats_equity_history.md)

* **العودة إلى:** [معلومات الحساب — نظرة عامة](Account_Information.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
