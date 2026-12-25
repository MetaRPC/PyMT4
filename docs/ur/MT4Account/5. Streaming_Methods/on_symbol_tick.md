# سمبل ٹک اسٹریم

> ایک یا زیادہ سمبلز کے tick (bid/ask) اپ ڈیٹس کا لائیو async stream۔

**API معلومات:**

* **لو لیول API:** `MT4Account.on_symbol_tick(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **پے لوڈ:** `OnSymbolTickData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** ایک async generator جو سبسکرائب شدہ سمبل کی قیمت بدلتے ہی ایک tick دیتا ہے۔
* **کیوں درکار ہے۔** [quote](../3. Symbols_Quotes/quote.md) کو پول کرنے کے بجائے ریئل ٹائم میں قیمت پر ردعمل دینے کے لیے۔
* **کب استعمال کریں۔** لائیو حکمتِ عملیاں، ڈیش بورڈز، spread/قیمت مانیٹرز۔ اسے ہمیشہ `cancellation_event` سے چلائیں۔

---

## 🎯 مقصد

* ہر سمبل کا لائیو bid/ask
* ایک stream میں کئی سمبلز کی سبسکرپشن
* cancellation event سے صاف رکنا

---

## طریقے کا دستخط

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست پیغام:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**پے لوڈ پیغام:**

```protobuf
message OnSymbolTickData {
  OnSymbolMqlTickInfo symbol_tick = 1;
  string terminal_instance_guid_id = 2;
}

message OnSymbolMqlTickInfo {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double bid = 3;
  double ask = 4;
  double last = 5;
  uint64 volume = 6;
  int64 time_msc = 7;
  int64 time_msc_utc = 8;
  string symbol = 9;
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `symbols` | `list[str]` | وہ سمبلز جن کی سبسکرپشن لینی ہے۔ |
| `cancellation_event` | asyncio.Event، اختیاری | stream روکنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `OnSymbolTickData` کا async generator

ہر آئٹم میں `symbol_tick` (`OnSymbolMqlTickInfo`) ہوتا ہے:

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `symbol` | `str` | سمبل |
| `bid` / `ask` | `float` | موجودہ bid / ask |
| `last` | `float` | آخری قیمت (اگر فراہم ہو) |
| `volume` | `int` | Tick والیوم |
| `time` / `time_utc` | `datetime` | Tick کا وقت (سرور / UTC) |

---

## 🧩 نوٹس اور تجاویز

* **`async for` سے استعمال کریں۔** ہر تکرار سبسکرائب شدہ سمبلز میں سے کسی ایک کا ایک tick ہے — انہیں الگ کرنے کے لیے `tick.symbol` دیکھیں۔
* **ہمیشہ ایک `cancellation_event` دیں** اور صاف رکنے کے لیے `.set()` کریں، ورنہ stream (اور اس کا دوبارہ کنکشن لوپ) چلتا رہتا ہے — دیکھیں [gRPC Stream کا انتظام](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)۔
* **خودکار دوبارہ کنکشن۔** عارضی gRPC منقطع ہونے پر اندرونی طور پر دوبارہ کوشش ہوتی ہے؛ دوبارہ کنکشن کے بعد بھی آپ کا `async for` دیتا رہتا ہے۔
* **بند مارکیٹ پر ticks نہیں۔** ہفتے کے آخر/تعطیلات پر stream کھلا رہتا ہے مگر کچھ نہیں دیتا — timeout استعمال کریں تاکہ ہمیشہ کے لیے بلاک نہ ہوں۔
* **ایک بار کی قیمت کے لیے** [quote](../3. Symbols_Quotes/quote.md) استعمال کریں؛ ایک ساتھ کئی کے لیے [quote_many](../3. Symbols_Quotes/quote_many.md)۔

---

## 🔗 استعمال کی مثالیں

### 1) N ticks stream کر کے رکیں

```python
import asyncio

async def first_ticks(account, symbol="EURUSD", n=5):
    cancel = asyncio.Event()
    count = 0
    async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
        t = td.symbol_tick
        print(f"{t.symbol}: bid={t.bid:.5f} ask={t.ask:.5f}")
        count += 1
        if count >= n:
            cancel.set()
            break
```

### 2) ہر سمبل کی تازہ ترین قیمت رکھیں

ایک لائیو اسنیپ شاٹ dict رکھیں جسے کہیں اور سے پڑھا جا سکے۔

```python
import asyncio

async def live_prices(account, symbols, stop: asyncio.Event):
    latest = {}
    cancel = asyncio.Event()
    async def pump():
        async for td in account.on_symbol_tick(symbols, cancellation_event=cancel):
            t = td.symbol_tick
            latest[t.symbol] = (t.bid, t.ask)
    task = asyncio.create_task(pump())
    await stop.wait()          # کال کرنے والے کے رکنے کا اشارہ آنے تک چلائیں
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) قیمت کی سطح پر الرٹ

ہدف پورا ہوتے ہی stream روک دیں۔

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} ہدف {target} پر پہنچ گیا (bid={bid:.5f})")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ عام غلطیاں

* **منسوخی نہ ہو تو لیک۔** اگر آپ `cancellation_event` سیٹ نہ کریں تو stream اور اس کا دوبارہ کنکشن لوپ ہمیشہ چلتے رہتے ہیں۔
* **خاموش مارکیٹ پر بلاک ہونا۔** بند سیشنز ticks نہیں دیتے — استعمال کو `asyncio.wait_for`/`asyncio.timeout` میں لپیٹیں۔
* **ہر tick کا کام تیز ہونا چاہیے۔** لوپ کے اندر بھاری پروسیسنگ stream کو پیچھے چھوڑ دیتی ہے — queue/task پر منتقل کریں۔
* **سمبلز الگ کریں۔** کئی سمبلز ہوں تو ہمیشہ `tick.symbol` پر شاخ بنائیں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **مارکیٹ کھلی ہو۔** زیادہ لین دین والے سمبل کی سبسکرپشن ایک سیکنڈ کے اندر ticks دیتی ہے؛ `ask >= bid`۔
* **صاف رکنا۔** `cancellation_event.set()` کے بعد `async for` فوراً نکلتا ہے اور tasks لیک نہیں ہوتے۔
* **timeout کا راستہ۔** بند مارکیٹ پر `wait_for(..., timeout=5)` لٹکنے کے بجائے واپس آتا یا exception اٹھاتا ہے۔

---

## 📚 یہ بھی دیکھیں

* [کوٹ](../3. Symbols_Quotes/quote.md)
* [ٹریڈ ایونٹس اسٹریم](on_trade.md)
* [gRPC Stream کا انتظام](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **واپس:** [اسٹریمنگ طریقے — جائزہ](Streaming_Methods.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
