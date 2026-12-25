# آرڈرز کی تاریخ

> وقت کی حد، صفحہ بندی اور ترتیب کے موڈ کے ساتھ بند (تاریخی) آرڈرز — آپ کا ٹریڈ لاگ۔

**API معلومات:**

* **لو لیول API:** `MT4Account.orders_history(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload:** `OrdersHistoryData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** وقت کی کھڑکی میں بند آرڈرز کی فہرست، ہر ایک میں کھلنے/بند ہونے کی قیمت اور وقت اور حاصل شدہ منافع۔
* **آپ کو اس کی ضرورت کیوں ہے۔** رپورٹنگ، P/L تجزیہ، جیت کی شرح کے اعداد، حکمتِ عملی کی توثیق۔
* **کب استعمال کریں۔** سیشنز کے بعد، یا جب بھی آپ جانچیں کہ حقیقت میں کیا ہوا۔

---

## 🎯 مقصد

* تاریخ کی حد میں بند آرڈرز
* ہر آرڈر کی کھلنے/بند ہونے کی قیمت، کھلنے/بند ہونے کا وقت، حاصل شدہ منافع
* بڑی تاریخ کے لیے صفحہ بندی (`total_count`، `next_page_token`)
* ترتیب منتخب کریں

---

## طریقے کا دستخط

```python
async def orders_history(
    self,
    sort_mode: EnumOrderHistorySortType = EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time: Optional[datetime] = None,
    to_time: Optional[datetime] = None,
    page_number: Optional[int] = None,
    items_per_page: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام (اہم فیلڈز):**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // کھڑکی کا آغاز
  Timestamp input_to = 3;          // کھڑکی کا اختتام
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**Payload پیغام:**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // proto ہجے (ایک s)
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
  Timestamp close_time = 17;
  double close_price = 18;
  int64 account_login = 19;
  Timestamp expiration_time_utc = 20;
  Timestamp open_time_utc = 21;
  Timestamp close_time_utc = 22;
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | ترتیب؛ ڈیفالٹ `HISTORY_SORT_BY_CLOSE_TIME_DESC`۔ |
| `from_time` | datetime، اختیاری | کھڑکی کا آغاز (UTC)۔ |
| `to_time` | datetime، اختیاری | کھڑکی کا اختتام (UTC)۔ |
| `page_number` | int، اختیاری | صفر سے شروع صفحہ اشاریہ۔ |
| `items_per_page` | int، اختیاری | صفحے کا سائز۔ |
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست منسوخ کرنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `OrdersHistoryData`

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | اس صفحے کے بند آرڈرز |
| `total_count` | `int` | استفسار سے مماثل کل آرڈرز (تمام صفحات پر) |
| `next_page_token` | `str` | اگلے صفحے کا token/cursor (اگر token سے صفحہ بندی ہو) |

ہر `HistoryOrderInfo` (کھلے آرڈر کی ساخت میں بند ہونے کے فیلڈز شامل کرتا ہے):

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `ticket` | `int` | آرڈر ticket |
| `symbol` | `str` | سمبل |
| `order_type` | `OpenedOrderType` (`int`) | آپریشن (`OO_OP_*`) |
| `lots` | `float` | حجم |
| `open_price` / `close_price` | `float` | داخلے / اخراج کی قیمت |
| `stop_loss` / `take_profit` | `float` | SL / TP قیمت (سیٹ نہ ہو تو 0) |
| `profit` | `float` | حاصل شدہ منافع (swap/کمیشن کے بغیر) |
| `swap` / `commision` | `float` | لاگتیں (proto ہجے `commision` نوٹ کریں) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | داخلے / اخراج کا وقت |
| `magic_number` | `int` | Expert/magic شناخت |
| `comment` | `str` | آرڈر تبصرہ |

---

## 🧱 متعلقہ enums (proto سے)

### `EnumOrderHistorySortType` — ان پٹ `sort_mode`

| مستقل | قدر | معنی |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | کھلنے کے وقت کے مطابق، صعودی |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | کھلنے کے وقت کے مطابق، نزولی |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | بند ہونے کے وقت کے مطابق، صعودی |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | بند ہونے کے وقت کے مطابق، نزولی (ڈیفالٹ) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | ticket شناخت کے مطابق، صعودی |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | ticket شناخت کے مطابق، نزولی |

> `order_type` وہی `OpenedOrderType` (`OO_OP_*`) enum استعمال کرتا ہے جو [opened_orders](opened_orders.md) میں ہے۔

---

## 🧩 نوٹس اور تجاویز

* **کھڑکی محدود کریں۔** `from_time` اور `to_time` دونوں دیں؛ انہیں چھوڑنے پر تمام تاریخ کا ڈیفالٹ صفحہ واپس آتا ہے۔
* **`total_count` صفحہ بندی چلاتا ہے۔** یہ مکمل مماثلت کی گنتی ہے — جب تک `page_number * items_per_page < total_count` ہو صفحات پر لوپ کریں۔
* **ہر ٹریڈ کا خالص نتیجہ** `profit + swap + commision` ہے (لاگتیں عموماً منفی ہوتی ہیں)۔
* **بیلنس/کریڈٹ قطاریں۔** کھلے آرڈرز کی طرح `OO_OP_BALANCE`/`OO_OP_CREDIT` نظر آ سکتے ہیں — ٹریڈ اعداد کے لیے انہیں چھوڑ دیں۔
* **تناسب کے لیے [trade_stats](../1. Account_Information/trade_stats.md) کو ترجیح دیں۔** یہ profit factor، جیت کی شرح، ڈراڈاؤنز آپ کے لیے حساب کرتا ہے؛ خام قطاریں درکار ہوں تو `orders_history` استعمال کریں۔

---

## 🔗 استعمال کی مثالیں

### 1) پچھلے 30 دن — بند ٹریڈز کی جدول

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"{days} دن میں {hist.total_count} بند آرڈر")
    for o in hist.orders_info[:20]:
        side = "BUY" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "SELL"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f}->{o.close_price:.5f}  خالص={net:+.2f}")
```

### 2) ایک کھڑکی کے لیے حاصل شدہ P/L اور جیت کی شرح

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)} ٹریڈز | حاصل شدہ {realized:+.2f} | جیت کی شرح {wr:.1f}%")
    return realized
```

### 3) لمبی تاریخ کے صفحات سے گزریں

ہر صفحہ چلنے کے لیے `total_count` + `items_per_page` استعمال کریں۔

```python
from datetime import datetime, timedelta, timezone

async def all_history(account, days: int = 365, page_size: int = 100):
    end = datetime.now(timezone.utc)
    start = end - timedelta(days=days)
    out, page = [], 0
    while True:
        res = await account.orders_history(
            from_time=start, to_time=end,
            page_number=page, items_per_page=page_size,
        )
        out.extend(res.orders_info)
        if (page + 1) * page_size >= res.total_count or not res.orders_info:
            break
        page += 1
    print(f"جمع کیے گئے {len(out)} / {res.total_count} آرڈرز")
    return out
```

---

## ⚠️ عام غلطیاں

* **لاگتیں الگ ہیں۔** `profit` میں `swap`/`commision` شامل نہیں — حقیقی خالص کے لیے انہیں جمع کریں۔
* **بامعنی نتائج کے لیے کھڑکی درکار ہے۔** `from_time`/`to_time` کے بغیر آپ کو ڈیفالٹ صفحہ ملتا ہے، "سب کچھ" نہیں۔
* **صفحے کی حدود۔** جب `total_count` جمع ہو جائیں (یا کوئی صفحہ خالی آئے) تو رک جائیں تاکہ لامحدود لوپ نہ ہو۔
* **Proto ہجے:** `commision` (ایک s)۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **معلوم کھڑکی۔** تاریخ والے ڈیمو اکاؤنٹ پر `len(orders_info) <= total_count` اور ٹائم اسٹیمپس `[from_time, to_time]` کے اندر آتے ہیں۔
* **راؤنڈ ٹرپ۔** ایک آرڈر کھولیں پھر بند کریں، پھر اب کو ڈھانپنے والی کھڑکی استفسار کریں — ticket ایک `close_time` اور حاصل شدہ `profit` کے ساتھ نظر آتا ہے۔
* **صفحہ بندی۔** جب `items_per_page` `total_count` سے چھوٹا ہو، جوڑے گئے صفحات بغیر نقل کے مکمل سیٹ کے برابر ہوں۔

---

## 📚 یہ بھی دیکھیں

* [کھلے آرڈرز](opened_orders.md)
* [کھلے آرڈرز کے tickets](opened_orders_tickets.md)
* [ٹریڈ اعدادوشمار](../1. Account_Information/trade_stats.md)

* **واپس جائیں:** [آرڈرز اور تاریخ — جائزہ](Orders_History.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
