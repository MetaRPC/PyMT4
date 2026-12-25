# ऑर्डर इतिहास

> समय सीमा में बंद (ऐतिहासिक) ऑर्डर, पेजिंग और सॉर्ट मोड के साथ — आपका ट्रेड लॉग।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.orders_history(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **पेलोड:** `OrdersHistoryData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** समय विंडो में बंद ऑर्डर की सूची, प्रत्येक के साथ खुलने/बंद होने का मूल्य और समय तथा प्राप्त लाभ।
* **आपको इसकी ज़रूरत क्यों है।** रिपोर्टिंग, लाभ/हानि विश्लेषण, जीत-दर आँकड़े, रणनीति सत्यापन।
* **कब इस्तेमाल करें।** सत्रों के बाद, या जब भी आप जाँचें कि वास्तव में क्या हुआ।

---

## 🎯 उद्देश्य

* तिथि सीमा में बंद ऑर्डर
* प्रति ऑर्डर खुलने/बंद होने का मूल्य, खुलने/बंद होने का समय, प्राप्त लाभ
* बड़े इतिहास के लिए पेजिनेशन (`total_count`, `next_page_token`)
* सॉर्ट क्रम चुनें

---

## मेथड सिग्नेचर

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

**अनुरोध संदेश (मुख्य फ़ील्ड):**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // विंडो की शुरुआत
  Timestamp input_to = 3;          // विंडो का अंत
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**पेलोड संदेश:**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // proto वर्तनी (एक s)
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

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | सॉर्ट क्रम; डिफ़ॉल्ट `HISTORY_SORT_BY_CLOSE_TIME_DESC`। |
| `from_time` | datetime, वैकल्पिक | विंडो की शुरुआत (UTC)। |
| `to_time` | datetime, वैकल्पिक | विंडो का अंत (UTC)। |
| `page_number` | int, वैकल्पिक | शून्य-आधारित पेज इंडेक्स। |
| `items_per_page` | int, वैकल्पिक | पेज आकार। |
| `deadline` | datetime, वैकल्पिक | gRPC कॉल के लिए निरपेक्ष UTC डेडलाइन। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रद्द करने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `OrdersHistoryData`

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | इस पेज के बंद ऑर्डर |
| `total_count` | `int` | क्वेरी से मेल खाने वाले कुल ऑर्डर (सभी पेजों में) |
| `next_page_token` | `str` | अगले पेज के लिए टोकन/कर्सर (यदि टोकन से पेजिंग हो) |

प्रत्येक `HistoryOrderInfo` (खुले-ऑर्डर आकार में बंद होने के फ़ील्ड जोड़ता है):

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `ticket` | `int` | ऑर्डर टिकट |
| `symbol` | `str` | सिंबल |
| `order_type` | `OpenedOrderType` (`int`) | ऑपरेशन (`OO_OP_*`) |
| `lots` | `float` | वॉल्यूम |
| `open_price` / `close_price` | `float` | प्रवेश / निकास मूल्य |
| `stop_loss` / `take_profit` | `float` | SL / TP मूल्य (सेट न होने पर 0) |
| `profit` | `float` | प्राप्त लाभ (स्वैप/कमीशन को छोड़कर) |
| `swap` / `commision` | `float` | लागत (proto वर्तनी `commision` ध्यान दें) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | प्रवेश / निकास समय |
| `magic_number` | `int` | एक्सपर्ट/magic आईडी |
| `comment` | `str` | ऑर्डर टिप्पणी |

---

## 🧱 संबंधित enum (proto से)

### `EnumOrderHistorySortType` — इनपुट `sort_mode`

| स्थिरांक | मान | अर्थ |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | खुलने के समय के अनुसार, आरोही |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | खुलने के समय के अनुसार, अवरोही |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | बंद होने के समय के अनुसार, आरोही |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | बंद होने के समय के अनुसार, अवरोही (डिफ़ॉल्ट) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | टिकट आईडी के अनुसार, आरोही |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | टिकट आईडी के अनुसार, अवरोही |

> `order_type` वही `OpenedOrderType` (`OO_OP_*`) enum इस्तेमाल करता है जो [opened_orders](opened_orders.md) में है।

---

## 🧩 नोट्स और सुझाव

* **विंडो बाँधें।** `from_time` और `to_time` दोनों पास करें; उन्हें छोड़ने पर पूरे इतिहास का डिफ़ॉल्ट पेज लौटता है।
* **`total_count` पेजिंग चलाता है।** यह पूरा मिलान गिनती है — जब तक `page_number * items_per_page < total_count` हो, पेज लूप करें।
* **प्रति ट्रेड शुद्ध परिणाम** `profit + swap + commision` है (लागत आमतौर पर ऋणात्मक होती है)।
* **बैलेंस/क्रेडिट पंक्तियाँ।** खुले ऑर्डर की तरह, `OO_OP_BALANCE`/`OO_OP_CREDIT` दिख सकते हैं — ट्रेड आँकड़ों के लिए इन्हें छोड़ दें।
* **अनुपातों के लिए [trade_stats](../1. Account_Information/trade_stats.md) को प्राथमिकता दें।** यह आपके लिए प्रॉफिट फ़ैक्टर, जीत दर, ड्रॉडाउन निकालता है; कच्ची पंक्तियाँ चाहिए तो `orders_history` इस्तेमाल करें।

---

## 🔗 उपयोग उदाहरण

### 1) पिछले 30 दिन — बंद ट्रेड की तालिका

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"{days} दिनों में {hist.total_count} बंद ऑर्डर")
    for o in hist.orders_info[:20]:
        side = "बाय" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "सेल"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f}->{o.close_price:.5f}  शुद्ध={net:+.2f}")
```

### 2) विंडो के लिए प्राप्त लाभ/हानि और जीत दर

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)} ट्रेड | प्राप्त {realized:+.2f} | जीत दर {wr:.1f}%")
    return realized
```

### 3) लंबे इतिहास में पेज दर पेज चलें

हर पेज पर जाने के लिए `total_count` + `items_per_page` इस्तेमाल करें।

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
    print(f"एकत्रित {len(out)} / {res.total_count} ऑर्डर")
    return out
```

---

## ⚠️ सावधानियाँ

* **लागत अलग है।** `profit` में `swap`/`commision` शामिल नहीं — वास्तविक शुद्ध के लिए उन्हें जोड़ें।
* **सार्थक परिणामों के लिए विंडो ज़रूरी है।** `from_time`/`to_time` के बिना आपको डिफ़ॉल्ट पेज मिलता है, "सब कुछ" नहीं।
* **पेज सीमाएँ।** अनंत लूप से बचने के लिए तब रुकें जब आपने `total_count` एकत्र कर लिया हो (या कोई पेज खाली लौटे)।
* **Proto वर्तनी:** `commision` (एक s)।

---

## 🧪 परीक्षण सुझाव

* **ज्ञात विंडो।** इतिहास वाले डेमो अकाउंट पर, `len(orders_info) <= total_count` और टाइमस्टैम्प `[from_time, to_time]` के अंदर आते हैं।
* **खोलकर बंद करना।** एक ऑर्डर खोलें फिर बंद करें, फिर अभी को कवर करने वाली विंडो क्वेरी करें — टिकट `close_time` और प्राप्त `profit` के साथ दिखता है।
* **पेजिंग।** `items_per_page` को `total_count` से छोटा रखने पर, जुड़े पेज बिना डुप्लिकेट के पूरे सेट के बराबर होते हैं।

---

## 📚 यह भी देखें

* [खुले ऑर्डर](opened_orders.md)
* [खुले ऑर्डर टिकट](opened_orders_tickets.md)
* [ट्रेड आँकड़े](../1. Account_Information/trade_stats.md)

* **वापस जाएँ:** [ऑर्डर और इतिहास — अवलोकन](Orders_History.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
