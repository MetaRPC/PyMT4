# कनेक्शन स्थिति स्ट्रीम

> टर्मिनल कनेक्शन-स्थिति बदलावों की लाइव async स्ट्रीम।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.on_connect_state(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **पेलोड:** `ConnectStateData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** एक async जनरेटर जो टर्मिनल की कनेक्शन स्थिति देता है — कनेक्टेड/जीवित फ़्लैग, सर्वर और खाता, टाइमस्टैम्प के साथ।
* **इसकी ज़रूरत क्यों है।** स्थिति निगरानी और स्वतः पुनर्प्राप्ति के लिए कनेक्टिविटी बदलावों (कटने, वापसी) पर प्रतिक्रिया देने के लिए।
* **कब उपयोग करें।** लंबे समय चलने वाले बॉट की निगरानी। इसे `cancellation_event` के साथ चलाएँ।

---

## 🎯 उद्देश्य

* टर्मिनल सत्र के लिए कनेक्टेड / जीवित फ़्लैग
* सर्वर और खाते का संदर्भ
* इवेंट टाइमस्टैम्प और कोई भी त्रुटि संदेश

---

## मेथड सिग्नेचर

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // वर्तमान सत्र के लिए छोड़ दें
}
```

**पेलोड संदेश:**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // जैसे "Connected"
  bool is_connected = 3;
  bool is_alive = 4;
  bool api_is_alive = 5;
  string server = 6;
  uint64 account = 7;
  string error_message = 8;
  Timestamp timestamp = 9;
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `terminal_ids` | list[str], वैकल्पिक | विशिष्ट टर्मिनल आईडी तक सीमित करें; वर्तमान सत्र के लिए छोड़ दें। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | स्ट्रीम रोकने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `ConnectStateData` का async जनरेटर

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `state` | `str` | स्थिति लेबल (जैसे `"Connected"`) |
| `is_connected` | `bool` | सत्र सर्वर से जुड़ा है |
| `is_alive` | `bool` | टर्मिनल जीवित है |
| `api_is_alive` | `bool` | API लेयर जीवित है |
| `server` | `str` | सर्वर नाम |
| `account` | `int` | खाता लॉगिन |
| `error_message` | `str` | त्रुटि पाठ, यदि कोई हो |
| `timestamp` | `datetime` | इवेंट समय |
| `id` | `str` | टर्मिनल/सत्र आईडी |

---

## 🧩 नोट्स और सुझाव

* **`state` एक स्ट्रिंग है**, enum नहीं — `"Connected"` जैसे लेबल से तुलना करें, या `is_connected` / `is_alive` बूलियन पर भरोसा करें।
* **तीन जीवन-स्थिति फ़्लैग।** `is_connected` (ब्रोकर से), `is_alive` (टर्मिनल), `api_is_alive` (गेटवे) — स्वस्थ सत्र में तीनों true होते हैं।
* **जब कोई फ़्लैग false हो तो `error_message` जाँचें** — उसमें कारण होता है।
* **बाज़ार घंटों से स्वतंत्र चलता है** — यह सत्र की स्थिति बताता है, भाव नहीं।
* **हमेशा `cancellation_event` दें** और रोकने के लिए उस पर `.set()` करें — देखें [gRPC स्ट्रीम प्रबंधन](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)।

---

## 🔗 उपयोग उदाहरण

### 1) कनेक्शन स्थिति देखें

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} कनेक्टेड={ev.is_connected} जीवित={ev.is_alive} "
                  f"server={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) कनेक्ट होने तक प्रतीक्षा करें

जब तक सत्र स्वस्थ स्थिति न बताए, ब्लॉक रहें (टाइमआउट के साथ)।

```python
import asyncio

async def wait_connected(account, timeout=30) -> bool:
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if ev.is_connected and ev.is_alive:
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

### 3) डिस्कनेक्ट पर अलर्ट

कनेक्टिविटी कटते ही कॉलबैक चलाएँ।

```python
import asyncio

async def on_disconnect(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if not ev.is_connected or not ev.is_alive:
                callback(ev.state, ev.error_message)
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ सावधानियाँ

* **`state` मुक्त-रूप पाठ है।** जहाँ संभव हो स्ट्रिंग मिलान से बूलियन फ़्लैग को प्राथमिकता दें।
* **रद्दीकरण नहीं = लीक।** ऐसे `cancellation_event` से रोकें जिस पर आप `.set()` करें।
* **इवेंट विरल होते हैं।** स्थिति बदलाव/हार्टबीट पर बताई जाती है — स्थिर स्ट्रीम की उम्मीद न करें; प्रतीक्षा करते समय टाइमआउट लगाएँ।

---

## 🧪 परीक्षण सुझाव

* **स्वस्थ सत्र।** कनेक्ट होने के थोड़ी देर बाद, किसी इवेंट में `state == "Connected"` होता है और तीनों जीवन-स्थिति फ़्लैग true होते हैं।
* **`wait_connected`।** लाइव डेमो सत्र पर टाइमआउट के भीतर True लौटाता है।
* **साफ़ रोक।** `cancellation_event.set()` बिना टास्क लीक किए लूप समाप्त करता है।

---

## 📚 यह भी देखें

* [ट्रेड इवेंट स्ट्रीम](on_trade.md)
* [खुले-ऑर्डर लाभ स्ट्रीम](on_opened_orders_profit.md)
* [gRPC स्ट्रीम प्रबंधन](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **वापस जाएँ:** [स्ट्रीमिंग मेथड — अवलोकन](Streaming_Methods.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
