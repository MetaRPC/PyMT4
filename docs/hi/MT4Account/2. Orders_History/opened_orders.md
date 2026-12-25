# खुले ऑर्डर

> वर्तमान में खुला हर ऑर्डर (मार्केट **और** पेंडिंग) पूरे विवरण के साथ, आपके चुने हुए सॉर्ट क्रम में।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.opened_orders(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **पेलोड:** `OpenedOrdersData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** अकाउंट पर लाइव ऑर्डर की पूरी सूची — मार्केट पोज़िशन और प्रतीक्षारत पेंडिंग ऑर्डर — प्रत्येक के साथ मूल्य, SL/TP, लाभ, magic और समय।
* **आपको इसकी ज़रूरत क्यों है।** वर्तमान एक्सपोज़र जाँचने, प्रबंधित करने या बंद करने के लिए।
* **कब इस्तेमाल करें।** जब भी आपको ऑर्डर विवरण चाहिए। यदि केवल टिकट नंबर चाहिए, तो [opened_orders_tickets](opened_orders_tickets.md) इस्तेमाल करें (सस्ता)।

---

## 🎯 उद्देश्य

* एक कॉल में सभी खुले मार्केट और पेंडिंग ऑर्डर
* प्रति ऑर्डर पूरा विवरण (मूल्य, SL/TP, लाभ, स्वैप, magic)
* सॉर्ट क्रम चुनें
* अपने कोड में सिंबल / magic / पक्ष से फ़िल्टर करें

---

## मेथड सिग्नेचर

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**पेलोड संदेश:**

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

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | सॉर्ट क्रम; डिफ़ॉल्ट `SORT_BY_OPEN_TIME_ASC`। |
| `deadline` | datetime, वैकल्पिक | gRPC कॉल के लिए निरपेक्ष UTC डेडलाइन। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रद्द करने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `OpenedOrdersData`

`order_infos` — `OpenedOrderInfo` की सूची:

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `ticket` | `int` | ऑर्डर टिकट |
| `symbol` | `str` | सिंबल |
| `order_type` | `OpenedOrderType` (`int`) | ऑपरेशन (`OO_OP_*`) |
| `lots` | `float` | वॉल्यूम |
| `open_price` | `float` | ओपन / पेंडिंग मूल्य |
| `stop_loss` / `take_profit` | `float` | SL / TP मूल्य (सेट न होने पर 0) |
| `profit` | `float` | वर्तमान फ्लोटिंग लाभ |
| `swap` / `commision` | `float` | स्वैप / कमीशन (proto वर्तनी `commision` ध्यान दें) |
| `magic_number` | `int` | एक्सपर्ट/magic आईडी |
| `comment` | `str` | ऑर्डर टिप्पणी |
| `open_time` / `_utc` | `datetime` | खुलने का समय (सर्वर / UTC) |
| `expiration_time` / `_utc` | `datetime` | पेंडिंग-ऑर्डर समाप्ति |

---

## 🧱 संबंधित enum (proto से)

### `EnumOpenedOrderSortType` — इनपुट `sort_mode`

| स्थिरांक | मान | अर्थ |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | खुलने के समय के अनुसार, आरोही |
| `SORT_BY_OPEN_TIME_DESC` | 1 | खुलने के समय के अनुसार, अवरोही |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | टिकट आईडी के अनुसार, आरोही |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | टिकट आईडी के अनुसार, अवरोही |

### `OpenedOrderType` — फ़ील्ड `order_type`

| स्थिरांक | मान | अर्थ |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | मार्केट बाय |
| `OO_OP_SELL` | 1 | मार्केट सेल |
| `OO_OP_BUYLIMIT` | 2 | बाय लिमिट (पेंडिंग) |
| `OO_OP_SELLLIMIT` | 3 | सेल लिमिट (पेंडिंग) |
| `OO_OP_BUYSTOP` | 4 | बाय स्टॉप (पेंडिंग) |
| `OO_OP_SELLSTOP` | 5 | सेल स्टॉप (पेंडिंग) |
| `OO_OP_BALANCE` | 6 | बैलेंस रिकॉर्ड (ट्रेड योग्य नहीं) |
| `OO_OP_CREDIT` | 7 | क्रेडिट रिकॉर्ड (ट्रेड योग्य नहीं) |

> Python में, मान `account_helper_pb2.OpenedOrderType.OO_OP_BUY` के ज़रिए प्राप्त करें।

---

## 🧩 नोट्स और सुझाव

* **मार्केट और पेंडिंग एक सूची में।** `order_type` उन्हें अलग बताता है: `OO_OP_BUY`/`OO_OP_SELL` भरे हुए मार्केट ऑर्डर हैं; `*LIMIT`/`*STOP` वेरिएंट प्रतीक्षारत पेंडिंग ऑर्डर हैं।
* **बाय बनाम सेल पक्ष।** बाय पक्ष = `OO_OP_BUY`, `OO_OP_BUYLIMIT`, `OO_OP_BUYSTOP`; विषम मान (1,3,5) सेल पक्ष हैं।
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** लेखा रिकॉर्ड हैं, ट्रेड योग्य ऑर्डर नहीं — एक्सपोज़र जोड़ते समय इन्हें छोड़ दें।
* **`profit` फ्लोटिंग है** और `swap`/`commision` शामिल नहीं करता; वास्तविक कैरी लागत के लिए उन्हें जोड़ें।
* **Proto वर्तनी:** कमीशन फ़ील्ड `commision` है (एक s) — इसे जैसा है वैसा इस्तेमाल करें।
* **हल्का विकल्प:** [opened_orders_tickets](opened_orders_tickets.md) तेज़ पोलिंग के लिए केवल टिकट नंबर लौटाता है।

---

## 🔗 उपयोग उदाहरण

### 1) खुले ऑर्डर की तालिका

वर्तमान में खुली हर चीज़ का पढ़ने योग्य स्नैपशॉट प्रिंट करें।

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "बाय",   ah.OpenedOrderType.OO_OP_SELL: "सेल",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "बाय लिमिट",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "सेल लिमिट",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "बाय स्टॉप",    ah.OpenedOrderType.OO_OP_SELLSTOP: "सेल स्टॉप",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'टिकट':>10} {'सिंबल':<8} {'प्रकार':<10} {'लॉट':>6} {'मूल्य':>10} {'लाभ':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"कुल फ्लोटिंग: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) केवल मेरे बॉट के ऑर्डर

किसी रणनीति द्वारा खोले गए ऑर्डर अलग करने के लिए `magic_number` से फ़िल्टर करें।

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}: {len(mine)} ऑर्डर, शुद्ध {floating:+.2f}")
    return mine
```

### 3) प्रति सिंबल शुद्ध एक्सपोज़र

वास्तविक दिशात्मक एक्सपोज़र देखने के लिए प्रति सिंबल हस्ताक्षरित लॉट जोड़ें (केवल मार्केट ऑर्डर)।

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
        side = "लॉन्ग" if lots > 0 else "शॉर्ट" if lots < 0 else "फ्लैट"
        print(f"{sym:<8} {lots:+.2f} लॉट ({side})")
    return dict(net)
```

---

## ⚠️ सावधानियाँ

* **पेंडिंग ऑर्डर का अभी लाभ नहीं होता।** `*LIMIT`/`*STOP` ऑर्डर भरा नहीं होता — उसका `profit` 0 है; इसे एक्सपोज़र न गिनें।
* **बैलेंस/क्रेडिट पंक्तियाँ छोड़ें।** `OO_OP_BALANCE` / `OO_OP_CREDIT` यहाँ दिखते हैं लेकिन ट्रेड नहीं हैं — लॉट/एक्सपोज़र गणना से इन्हें बाहर रखें।
* **SL/TP का 0 मतलब "सेट नहीं" है**, शून्य मूल्य नहीं।
* **स्नैपशॉट।** सूची कॉल के क्षण को दर्शाती है; बदलावों पर लाइव प्रतिक्रिया के लिए [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) इस्तेमाल करें।

---

## 🧪 परीक्षण सुझाव

* **फ्लैट अकाउंट।** `order_infos` खाली है; तालिका बिना त्रुटि के शून्य कुल प्रिंट करती है।
* **मार्केट ऑर्डर खुला होने पर।** नया टिकट `order_type == OO_OP_BUY`/`OO_OP_SELL` और समझदारी भरे `open_price` के साथ दिखता है।
* **Magic फ़िल्टर।** अलग-अलग magic वाले दो ऑर्डर खोलें और जाँचें कि `my_orders()` केवल मेल खाने वाला लौटाता है।

---

## 📚 यह भी देखें

* [खुले ऑर्डर टिकट](opened_orders_tickets.md)
* [ऑर्डर इतिहास](orders_history.md)
* [ऑर्डर भेजें](../4. Trading_Operations/order_send.md)

* **वापस जाएँ:** [ऑर्डर और इतिहास — अवलोकन](Orders_History.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
