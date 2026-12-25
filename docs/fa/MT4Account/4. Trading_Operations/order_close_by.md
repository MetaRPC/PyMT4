# بستن با سفارش مقابل

> بستن یک سفارش با سفارش مقابل روی همان نماد — خنثی کردن یک پوشش ریسک در یک عملیات.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.order_close_by(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **Payload:** `OrderCloseByData`

## 💬 فقط نکات ضروری

* **چیست.** یک سفارش را با سفارشی در جهت مقابل روی همان نماد می‌بندد و آن‌ها را در برابر یکدیگر خنثی می‌کند.
* **چرا لازم است.** برای باز کردن یک پوشش ریسک (یک خرید و یک فروش روی همان نماد) در یک عملیات، به‌جای بستن جداگانه هر پا.
* **زمان استفاده.** وقتی سفارش‌های مقابل روی یک نماد دارید و می‌خواهید آن‌ها را خنثی کنید.

---

## 🎯 هدف

* بستن با سفارش مقابل میان دو تیکت مخالف
* خنثی کردن یک پوشش ریسک در یک فراخوانی
* گرفتن قیمت بستن / سود حاصل

---

## امضای متد

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**پیام Payload:**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `ticket_to_close` | `int` | تیکتی که باید بسته شود. |
| `opposite_ticket_closing_by` | `int` | تیکت جهت‌مقابل که برای بستن آن استفاده می‌شود. |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم شود. |

---

## ⬆️ خروجی — `OrderCloseByData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `close_price` | `float` | قیمتی که بستن با سفارش مقابل در آن تسویه شد |
| `profit` | `float` | سود تحقق‌یافته از این عملیات |
| `close_time` / `close_time_utc` | `datetime` | زمان بستن (سرور / UTC) |

---

## 🧩 نکات و راهنما

* **هر دو پا باید مقابل و هم‌نماد باشند.** یک BUY و یک SELL روی همان ابزار؛ بستن با سفارش مقابل آن‌ها را خنثی می‌کند.
* **ترتیب تیکت‌ها مهم است.** `ticket_to_close` همانی است که بسته می‌شود؛ `opposite_ticket_closing_by` سفارش مقابل است.
* **پشتیبانی کارگزار متفاوت است.** همه کارگزاران بستن با سفارش مقابل را اجازه نمی‌دهند (و پوشش ریسک باید مجاز باشد)؛ پیکربندی‌های پشتیبانی‌نشده استثنای `ApiExceptionMT4` ایجاد می‌کنند.
* **جایگزین:** اگر بستن با سفارش مقابل در دسترس نیست، هر پا را جداگانه با [order_close_delete](order_close_delete.md) ببندید.
* **بازار باید باز باشد** — نشست بسته استثنای `ERR_MARKET_CLOSED` (132) ایجاد می‌کند.

---

## 🔗 نمونه‌های استفاده

### 1) بستن یک سفارش با سفارش دیگر

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"بسته شد #{ticket} با #{opposite}: سود={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) خنثی کردن پوشش ریسک روی یک نماد

یک خرید و یک فروش روی همان نماد پیدا کنید و آن‌ها را در برابر یکدیگر ببندید.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"خنثی شد {symbol}: سود={res.profit:+.2f}")
        return res
    print(f"جفت مقابل روی {symbol} نیست")
```

---

## ⚠️ دام‌ها

* **باید یک جفت واقعاً مقابل باشد.** همان نماد، جهت‌های مقابل — وگرنه فراخوانی رد می‌شود.
* **پوشش ریسک ممکن است غیرفعال باشد.** کارگزارانی که پوشش ریسک (یا بستن با سفارش مقابل) را ممنوع می‌کنند استثنای `ApiExceptionMT4` ایجاد می‌کنند؛ به [order_close_delete](order_close_delete.md) برگردید.
* **بازار بسته.** روی نشست بسته استثنای `ERR_MARKET_CLOSED` (132) ایجاد می‌کند.
* **استثنا، نه کد.** در `try/except` بپیچید.

---

## 🧪 پیشنهادهای آزمایش

* **مسیر موفق (بازار باز، پوشش ریسک مجاز).** یک BUY و یک SELL ۰٫۰۱ روی یک نماد باز کنید، سپس `order_close_by` → هر دو از [opened_orders](../2. Orders_History/opened_orders.md) خارج می‌شوند.
* **پشتیبانی‌نشده.** روی کارگزار بدون پوشش ریسک، تأیید کنید فراخوانی استثنا ایجاد می‌کند و بی‌صدا هیچ کاری نمی‌کند.
* **فیلدهای نتیجه.** در موفقیت `close_price` و `close_time` پر می‌شوند.

---

## 📚 همچنین ببینید

* [ارسال سفارش](order_send.md)
* [بستن / حذف سفارش](order_close_delete.md)
* [ویرایش سفارش](order_modify.md)

* **بازگشت به:** [عملیات معاملاتی — نمای کلی](Trading_Operations.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
