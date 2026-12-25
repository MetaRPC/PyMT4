# کھلے آرڈرز

> آپ کی منتخب ترتیب میں، مکمل تفصیل کے ساتھ ہر فی الحال کھلا آرڈر (مارکیٹ **اور** پینڈنگ)۔

**API معلومات:**

* **لو لیول API:** `MT4Account.opened_orders(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload:** `OpenedOrdersData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** اکاؤنٹ پر زندہ آرڈرز کی مکمل فہرست — مارکیٹ پوزیشنز اور منتظر پینڈنگ آرڈرز — ہر ایک میں قیمت، SL/TP، منافع، magic اور اوقات۔
* **آپ کو اس کی ضرورت کیوں ہے۔** موجودہ ایکسپوژر دیکھنے، سنبھالنے یا بند کرنے کے لیے۔
* **کب استعمال کریں۔** جب بھی آرڈر کی تفصیل درکار ہو۔ اگر صرف ticket نمبر چاہییں تو [opened_orders_tickets](opened_orders_tickets.md) استعمال کریں (سستا)۔

---

## 🎯 مقصد

* ایک کال میں تمام کھلے مارکیٹ اور پینڈنگ آرڈرز
* ہر آرڈر کی مکمل تفصیل (قیمت، SL/TP، منافع، swap، magic)
* ترتیب منتخب کریں
* اپنے کوڈ میں symbol / magic / سمت سے فلٹر کریں

---

## طریقے کا دستخط

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**Payload پیغام:**

```protobuf
message OpenedOrdersData {
  repeated OpenedOrderInfo order_infos = 1;
}

message OpenedOrderInfo {
  string comment = 1;
  double commision = 2;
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
  int64 account_login = 17;
  Timestamp expiration_time_utc = 18;
  Timestamp open_time_utc = 19;
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | ترتیب؛ ڈیفالٹ `SORT_BY_OPEN_TIME_ASC`۔ |
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست منسوخ کرنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `OpenedOrdersData`

`order_infos` — `OpenedOrderInfo` کی فہرست:

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `ticket` | `int` | آرڈر ticket |
| `symbol` | `str` | سمبل |
| `order_type` | `OpenedOrderType` (`int`) | آپریشن (`OO_OP_*`) |
| `lots` | `float` | حجم |
| `open_price` | `float` | کھلنے / پینڈنگ قیمت |
| `stop_loss` / `take_profit` | `float` | SL / TP قیمت (سیٹ نہ ہو تو 0) |
| `profit` | `float` | موجودہ فلوٹنگ منافع |
| `swap` / `commision` | `float` | Swap / کمیشن (proto ہجے `commision` نوٹ کریں) |
| `magic_number` | `int` | Expert/magic شناخت |
| `comment` | `str` | آرڈر تبصرہ |
| `open_time` / `_utc` | `datetime` | کھلنے کا وقت (سرور / UTC) |
| `expiration_time` / `_utc` | `datetime` | پینڈنگ آرڈر کی میعاد |

---

## 🧱 متعلقہ enums (proto سے)

### `EnumOpenedOrderSortType` — ان پٹ `sort_mode`

| مستقل | قدر | معنی |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | کھلنے کے وقت کے مطابق، صعودی |
| `SORT_BY_OPEN_TIME_DESC` | 1 | کھلنے کے وقت کے مطابق، نزولی |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | ticket شناخت کے مطابق، صعودی |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | ticket شناخت کے مطابق، نزولی |

### `OpenedOrderType` — فیلڈ `order_type`

| مستقل | قدر | معنی |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | مارکیٹ خرید |
| `OO_OP_SELL` | 1 | مارکیٹ فروخت |
| `OO_OP_BUYLIMIT` | 2 | خرید لمٹ (پینڈنگ) |
| `OO_OP_SELLLIMIT` | 3 | فروخت لمٹ (پینڈنگ) |
| `OO_OP_BUYSTOP` | 4 | خرید اسٹاپ (پینڈنگ) |
| `OO_OP_SELLSTOP` | 5 | فروخت اسٹاپ (پینڈنگ) |
| `OO_OP_BALANCE` | 6 | بیلنس ریکارڈ (قابلِ تجارت نہیں) |
| `OO_OP_CREDIT` | 7 | کریڈٹ ریکارڈ (قابلِ تجارت نہیں) |

> Python میں اقدار `account_helper_pb2.OpenedOrderType.OO_OP_BUY` کے ذریعے حاصل کریں۔

---

## 🧩 نوٹس اور تجاویز

* **مارکیٹ اور پینڈنگ ایک ہی فہرست میں۔** `order_type` انہیں الگ کرتا ہے: `OO_OP_BUY`/`OO_OP_SELL` بھرے ہوئے مارکیٹ آرڈرز ہیں؛ `*LIMIT`/`*STOP` اقسام منتظر پینڈنگ آرڈرز ہیں۔
* **خرید بمقابلہ فروخت سمت۔** خرید سمت = `OO_OP_BUY`، `OO_OP_BUYLIMIT`، `OO_OP_BUYSTOP`؛ طاق اقدار (1، 3، 5) فروخت سمت ہیں۔
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** حساب کتاب کے ریکارڈ ہیں، قابلِ تجارت آرڈرز نہیں — ایکسپوژر جمع کرتے وقت انہیں چھوڑ دیں۔
* **`profit` فلوٹنگ ہے** اور اس میں `swap`/`commision` شامل نہیں؛ حقیقی کیری لاگت کے لیے انہیں جمع کریں۔
* **Proto ہجے:** کمیشن فیلڈ `commision` ہے (ایک s) — اسے جوں کا توں استعمال کریں۔
* **ہلکا متبادل:** [opened_orders_tickets](opened_orders_tickets.md) تیز پولنگ کے لیے صرف ticket نمبر واپس کرتا ہے۔

---

## 🔗 استعمال کی مثالیں

### 1) کھلے آرڈرز کی جدول

فی الحال کھلی ہر چیز کا پڑھنے کے قابل اسنیپ شاٹ پرنٹ کریں۔

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "BUY",   ah.OpenedOrderType.OO_OP_SELL: "SELL",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "BUY LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "SELL LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "BUY STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "SELL STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'ٹکٹ':>10} {'سمبل':<8} {'قسم':<10} {'لاٹس':>6} {'قیمت':>10} {'منافع':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"کل فلوٹنگ: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) صرف میرے بوٹ کے آرڈرز

کسی حکمتِ عملی نے جو آرڈرز کھولے انہیں الگ کرنے کے لیے `magic_number` سے فلٹر کریں۔

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}: {len(mine)} آرڈر، خالص {floating:+.2f}")
    return mine
```

### 3) ہر سمبل پر خالص ایکسپوژر

اپنا حقیقی سمتی ایکسپوژر دیکھنے کے لیے ہر سمبل پر نشان زد لاٹس جمع کریں (صرف مارکیٹ آرڈرز)۔

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah
from collections import defaultdict

BUY  = {ah.OpenedOrderType.OO_OP_BUY}
SELL = {ah.OpenedOrderType.OO_OP_SELL}

async def net_exposure(account):
    data = await account.opened_orders()
    net = defaultdict(float)
    for o in data.order_infos:
        if o.order_type in BUY:
            net[o.symbol] += o.lots
        elif o.order_type in SELL:
            net[o.symbol] -= o.lots
    for sym, lots in sorted(net.items()):
        side = "لانگ" if lots > 0 else "شارٹ" if lots < 0 else "فلیٹ"
        print(f"{sym:<8} {lots:+.2f} لاٹس ({side})")
    return dict(net)
```

---

## ⚠️ عام غلطیاں

* **پینڈنگ آرڈرز میں ابھی منافع نہیں۔** `*LIMIT`/`*STOP` آرڈر بھرا نہیں ہوتا — اس کا `profit` 0 ہوتا ہے؛ اسے ایکسپوژر نہ گنیں۔
* **بیلنس/کریڈٹ قطاریں چھوڑ دیں۔** `OO_OP_BALANCE` / `OO_OP_CREDIT` یہاں نظر آتے ہیں مگر یہ ٹریڈز نہیں — لاٹس/ایکسپوژر کے حساب سے انہیں خارج کریں۔
* **SL/TP کا 0 مطلب "سیٹ نہیں"**، صفر قیمت نہیں۔
* **اسنیپ شاٹ۔** فہرست کال کے لمحے کی حالت دکھاتی ہے؛ تبدیلیوں پر لائیو ردعمل کے لیے [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) استعمال کریں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **فلیٹ اکاؤنٹ۔** `order_infos` خالی ہے؛ جدول بغیر خرابی کے صفر کل پرنٹ کرتا ہے۔
* **مارکیٹ آرڈر کھلا ہو۔** نیا ticket `order_type == OO_OP_BUY`/`OO_OP_SELL` اور معقول `open_price` کے ساتھ نظر آتا ہے۔
* **Magic فلٹر۔** مختلف magic کے ساتھ دو آرڈرز کھولیں اور تصدیق کریں کہ `my_orders()` صرف مماثل آرڈر واپس کرتا ہے۔

---

## 📚 یہ بھی دیکھیں

* [کھلے آرڈرز کے tickets](opened_orders_tickets.md)
* [آرڈرز کی تاریخ](orders_history.md)
* [آرڈر بھیجنا](../4. Trading_Operations/order_send.md)

* **واپس جائیں:** [آرڈرز اور تاریخ — جائزہ](Orders_History.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
