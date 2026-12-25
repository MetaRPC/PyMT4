# سجل الأوامر

> الأوامر المغلقة (التاريخية) خلال نطاق زمني، مع ترقيم الصفحات ووضع فرز — سجل تداولك.

**معلومات API:**

* **واجهة API منخفضة المستوى:** `MT4Account.orders_history(...)` (معرّف في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **الحمولة:** `OrdersHistoryData`

## 💬 الأساسيات فقط

* **ما هو.** قائمة الأوامر المغلقة في نافذة زمنية، ولكل منها سعر ووقت الفتح/الإغلاق والربح المحقّق.
* **لماذا تحتاجه.** التقارير، وتحليل الربح/الخسارة، وإحصاءات نسبة الفوز، والتحقق من الاستراتيجية.
* **متى تستخدمه.** بعد الجلسات، أو في أي وقت تدقّق فيه ما حدث فعليًا.

---

## 🎯 الغرض

* الأوامر المغلقة خلال نطاق تاريخ
* سعر الفتح/الإغلاق، ووقت الفتح/الإغلاق، والربح المحقّق لكل أمر
* ترقيم الصفحات للسجلات الكبيرة (`total_count`، `next_page_token`)
* اختيار ترتيب الفرز

---

## توقيع الطريقة

```python
async def orders_history(
    self,
    sort_mode: EnumOrderHistorySortType = EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time: Optional[datetime] = None,
    to_time: Optional[datetime] = None,
    page_number: Optional[int] = None,
    items_per_page: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب (الحقول الرئيسية):**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // بداية النافذة
  Timestamp input_to = 3;          // نهاية النافذة
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**رسالة الحمولة:**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // تهجئة proto (حرف s واحد)
  Timestamp expiration_time = 3;
  double lots = 4;
  int32 magic_number = 5;
  double open_price = 6;
  double profit = 7;
  double stop_loss = 8;
  double swap = 9;
  string symbol = 10;
  double take_profit = 11;
  int32 ticket = 12;
  int32 position_index = 13;
  OpenedOrderType order_type = 14;
  int32 sort_index = 15;
  Timestamp open_time = 16;
  Timestamp close_time = 17;
  double close_price = 18;
  int64 account_login = 19;
  Timestamp expiration_time_utc = 20;
  Timestamp open_time_utc = 21;
  Timestamp close_time_utc = 22;
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | ترتيب الفرز؛ الافتراضي `HISTORY_SORT_BY_CLOSE_TIME_DESC`. |
| `from_time` | datetime، اختياري | بداية النافذة (UTC). |
| `to_time` | datetime، اختياري | نهاية النافذة (UTC). |
| `page_number` | int، اختياري | فهرس الصفحة بدءًا من الصفر. |
| `items_per_page` | int، اختياري | حجم الصفحة. |
| `deadline` | datetime، اختياري | الموعد النهائي المطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `OrdersHistoryData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | الأوامر المغلقة لهذه الصفحة |
| `total_count` | `int` | إجمالي الأوامر المطابقة للاستعلام (عبر الصفحات) |
| `next_page_token` | `str` | رمز/مؤشر الصفحة التالية (إذا كان الترقيم بالرمز) |

كل `HistoryOrderInfo` (يضيف حقول الإغلاق إلى شكل الأمر المفتوح):

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `ticket` | `int` | تذكرة الأمر |
| `symbol` | `str` | الرمز |
| `order_type` | `OpenedOrderType` (`int`) | العملية (`OO_OP_*`) |
| `lots` | `float` | الحجم |
| `open_price` / `close_price` | `float` | سعر الدخول / الخروج |
| `stop_loss` / `take_profit` | `float` | سعر SL / TP (0 إذا لم يُضبط) |
| `profit` | `float` | الربح المحقّق (باستثناء السواب/العمولة) |
| `swap` / `commision` | `float` | التكاليف (لاحظ تهجئة proto `commision`) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | وقت الدخول / الخروج |
| `magic_number` | `int` | معرّف الخبير/magic |
| `comment` | `str` | تعليق الأمر |

---

## 🧱 التعدادات ذات الصلة (من proto)

### `EnumOrderHistorySortType` — المدخل `sort_mode`

| الثابت | القيمة | المعنى |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | حسب وقت الفتح، تصاعديًا |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | حسب وقت الفتح، تنازليًا |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | حسب وقت الإغلاق، تصاعديًا |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | حسب وقت الإغلاق، تنازليًا (الافتراضي) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | حسب معرّف التذكرة، تصاعديًا |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | حسب معرّف التذكرة، تنازليًا |

> يستخدم `order_type` تعداد `OpenedOrderType` (`OO_OP_*`) نفسه كما في [opened_orders](opened_orders.md).

---

## 🧩 ملاحظات ونصائح

* **حدّد النافذة.** مرّر كلاً من `from_time` و`to_time`؛ وإغفالهما يعيد الصفحة الافتراضية من كامل السجل.
* **`total_count` يقود ترقيم الصفحات.** هو عدد المطابقات الكامل — كرّر الصفحات ما دام `page_number * items_per_page < total_count`.
* **النتيجة الصافية لكل صفقة** هي `profit + swap + commision` (التكاليف عادة سالبة).
* **صفوف الرصيد/الائتمان.** كما في الأوامر المفتوحة، قد يظهر `OO_OP_BALANCE`/`OO_OP_CREDIT` — تجاوزها لإحصاءات الصفقات.
* **فضّل [trade_stats](../1. Account_Information/trade_stats.md) للنسب.** يحسب عامل الربح ونسبة الفوز والتراجعات نيابة عنك؛ استخدم `orders_history` عندما تحتاج الصفوف الخام.

---

## 🔗 أمثلة الاستخدام

### 1) آخر 30 يومًا — جدول الصفقات المغلقة

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"{hist.total_count} أمر مغلق خلال {days}ي")
    for o in hist.orders_info[:20]:
        side = "BUY" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "SELL"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f}->{o.close_price:.5f}  الصافي={net:+.2f}")
```

### 2) الربح/الخسارة المحقّقة ونسبة الفوز لنافذة

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)} صفقة | المحقّق {realized:+.2f} | نسبة الفوز {wr:.1f}%")
    return realized
```

### 3) التنقّل صفحة بصفحة عبر سجل طويل

استخدم `total_count` + `items_per_page` للمرور على كل صفحة.

```python
from datetime import datetime, timedelta, timezone

async def all_history(account, days: int = 365, page_size: int = 100):
    end = datetime.now(timezone.utc)
    start = end - timedelta(days=days)
    out, page = [], 0
    while True:
        res = await account.orders_history(
            from_time=start, to_time=end,
            page_number=page, items_per_page=page_size,
        )
        out.extend(res.orders_info)
        if (page + 1) * page_size >= res.total_count or not res.orders_info:
            break
        page += 1
    print(f"جُمع {len(out)} / {res.total_count} أمر")
    return out
```

---

## ⚠️ المزالق

* **التكاليف منفصلة.** يستبعد `profit` قيمتي `swap`/`commision` — أضفهما للحصول على الصافي الحقيقي.
* **النافذة مطلوبة لنتائج ذات معنى.** بدون `from_time`/`to_time` تحصل على الصفحة الافتراضية، وليس «كل شيء».
* **حدود الصفحات.** توقّف عندما تجمع `total_count` (أو تعود صفحة فارغة) لتجنّب حلقة لا نهائية.
* **تهجئة proto:** `commision` (حرف s واحد).

---

## 🧪 اقتراحات الاختبار

* **نافذة معروفة.** على حساب تجريبي له سجل، `len(orders_info) <= total_count` والطوابع الزمنية تقع داخل `[from_time, to_time]`.
* **دورة كاملة.** افتح ثم أغلق أمرًا، ثم استعلم نافذة تغطي الآن — تظهر التذكرة مع `close_time` و`profit` محقّق.
* **ترقيم الصفحات.** مع `items_per_page` أصغر من `total_count`، تساوي الصفحات المتسلسلة المجموعة الكاملة بلا تكرار.

---

## 📚 انظر أيضًا

* [الأوامر المفتوحة](opened_orders.md)
* [تذاكر الأوامر المفتوحة](opened_orders_tickets.md)
* [إحصاءات التداول](../1. Account_Information/trade_stats.md)

* **العودة إلى:** [الأوامر والسجل — نظرة عامة](Orders_History.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
