# ٹریڈ ایونٹس اسٹریم

> ٹریڈ ایونٹس کا لائیو async stream — آرڈر کھلنا، اپ ڈیٹ ہونا اور ہٹایا جانا۔

**API معلومات:**

* **لو لیول API:** `MT4Account.on_trade(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **پے لوڈ:** `OnTradeData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** ایک async generator جو آرڈر کی زندگی کے چکر میں تبدیلی پر چلتا ہے — نیا، ترمیم شدہ، بند/ہٹایا گیا۔
* **کیوں درکار ہے۔** پول کرنے کے بجائے آرڈر کی سرگرمی پر فوراً ردعمل دینے کے لیے (مانیٹرز، کاپی بوٹس، ڈیش بورڈز)۔
* **کب استعمال کریں۔** آرڈرز کے گرد کوئی بھی ایونٹ پر مبنی منطق۔ اسے `cancellation_event` سے چلائیں۔

---

## 🎯 مقصد

* نئے / اپ ڈیٹ شدہ / ہٹائے گئے آرڈر ایونٹس
* فی آرڈر آپریشن قسم (`SUB_OP_*`)
* ایونٹ گروپ قسم (منافع بمقابلہ اپ ڈیٹ)
* ہر ایونٹ کے ساتھ اکاؤنٹ اسنیپ شاٹ

---

## طریقے کا دستخط

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست پیغام:**

```protobuf
message OnTradeRequest {}
```

**پے لوڈ پیغام:**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // ہر ایک میں previous / current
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

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event، اختیاری | stream روکنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `OnTradeData` کا async generator

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | ایونٹ گروپ (منافع بمقابلہ اپ ڈیٹ) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | نئے کھلے/رکھے گئے آرڈرز |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | تبدیل شدہ آرڈرز (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | بند / حذف شدہ آرڈرز |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | وہ آرڈرز جو تاریخ میں چلے گئے |

ہر `OnTradeOrderInfo` میں `ticket`، `symbol`، `lots`، `open_price`، `stop_loss`، `take_profit`، `order_profit`، اور `type` (`SUB_ORDER_OPERATION_TYPE`) ہوتا ہے۔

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate` سے کریں۔

---

## 🧩 نوٹس اور تجاویز

* **ہر ایونٹ میں چار خانے۔** `event_data` تبدیلیوں کو `new_orders`، `updated_orders`، `removed_orders`، `new_history_orders` میں بانٹتا ہے — جن کی ضرورت ہو انہیں دہرائیں۔
* **اپ ڈیٹس میں پہلے/بعد ہوتا ہے۔** ہر `updated_orders` آئٹم میں `.previous` اور `.current` ہوتے ہیں (دونوں `OnTradeOrderInfo`) — فرق نکال کر دیکھیں کہ بالکل کیا بدلا (مثلاً SL/TP)۔
* **آرڈر آپریشن enum ٹریڈنگ سے مختلف ہے۔** اسٹریمنگ `SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`) استعمال کرتی ہے، [order_send](../4. Trading_Operations/order_send.md) والا `OC_OP_*` نہیں — آپریشنز ایک جیسے، enum الگ۔
* **ہمیشہ ایک `cancellation_event` دیں** اور روکنے کے لیے `.set()` کریں — دیکھیں [gRPC Stream کا انتظام](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)۔
* **سرگرمی کے بغیر ایونٹس نہیں۔** اگر کچھ ٹریڈ نہ ہو تو کچھ نہیں آتا — جب خاموشی متوقع ہو تو timeout استعمال کریں۔

---

## 🔗 استعمال کی مثالیں

### 1) نئے آرڈرز لاگ کریں

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "BUY",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "SELL",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "BUY LIMIT",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "SELL LIMIT",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "BUY STOP",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "SELL STOP",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[نیا] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### 2) SL/TP تبدیلیاں دیکھیں

بالکل کیا بدلا یہ بتانے کے لیے `previous`/`current` جوڑا استعمال کریں۔

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[ترمیم] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### 3) کسی بھی بندش پر callback چلائیں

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

## ⚠️ عام غلطیاں

* **غلط enum۔** یہاں آرڈر آپریشنز `SUB_OP_*` ہیں، `OC_OP_*` نہیں — ملانے سے خاموشی سے میل نہیں کھاتے۔
* **منسوخی نہ ہو تو لیک۔** stream ہمیشہ اپنے `.set()` کیے ہوئے `cancellation_event` سے روکیں۔
* **خاموش ادوار۔** ٹریڈنگ سرگرمی نہیں → ایونٹس نہیں؛ ہمیشہ کے لیے بلاک نہ ہوں، timeout استعمال کریں۔
* **اپ ڈیٹس کو پہلے/بعد چاہیے۔** کیا بدلا یہ فرض کرنے کے بجائے `previous` بمقابلہ `current` کا موازنہ کریں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **مارکیٹ کھلی ہو۔** سبسکرپشن کے دوران 0.01 کا آرڈر کھولیں پھر بند کریں — پہلے `new_orders` میں، پھر `removed_orders` میں نظر آئے گا۔
* **ترمیم۔** کسی آرڈر کا SL بدلیں اور تصدیق کریں کہ وہ `updated_orders` میں مختلف `previous`/`current` کے ساتھ آتا ہے۔
* **صاف رکنا۔** `cancellation_event.set()` tasks لیک کیے بغیر `async for` ختم کرتا ہے۔

---

## 📚 یہ بھی دیکھیں

* [سمبل ٹک اسٹریم](on_symbol_tick.md)
* [کھلے آرڈر منافع اسٹریم](on_opened_orders_profit.md)
* [آرڈر بھیجنا](../4. Trading_Operations/order_send.md)
* [gRPC Stream کا انتظام](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **واپس:** [اسٹریمنگ طریقے — جائزہ](Streaming_Methods.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
