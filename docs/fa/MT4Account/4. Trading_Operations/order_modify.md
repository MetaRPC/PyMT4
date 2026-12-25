# ویرایش سفارش

> تغییر SL، TP، قیمت معلق یا زمان انقضای یک سفارش موجود.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.order_modify(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **Payload:** `OrderModifyData`

## 💬 فقط نکات ضروری

* **چیست.** SL/TP (و برای سفارش‌های معلق، قیمت ورود / زمان انقضا) سفارشی را که از قبل وجود دارد به‌روز می‌کند.
* **چرا لازم است.** برای مدیریت سفارش‌های زنده بدون بستن آن‌ها — حد ضرر متحرک، سربه‌سر، قیمت‌گذاری دوباره سفارش‌های معلق.
* **زمان استفاده.** هر وقت حفاظت یا قیمت معلق را تنظیم می‌کنید. `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` در MT4Sugar این متد را می‌پوشانند.

---

## 🎯 هدف

* تغییر SL / TP روی یک سفارش زنده
* قیمت‌گذاری دوباره یک سفارش معلق
* به‌روزرسانی زمان انقضای یک سفارش معلق

---

## امضای متد

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // قیمت سفارش معلق
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (به‌علاوه new_expiration_utc)
}
```

**پیام Payload:**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `order_ticket` | `int` | تیکتی که باید ویرایش شود. |
| `new_price` | float، اختیاری | قیمت جدید سفارش معلق (برای سفارش‌های بازار پرشده نادیده گرفته می‌شود). |
| `new_stop_loss` | float، اختیاری | قیمت جدید SL. |
| `new_take_profit` | float، اختیاری | قیمت جدید TP. |
| `new_expiration` | datetime، اختیاری | زمان انقضای جدید (سفارش‌های معلق). |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم شود. |

---

## ⬆️ خروجی — `OrderModifyData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | اگر تغییر اعمال شده باشد True |

> در صورت شکست، فراخوانی استثنای `ApiExceptionMT4` ایجاد می‌کند — مثلاً `ERR_INVALID_STOPS` (130) وقتی SL/TP خیلی نزدیک باشد، یا `ERR_NO_RESULT`/`ERR_TRADE_MODIFY_DENIED` (145) وقتی چیزی تغییر نکرده یا سفارش خیلی نزدیک به بازار باشد.

---

## 🧩 نکات و راهنما

* **قیمت، نه پیپ.** `new_stop_loss` / `new_take_profit` قیمت‌های مطلق هستند — خودتان از پیپ تبدیل کنید (یا از `modify_sl_tp_by_pips` در MT4Sugar استفاده کنید).
* **فقط آنچه تغییر می‌کند را بفرستید.** فقط فیلدهایی را که می‌خواهید به‌روز شوند بدهید؛ بقیه را `None` بگذارید.
* **سطح استاپ‌ها را رعایت کنید.** SL/TP جدید باید دست‌کم `TradeStopsLevel` پوینت از قیمت فاصله داشته باشد ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)).
* **معلق در برابر بازار.** `new_price`/`new_expiration` فقط برای سفارش‌های معلق معنا دارند؛ برای سفارش‌های بازار پرشده، SL/TP را ویرایش کنید.
* **عمل بدون تغییر در بعضی کارگزاران خطاست.** ارسال دوباره مقادیر بدون تغییر ممکن است استثنا ایجاد کند و بی‌صدا موفق نشود — فقط وقتی چیزی واقعاً تغییر می‌کند فراخوانی کنید.

---

## 🔗 نمونه‌های استفاده

### 1) تنظیم SL و TP روی یک سفارش

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("ویرایش شد" if res.order_was_modified else "بدون تغییر")
    return res.order_was_modified
```

### 2) دنبال کردن حد ضرر (فقط جابه‌جایی SL)

با پیشروی قیمت، حد ضرر را روی یک خرید بالا ببرید — یک گام دنبال‌کردن.

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # برای یک BUY
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) قیمت‌گذاری دوباره یک سفارش معلق

یک BUY LIMIT در حال انتظار را به سطح جدید منتقل کنید.

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ دام‌ها

* **قیمت‌های مطلق.** SL/TP/قیمت، قیمت هستند نه فاصله — پیش از فراخوانی آن‌ها را محاسبه کنید.
* **حدهای خیلی نزدیک.** نقض `TradeStopsLevel` استثنای `ERR_INVALID_STOPS` (130) ایجاد می‌کند.
* **فراخوانی‌های بدون تغییر.** ارسال دوباره مقادیر یکسان ممکن است استثنا ایجاد کند (`ERR_TRADE_MODIFY_DENIED` 145 / بدون نتیجه) — در برابر آن محافظت کنید.
* **استثنا، نه کد.** شکست‌ها استثنای `ApiExceptionMT4` ایجاد می‌کنند؛ در `try/except` بپیچید.

---

## 🧪 پیشنهادهای آزمایش

* **مسیر موفق (بازار باز).** ویرایش SL/TP یک سفارش باز `order_was_modified == True` برمی‌گرداند و مقادیر جدید در [opened_orders](../2. Orders_History/opened_orders.md) دیده می‌شوند.
* **SL خیلی نزدیک.** حد ضرری داخل `TradeStopsLevel` استثنای `ERR_INVALID_STOPS` (130) ایجاد می‌کند.
* **بدون تغییر.** اعمال دوباره همان SL/TP یا False برمی‌گرداند یا استثنا ایجاد می‌کند — تأیید کنید کد شما هر دو را تحمل می‌کند.

---

## 📚 همچنین ببینید

* [ارسال سفارش](order_send.md)
* [بستن / حذف سفارش](order_close_delete.md)
* [سفارش‌های باز](../2. Orders_History/opened_orders.md)

* **بازگشت به:** [عملیات معاملاتی — نمای کلی](Trading_Operations.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
