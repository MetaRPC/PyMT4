# کھلے آرڈر منافع اسٹریم

> کھلے آرڈرز کا لائیو P/L ٹکر، ٹائمر پر بھیجا جاتا ہے — ساتھ اکاؤنٹ اسنیپ شاٹ۔

**API معلومات:**

* **لو لیول API:** `MT4Account.on_opened_orders_profit(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **پے لوڈ:** `OnOpenedOrdersProfitData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** ہر `timer_period_milliseconds` پر یہ ہر کھلے آرڈر کا موجودہ تیرتا P/L دیتا ہے۔
* **کیوں درکار ہے۔** پول کیے بغیر ریئل ٹائم تیرتا P/L — رسک ڈیش بورڈز، ٹریلنگ/خروج منطق۔
* **کب استعمال کریں۔** لائیو P/L مانیٹرنگ اور منافع ہدف کی خودکاریت۔ اسے `cancellation_event` سے چلائیں۔

---

## 🎯 مقصد

* فی آرڈر لائیو منافع
* بھیجنے کے وقفے کا کنٹرول
* ہر اپ ڈیٹ کے ساتھ اکاؤنٹ اسنیپ شاٹ

---

## طریقے کا دستخط

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست پیغام:**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**پے لوڈ پیغام:**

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

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | اپ ڈیٹس کتنی بار بھیجی جاتی ہیں۔ ڈیفالٹ 1000۔ |
| `cancellation_event` | asyncio.Event، اختیاری | stream روکنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `OnOpenedOrdersProfitData` کا async generator

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | ایونٹ گروپ |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | لائیو P/L والے کھلے آرڈرز |

ہر `OnOpenedOrdersProfitOrderInfo` میں `ticket`، `symbol`، `order_profit`، `lots`، `open_price`، `stop_loss`، `take_profit`، اور `type` (`SUB_ORDER_OPERATION_TYPE`) ہوتا ہے۔

---

## 🧱 متعلقہ enums (proto سے)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — فیلڈ `type`

| مستقل | قدر | معنی |
|----------|-------|---------|
| `OrderProfit` | 0 | منافع اپ ڈیٹ گروپ |
| `OrderUpdate` | 1 | آرڈر کی زندگی کے چکر میں تبدیلی |

### `SUB_ORDER_OPERATION_TYPE` — آرڈر `type`

| مستقل | قدر | معنی |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | مارکیٹ خرید |
| `SUB_OP_SELL` | 1 | مارکیٹ فروخت |
| `SUB_OP_BUYLIMIT` | 2 | خرید لمٹ |
| `SUB_OP_SELLLIMIT` | 3 | فروخت لمٹ |
| `SUB_OP_BUYSTOP` | 4 | خرید اسٹاپ |
| `SUB_OP_SELLSTOP` | 5 | فروخت اسٹاپ |

> رسائی `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` اور
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit` سے کریں۔

---

## 🧩 نوٹس اور تجاویز

* **منافع فیلڈ `order_profit` ہے** (ان آئٹمز پر `profit` نہیں)۔
* **ٹائمر سے چلتا ہے۔** اپ ڈیٹس `timer_period_milliseconds` پر آتی ہیں، ticks سے آزاد — اس لیے قیمت کی تبدیلیوں کے درمیان بھی P/L اپ ڈیٹس ملتی ہیں۔
* **[on_trade](on_trade.md) والا ہی آپریشن enum۔** آرڈر `type` `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) ہے۔
* **بند مارکیٹ پر کام کرتا ہے** (یہ موجودہ آرڈرز کی قدر ٹائمر پر دوبارہ لگاتا ہے)، اگرچہ قیمت کی تبدیلی کے بغیر P/L نہیں ہلے گا۔
* **ہمیشہ ایک `cancellation_event` دیں** اور روکنے کے لیے `.set()` کریں — دیکھیں [gRPC Stream کا انتظام](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)۔

---

## 🔗 استعمال کی مثالیں

### 1) فی آرڈر لائیو P/L

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) کل تیرتے نقصان پر الرٹ

جب مجموعی تیرتا P/L حد توڑے تو رکیں اور الرٹ دیں۔

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"تیرتا: {total:+.2f}")
        if total <= max_loss:
            print(f"[الرٹ] تیرتا {total:.2f} <= {max_loss} — رسک کم کریں!")
            cancel.set()
            break
```

### 3) منافع ہدف پر پہنچنے پر آرڈر بند کریں

stream دیکھیں اور منافع ہدف تک پہنچتے ہی ticket بند کر دیں۔

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} ہدف {target:.2f} پر پہنچا -> بند")
                cancel.set()
                return
```

---

## ⚠️ عام غلطیاں

* **فیلڈ `order_profit` ہے۔** `profit` نہیں — ایک عام `AttributeError`۔
* **منسوخی نہ ہو تو لیک۔** اپنے `.set()` کیے ہوئے `cancellation_event` سے روکیں۔
* **لوپ کے اندر عمل۔** stream کے اندر سے بند/ترمیم کرنا ٹھیک ہے، مگر ہر tick کا کام ہلکا رکھیں۔
* **خالی اکاؤنٹ۔** کچھ کھلا نہ ہو تو `opened_orders_with_profit_updated` خالی ہوتا ہے۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **کھلے آرڈرز کے ساتھ۔** ہر اپ ڈیٹ آپ کی کھلی tickets درج کرتی ہے؛ `order_profit` قیمت کے ساتھ بدلتا ہے۔
* **کل۔** جمع شدہ `order_profit` تقریباً [account_summary](../1. Account_Information/account_summary.md) کے `equity − balance` سے میل کھاتا ہے۔
* **صاف رکنا۔** `cancellation_event.set()` tasks لیک کیے بغیر لوپ ختم کرتا ہے۔

---

## 📚 یہ بھی دیکھیں

* [کھلے آرڈر ٹکٹس اسٹریم](on_opened_orders_tickets.md)
* [ٹریڈ ایونٹس اسٹریم](on_trade.md)
* [اکاؤنٹ خلاصہ](../1. Account_Information/account_summary.md)
* [gRPC Stream کا انتظام](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **واپس:** [اسٹریمنگ طریقے — جائزہ](Streaming_Methods.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
