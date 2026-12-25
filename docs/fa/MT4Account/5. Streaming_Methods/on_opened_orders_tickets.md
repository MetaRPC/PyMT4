# جریان تیکت سفارش‌های باز

> جریان دوره‌ای فهرست‌های زنده تیکت‌های باز — موقعیت‌ها و سفارش‌های معلق.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.on_opened_orders_tickets(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **محموله:** `OnOpenedOrdersTicketsData`

## 💬 فقط نکات ضروری

* **چیست.** یک ضربان سبک: هر `pull_interval_milliseconds` فهرست‌های فعلی تیکت موقعیت‌های باز و سفارش‌های معلق را می‌دهد.
* **چرا به آن نیاز دارید.** پایش ارزان «الان چه چیزی باز است؟» بدون کشیدن جزئیات کامل سفارش.
* **چه زمانی استفاده کنید.** تشخیص تغییر و زنده‌بودن. برای جزئیات کامل، وقتی چیزی تغییر کرد [opened_orders](../2. Orders_History/opened_orders.md) را بگیرید.

---

## 🎯 هدف

* فهرست‌های جداگانه تیکت موقعیت و سفارش معلق
* فاصله نمونه‌برداری سمت سرور
* محموله حداقلی برای حلقه‌های پایش

---

## امضای متد

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**پیام محموله:**

```protobuf
message OnOpenedOrdersTicketsData {
  repeated int32 position_tickets = 1;
  repeated int32 pending_order_tickets = 2;
  Timestamp server_time = 3;
  Timestamp server_time_utc = 4;
  string terminal_instance_guid_id = 5;
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | فاصله نمونه‌برداری سرور از فهرست تیکت‌ها. پیش‌فرض 500. |
| `cancellation_event` | asyncio.Event، اختیاری | برای توقف جریان آن را set کنید. |

---

## ⬆️ خروجی — مولد async از `OnOpenedOrdersTicketsData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | تیکت‌های موقعیت باز (سفارش بازار) |
| `pending_order_tickets` | `list[int]` | تیکت‌های سفارش معلق |
| `server_time` / `server_time_utc` | `datetime` | زمان نمونه (سرور / UTC) |

---

## 🧩 نکات و توصیه‌ها

* **موقعیت‌ها و سفارش‌های معلق اینجا جدا هستند** — برخلاف فراخوانی یک‌باره [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) که یک فهرست تخت برمی‌گرداند.
* **`pull_interval_milliseconds` را تنظیم کنید.** 500 ms واکنش‌پذیر است؛ برای استراتژی‌های کند آن را افزایش دهید (مثلاً 2000) تا ترافیک کمتر شود.
* **جزئیات را هنگام تغییر بگیرید.** وقتی مجموعه تیکت تغییر کرد، یک‌بار [opened_orders](../2. Orders_History/opened_orders.md) را فراخوانی کنید — جزئیات کامل را جریان نکنید.
* **همیشه یک `cancellation_event` بفرستید** و برای توقف `.set()` کنید — نگاه کنید به [مدیریت جریان gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **این ضربان حتی روی بازار بسته هم کار می‌کند** (وضعیت فعلی را نمونه می‌گیرد، نه تیک‌ها را).

---

## 🔗 نمونه‌های استفاده

### 1) ضربان تیکت‌های باز

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"موقعیت‌ها={list(ev.position_tickets)} معلق={list(ev.pending_order_tickets)}")
```

### 2) تشخیص موقعیت‌های بازشده / بسته‌شده

نمونه‌های پشت‌سرهم را مقایسه کنید و فقط هنگام تغییر اقدام کنید.

```python
import asyncio

async def watch_positions(account, stop: asyncio.Event):
    prev = set()
    cancel = asyncio.Event()
    async def pump():
        nonlocal prev
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            now = set(ev.position_tickets)
            if now != prev:
                print("بازشده:", now - prev, "بسته‌شده:", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3) واکنش وقتی سفارش معلق ظاهر می‌شود

```python
import asyncio

async def wait_for_pending(account, timeout=30):
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            if ev.pending_order_tickets:
                return list(ev.pending_order_tickets)
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return []
```

---

## ⚠️ دام‌ها

* **فقط شناسه‌ها.** اینجا قیمت/سود نیست — برای جزئیات [opened_orders](../2. Orders_History/opened_orders.md) را بگیرید.
* **بدون لغو = نشت منابع.** با یک `cancellation_event` که `.set()` می‌کنید متوقف کنید.
* **موازنه فاصله.** `pull_interval_milliseconds` خیلی کوچک پرگفت‌وگو است؛ خیلی بزرگ تأخیر دارد — مطابق نیاز تنظیم کنید.

---

## 🧪 پیشنهادهای آزمایش

* **سفارش‌های موجود.** با سفارش‌های باز، `position_tickets` با فراخوانی یک‌باره [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) هم‌خوان است.
* **تشخیص تغییر.** یک سفارش را باز کنید سپس ببندید و تأیید کنید اختلاف یک‌بار باز شدن و یک‌بار بسته شدن را گزارش می‌کند.
* **توقف تمیز.** `cancellation_event.set()` حلقه را بدون نشت task پایان می‌دهد.

---

## 📚 همچنین ببینید

* [تیکت سفارش‌های باز](../2. Orders_History/opened_orders_tickets.md)
* [جریان سود سفارش‌های باز](on_opened_orders_profit.md)
* [مدیریت جریان gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **بازگشت به:** [روش‌های جریانی — نمای کلی](Streaming_Methods.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
