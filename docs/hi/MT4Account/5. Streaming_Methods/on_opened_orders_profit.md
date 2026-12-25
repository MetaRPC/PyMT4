# खुले-ऑर्डर लाभ स्ट्रीम

> खुले ऑर्डर के लिए लाइव P/L टिकर, टाइमर पर भेजा जाता है — साथ में खाते का स्नैपशॉट।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.on_opened_orders_profit(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **पेलोड:** `OnOpenedOrdersProfitData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** हर `timer_period_milliseconds` पर यह हर खुले ऑर्डर का वर्तमान फ़्लोटिंग P/L देता है।
* **इसकी ज़रूरत क्यों है।** बिना पोल के रियल-टाइम फ़्लोटिंग P/L — जोखिम डैशबोर्ड, ट्रेलिंग/एग्ज़िट लॉजिक।
* **कब उपयोग करें।** लाइव P/L निगरानी और लाभ-लक्ष्य स्वचालन। इसे `cancellation_event` के साथ चलाएँ।

---

## 🎯 उद्देश्य

* प्रति-ऑर्डर लाइव लाभ
* उत्सर्जन अंतराल नियंत्रण
* हर अपडेट के साथ खाते का स्नैपशॉट

---

## मेथड सिग्नेचर

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**पेलोड संदेश:**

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

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | अपडेट कितनी बार भेजे जाते हैं। डिफ़ॉल्ट 1000। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | स्ट्रीम रोकने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `OnOpenedOrdersProfitData` का async जनरेटर

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | इवेंट समूह |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | लाइव P/L वाले खुले ऑर्डर |

हर `OnOpenedOrdersProfitOrderInfo` में `ticket`, `symbol`, `order_profit`, `lots`, `open_price`, `stop_loss`, `take_profit` और `type` (`SUB_ORDER_OPERATION_TYPE`) होते हैं।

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit` से करें।

---

## 🧩 नोट्स और सुझाव

* **लाभ फ़ील्ड `order_profit` है** (इन आइटम पर `profit` नहीं)।
* **टाइमर-चालित।** अपडेट `timer_period_milliseconds` पर आते हैं, टिक से स्वतंत्र — इसलिए भाव बदलावों के बीच भी P/L अपडेट मिलते हैं।
* **[on_trade](on_trade.md) जैसा ही ऑपरेशन enum।** ऑर्डर `type` है `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`)।
* **बंद बाज़ार पर चलता है** (यह वर्तमान ऑर्डर का टाइमर पर पुनर्मूल्यांकन करता है), हालाँकि भाव बदले बिना P/L नहीं हिलेगा।
* **हमेशा `cancellation_event` दें** और रोकने के लिए उस पर `.set()` करें — देखें [gRPC स्ट्रीम प्रबंधन](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)।

---

## 🔗 उपयोग उदाहरण

### 1) प्रति ऑर्डर लाइव P/L

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) कुल फ़्लोटिंग हानि पर अलर्ट

जब समग्र फ़्लोटिंग P/L सीमा तोड़े तो रोकें और अलर्ट दें।

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"फ़्लोटिंग: {total:+.2f}")
        if total <= max_loss:
            print(f"[अलर्ट] फ़्लोटिंग {total:.2f} <= {max_loss} — जोखिम घटाएँ!")
            cancel.set()
            break
```

### 3) लाभ लक्ष्य छूने पर ऑर्डर बंद करें

स्ट्रीम देखें और लाभ लक्ष्य तक पहुँचते ही टिकट बंद करें।

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} ने {target:.2f} छुआ -> बंद")
                cancel.set()
                return
```

---

## ⚠️ सावधानियाँ

* **फ़ील्ड `order_profit` है।** `profit` नहीं — यह आम `AttributeError` है।
* **रद्दीकरण नहीं = लीक।** ऐसे `cancellation_event` से रोकें जिस पर आप `.set()` करें।
* **लूप के अंदर कार्रवाई।** स्ट्रीम के भीतर से बंद/संशोधित करना ठीक है, पर प्रति-टिक काम हल्का रखें।
* **खाली खाता।** कुछ खुला न होने पर `opened_orders_with_profit_updated` खाली होता है।

---

## 🧪 परीक्षण सुझाव

* **खुले ऑर्डर के साथ।** हर अपडेट आपके खुले टिकट सूचीबद्ध करता है; `order_profit` भाव के साथ चलता है।
* **कुल।** जोड़ा गया `order_profit` लगभग [account_summary](../1. Account_Information/account_summary.md) के `equity − balance` से मेल खाता है।
* **साफ़ रोक।** `cancellation_event.set()` बिना टास्क लीक किए लूप समाप्त करता है।

---

## 📚 यह भी देखें

* [खुले ऑर्डर टिकट स्ट्रीम](on_opened_orders_tickets.md)
* [ट्रेड इवेंट स्ट्रीम](on_trade.md)
* [खाता सारांश](../1. Account_Information/account_summary.md)
* [gRPC स्ट्रीम प्रबंधन](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **वापस जाएँ:** [स्ट्रीमिंग मेथड — अवलोकन](Streaming_Methods.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
