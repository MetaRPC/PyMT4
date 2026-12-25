# सिंबल टिक स्ट्रीम

> एक या अधिक सिंबल के लिए टिक (bid/ask) अपडेट की लाइव async स्ट्रीम।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.on_symbol_tick(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **पेलोड:** `OnSymbolTickData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** एक async जनरेटर जो सदस्यता वाले सिंबल का भाव बदलते ही एक टिक देता है।
* **इसकी ज़रूरत क्यों है।** [quote](../3. Symbols_Quotes/quote.md) को पोल करने के बजाय रियल टाइम में भाव पर प्रतिक्रिया देने के लिए।
* **कब उपयोग करें।** लाइव रणनीतियाँ, डैशबोर्ड, स्प्रेड/भाव मॉनिटर। इसे हमेशा `cancellation_event` के साथ चलाएँ।

---

## 🎯 उद्देश्य

* प्रति सिंबल लाइव bid/ask
* एक स्ट्रीम में कई सिंबल की सदस्यता
* रद्दीकरण इवेंट से साफ़ रोक

---

## मेथड सिग्नेचर

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**पेलोड संदेश:**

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

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `symbols` | `list[str]` | जिन सिंबल की सदस्यता लेनी है। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | स्ट्रीम रोकने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `OnSymbolTickData` का async जनरेटर

हर आइटम में `symbol_tick` (`OnSymbolMqlTickInfo`) होता है:

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `symbol` | `str` | सिंबल |
| `bid` / `ask` | `float` | वर्तमान bid / ask |
| `last` | `float` | अंतिम भाव (यदि दिया गया हो) |
| `volume` | `int` | टिक वॉल्यूम |
| `time` / `time_utc` | `datetime` | टिक समय (सर्वर / UTC) |

---

## 🧩 नोट्स और सुझाव

* **`async for` से उपभोग करें।** हर पुनरावृत्ति सदस्यता वाले किसी एक सिंबल का एक टिक है — उन्हें अलग पहचानने के लिए `tick.symbol` जाँचें।
* **हमेशा `cancellation_event` दें** और साफ़ रोक के लिए उस पर `.set()` करें, अन्यथा स्ट्रीम (और उसका पुनःकनेक्ट लूप) चलता रहता है — देखें [gRPC स्ट्रीम प्रबंधन](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)।
* **स्वतः पुनःकनेक्ट।** क्षणिक gRPC कटने पर अंदर ही दोबारा कोशिश होती है; पुनःकनेक्ट के दौरान भी आपका `async for` देता रहता है।
* **बंद बाज़ार पर टिक नहीं।** सप्ताहांत/छुट्टियों पर स्ट्रीम खुली रहती है पर कुछ नहीं देती — टाइमआउट लगाएँ ताकि हमेशा के लिए ब्लॉक न हों।
* **एक बार के भाव के लिए** [quote](../3. Symbols_Quotes/quote.md) इस्तेमाल करें; एक साथ कई के लिए [quote_many](../3. Symbols_Quotes/quote_many.md)।

---

## 🔗 उपयोग उदाहरण

### 1) N टिक स्ट्रीम करें फिर रोकें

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

### 2) हर सिंबल का नवीनतम भाव रखें

एक लाइव स्नैपशॉट dict बनाए रखें जिसे आप कहीं और से पढ़ सकें।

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
    await stop.wait()          # कॉलर के रोकने का संकेत देने तक चलें
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) भाव स्तर पर अलर्ट

लक्ष्य छूते ही स्ट्रीम रोक दें।

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} ने {target} छुआ (bid={bid:.5f})")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ सावधानियाँ

* **रद्दीकरण नहीं = लीक।** बिना ऐसे `cancellation_event` के जिसे आप सेट करें, स्ट्रीम और उसका पुनःकनेक्ट लूप हमेशा चलते रहते हैं।
* **शांत बाज़ार पर ब्लॉक होना।** बंद सत्र टिक नहीं देते — उपभोग को `asyncio.wait_for`/`asyncio.timeout` में लपेटें।
* **प्रति-टिक काम तेज़ होना चाहिए।** लूप के अंदर भारी प्रोसेसिंग स्ट्रीम को पीछे धकेलती है — कतार/टास्क पर सौंप दें।
* **सिंबल अलग पहचानें।** कई सिंबल होने पर हमेशा `tick.symbol` पर शाखा चुनें।

---

## 🧪 परीक्षण सुझाव

* **बाज़ार खुला।** तरल सिंबल की सदस्यता एक सेकंड के भीतर टिक देती है; `ask >= bid`।
* **साफ़ रोक।** `cancellation_event.set()` के बाद `async for` तुरंत निकलता है, बिना टास्क लीक किए।
* **टाइमआउट पथ।** बंद बाज़ार पर `wait_for(..., timeout=5)` लटकने के बजाय लौटता/उठाता है।

---

## 📚 यह भी देखें

* [कोट](../3. Symbols_Quotes/quote.md)
* [ट्रेड इवेंट स्ट्रीम](on_trade.md)
* [gRPC स्ट्रीम प्रबंधन](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **वापस जाएँ:** [स्ट्रीमिंग मेथड — अवलोकन](Streaming_Methods.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
