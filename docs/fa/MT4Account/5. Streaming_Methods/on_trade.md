# جریان رویدادهای معامله

> جریان async زنده از رویدادهای معامله — سفارش‌های بازشده، به‌روزشده و حذف‌شده.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.on_trade(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **محموله:** `OnTradeData`

## 💬 فقط نکات ضروری

* **چیست.** یک مولد async که هر وقت چرخه عمر سفارش تغییر کند فعال می‌شود — جدید، تغییریافته، بسته‌شده/حذف‌شده.
* **چرا به آن نیاز دارید.** برای واکنش فوری به فعالیت سفارش (پایشگرها، ربات‌های کپی، داشبوردها) به‌جای پرس‌وجوی دوره‌ای.
* **چه زمانی استفاده کنید.** هر منطق رویدادمحور پیرامون سفارش‌ها. آن را با یک `cancellation_event` هدایت کنید.

---

## 🎯 هدف

* رویدادهای سفارش جدید / به‌روزشده / حذف‌شده
* نوع عملیات هر سفارش (`SUB_OP_*`)
* نوع گروه رویداد (سود در برابر به‌روزرسانی)
* تصویر لحظه‌ای حساب همراه هر رویداد

---

## امضای متد

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message OnTradeRequest {}
```

**پیام محموله:**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // هر کدام previous / current دارد
  repeated OnTradeOrderInfo removed_orders = 3;
  repeated OnTradeOrderInfo new_history_orders = 4;
}

message OnTradeOrderInfo {
  int32 ticket = 2;
  double lots = 7;
  double open_price = 9;
  double order_profit = 11;
  double stop_loss = 12;
  string symbol = 14;
  double take_profit = 15;
  SUB_ORDER_OPERATION_TYPE type = 16;
  // ... index, is_history, comment, commission, magic_number, open_time, swap, close_price, close_time, account_login
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event، اختیاری | برای توقف جریان آن را set کنید. |

---

## ⬆️ خروجی — مولد async از `OnTradeData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | گروه رویداد (سود در برابر به‌روزرسانی) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | سفارش‌های تازه‌بازشده/ثبت‌شده |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | سفارش‌های تغییریافته (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | سفارش‌های بسته‌شده / حذف‌شده |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | سفارش‌هایی که به تاریخچه منتقل شدند |

هر `OnTradeOrderInfo` شامل `ticket`، `symbol`، `lots`، `open_price`، `stop_loss`، `take_profit`، `order_profit` و `type` (`SUB_ORDER_OPERATION_TYPE`) است.

---

## 🧱 enumهای مرتبط (از proto)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — فیلد `type`

| ثابت | مقدار | معنا |
|----------|-------|---------|
| `OrderProfit` | 0 | گروه به‌روزرسانی سود |
| `OrderUpdate` | 1 | تغییر چرخه عمر سفارش |

### `SUB_ORDER_OPERATION_TYPE` — `type` سفارش

| ثابت | مقدار | معنا |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | خرید بازار |
| `SUB_OP_SELL` | 1 | فروش بازار |
| `SUB_OP_BUYLIMIT` | 2 | خرید محدود |
| `SUB_OP_SELLLIMIT` | 3 | فروش محدود |
| `SUB_OP_BUYSTOP` | 4 | خرید توقف |
| `SUB_OP_SELLSTOP` | 5 | فروش توقف |

> دسترسی از طریق `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` و
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate`.

---

## 🧩 نکات و توصیه‌ها

* **چهار سطل در هر رویداد.** `event_data` تغییرات را به `new_orders`، `updated_orders`، `removed_orders`، `new_history_orders` تقسیم می‌کند — آن‌هایی را که برایتان مهم است پیمایش کنید.
* **به‌روزرسانی‌ها قبل/بعد را حمل می‌کنند.** هر مورد `updated_orders` دارای `.previous` و `.current` است (هر دو `OnTradeOrderInfo`) — آن‌ها را مقایسه کنید تا دقیقاً ببینید چه چیزی تغییر کرده (مثلاً SL/TP).
* **enum عملیات سفارش با معاملات فرق دارد.** جریان از `SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`) استفاده می‌کند، نه `OC_OP_*` که [order_send](../4. Trading_Operations/order_send.md) به‌کار می‌برد — همان عملیات، enum متفاوت.
* **همیشه یک `cancellation_event` بفرستید** و برای توقف `.set()` کنید — نگاه کنید به [مدیریت جریان gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **بدون فعالیت رویدادی نیست.** اگر چیزی معامله نشود، چیزی داده نمی‌شود — وقتی انتظار سکوت دارید از مهلت زمانی استفاده کنید.

---

## 🔗 نمونه‌های استفاده

### 1) ثبت سفارش‌های جدید

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "خرید",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "فروش",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "خرید محدود",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "فروش محدود",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "خرید توقف",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "فروش توقف",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[جدید] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### 2) پایش تغییرات SL/TP

از جفت `previous`/`current` استفاده کنید تا دقیقاً گزارش دهید چه چیزی جابه‌جا شده است.

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[تغییر] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### 3) اجرای callback روی هر بستن

```python
import asyncio

async def on_close(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_trade(cancellation_event=cancel):
            for o in ev.event_data.removed_orders:
                callback(o)
    task = asyncio.create_task(pump())
    await stop.wait()
    cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ دام‌ها

* **enum اشتباه.** عملیات سفارش اینجا `SUB_OP_*` است، نه `OC_OP_*` — مخلوط کردن آن‌ها بی‌صدا ناسازگار می‌شود.
* **بدون لغو = نشت منابع.** همیشه جریان را با یک `cancellation_event` که `.set()` می‌کنید متوقف کنید.
* **دوره‌های آرام.** بدون فعالیت معاملاتی → بدون رویداد؛ برای همیشه مسدود نشوید، از مهلت زمانی استفاده کنید.
* **به‌روزرسانی‌ها به قبل/بعد نیاز دارند.** `previous` را با `current` مقایسه کنید و فرض نکنید چه چیزی تغییر کرده است.

---

## 🧪 پیشنهادهای آزمایش

* **بازار باز.** هنگام اشتراک، یک سفارش 0.01 را باز کنید سپس ببندید — آن را در `new_orders` و سپس در `removed_orders` می‌بینید.
* **تغییر.** SL یک سفارش را عوض کنید و تأیید کنید در `updated_orders` با `previous`/`current` متفاوت ظاهر می‌شود.
* **توقف تمیز.** `cancellation_event.set()` حلقه `async for` را بدون نشت task پایان می‌دهد.

---

## 📚 همچنین ببینید

* [جریان تیک نماد](on_symbol_tick.md)
* [جریان سود سفارش‌های باز](on_opened_orders_profit.md)
* [ارسال سفارش](../4. Trading_Operations/order_send.md)
* [مدیریت جریان gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **بازگشت به:** [روش‌های جریانی — نمای کلی](Streaming_Methods.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
