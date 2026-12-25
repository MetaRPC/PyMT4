# الأوامر المفتوحة

> كل أمر مفتوح حاليًا (السوق **و** المعلّق) بتفاصيل كاملة، وفق ترتيب الفرز الذي تختاره.

**معلومات API:**

* **واجهة API منخفضة المستوى:** `MT4Account.opened_orders(...)` (معرّف في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **الحمولة:** `OpenedOrdersData`

## 💬 الأساسيات فقط

* **ما هو.** القائمة الكاملة للأوامر الحيّة على الحساب — مراكز السوق والأوامر المعلّقة المنتظرة — ولكل منها السعر وSL/TP والربح وmagic والأوقات.
* **لماذا تحتاجه.** لفحص التعرّض الحالي أو إدارته أو إغلاقه.
* **متى تستخدمه.** كلما احتجت تفاصيل الأوامر. إذا كنت تحتاج أرقام التذاكر فقط، استخدم [opened_orders_tickets](opened_orders_tickets.md) (أقل تكلفة).

---

## 🎯 الغرض

* جميع أوامر السوق والأوامر المعلّقة المفتوحة في استدعاء واحد
* تفاصيل كاملة لكل أمر (السعر، SL/TP، الربح، السواب، magic)
* اختيار ترتيب الفرز
* التصفية في شيفرتك حسب الرمز / magic / الجانب

---

## توقيع الطريقة

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**رسالة الحمولة:**

```protobuf
message OpenedOrdersData {
  repeated OpenedOrderInfo order_infos = 1;
}

message OpenedOrderInfo {
  string comment = 1;
  double commision = 2;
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
  int64 account_login = 17;
  Timestamp expiration_time_utc = 18;
  Timestamp open_time_utc = 19;
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | ترتيب الفرز؛ الافتراضي `SORT_BY_OPEN_TIME_ASC`. |
| `deadline` | datetime، اختياري | الموعد النهائي المطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `OpenedOrdersData`

`order_infos` — قائمة من `OpenedOrderInfo`:

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `ticket` | `int` | تذكرة الأمر |
| `symbol` | `str` | الرمز |
| `order_type` | `OpenedOrderType` (`int`) | العملية (`OO_OP_*`) |
| `lots` | `float` | الحجم |
| `open_price` | `float` | سعر الفتح / السعر المعلّق |
| `stop_loss` / `take_profit` | `float` | سعر SL / TP (0 إذا لم يُضبط) |
| `profit` | `float` | الربح العائم الحالي |
| `swap` / `commision` | `float` | السواب / العمولة (لاحظ تهجئة proto `commision`) |
| `magic_number` | `int` | معرّف الخبير/magic |
| `comment` | `str` | تعليق الأمر |
| `open_time` / `_utc` | `datetime` | وقت الفتح (الخادم / UTC) |
| `expiration_time` / `_utc` | `datetime` | انتهاء صلاحية الأمر المعلّق |

---

## 🧱 التعدادات ذات الصلة (من proto)

### `EnumOpenedOrderSortType` — المدخل `sort_mode`

| الثابت | القيمة | المعنى |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | حسب وقت الفتح، تصاعديًا |
| `SORT_BY_OPEN_TIME_DESC` | 1 | حسب وقت الفتح، تنازليًا |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | حسب معرّف التذكرة، تصاعديًا |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | حسب معرّف التذكرة، تنازليًا |

### `OpenedOrderType` — الحقل `order_type`

| الثابت | القيمة | المعنى |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | شراء سوق |
| `OO_OP_SELL` | 1 | بيع سوق |
| `OO_OP_BUYLIMIT` | 2 | شراء حد (معلّق) |
| `OO_OP_SELLLIMIT` | 3 | بيع حد (معلّق) |
| `OO_OP_BUYSTOP` | 4 | شراء إيقاف (معلّق) |
| `OO_OP_SELLSTOP` | 5 | بيع إيقاف (معلّق) |
| `OO_OP_BALANCE` | 6 | سجل رصيد (غير قابل للتداول) |
| `OO_OP_CREDIT` | 7 | سجل ائتمان (غير قابل للتداول) |

> في Python، صل إلى القيم عبر `account_helper_pb2.OpenedOrderType.OO_OP_BUY`.

---

## 🧩 ملاحظات ونصائح

* **السوق والمعلّق في قائمة واحدة.** يميّزها `order_type`: `OO_OP_BUY`/`OO_OP_SELL` أوامر سوق منفّذة؛ ومتغيرات `*LIMIT`/`*STOP` أوامر معلّقة منتظرة.
* **جانب الشراء مقابل جانب البيع.** جانب الشراء = `OO_OP_BUY` و`OO_OP_BUYLIMIT` و`OO_OP_BUYSTOP`؛ والقيم الفردية (1،3،5) هي جانب البيع.
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** سجلات محاسبية وليست أوامر قابلة للتداول — تجاوزها عند جمع التعرّض.
* **`profit` عائم** ولا يشمل `swap`/`commision`؛ أضفهما للحصول على تكلفة الحمل الحقيقية.
* **تهجئة proto:** حقل العمولة هو `commision` (بحرف s واحد) — استخدمه كما هو.
* **بديل خفيف:** [opened_orders_tickets](opened_orders_tickets.md) يعيد أرقام التذاكر فقط للاستطلاع السريع.

---

## 🔗 أمثلة الاستخدام

### 1) جدول الأوامر المفتوحة

اطبع لقطة مقروءة لكل ما هو مفتوح حاليًا.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "BUY",   ah.OpenedOrderType.OO_OP_SELL: "SELL",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "BUY LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "SELL LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "BUY STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "SELL STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'التذكرة':>10} {'الرمز':<8} {'النوع':<10} {'اللوت':>6} {'السعر':>10} {'الربح':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"إجمالي العائم: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) أوامر البوت الخاص بي فقط

صفِّ حسب `magic_number` لعزل الأوامر التي فتحتها استراتيجية معيّنة.

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}: {len(mine)} أمر، الصافي {floating:+.2f}")
    return mine
```

### 3) التعرّض الصافي لكل رمز

اجمع اللوتات الموقّعة لكل رمز لترى تعرّضك الاتجاهي الحقيقي (أوامر السوق فقط).

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah
from collections import defaultdict

BUY  = {ah.OpenedOrderType.OO_OP_BUY}
SELL = {ah.OpenedOrderType.OO_OP_SELL}

async def net_exposure(account):
    data = await account.opened_orders()
    net = defaultdict(float)
    for o in data.order_infos:
        if o.order_type in BUY:
            net[o.symbol] += o.lots
        elif o.order_type in SELL:
            net[o.symbol] -= o.lots
    for sym, lots in sorted(net.items()):
        side = "طويل" if lots > 0 else "قصير" if lots < 0 else "محايد"
        print(f"{sym:<8} {lots:+.2f} لوت ({side})")
    return dict(net)
```

---

## ⚠️ المزالق

* **الأوامر المعلّقة ليس لها ربح بعد.** أمر `*LIMIT`/`*STOP` غير منفّذ — قيمة `profit` له 0؛ لا تحسبه تعرّضًا.
* **تجاوز صفوف الرصيد/الائتمان.** يظهر `OO_OP_BALANCE` / `OO_OP_CREDIT` هنا لكنها ليست صفقات — استبعدها من حساب اللوت/التعرّض.
* **قيمة SL/TP تساوي 0 تعني «غير مضبوط»**، وليست سعرًا صفريًا.
* **لقطة.** تعكس القائمة لحظة الاستدعاء؛ استخدم [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) للتفاعل مع التغييرات مباشرة.

---

## 🧪 اقتراحات الاختبار

* **حساب بلا مراكز.** `order_infos` فارغة؛ يطبع الجدول إجماليًا صفريًا دون خطأ.
* **مع أمر سوق مفتوح.** تظهر التذكرة الجديدة مع `order_type == OO_OP_BUY`/`OO_OP_SELL` و`open_price` معقول.
* **مرشّح magic.** افتح أمرين بقيمتي magic مختلفتين وتحقّق أن `my_orders()` يعيد المطابق فقط.

---

## 📚 انظر أيضًا

* [تذاكر الأوامر المفتوحة](opened_orders_tickets.md)
* [سجل الأوامر](orders_history.md)
* [إرسال أمر](../4. Trading_Operations/order_send.md)

* **العودة إلى:** [الأوامر والسجل — نظرة عامة](Orders_History.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
