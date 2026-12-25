# ऑर्डर भेजें

> मार्केट या पेंडिंग ऑर्डर भेजें — ट्रेड खोलने का लो-लेवल प्रवेश बिंदु।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.order_send(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **पेलोड:** `OrderSendData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** वैकल्पिक SL/TP, टिप्पणी और magic के साथ मार्केट ऑर्डर खोलता है या पेंडिंग ऑर्डर लगाता है।
* **इसकी ज़रूरत क्यों है।** सबसे निचले स्तर पर ऑर्डर के हर फ़ील्ड पर पूरा नियंत्रण।
* **कब उपयोग करें।** जब कच्चा नियंत्रण चाहिए। पिप्स-आधारित SL/TP, सामान्यीकरण और जोखिम आधारित आकार के लिए MT4Sugar (`buy_market`, `buy_limit`, …) चुनें, जो इसे लपेटता है।

---

## 🎯 उद्देश्य

* मार्केट ऑर्डर खोलना (BUY / SELL)
* पेंडिंग ऑर्डर लगाना (LIMIT / STOP)
* SL / TP, टिप्पणी और magic नंबर जोड़ना
* स्लिपेज और पेंडिंग-ऑर्डर समाप्ति सेट करना

---

## मेथड सिग्नेचर

```python
async def order_send(
    self,
    symbol: str,
    operation_type: OrderSendOperationType,
    volume: float,
    price: Optional[float] = None,
    slippage: Optional[int] = None,
    stoploss: Optional[float] = None,
    takeprofit: Optional[float] = None,
    comment: Optional[str] = None,
    magic_number: Optional[int] = None,
    expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message OrderSendRequest {
  string symbol = 1;
  OrderSendOperationType operation_type = 2;
  double volume = 3;
  double price = 4;
  int32 slippage = 5;
  double stoploss = 6;
  double takeprofit = 7;
  string comment = 8;
  int32 magic_number = 9;
  Timestamp expiration = 10;      // (+ expiration_utc)
}
```

**पेलोड संदेश:**

```protobuf
message OrderSendData {
  int32 ticket = 1;
  double volume = 2;
  double price = 3;
  Timestamp open_time = 4;
  Timestamp open_time_utc = 5;
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `symbol` | `str` | सिंबल नाम। |
| `operation_type` | `OrderSendOperationType` | खरीद/बिक्री, मार्केट या पेंडिंग (enum देखें)। |
| `volume` | `float` | लॉट। |
| `price` | float, वैकल्पिक | प्रवेश भाव — **पेंडिंग ऑर्डर के लिए आवश्यक**; मार्केट ऑर्डर के लिए छोड़ा जा सकता है। |
| `slippage` | int, वैकल्पिक | पॉइंट में अधिकतम स्लिपेज (मार्केट ऑर्डर)। |
| `stoploss` | float, वैकल्पिक | स्टॉप-लॉस भाव (कोई न हो तो 0 / छोड़ दें)। |
| `takeprofit` | float, वैकल्पिक | टेक-प्रॉफिट भाव (कोई न हो तो 0 / छोड़ दें)। |
| `comment` | str, वैकल्पिक | ऑर्डर टिप्पणी। |
| `magic_number` | int, वैकल्पिक | ऑर्डर टैग करने के लिए Expert/magic id। |
| `expiration` | datetime, वैकल्पिक | पेंडिंग ऑर्डर की समाप्ति। |
| `deadline` | datetime, वैकल्पिक | gRPC कॉल की पूर्ण UTC समय-सीमा। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रोकने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `OrderSendData`

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `ticket` | `int` | नए ऑर्डर का टिकट |
| `volume` | `float` | फ़िल/लगाया गया वॉल्यूम |
| `price` | `float` | फ़िल भाव (मार्केट) या पेंडिंग भाव |
| `open_time` / `open_time_utc` | `datetime` | खुलने/लगाने का समय (सर्वर / UTC) |

> विफलता पर कॉल `ApiExceptionMT4` उठाती है — `e.error.mql_error_int_code` / `e.error.mql_error_description` देखें ([रिटर्न कोड संदर्भ](../../All_Guides/RETURN_CODES_REFERENCE.md) देखें)।

---

## 🧱 संबंधित enum (proto से)

### `OrderSendOperationType` — इनपुट `operation_type`

| स्थिरांक | मान | अर्थ |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | मार्केट खरीद |
| `OC_OP_SELL` | 1 | मार्केट बिक्री |
| `OC_OP_BUYLIMIT` | 2 | बाय लिमिट (पेंडिंग, भाव से नीचे) |
| `OC_OP_SELLLIMIT` | 3 | सेल लिमिट (पेंडिंग, भाव से ऊपर) |
| `OC_OP_BUYSTOP` | 4 | बाय स्टॉप (पेंडिंग, भाव से ऊपर) |
| `OC_OP_SELLSTOP` | 5 | सेल स्टॉप (पेंडिंग, भाव से नीचे) |

> `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY` के ज़रिए पहुँचें।

---

## 🧩 नोट्स और सुझाव

* **मार्केट बनाम पेंडिंग।** `OC_OP_BUY`/`OC_OP_SELL` तुरंत फ़िल होते हैं (भाव वैकल्पिक); `*LIMIT`/`*STOP` वेरिएंट पेंडिंग हैं और **`price` आवश्यक** है।
* **पूर्ण SL/TP भाव।** `stoploss`/`takeprofit` भाव हैं, पिप्स दूरी नहीं। सिंबल के `TradeStopsLevel` का पालन करें ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)) वरना `ERR_INVALID_STOPS` (130) मिलेगा।
* **पहले सामान्य करें।** `volume` को `VolumeStep` पर और भाव को `Digits` पर राउंड करें; MT4Sugar यह अपने आप करता है।
* **`magic_number` से टैग करें।** बाद में [opened_orders](../2. Orders_History/opened_orders.md) में "मेरे" ऑर्डर इसी से पहचाने जाते हैं।
* **सफलता पर टिकट लौटाता है** — कोई संख्यात्मक `returned_code` नहीं है (वह MT5 का है); त्रुटियाँ अपवाद हैं।

---

## 🔗 उपयोग उदाहरण

> ⚠️ ये **कनेक्टेड (डेमो) अकाउंट पर असली ऑर्डर** लगाते हैं। 0.01 लॉट इस्तेमाल करें और साफ़ करें।

### 1) मार्केट BUY खोलें

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"खुला #{res.ticket} {res.volume} लॉट @ {res.price:.5f}")
    return res.ticket
```

### 2) SL/TP, टिप्पणी और magic के साथ मार्केट SELL

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # शॉर्ट के लिए 20 पिप्स ऊपर
    tp = round(q.bid - 0.0030, 5)   # 30 पिप्स नीचे
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="demo sell", magic_number=777,
    )
    print(f"खुला #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) बाज़ार से नीचे BUY LIMIT लगाएं

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # वर्तमान ask से 30 पिप्स नीचे
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"BUY LIMIT लगाया #{res.ticket} @ {price}")
    return res.ticket
```

### 4) त्रुटि प्रबंधन के साथ मज़बूत भेजना

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err

async def safe_buy(account, symbol="EURUSD", lots=0.01):
    try:
        res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
        return res.ticket
    except ApiExceptionMT4 as e:
        code = e.error.mql_error_int_code
        if code == err.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:      # 134
            print("पर्याप्त धन नहीं")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP भाव के बहुत पास")
        else:
            print(f"अस्वीकृत: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ सावधानियां

* **पेंडिंग ऑर्डर को `price` चाहिए।** `*LIMIT`/`*STOP` ऑर्डर में इसे छोड़ने पर विफलता होती है।
* **SL/TP भाव हैं।** और `TradeStopsLevel` का पालन करना चाहिए — बहुत पास के स्टॉप `ERR_INVALID_STOPS` (130) उठाते हैं।
* **असामान्यीकृत वॉल्यूम/भाव।** ब्रोकर के स्टेप/डिजिट से बाहर मान अस्वीकृत होते हैं (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129)।
* **अस्वीकृति अपवाद हैं**, रिटर्न कोड नहीं — ट्रेडिंग कॉल हमेशा `try/except ApiExceptionMT4` में लपेटें।
* **डेमो साफ़ करें।** जो खोलें उसे [order_close_delete](order_close_delete.md) से बंद करें।

---

## 🧪 परीक्षण सुझाव

* **सफल परिदृश्य (डेमो)।** 0.01 मार्केट BUY धनात्मक `ticket` लौटाता है; टिकट [opened_orders](../2. Orders_History/opened_orders.md) में दिखता है।
* **पूरा चक्र।** खोलें फिर टिकट को [order_close_delete](order_close_delete.md) करें; वह `opened_orders` से निकल जाता है।
* **विफलता परिदृश्य।** बहुत बड़ा वॉल्यूम भेजें और समझदार `mql_error_int_code` के साथ `ApiExceptionMT4` की पुष्टि करें।

---

## 📚 यह भी देखें

* [ऑर्डर संशोधित करें](order_modify.md)
* [ऑर्डर बंद / हटाएं](order_close_delete.md)
* [विपरीत ऑर्डर से बंद करें](order_close_by.md)
* [खुले ऑर्डर](../2. Orders_History/opened_orders.md)

* **वापस जाएं:** [ट्रेडिंग ऑपरेशन — अवलोकन](Trading_Operations.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
