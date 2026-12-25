# تیکت‌های سفارش باز

> فقط شماره تیکت سفارش‌های باز فعلی — ارزان‌ترین راه برای بررسی دوره‌ای «اکنون چه چیزی باز است».

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.opened_orders_tickets(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload:** `OpenedOrdersTicketsData`

## 💬 فقط نکات ضروری

* **چیست.** یک فهرست تخت از شماره تیکت‌های باز — بدون قیمت، بدون سود، فقط شناسه‌ها.
* **چرا به آن نیاز دارید.** بار حداقلی برای بررسی‌های پرتکرار «چیزی باز است / تغییر کرد؟».
* **چه زمانی استفاده کنید.** حلقه‌های بررسی دوره‌ای. وقتی به جزئیات واقعی نیاز دارید، [opened_orders](opened_orders.md) را فراخوانی کنید.

---

## 🎯 هدف

* بار حداقلی — فقط شناسه تیکت‌ها
* فراخوانی ارزان در حلقه فشرده
* همراه با [opened_orders](opened_orders.md) تا جزئیات فقط وقتی چیزی تغییر کرده گرفته شود

---

## امضای متد

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**پیام Payload:**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // تیکت سفارش‌های باز (بازار + معلق)
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم کنید. |

---

## ⬆️ خروجی — `OpenedOrdersTicketsData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `tickets` | `list[int]` | شماره تیکت همه سفارش‌های باز (بازار + معلق) |

---

## 🧩 نکات و راهنماها

* **یک فهرست تخت.** برخلاف استریم [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) (که موقعیت‌ها را از معلق جدا می‌کند)، این متد یک فهرست واحد `tickets` برمی‌گرداند که هر دو را پوشش می‌دهد.
* **عملیات مجموعه به کارتان می‌آید.** به `set` تبدیل کنید تا با بررسی دوره‌ای قبلی مقایسه شود و ببینید چه چیزی باز یا بسته شده است.
* **جزئیات را فقط هنگام تغییر بگیرید.** این را به‌صورت دوره‌ای بررسی کنید؛ وقتی مجموعه عوض شد، یک بار [opened_orders](opened_orders.md) را فراخوانی کنید تا جزئیات جدید را بگیرید — بسیار ارزان‌تر از گرفتن جزئیات کامل در هر تیک.

---

## 🔗 نمونه‌های استفاده

### 1) چیزی باز است؟

یک بررسی یک‌خطی برای زنده بودن / مواجهه.

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) تشخیص باز / بسته شدن بین بررسی‌های دوره‌ای

دو تصویر لحظه‌ای را مقایسه کنید تا فقط وقتی مجموعه سفارش‌های باز تغییر کرد واکنش نشان دهید.

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("بازشده:", sorted(opened))
        if closed:
            print("بسته‌شده:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) بررسی دوره‌ای ارزان، گرفتن جزئیات هنگام تغییر

جزئیات کامل سفارش را فقط وقتی مجموعه تیکت واقعاً تغییر کرد بگیرید.

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # یک فراخوانی جزئیات، فقط وقتی لازم است
        print(f"اکنون {len(details.order_infos)} سفارش باز")
        return now, details
    return now, None
```

---

## ⚠️ دام‌ها

* **فقط شناسه‌ها.** اینجا قیمت، SL/TP یا سود نیست — از این فراخوانی به‌تنهایی برای تصمیم ریسک استفاده نکنید.
* **بازار + معلق مخلوط.** فهرست نمی‌گوید کدام تیکت‌ها پر شده‌اند و کدام در انتظارند؛ برای آن از [opened_orders](opened_orders.md) استفاده کنید.
* **وقتی موقعیتی نیست خالی است.** هیچ سفارش بازی نیست → فهرست `tickets` خالی.

---

## 🧪 پیشنهادهای آزمایش

* **حساب بدون موقعیت.** `tickets` خالی است.
* **پس از باز کردن یک سفارش.** تیکت جدید در `tickets` ظاهر می‌شود و با تیکت برگشتی از [order_send](../4. Trading_Operations/order_send.md) یکی است.
* **منطق مقایسه.** یک سفارش را در دو بررسی دوره‌ای باز و سپس ببندید و بررسی کنید آشکارساز تغییر آن را یک بار به‌عنوان بازشده و یک بار به‌عنوان بسته‌شده گزارش کند.

---

## 📚 همچنین ببینید

* [سفارش‌های باز](opened_orders.md)
* [تاریخچه سفارش‌ها](orders_history.md)
* [تیکت‌های سفارش باز (استریم)](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **بازگشت به:** [سفارش‌ها و تاریخچه — نمای کلی](Orders_History.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
