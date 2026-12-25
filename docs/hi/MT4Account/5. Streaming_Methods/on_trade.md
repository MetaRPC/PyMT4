# ट्रेड इवेंट स्ट्रीम

> ट्रेड इवेंट की लाइव async स्ट्रीम — ऑर्डर खुले, अपडेट हुए और हटाए गए।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.on_trade(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **पेलोड:** `OnTradeData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** एक async जनरेटर जो ऑर्डर के जीवनचक्र बदलते ही चलता है — नया, संशोधित, बंद/हटाया गया।
* **इसकी ज़रूरत क्यों है।** पोल करने के बजाय ऑर्डर गतिविधि (मॉनिटर, कॉपी रोबॉट, डैशबोर्ड) पर तुरंत प्रतिक्रिया देने के लिए।
* **कब उपयोग करें।** ऑर्डर के आसपास कोई भी इवेंट-चालित लॉजिक। इसे `cancellation_event` के साथ चलाएँ।

---

## 🎯 उद्देश्य

* नए / अपडेटेड / हटाए गए ऑर्डर इवेंट
* प्रति-ऑर्डर ऑपरेशन प्रकार (`SUB_OP_*`)
* इवेंट समूह प्रकार (लाभ बनाम अपडेट)
* हर इवेंट के साथ खाते का स्नैपशॉट

---

## मेथड सिग्नेचर

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message OnTradeRequest {}
```

**पेलोड संदेश:**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // हर एक में previous / current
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

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event, वैकल्पिक | स्ट्रीम रोकने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `OnTradeData` का async जनरेटर

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | इवेंट समूह (लाभ बनाम अपडेट) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | नए खुले/लगाए गए ऑर्डर |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | बदले हुए ऑर्डर (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | बंद / हटाए गए ऑर्डर |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | इतिहास में गए ऑर्डर |

हर `OnTradeOrderInfo` में `ticket`, `symbol`, `lots`, `open_price`, `stop_loss`, `take_profit`, `order_profit` और `type` (`SUB_ORDER_OPERATION_TYPE`) होते हैं।

---

## 🧱 संबंधित enum (proto से)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — फ़ील्ड `type`

| स्थिरांक | मान | अर्थ |
|----------|-------|---------|
| `OrderProfit` | 0 | लाभ-अपडेट समूह |
| `OrderUpdate` | 1 | ऑर्डर जीवनचक्र बदलाव |

### `SUB_ORDER_OPERATION_TYPE` — ऑर्डर `type`

| स्थिरांक | मान | अर्थ |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | मार्केट खरीद |
| `SUB_OP_SELL` | 1 | मार्केट बिक्री |
| `SUB_OP_BUYLIMIT` | 2 | बाय लिमिट |
| `SUB_OP_SELLLIMIT` | 3 | सेल लिमिट |
| `SUB_OP_BUYSTOP` | 4 | बाय स्टॉप |
| `SUB_OP_SELLSTOP` | 5 | सेल स्टॉप |

> पहुँच `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` और
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate` से करें।

---

## 🧩 नोट्स और सुझाव

* **हर इवेंट में चार समूह।** `event_data` बदलावों को `new_orders`, `updated_orders`, `removed_orders`, `new_history_orders` में बाँटता है — जिनकी आपको ज़रूरत हो उन पर घूमें।
* **अपडेट में पहले/बाद दोनों होते हैं।** हर `updated_orders` आइटम में `.previous` और `.current` होते हैं (दोनों `OnTradeOrderInfo`) — ठीक-ठीक क्या बदला देखने के लिए उनकी तुलना करें (जैसे SL/TP)।
* **ऑर्डर ऑपरेशन enum ट्रेडिंग से अलग है।** स्ट्रीमिंग `SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`) इस्तेमाल करती है, [order_send](../4. Trading_Operations/order_send.md) वाला `OC_OP_*` नहीं — ऑपरेशन वही, enum अलग।
* **हमेशा `cancellation_event` दें** और रोकने के लिए उस पर `.set()` करें — देखें [gRPC स्ट्रीम प्रबंधन](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)।
* **बिना गतिविधि के इवेंट नहीं।** अगर कुछ ट्रेड नहीं होता तो कुछ नहीं आता — जब शांति की उम्मीद हो तो टाइमआउट लगाएँ।

---

## 🔗 उपयोग उदाहरण

### 1) नए ऑर्डर लॉग करें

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
            print(f"[नया] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### 2) SL/TP बदलाव देखें

ठीक-ठीक क्या चला, यह बताने के लिए `previous`/`current` जोड़ी इस्तेमाल करें।

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[संशोधन] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### 3) किसी भी क्लोज़ पर कॉलबैक चलाएँ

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

## ⚠️ सावधानियाँ

* **गलत enum।** यहाँ ऑर्डर ऑपरेशन `SUB_OP_*` हैं, `OC_OP_*` नहीं — इन्हें मिलाने पर चुपचाप बेमेल हो जाता है।
* **रद्दीकरण नहीं = लीक।** स्ट्रीम हमेशा ऐसे `cancellation_event` से रोकें जिस पर आप `.set()` करें।
* **शांत अवधि।** ट्रेडिंग गतिविधि नहीं → इवेंट नहीं; हमेशा के लिए ब्लॉक न हों, टाइमआउट लगाएँ।
* **अपडेट को पहले/बाद चाहिए।** क्या बदला यह मान लेने के बजाय `previous` और `current` की तुलना करें।

---

## 🧪 परीक्षण सुझाव

* **बाज़ार खुला।** सदस्यता के दौरान 0.01 का ऑर्डर खोलें फिर बंद करें — आप उसे `new_orders` में फिर `removed_orders` में देखेंगे।
* **संशोधन।** किसी ऑर्डर का SL बदलें और जाँचें कि वह `updated_orders` में अलग `previous`/`current` के साथ आता है।
* **साफ़ रोक।** `cancellation_event.set()` बिना टास्क लीक किए `async for` समाप्त करता है।

---

## 📚 यह भी देखें

* [सिंबल टिक स्ट्रीम](on_symbol_tick.md)
* [खुले-ऑर्डर लाभ स्ट्रीम](on_opened_orders_profit.md)
* [ऑर्डर भेजें](../4. Trading_Operations/order_send.md)
* [gRPC स्ट्रीम प्रबंधन](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **वापस जाएँ:** [स्ट्रीमिंग मेथड — अवलोकन](Streaming_Methods.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
