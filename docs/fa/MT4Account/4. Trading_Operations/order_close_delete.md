# بستن / حذف سفارش

> بستن سفارش بازار (کامل یا جزئی) یا حذف سفارش معلق — یک فراخوانی برای هر دو.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.order_close_delete(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **Payload:** `OrderCloseDeleteData`

## 💬 فقط نکات ضروری

* **چیست.** یک سفارش بازار پرشده را (کامل یا جزئی) می‌بندد یا یک سفارش معلق در حال انتظار را برمی‌دارد — سرور بر اساس نوع سفارش عمل درست را انتخاب می‌کند.
* **چرا لازم است.** برای خروج از موقعیت‌ها، گرفتن سود جزئی، یا لغو سفارش‌های معلق.
* **زمان استفاده.** گرفتن سود/زیان، خروج پله‌ای، یا پاکسازی. `close` / `close_all` / `cancel_pendings` در MT4Sugar این متد را می‌پوشانند.

---

## 🎯 هدف

* بستن کامل یک سفارش بازار
* بستن جزئی یک سفارش بازار (ارسال `lots`)
* حذف یک سفارش معلق
* دانستن اینکه کدام عمل رخ داده از طریق `mode`

---

## امضای متد

```python
async def order_close_delete(
    self,
    order_ticket: int,
    lots: Optional[float] = None,
    closing_price: Optional[float] = None,
    slippage: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // حجم بستن جزئی؛ برای بستن کامل حذف شود
  double closing_price = 3;   // قیمت بستن بازار (اختیاری)
  int32 slippage = 4;
}
```

**پیام Payload:**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // کدام عمل رخ داده است
  string history_order_comment = 2;
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `order_ticket` | `int` | تیکتی که باید بسته یا حذف شود. |
| `lots` | float، اختیاری | لات‌هایی که باید بسته شوند (جزئی)؛ برای بستن کامل حذف شود. |
| `closing_price` | float، اختیاری | قیمت بستن برای سفارش‌های بازار. |
| `slippage` | int، اختیاری | حداکثر لغزش قیمت بر حسب پوینت. |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم شود. |

---

## ⬆️ خروجی — `OrderCloseDeleteData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | اینکه سفارش بازار بسته شده یا سفارش معلق حذف شده |
| `history_order_comment` | `str` | توضیح تاریخچه/بستن حاصل |

---

## 🧱 enumهای مرتبط (از proto)

### `OrderCloseDeleteMode` — فیلد `mode`

| ثابت | مقدار | معنا |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | یک سفارش بازار بسته شد |
| `OCD_PENDING_ORDER` | 1 | یک سفارش معلق حذف شد |

> دسترسی از طریق `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER`.

---

## 🧩 نکات و راهنما

* **یک فراخوانی، هر دو عمل.** شما بستن در برابر حذف را انتخاب نمی‌کنید — سرور بر اساس نوع سفارش این کار را انجام می‌دهد و آن را در `mode` گزارش می‌کند.
* **بستن جزئی.** `lots` کوچک‌تر از حجم سفارش بفرستید؛ باقی‌مانده به‌صورت تیکت جدا باز می‌ماند.
* **حذف معلق `lots` را نادیده می‌گیرد.** برای سفارش معلق کل آن برداشته می‌شود.
* **بازار باید باز باشد** تا سفارش بازار بسته شود — بازار تعطیل آخر هفته/بسته استثنای `ERR_MARKET_CLOSED` (132) ایجاد می‌کند.
* **خروج‌های گروهی.** برای بستن بسیاری از سفارش‌ها از `close_all` / `cancel_pendings` در MT4Sugar استفاده کنید و این متد را دستی حلقه نزنید.

---

## 🔗 نمونه‌های استفاده

### 1) بستن کامل یک سفارش

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "بازار بسته شد" if res.mode == 0 else "معلق حذف شد"
    print(f"#{ticket}: {kind}")
    return res
```

### 2) بستن جزئی (خروج پله‌ای)

نیمی از یک موقعیت را ببندید و بقیه را برای ادامه باز بگذارید.

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}: {half} لات بسته شد، بقیه باز ماند")
```

### 3) بستن همه چیز روی یک نماد

سفارش‌های باز را بگیرید، سپس هر تیکت منطبق را ببندید.

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"بسته شد #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} ناموفق: {e}")
```

---

## ⚠️ دام‌ها

* **بازار بسته.** بستن سفارش بازار وقتی نشست بسته است استثنای `ERR_MARKET_CLOSED` (132) ایجاد می‌کند — معمولاً هنوز می‌توان سفارش‌های معلق را حذف کرد.
* **محدودیت‌های بستن جزئی.** `lots` باید گام حجم نماد را رعایت کند و ≤ حجم سفارش باشد.
* **استثنا، نه کد.** شکست‌ها استثنای `ApiExceptionMT4` ایجاد می‌کنند؛ در `try/except` بپیچید.
* **از قبل بسته شده.** بستن تیکتی که دیگر وجود ندارد استثنا ایجاد می‌کند — در حلقه‌های پاکسازی آن را تحمل کنید.

---

## 🧪 پیشنهادهای آزمایش

* **رفت‌وبرگشت (بازار باز).** [order_send](order_send.md) سپس `order_close_delete` → `mode == OCD_MARKET_ORDER`؛ تیکت از [opened_orders](../2. Orders_History/opened_orders.md) خارج می‌شود.
* **حذف معلق.** یک سفارش معلق بگذارید و آن را حذف کنید → `mode == OCD_PENDING_ORDER`.
* **جزئی.** بخشی از یک موقعیت ۰٫۰۲ را ببندید و تأیید کنید باقی‌مانده ۰٫۰۱ باز می‌ماند.

---

## 📚 همچنین ببینید

* [ارسال سفارش](order_send.md)
* [ویرایش سفارش](order_modify.md)
* [بستن با سفارش مقابل](order_close_by.md)

* **بازگشت به:** [عملیات معاملاتی — نمای کلی](Trading_Operations.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
