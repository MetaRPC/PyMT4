# بث تيك الرمز

> بث async مباشر لتحديثات التيك (bid/ask) لرمز واحد أو أكثر.

**معلومات API:**

* **API بمستوى منخفض:** `MT4Account.on_symbol_tick(...)` (معرّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **الحمولة:** `OnSymbolTickData`

## 💬 الأساسيات فقط

* **ما هي.** مولّد async يُنتج تيكًا كلما تغيّر سعر رمز مشترك فيه.
* **لماذا تحتاجها.** للتفاعل مع السعر في الوقت الفعلي بدل استطلاع [quote](../3. Symbols_Quotes/quote.md).
* **متى تستخدمها.** الاستراتيجيات المباشرة، ولوحات المعلومات، ومراقبات السبريد/السعر. شغّلها دائمًا مع `cancellation_event`.

---

## 🎯 الغرض

* bid/ask مباشر لكل رمز
* الاشتراك في عدة رموز في بث واحد
* إيقاف نظيف عبر حدث إلغاء

---

## توقيع الطريقة

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**رسالة الحمولة:**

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

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `symbols` | `list[str]` | الرموز المطلوب الاشتراك فيها. |
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإيقاف البث. |

---

## ⬆️ المخرجات — مولّد async من `OnSymbolTickData`

لكل عنصر `symbol_tick` (`OnSymbolMqlTickInfo`):

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `symbol` | `str` | الرمز |
| `bid` / `ask` | `float` | bid / ask الحاليان |
| `last` | `float` | آخر سعر (إن وُفّر) |
| `volume` | `int` | حجم التيك |
| `time` / `time_utc` | `datetime` | وقت التيك (الخادم / UTC) |

---

## 🧩 ملاحظات ونصائح

* **استهلك بـ `async for`.** كل تكرار هو تيك واحد لأحد الرموز المشترك فيها — افحص `tick.symbol` للتمييز بينها.
* **مرّر دائمًا `cancellation_event`** واستدعِ `.set()` عليه للإيقاف النظيف، وإلا يستمر البث (وحلقة إعادة اتصاله) في العمل — انظر [إدارة بث gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **إعادة اتصال تلقائية.** تُعاد محاولة انقطاعات gRPC العابرة في الخلفية؛ ويستمر `async for` في الإنتاج عبر إعادة الاتصال.
* **لا تيكات على سوق مغلق.** في عطلات نهاية الأسبوع/العطل يبقى البث مفتوحًا لكنه لا يُنتج شيئًا — استخدم مهلة حتى لا تحجب إلى الأبد.
* **لسعر لمرة واحدة** استخدم [quote](../3. Symbols_Quotes/quote.md)؛ ولعدة أسعار دفعة واحدة [quote_many](../3. Symbols_Quotes/quote_many.md).

---

## 🔗 أمثلة الاستخدام

### 1) ابث N تيكات ثم توقّف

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

### 2) احتفظ بأحدث سعر لكل رمز

حافظ على قاموس لقطة مباشرة يمكنك قراءته من مكان آخر.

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
    await stop.wait()          # يعمل حتى يشير المستدعي بالتوقف
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) نبّه عند مستوى سعر

أوقف البث فور بلوغ الهدف.

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} بلغ {target} (bid={bid:.5f})")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ المزالق

* **بلا إلغاء = تسريب.** دون `cancellation_event` تعيّنه، يعمل البث وحلقة إعادة اتصاله إلى الأبد.
* **الحجب على سوق هادئ.** الجلسات المغلقة لا تُنتج تيكات — غلّف الاستهلاك في `asyncio.wait_for`/`asyncio.timeout`.
* **العمل لكل تيك يجب أن يكون سريعًا.** المعالجة الثقيلة داخل الحلقة تؤخّر البث — انقلها إلى طابور/مهمة.
* **ميّز الرموز.** مع عدة رموز، تفرّع دائمًا حسب `tick.symbol`.

---

## 🧪 اقتراحات الاختبار

* **السوق مفتوح.** الاشتراك في رمز سائل يُنتج تيكات خلال ثانية؛ `ask >= bid`.
* **إيقاف نظيف.** بعد `cancellation_event.set()` يخرج `async for` فورًا دون تسريب المهام.
* **مسار المهلة.** على سوق مغلق، يُرجع/يرفع `wait_for(..., timeout=5)` بدل التعليق.

---

## 📚 انظر أيضًا

* [السعر](../3. Symbols_Quotes/quote.md)
* [بث أحداث التداول](on_trade.md)
* [إدارة بث gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **العودة إلى:** [طرق البث — نظرة عامة](Streaming_Methods.Overview.md) · [MT4Account — نظرة عامة شاملة](../MT4Account.Master.Overview.md)
