# تاریخچه سفارش‌ها

> سفارش‌های بسته‌شده (تاریخی) در یک بازه زمانی، با صفحه‌بندی و حالت مرتب‌سازی — دفتر معاملات شما.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.orders_history(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload:** `OrdersHistoryData`

## 💬 فقط نکات ضروری

* **چیست.** فهرست سفارش‌های بسته‌شده در یک پنجره زمانی، هر کدام با قیمت و زمان باز/بسته شدن و سود تحقق‌یافته.
* **چرا به آن نیاز دارید.** گزارش‌گیری، تحلیل سود و زیان، آمار نرخ برد، اعتبارسنجی استراتژی.
* **چه زمانی استفاده کنید.** پس از نشست‌ها، یا هر وقت آنچه واقعاً رخ داده را ممیزی می‌کنید.

---

## 🎯 هدف

* سفارش‌های بسته‌شده در یک بازه تاریخ
* قیمت باز/بسته، زمان باز/بسته، سود تحقق‌یافته به‌ازای هر سفارش
* صفحه‌بندی برای تاریخچه‌های بزرگ (`total_count`، `next_page_token`)
* انتخاب ترتیب مرتب‌سازی

---

## امضای متد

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

**پیام درخواست (فیلدهای کلیدی):**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // شروع پنجره
  Timestamp input_to = 3;          // پایان پنجره
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**پیام Payload:**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // املای proto (یک s)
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

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | ترتیب مرتب‌سازی؛ پیش‌فرض `HISTORY_SORT_BY_CLOSE_TIME_DESC`. |
| `from_time` | datetime، اختیاری | شروع پنجره (UTC). |
| `to_time` | datetime، اختیاری | پایان پنجره (UTC). |
| `page_number` | int، اختیاری | نمایه صفحه از صفر. |
| `items_per_page` | int، اختیاری | اندازه صفحه. |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم کنید. |

---

## ⬆️ خروجی — `OrdersHistoryData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | سفارش‌های بسته‌شده این صفحه |
| `total_count` | `int` | کل سفارش‌های منطبق با پرس‌وجو (در همه صفحه‌ها) |
| `next_page_token` | `str` | توکن/مکان‌نما برای صفحه بعد (اگر صفحه‌بندی با توکن باشد) |

هر `HistoryOrderInfo` (فیلدهای بستن را به شکل سفارش باز اضافه می‌کند):

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `ticket` | `int` | تیکت سفارش |
| `symbol` | `str` | نماد |
| `order_type` | `OpenedOrderType` (`int`) | عملیات (`OO_OP_*`) |
| `lots` | `float` | حجم |
| `open_price` / `close_price` | `float` | قیمت ورود / خروج |
| `stop_loss` / `take_profit` | `float` | قیمت SL / TP (اگر تنظیم نشده باشد 0) |
| `profit` | `float` | سود تحقق‌یافته (بدون swap/کمیسیون) |
| `swap` / `commision` | `float` | هزینه‌ها (به املای proto یعنی `commision` توجه کنید) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | زمان ورود / خروج |
| `magic_number` | `int` | شناسه Expert/magic |
| `comment` | `str` | توضیح سفارش |

---

## 🧱 enumهای مرتبط (از proto)

### `EnumOrderHistorySortType` — ورودی `sort_mode`

| ثابت | مقدار | معنی |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | بر اساس زمان باز شدن، صعودی |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | بر اساس زمان باز شدن، نزولی |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | بر اساس زمان بسته شدن، صعودی |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | بر اساس زمان بسته شدن، نزولی (پیش‌فرض) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | بر اساس شناسه تیکت، صعودی |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | بر اساس شناسه تیکت، نزولی |

> `order_type` همان enum `OpenedOrderType` (`OO_OP_*`) را مثل [opened_orders](opened_orders.md) به کار می‌برد.

---

## 🧩 نکات و راهنماها

* **پنجره را محدود کنید.** هر دو `from_time` و `to_time` را بفرستید؛ حذف آن‌ها صفحه پیش‌فرض کل تاریخچه را برمی‌گرداند.
* **`total_count` صفحه‌بندی را هدایت می‌کند.** این تعداد کامل تطابق است — تا وقتی `page_number * items_per_page < total_count` صفحه‌ها را حلقه کنید.
* **نتیجه خالص هر معامله** برابر است با `profit + swap + commision` (هزینه‌ها معمولاً منفی‌اند).
* **ردیف‌های موجودی/اعتبار.** مانند سفارش‌های باز، `OO_OP_BALANCE`/`OO_OP_CREDIT` می‌توانند ظاهر شوند — برای آمار معامله آن‌ها را رد کنید.
* **برای نسبت‌ها [trade_stats](../1. Account_Information/trade_stats.md) را ترجیح دهید.** ضریب سود، نرخ برد و افت سرمایه را برایتان حساب می‌کند؛ وقتی به ردیف‌های خام نیاز دارید از `orders_history` استفاده کنید.

---

## 🔗 نمونه‌های استفاده

### 1) ۳۰ روز اخیر — جدول معاملات بسته‌شده

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"{hist.total_count} سفارش بسته‌شده در {days} روز")
    for o in hist.orders_info[:20]:
        side = "خرید" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "فروش"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f}->{o.close_price:.5f}  خالص={net:+.2f}")
```

### 2) سود و زیان تحقق‌یافته و نرخ برد برای یک پنجره

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)} معامله | تحقق‌یافته {realized:+.2f} | نرخ برد {wr:.1f}%")
    return realized
```

### 3) پیمایش یک تاریخچه بلند

از `total_count` + `items_per_page` برای رفتن روی هر صفحه استفاده کنید.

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
    print(f"جمع‌آوری‌شده {len(out)} / {res.total_count} سفارش")
    return out
```

---

## ⚠️ دام‌ها

* **هزینه‌ها جدا هستند.** `profit` شامل `swap`/`commision` نیست — برای خالص واقعی آن‌ها را اضافه کنید.
* **برای نتیجه معنادار پنجره لازم است.** بدون `from_time`/`to_time` صفحه پیش‌فرض را می‌گیرید، نه «همه‌چیز».
* **مرز صفحه.** وقتی `total_count` را جمع کردید (یا صفحه‌ای خالی برگشت) متوقف شوید تا حلقه بی‌پایان پیش نیاید.
* **املای Proto:** `commision` (یک s).

---

## 🧪 پیشنهادهای آزمایش

* **پنجره معلوم.** روی حساب دمو با تاریخچه، `len(orders_info) <= total_count` و مهرهای زمانی داخل `[from_time, to_time]` قرار می‌گیرند.
* **رفت‌وبرگشت.** یک سفارش را باز و سپس ببندید، بعد پنجره‌ای که اکنون را پوشش می‌دهد پرس‌وجو کنید — تیکت با `close_time` و `profit` تحقق‌یافته ظاهر می‌شود.
* **صفحه‌بندی.** با `items_per_page` کوچک‌تر از `total_count`، صفحه‌های به‌هم‌پیوسته برابر مجموعه کامل بدون تکرار هستند.

---

## 📚 همچنین ببینید

* [سفارش‌های باز](opened_orders.md)
* [تیکت‌های سفارش باز](opened_orders_tickets.md)
* [آمار معاملات](../1. Account_Information/trade_stats.md)

* **بازگشت به:** [سفارش‌ها و تاریخچه — نمای کلی](Orders_History.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
