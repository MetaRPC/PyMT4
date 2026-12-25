# MT4 त्रुटि / रिटर्न कोड संदर्भ - Python

## 🛡️ MT4 त्रुटियाँ कैसे रिपोर्ट करता है

MT5 के विपरीत (जो हर ट्रेड परिणाम पर संख्यात्मक `returned_code` / `TRADE_RETCODE_*` लौटाता है),
**MT4 विफलताओं को Python अपवाद के रूप में रिपोर्ट करता है**। ट्रेडिंग कॉल या तो:

- **सफल होती है** — और अपना डेटा लौटाती है (जैसे `order_send` एक टिकट लौटाता है), या
- **विफल होती है** — और संरचित त्रुटि वाला अपवाद उठाती है।

> PyMT4 में **कोई** `returned_code` फ़ील्ड **नहीं** है और **कोई** `TRADE_RETCODE_*` स्थिरांक **नहीं** हैं।
> क्लासिक MQL4 त्रुटि कोड `MqlErrorCode` enum में रहते हैं (नीचे देखें)।

### त्वरित उदाहरण

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ ऑर्डर खुला: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error संरचित protobuf Error है
    print(f"✗ ट्रेड विफल: {e.error.mql_error_description} "
          f"(कोड {e.error.mql_error_int_code})")
```

**मुख्य बिंदु:** कोई अपवाद नहीं = ट्रेड पूरा हो गया; अपवाद बताता है कि वह *क्यों*
नहीं हुआ।

---

## कोड कहाँ से आते हैं?

त्रुटि कोड मानक **MQL4 त्रुटि कोड** हैं, जो protobuf enum
`MqlErrorCode` में `package/MetaRpcMT4/mrpc_mt4_error_pb2.py` के अंदर परिभाषित हैं। इन्हें
ट्रेडिंग सर्वर लौटाता है और ये उन कोड से मेल खाते हैं जो MQL4 EA के अंदर `GetLastError()` लौटाता है।

---

## त्रुटियाँ API में कैसे दिखती हैं

### लो-लेवल — `MT4Account`

`MT4Account` दो अपवाद प्रकार उठाता है (`MetaRpcMT4.mt4_account` में परिभाषित):

| अपवाद | कब |
|-----------|------|
| `ConnectExceptionMT4` | `connect_by_server_name` / `connect_by_host_port` से पहले कोई मेथड कॉल किया गया |
| `ApiExceptionMT4` | सर्वर ने अनुरोध के लिए त्रुटि लौटाई |

`ApiExceptionMT4.error` एक protobuf `Error` संदेश है, जिसमें ये फ़ील्ड हैं:

| फ़ील्ड | प्रकार | अर्थ |
|-------|------|---------|
| `type` | `ErrorType` | उच्च-स्तरीय श्रेणी: `MRPC`, `MRPC_VALIDATION`, `MRPC_TIMEOUT`, `TERMINAL_API_TIMEOUT`, … |
| `error_code` | `string` | गेटवे त्रुटि कोड (जैसे `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | पढ़ने योग्य गेटवे संदेश |
| `mql_error_code` | `MqlErrorCode` | प्रतीकात्मक MQL4 त्रुटि (जैसे `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | संख्यात्मक MQL4 त्रुटि (जैसे `134`) |
| `mql_error_description` | `string` | MQL4 त्रुटि का विवरण |
| `stack_trace` | `string` | सर्वर-साइड स्टैक ट्रेस (निदान) |
| `command_type_name` | `string` | किस RPC ने त्रुटि उत्पन्न की |

### हाई-लेवल — `MT4Service` / `MT4Sugar`

Sugar लेयर बैकएंड त्रुटियों को
`app/Helper/errors.py` के डोमेन अपवादों में बदलती है:

| अपवाद | किसके लिए उठाया जाता है (संदर्भ के अनुसार) |
|-----------|-------------------------|
| `OrderRejected` | `order_send` / `place_order` विफलताएँ |
| `ModifyRejected` | `order_modify` / `order_close_delete` / `order_close_by` विफलताएँ |
| `ConnectivityError` | पुनः कनेक्ट / सेशन / हैंडशेक समस्याएँ |
| `RateLimitExceeded` | क्लाइंट-साइड रेट-लिमिट सुरक्षा ट्रिगर हुई |
| `MT4Error` | आधार वर्ग / अन्य कुछ भी |

हर `MT4Error` में वैकल्पिक `.code` और `.details` विशेषताएँ होती हैं, और उसका संदेश
मूल लो-लेवल त्रुटि को लपेटता है।

---

## MQL4 त्रुटि कोड (`MqlErrorCode`)

### ट्रेड सर्वर और सामान्य कोड

| कोड | स्थिरांक | अर्थ |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | कोई त्रुटि नहीं (सफलता) |
| **1** | `ERR_NO_RESULT` | कोई त्रुटि नहीं, लेकिन परिणाम अज्ञात |
| **2** | `ERR_COMMON_ERROR` | सामान्य त्रुटि |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | अमान्य ट्रेड पैरामीटर |
| **4** | `ERR_SERVER_BUSY` | ट्रेड सर्वर व्यस्त है |
| **5** | `ERR_OLD_VERSION` | पुराना टर्मिनल संस्करण |
| **6** | `ERR_NO_CONNECTION` | ट्रेड सर्वर से कनेक्शन नहीं |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | पर्याप्त अधिकार नहीं |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | बहुत बार-बार अनुरोध |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | खराब ट्रेड ऑपरेशन |
| **64** | `ERR_ACCOUNT_DISABLED` | खाता अक्षम |
| **65** | `ERR_INVALID_ACCOUNT` | अमान्य खाता |
| **128** | `ERR_TRADE_TIMEOUT` | ट्रेड टाइमआउट |
| **129** | `ERR_INVALID_PRICE` | अमान्य भाव |
| **130** | `ERR_INVALID_STOPS` | अमान्य स्टॉप (SL/TP भाव के बहुत पास) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | अमान्य ट्रेड वॉल्यूम |
| **132** | `ERR_MARKET_CLOSED` | बाज़ार बंद है |
| **133** | `ERR_TRADE_DISABLED` | ट्रेडिंग अक्षम है |
| **134** | `ERR_NOT_ENOUGH_MONEY` | पर्याप्त धन नहीं |
| **135** | `ERR_PRICE_CHANGED` | भाव बदल गया |
| **136** | `ERR_OFF_QUOTES` | कोट उपलब्ध नहीं (कोई भाव नहीं) |
| **137** | `ERR_BROKER_BUSY` | ब्रोकर व्यस्त है |
| **138** | `ERR_REQUOTE` | रीकोट |
| **139** | `ERR_ORDER_LOCKED` | ऑर्डर लॉक है |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | केवल लॉन्ग पोज़िशन की अनुमति |
| **141** | `ERR_TOO_MANY_REQUESTS` | बहुत अधिक अनुरोध |
| **145** | `ERR_TRADE_MODIFY_DENIED` | संशोधन अस्वीकृत (ऑर्डर बाज़ार के बहुत पास) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | ट्रेड संदर्भ व्यस्त है |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | ब्रोकर ने समाप्ति सेटिंग अस्वीकार की |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | बहुत अधिक खुले ऑर्डर / पेंडिंग ऑर्डर |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | हेजिंग निषिद्ध |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | FIFO नियम से निषिद्ध |

> कोड **4000+** (`ERR_NO_MQLERROR`, `ERR_ZERO_DIVIDE`, …) MQL4 *रनटाइम* त्रुटियाँ हैं
> और API ट्रेडिंग में कम ही दिखती हैं। पूरे enum में 112 प्रविष्टियाँ हैं — पूरी सूची के लिए
> `mrpc_mt4_error_pb2` में `MqlErrorCode` देखें।

---

## त्रुटियों की जाँच

### लो-लेवल (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ ऑर्डर #{result.ticket} @ {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("पर्याप्त धन नहीं — वॉल्यूम घटाएँ या मार्जिन जोड़ें")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("बाज़ार बंद है — ट्रेडिंग घंटों में प्रयास करें")
    else:
        print(f"ट्रेड विफल: {e.error.mql_error_description} (कोड {code})")
```

### हाई-लेवल (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ ऑर्डर #{ticket} खुला")
except OrderRejected as e:
    print(f"ऑर्डर अस्वीकृत: {e}")      # संदेश सर्वर त्रुटि को लपेटता है
    print(f"विवरण: {e.details}")     # पेलोड (सिंबल, लॉट, …)
except MT4Error as e:
    print(f"SDK त्रुटि: {e}")
```

---

## अस्थायी त्रुटियों का पुनः प्रयास

कुछ कोड **अस्थायी** हैं और पुनः प्रयास के लिए सुरक्षित हैं (आदर्श रूप से छोटे बैकऑफ़ के साथ):

`ERR_SERVER_BUSY` (4), `ERR_NO_CONNECTION` (6), `ERR_TOO_FREQUENT_REQUESTS` (8),
`ERR_TRADE_TIMEOUT` (128), `ERR_PRICE_CHANGED` (135), `ERR_OFF_QUOTES` (136),
`ERR_BROKER_BUSY` (137), `ERR_REQUOTE` (138), `ERR_TRADE_CONTEXT_BUSY` (146),
`ERR_TOO_MANY_REQUESTS` (141).

```python
import asyncio
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

RETRYABLE = {
    err_pb2.MqlErrorCode.ERR_SERVER_BUSY,
    err_pb2.MqlErrorCode.ERR_NO_CONNECTION,
    err_pb2.MqlErrorCode.ERR_TOO_FREQUENT_REQUESTS,
    err_pb2.MqlErrorCode.ERR_TRADE_TIMEOUT,
    err_pb2.MqlErrorCode.ERR_PRICE_CHANGED,
    err_pb2.MqlErrorCode.ERR_OFF_QUOTES,
    err_pb2.MqlErrorCode.ERR_BROKER_BUSY,
    err_pb2.MqlErrorCode.ERR_REQUOTE,
    err_pb2.MqlErrorCode.ERR_TRADE_CONTEXT_BUSY,
}

async def buy_with_retry(sugar, symbol, lots, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return await sugar.buy_market(symbol, lots=lots)
        except ApiExceptionMT4 as e:
            if e.error.mql_error_int_code in RETRYABLE and attempt < max_retries:
                await asyncio.sleep(attempt)   # 1s, 2s, …
                continue
            raise
    raise RuntimeError(f"failed after {max_retries} attempts")
```

**स्थायी** त्रुटियाँ (पुनः प्रयास न करें): `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133)। अनुरोध या शर्तें ठीक करें।

---

## सर्वोत्तम अभ्यास

### ✅ करें

1. **ट्रेडिंग कॉल को `try/except` में लपेटें** — MT4 विफलताएँ इसी तरह रिपोर्ट करता है।
2. **सटीक कारण पर शाखा के लिए `e.error.mql_error_int_code` जाँचें।**
3. **जादुई संख्याओं के बजाय `MqlErrorCode` enum इस्तेमाल करें** (`ERR_NOT_ENOUGH_MONEY`, `134` नहीं)।
4. **केवल अस्थायी कोड का छोटे बैकऑफ़ के साथ पुनः प्रयास करें।**

### ❌ न करें

1. **`returned_code` को पोल न करें** — MT4 में यह नहीं है; लौटाया गया टिकट पहले से सफलता दर्शाता है।
2. **स्थायी त्रुटियों का पुनः प्रयास न करें** (अपर्याप्त धन, अमान्य स्टॉप, बाज़ार बंद)।
3. **अपवाद चुपचाप न निगलें** — `e.error.mql_error_description` लॉग करें।

---

## त्वरित संदर्भ तालिका

| श्रेणी | कोड | कार्रवाई |
|----------|-------|--------|
| **सफलता** | 0 (`ERR_NO_ERROR`) + लौटाया गया टिकट | जारी रखें |
| **अस्थायी** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | देरी के साथ पुनः प्रयास |
| **अमान्य अनुरोध** | 3, 129, 130, 131 | पैरामीटर ठीक करें |
| **प्रतिबंध** | 132, 133, 140, 149, 150 | ट्रेडिंग शर्तें जाँचें |
| **सीमाएँ** | 134, 148 | वॉल्यूम घटाएँ / ऑर्डर बंद करें |
| **खाता / अधिकार** | 7, 64, 65 | खाता और अनुमतियाँ जाँचें |

---

## यह भी देखें

- [ENUM उपयोग संदर्भ](ENUMS_USAGE_REFERENCE.md) - सभी protobuf enum
- [MT4Account API संदर्भ](../MT4Account/MT4Account.Master.Overview.md) - लो-लेवल API
- [उपयोगकर्ता कोड सैंडबॉक्स गाइड](USERCODE_SANDBOX_GUIDE.md) - व्यवहार में त्रुटि-हैंडलिंग पैटर्न
