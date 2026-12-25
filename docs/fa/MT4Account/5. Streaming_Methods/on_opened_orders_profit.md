# جریان سود سفارش‌های باز

> نمایشگر زنده سود/زیان سفارش‌های باز که روی تایمر ارسال می‌شود — به‌علاوه تصویر لحظه‌ای حساب.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.on_opened_orders_profit(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **محموله:** `OnOpenedOrdersProfitData`

## 💬 فقط نکات ضروری

* **چیست.** هر `timer_period_milliseconds` سود/زیان شناور فعلی هر سفارش باز را می‌دهد.
* **چرا به آن نیاز دارید.** سود/زیان شناور بلادرنگ بدون پرس‌وجوی دوره‌ای — داشبوردهای ریسک، منطق حد ضرر متحرک/خروج.
* **چه زمانی استفاده کنید.** پایش زنده سود/زیان و خودکارسازی هدف سود. آن را با یک `cancellation_event` هدایت کنید.

---

## 🎯 هدف

* سود زنده هر سفارش
* کنترل فاصله ارسال
* تصویر لحظه‌ای حساب همراه هر به‌روزرسانی

---

## امضای متد

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**پیام محموله:**

```protobuf
message OnOpenedOrdersProfitData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  repeated OnOpenedOrdersProfitOrderInfo opened_orders_with_profit_updated = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnOpenedOrdersProfitOrderInfo {
  int32 ticket = 2;
  double lots = 6;
  double open_price = 8;
  double order_profit = 10;
  double stop_loss = 11;
  string symbol = 13;
  double take_profit = 14;
  SUB_ORDER_OPERATION_TYPE type = 15;
  // ... index, comment, commission, expiration, magic_number, open_time, swap
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | فاصله ارسال به‌روزرسانی‌ها. پیش‌فرض 1000. |
| `cancellation_event` | asyncio.Event، اختیاری | برای توقف جریان آن را set کنید. |

---

## ⬆️ خروجی — مولد async از `OnOpenedOrdersProfitData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | گروه رویداد |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | سفارش‌های باز با سود/زیان زنده |

هر `OnOpenedOrdersProfitOrderInfo` شامل `ticket`، `symbol`، `order_profit`، `lots`، `open_price`، `stop_loss`، `take_profit` و `type` (`SUB_ORDER_OPERATION_TYPE`) است.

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit`.

---

## 🧩 نکات و توصیه‌ها

* **فیلد سود `order_profit` است** (نه `profit`) روی این اقلام.
* **مبتنی بر تایمر.** به‌روزرسانی‌ها روی `timer_period_milliseconds` می‌رسند، مستقل از تیک‌ها — بنابراین حتی بین تغییرات قیمت هم به‌روزرسانی سود/زیان می‌گیرید.
* **همان enum عملیات [on_trade](on_trade.md).** `type` سفارش `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) است.
* **روی بازار بسته هم کار می‌کند** (سفارش‌های فعلی را روی تایمر دوباره ارزش‌گذاری می‌کند)، هرچند بدون تغییر قیمت سود/زیان جابه‌جا نمی‌شود.
* **همیشه یک `cancellation_event` بفرستید** و برای توقف `.set()` کنید — نگاه کنید به [مدیریت جریان gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 نمونه‌های استفاده

### 1) سود/زیان زنده هر سفارش

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) هشدار روی مجموع زیان شناور

وقتی مجموع سود/زیان شناور از حد عبور کند، متوقف شوید و هشدار دهید.

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"شناور: {total:+.2f}")
        if total <= max_loss:
            print(f"[هشدار] شناور {total:.2f} <= {max_loss} — ریسک را کم کنید!")
            cancel.set()
            break
```

### 3) بستن سفارش وقتی به هدف سود می‌رسد

جریان را پایش کنید و تیکت را وقتی سودش به هدف رسید ببندید.

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} به {target:.2f} رسید -> بسته شد")
                cancel.set()
                return
```

---

## ⚠️ دام‌ها

* **فیلد `order_profit` است.** نه `profit` — یک `AttributeError` رایج.
* **بدون لغو = نشت منابع.** با یک `cancellation_event` که `.set()` می‌کنید متوقف کنید.
* **اقدام داخل حلقه.** بستن/تغییر از داخل جریان اشکالی ندارد، اما کار هر تیک را سبک نگه دارید.
* **حساب خالی.** وقتی چیزی باز نباشد، `opened_orders_with_profit_updated` خالی است.

---

## 🧪 پیشنهادهای آزمایش

* **با سفارش‌های باز.** هر به‌روزرسانی تیکت‌های باز شما را فهرست می‌کند؛ `order_profit` با قیمت جابه‌جا می‌شود.
* **مجموع.** جمع `order_profit` تقریباً با `equity − balance` از [account_summary](../1. Account_Information/account_summary.md) هم‌خوان است.
* **توقف تمیز.** `cancellation_event.set()` حلقه را بدون نشت task پایان می‌دهد.

---

## 📚 همچنین ببینید

* [جریان تیکت سفارش‌های باز](on_opened_orders_tickets.md)
* [جریان رویدادهای معامله](on_trade.md)
* [خلاصه حساب](../1. Account_Information/account_summary.md)
* [مدیریت جریان gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **بازگشت به:** [روش‌های جریانی — نمای کلی](Streaming_Methods.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
