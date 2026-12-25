# سفارش‌های باز

> هر سفارش باز فعلی (بازار **و** معلق) با جزئیات کامل، در ترتیب مرتب‌سازی که انتخاب می‌کنید.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.opened_orders(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload:** `OpenedOrdersData`

## 💬 فقط نکات ضروری

* **چیست.** فهرست کامل سفارش‌های زنده روی حساب — موقعیت‌های بازار و سفارش‌های معلق در انتظار — هر کدام با قیمت، SL/TP، سود، magic و زمان‌ها.
* **چرا به آن نیاز دارید.** برای بررسی، مدیریت یا بستن مواجهه فعلی.
* **چه زمانی استفاده کنید.** هرگاه به جزئیات سفارش نیاز دارید. اگر فقط شماره تیکت لازم است، از [opened_orders_tickets](opened_orders_tickets.md) استفاده کنید (ارزان‌تر).

---

## 🎯 هدف

* همه سفارش‌های باز بازار و معلق در یک فراخوانی
* جزئیات کامل هر سفارش (قیمت، SL/TP، سود، swap، magic)
* انتخاب ترتیب مرتب‌سازی
* فیلتر در کد خودتان بر اساس نماد / magic / سمت

---

## امضای متد

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**پیام Payload:**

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

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | ترتیب مرتب‌سازی؛ پیش‌فرض `SORT_BY_OPEN_TIME_ASC`. |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم کنید. |

---

## ⬆️ خروجی — `OpenedOrdersData`

`order_infos` — فهرستی از `OpenedOrderInfo`:

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `ticket` | `int` | تیکت سفارش |
| `symbol` | `str` | نماد |
| `order_type` | `OpenedOrderType` (`int`) | عملیات (`OO_OP_*`) |
| `lots` | `float` | حجم |
| `open_price` | `float` | قیمت باز / معلق |
| `stop_loss` / `take_profit` | `float` | قیمت SL / TP (اگر تنظیم نشده باشد 0) |
| `profit` | `float` | سود شناور فعلی |
| `swap` / `commision` | `float` | سواپ / کمیسیون (به املای proto یعنی `commision` توجه کنید) |
| `magic_number` | `int` | شناسه Expert/magic |
| `comment` | `str` | توضیح سفارش |
| `open_time` / `_utc` | `datetime` | زمان باز شدن (سرور / UTC) |
| `expiration_time` / `_utc` | `datetime` | انقضای سفارش معلق |

---

## 🧱 enumهای مرتبط (از proto)

### `EnumOpenedOrderSortType` — ورودی `sort_mode`

| ثابت | مقدار | معنی |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | بر اساس زمان باز شدن، صعودی |
| `SORT_BY_OPEN_TIME_DESC` | 1 | بر اساس زمان باز شدن، نزولی |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | بر اساس شناسه تیکت، صعودی |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | بر اساس شناسه تیکت، نزولی |

### `OpenedOrderType` — فیلد `order_type`

| ثابت | مقدار | معنی |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | خرید بازار |
| `OO_OP_SELL` | 1 | فروش بازار |
| `OO_OP_BUYLIMIT` | 2 | خرید لیمیت (معلق) |
| `OO_OP_SELLLIMIT` | 3 | فروش لیمیت (معلق) |
| `OO_OP_BUYSTOP` | 4 | خرید استاپ (معلق) |
| `OO_OP_SELLSTOP` | 5 | فروش استاپ (معلق) |
| `OO_OP_BALANCE` | 6 | رکورد موجودی (غیرقابل معامله) |
| `OO_OP_CREDIT` | 7 | رکورد اعتبار (غیرقابل معامله) |

> در Python، مقادیر را از طریق `account_helper_pb2.OpenedOrderType.OO_OP_BUY` بخوانید.

---

## 🧩 نکات و راهنماها

* **بازار و معلق در یک فهرست.** `order_type` آن‌ها را از هم جدا می‌کند: `OO_OP_BUY`/`OO_OP_SELL` سفارش‌های بازار پرشده هستند؛ گونه‌های `*LIMIT`/`*STOP` سفارش‌های معلق در انتظارند.
* **سمت خرید در برابر فروش.** سمت خرید = `OO_OP_BUY`، `OO_OP_BUYLIMIT`، `OO_OP_BUYSTOP`؛ مقادیر فرد (1، 3، 5) سمت فروش هستند.
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** رکوردهای حسابداری‌اند، نه سفارش قابل معامله — هنگام جمع مواجهه آن‌ها را رد کنید.
* **`profit` شناور است** و `swap`/`commision` را شامل نمی‌شود؛ برای هزینه واقعی نگهداری آن‌ها را اضافه کنید.
* **املای Proto:** فیلد کمیسیون `commision` است (یک s) — همان را بدون تغییر به کار ببرید.
* **جایگزین سبک:** [opened_orders_tickets](opened_orders_tickets.md) فقط شماره تیکت‌ها را برای بررسی دوره‌ای سریع برمی‌گرداند.

---

## 🔗 نمونه‌های استفاده

### 1) جدول سفارش‌های باز

یک تصویر خوانا از همه چیزهایی که اکنون باز هستند چاپ کنید.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "خرید",   ah.OpenedOrderType.OO_OP_SELL: "فروش",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "خرید لیمیت",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "فروش لیمیت",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "خرید استاپ",    ah.OpenedOrderType.OO_OP_SELLSTOP: "فروش استاپ",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'تیکت':>10} {'نماد':<8} {'نوع':<10} {'لات':>6} {'قیمت':>10} {'سود':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"مجموع شناور: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) فقط سفارش‌های ربات من

با `magic_number` فیلتر کنید تا سفارش‌هایی که یک استراتژی مشخص باز کرده جدا شوند.

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}: {len(mine)} سفارش، خالص {floating:+.2f}")
    return mine
```

### 3) مواجهه خالص به‌ازای هر نماد

لات‌های علامت‌دار را به‌ازای هر نماد جمع کنید تا مواجهه جهتی واقعی را ببینید (فقط سفارش‌های بازار).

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
        side = "خرید" if lots > 0 else "فروش" if lots < 0 else "بدون موقعیت"
        print(f"{sym:<8} {lots:+.2f} لات ({side})")
    return dict(net)
```

---

## ⚠️ دام‌ها

* **سفارش‌های معلق هنوز سود ندارند.** سفارش `*LIMIT`/`*STOP` پر نشده است — `profit` آن 0 است؛ آن را به‌عنوان مواجهه نشمارید.
* **ردیف‌های موجودی/اعتبار را رد کنید.** `OO_OP_BALANCE` / `OO_OP_CREDIT` اینجا ظاهر می‌شوند اما معامله نیستند — آن‌ها را از محاسبه لات/مواجهه کنار بگذارید.
* **SL/TP برابر 0 یعنی «تنظیم‌نشده»**، نه قیمت صفر.
* **تصویر لحظه‌ای.** فهرست وضعیت لحظه فراخوانی را نشان می‌دهد؛ برای واکنش زنده به تغییرات از [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) استفاده کنید.

---

## 🧪 پیشنهادهای آزمایش

* **حساب بدون موقعیت.** `order_infos` خالی است؛ جدول مجموع صفر را بدون خطا چاپ می‌کند.
* **با یک سفارش بازار باز.** تیکت جدید با `order_type == OO_OP_BUY`/`OO_OP_SELL` و یک `open_price` معقول ظاهر می‌شود.
* **فیلتر magic.** دو سفارش با magicهای متفاوت باز کنید و بررسی کنید که `my_orders()` فقط مورد منطبق را برمی‌گرداند.

---

## 📚 همچنین ببینید

* [تیکت‌های سفارش باز](opened_orders_tickets.md)
* [تاریخچه سفارش‌ها](orders_history.md)
* [ارسال سفارش](../4. Trading_Operations/order_send.md)

* **بازگشت به:** [سفارش‌ها و تاریخچه — نمای کلی](Orders_History.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
