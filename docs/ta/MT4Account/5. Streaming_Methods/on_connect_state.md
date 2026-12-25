# இணைப்பு நிலை Stream

> Terminal இணைப்பு-நிலை மாற்றங்களின் நேரடி async stream.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.on_connect_state(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **Payload:** `ConnectStateData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** Terminal-இன் இணைப்பு நிலையைத் திருப்பி அளிக்கும் async generator — இணைக்கப்பட்ட/உயிருள்ள flag-கள், server மற்றும் கணக்கு, timestamp-உடன்.
* **இது ஏன் தேவை.** இணைப்பு நிலைக் கண்காணிப்பு மற்றும் தானியங்கி மீட்புக்காக இணைப்பு மாற்றங்களுக்கு (துண்டிப்பு, மீட்பு) பதிலளிக்க.
* **எப்போது பயன்படுத்த வேண்டும்.** நீண்ட நேரம் இயங்கும் bot-ஐ மேற்பார்வை செய்ய. `cancellation_event` மூலம் இயக்குங்கள்.

---

## 🎯 நோக்கம்

* Terminal session-க்கான இணைக்கப்பட்ட / உயிருள்ள flag-கள்
* Server மற்றும் கணக்குச் சூழல்
* நிகழ்வு timestamp-கள் மற்றும் ஏதேனும் பிழைச் செய்தி

---

## Method கையொப்பம்

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // தற்போதைய session-க்கு விட்டுவிடுங்கள்
}
```

**Payload செய்தி:**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // எ.கா. "Connected"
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

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `terminal_ids` | list[str], விருப்பமானது | குறிப்பிட்ட terminal id-களுக்கு வரம்பிடுங்கள்; தற்போதைய session-க்கு விட்டுவிடுங்கள். |
| `cancellation_event` | asyncio.Event, விருப்பமானது | Stream-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `ConnectStateData`-இன் async generator

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `state` | `str` | நிலை லேபிள் (எ.கா. `"Connected"`) |
| `is_connected` | `bool` | Session server-உடன் இணைக்கப்பட்டுள்ளது |
| `is_alive` | `bool` | Terminal உயிருடன் உள்ளது |
| `api_is_alive` | `bool` | API அடுக்கு உயிருடன் உள்ளது |
| `server` | `str` | Server பெயர் |
| `account` | `int` | கணக்கு login |
| `error_message` | `str` | பிழை உரை, இருந்தால் |
| `timestamp` | `datetime` | நிகழ்வு நேரம் |
| `id` | `str` | Terminal/session id |

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **`state` ஒரு string**, enum அல்ல — `"Connected"` போன்ற லேபிள்களுடன் ஒப்பிடுங்கள், அல்லது `is_connected` / `is_alive` boolean-களை நம்புங்கள்.
* **மூன்று உயிர்நிலை flag-கள்.** `is_connected` (broker-க்கு), `is_alive` (terminal), `api_is_alive` (gateway) — ஆரோக்கியமான session-இல் மூன்றும் true.
* **ஒரு flag false ஆக மாறும்போது `error_message`-ஐச் சரிபார்க்கவும்** — அது காரணத்தைக் கொண்டுள்ளது.
* **சந்தை நேரங்களைப் பொருட்படுத்தாமல் செயல்படும்** — இது session நிலையைத் தெரிவிக்கிறது, விலைகளை அல்ல.
* **எப்போதும் `cancellation_event`-ஐ அனுப்பி**, நிறுத்த `.set()` செய்யுங்கள் — [gRPC Stream மேலாண்மை](../../All_Guides/GRPC_STREAM_MANAGEMENT.md) பார்க்கவும்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) இணைப்பு நிலையைக் கண்காணிக்கவும்

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} இணைக்கப்பட்டது={ev.is_connected} உயிருடன்={ev.is_alive} "
                  f"server={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) இணைக்கப்படும் வரை காத்திருங்கள்

Session ஆரோக்கியமான நிலையைத் தெரிவிக்கும் வரை தடுக்கவும் (timeout-உடன்).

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

### 3) துண்டிப்பில் எச்சரிக்கை விடுங்கள்

இணைப்பு துண்டிக்கப்படும் தருணத்தில் callback-ஐ இயக்குங்கள்.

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

## ⚠️ கவனிக்க வேண்டியவை

* **`state` சுதந்திர உரை.** முடிந்தவரை string பொருத்தத்தை விட boolean flag-களை விரும்புங்கள்.
* **ரத்து இல்லாமல் = கசிவு.** நீங்கள் `.set()` செய்யும் `cancellation_event` மூலம் நிறுத்துங்கள்.
* **நிகழ்வுகள் அரிதானவை.** நிலை மாற்றம்/heartbeat-இல் தெரிவிக்கப்படும் — நிலையான stream-ஐ எதிர்பார்க்க வேண்டாம்; காத்திருக்கும்போது timeout பயன்படுத்துங்கள்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **ஆரோக்கியமான session.** இணைத்த சிறிது நேரத்தில், ஒரு நிகழ்வில் `state == "Connected"` மற்றும் மூன்று உயிர்நிலை flag-களும் true.
* **`wait_connected`.** நேரடி demo session-இல் timeout-க்குள் True-ஐத் திருப்பி அளிக்கிறது.
* **சுத்தமான நிறுத்தம்.** `cancellation_event.set()` task-களைக் கசியவிடாமல் loop-ஐ முடிக்கிறது.

---

## 📚 மேலும் பார்க்க

* [வர்த்தக நிகழ்வு Stream](on_trade.md)
* [திறந்த Order லாப Stream](on_opened_orders_profit.md)
* [gRPC Stream மேலாண்மை](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **திரும்ப:** [Streaming முறைகள் — மேலோட்டம்](Streaming_Methods.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
