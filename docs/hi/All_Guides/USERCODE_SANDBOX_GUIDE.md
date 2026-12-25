# यूज़र कोड सैंडबॉक्स गाइड

## यह क्या है?

यह Python में कस्टम MT4 ट्रेडिंग कोड लिखने के लिए **आपका सैंडबॉक्स** है। कनेक्शन सेटअप पहले से हो चुका है - आपको केवल अपना ट्रेडिंग लॉजिक जोड़ना है!

## 🏁 त्वरित शुरुआत

1. **main.py में पहले से जुड़ा हुआ**
   - `examples/main.py` खोलें
   - प्रविष्टि **17** ("आपका सैंडबॉक्स") उपयोग के लिए तैयार है

2. **`examples/5_usercode/17_usercode.py` खोलें**
   - अपना कोड लिखें या `run_user_code(account, service, sugar)` के अंदर उदाहरणों का कमेंट हटाएँ

3. **चलाएँ:**
   ```bash
   cd examples
   python main.py usercode
   ```

बस इतना ही! आपका कोड पहले से स्थापित लाइव MT4 कनेक्शन के साथ चलता है।

## उपयोग कैसे करें

सैंडबॉक्स आपको `run_user_code(account, service, sugar)` के अंदर तीन तैयार ऑब्जेक्ट देता है:

- `account` - लो-लेवल gRPC क्लाइंट (`MT4Account`)
- `service` - टाइप्ड फ़साड (`MT4Service`)
- `sugar` - हाई-लेवल हेल्पर (`MT4Sugar`)

### विकल्प 1: किसी उदाहरण का कमेंट हटाएँ

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

सक्रिय करने के लिए बस `#` हटाएँ।

### विकल्प 2: अपना कोड लिखें

```python
# =================================================================
# आपका कोड यहाँ
# =================================================================

# आपकी ट्रेडिंग रणनीति यहाँ...

# =================================================================
```

## उपलब्ध कमांड

```bash
# examples डायरेक्टरी से
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## पहले से क्या कॉन्फ़िगर है

+ **कनेक्शन** - MT4 टर्मिनल gRPC के ज़रिए जुड़ा हुआ
+ **कॉन्फ़िगरेशन** - `examples/0_common/settings.json` से लोड
+ **account** - लो-लेवल gRPC क्लाइंट (`MT4Account`)
+ **service** - टाइप्ड फ़साड (`MT4Service`)
+ **sugar** - हाई-लेवल Sugar API (`MT4Sugar`)
+ **async/await** - सभी मेथड असिंक्रोनस हैं

## 🧩 क्या मैं API स्तर मिला सकता हूँ?

**हाँ!** तीनों ऑब्जेक्ट एक ही कनेक्शन से बात करते हैं:

```python
# लो-लेवल (सीधा gRPC protobuf)
summary = await account.account_summary()
balance_pb = summary.account_balance

# मिड-लेवल (MT4Service) - वही protobuf ऑब्जेक्ट, फ़साड के ज़रिए
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# हाई-लेवल (MT4Sugar) - सुविधाजनक हेल्पर
q = await sugar.last_quote("EURUSD")
```

- `account` - पूर्ण नियंत्रण के लिए (gRPC protobuf)
- `service` - MT4Account के ऊपर टाइप्ड फ़साड
- `sugar` - सबसे सरल एक-पंक्ति कॉल के लिए

## त्वरित संदर्भ

### खाता जानकारी प्राप्त करें

```python
# खाते की स्थिति account_summary() से आती है (protobuf ऑब्जेक्ट)
summary = await service.account_summary()
print(f"बैलेंस: {summary.account_balance:.2f} {summary.account_currency}")
print(f"इक्विटी:  {summary.account_equity:.2f}")
print(f"उपलब्ध मार्जिन: {summary.account_margin_free:.2f}")
```

### वर्तमान भाव प्राप्त करें

```python
# Sugar API
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# Service API
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### मार्केट ऑर्डर खोलें

```python
# Sugar API (lots केवल कीवर्ड आर्ग्युमेंट है)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"ऑर्डर खुला: #{ticket}")
except Exception as e:
    print(f"ऑर्डर विफल: {e}")

# पिप्स में SL/TP के साथ
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# जोखिम के आधार पर लॉट आकार (50-पिप SL के साथ 2%)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### पेंडिंग ऑर्डर लगाएँ

```python
# निरपेक्ष भाव और पिप्स में SL/TP के साथ Buy Limit
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# निरपेक्ष भाव के साथ Buy Stop
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# निरपेक्ष SL/TP भावों के साथ Sell Limit
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### खुले ऑर्डर सूचीबद्ध करें

```python
# Sugar API - dict की सूची लौटाता है
orders = await sugar.find_orders(symbol="EURUSD")
print(f"खुले ऑर्डर: {len(orders)}")
for o in orders:
    print(o)

# Service API - लो-लेवल protobuf
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} लॉट, लाभ: {o.profit:.2f}")
```

### ऑर्डर बंद करें

```python
# किसी विशिष्ट ऑर्डर को बंद करें (मार्केट) या पेंडिंग ऑर्डर हटाएँ
await sugar.close(ticket)

# किसी सिंबल के सभी ऑर्डर बंद करें
await sugar.close_all(symbol="EURUSD")

# सभी ऑर्डर बंद करें (सभी सिंबल)
await sugar.close_all()

# केवल पेंडिंग ऑर्डर रद्द करें
await sugar.cancel_pendings(symbol="EURUSD")
```

### ऑर्डर संशोधित करें

```python
# निरपेक्ष भावों से SL/TP संशोधित करें
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# एंट्री के सापेक्ष पिप्स से SL/TP संशोधित करें
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### लॉट आकार गणना करें

```python
# जोखिम के आधार पर लॉट आकार
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"20-पिप SL के साथ 2% जोखिम के लिए लॉट: {lots:.2f}")

# फिर उसका उपयोग करें
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ त्रुटि प्रबंधन

PyMT4 विफलताओं को **Python exceptions** के रूप में दिखाता है (पोल करने के लिए MT5-शैली का
`returned_code` नहीं है)। ऑर्डर हेल्पर सफलता पर **टिकट नंबर** लौटाते हैं।

- `MT4Account` सर्वर त्रुटियों पर `ApiExceptionMT4` उठाता है, और `ConnectExceptionMT4`
  तब उठाता है जब आप कनेक्ट करने से पहले कोई मेथड कॉल करते हैं।
- `MT4Sugar`, `MT4Error` की उप-क्लासें उठाता है (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`)।

### अनुशंसित पैटर्न

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] ऑर्डर खुला: #{ticket}")
except OrderRejected as e:
    print(f"[X] ऑर्डर अस्वीकृत: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] त्रुटि: {e}")
```

## 📝 दस्तावेज़

- [MT4Account API संदर्भ](../MT4Account/MT4Account.Master.Overview.md) - लो-लेवल API (18 मुख्य मेथड)
- [MT4Service अवलोकन](../MT4Service/MT4Service.Overview.md) - टाइप्ड फ़साड + ट्रेड हेल्पर
- [MT4Sugar संदर्भ](../MT4Sugar/MT4Sugar.Master.Overview.md) - हाई-लेवल Sugar API (~60 मेथड)
- [ENUMS उपयोग संदर्भ](ENUMS_USAGE_REFERENCE.md) - सभी ENUM एक ही जगह
- [रिटर्न कोड संदर्भ](RETURN_CODES_REFERENCE.md) - त्रुटि / रिटर्न कोड

## 🔑 कॉन्फ़िगरेशन

### settings.json

`examples/0_common/settings.json` संपादित करें:

```json
{
  "user": 591129415,
  "password": "YourPassword",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

### एनवायरनमेंट ओवरराइड

`examples/0_common/demo_helpers.py` दो एनवायरनमेंट वेरिएबल सेट होने पर
फ़ाइल को ओवरराइड करने देता है (CI के लिए या JSON संपादित किए बिना सर्वर बदलने के लिए सुविधाजनक):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## सुझाव

1. **सरल शुरुआत करें** - एक बार में एक उदाहरण का कमेंट हटाएँ
2. **Sugar API उपयोग करें** - `buy_market(..., sl_pips=, tp_pips=)` और `calc_lot_by_risk()` लो-लेवल कॉल से आसान हैं
3. **exceptions संभालें** - ट्रेडिंग कॉल को `try/except` में लपेटें
4. **डेमो पर टेस्ट करें** - पहले सुनिश्चित करें कि आप डेमो अकाउंट पर हैं
5. **दस्तावेज़ पढ़ें** - [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) त्रुटि कोड समझाता है
6. **async/await उपयोग करें** - सभी मेथड असिंक्रोनस हैं
7. **टाइप हिंट** - IDE ऑटोकम्प्लीट पर भरोसा करें
8. **उदाहरण देखें** - `examples/` फ़ोल्डर में काम करने वाले उदाहरणों का पूरा सेट है

## सामान्य गलतियाँ

[X] **await का उपयोग भूल गए**
```python
q = sugar.last_quote("EURUSD")  # await भूलें नहीं!
```

[+] **हमेशा await उपयोग करें**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **lots को पोज़िशनल रूप से पास करना**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots केवल कीवर्ड है!
```

[+] **lots को कीवर्ड के रूप में पास करें**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **exceptions न संभालना**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # कोई try/except नहीं!
```

[+] **हमेशा exceptions संभालें**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"ऑर्डर खुला: #{ticket}")
except Exception as e:
    print(f"त्रुटि: {e}")
```

## सहायता प्राप्त करना

- **Protobuf प्रकार**: सभी protobuf परिभाषाओं के लिए `package/MetaRpcMT4/` फ़ोल्डर देखें
- **त्रुटि कोड**: [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) देखें
- **उदाहरण**: काम करने वाले कोड के लिए `examples/` फ़ोल्डर देखें
- **API दस्तावेज़**: API संदर्भ अनुभाग देखें

## उदाहरण: पूरा सैंडबॉक्स फ़ंक्शन

यह `examples/5_usercode/17_usercode.py` में वास्तविक
`run_user_code(account, service, sugar)` को दर्शाता है — कनेक्शन आपके लिए पहले से हो चुका है, इसलिए आप
केवल लॉजिक जोड़ते हैं:

```python
async def run_user_code(account, service, sugar):
    """आपका सैंडबॉक्स। `account`, `service`, `sugar` जुड़े और तैयार हैं।"""

    # खाते की स्थिति
    try:
        summary = await service.account_summary()
        print(f"बैलेंस: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"बैलेंस त्रुटि: {e}")
        return

    # जोखिम के आधार पर लॉट आकार (50-पिप SL के साथ 1%)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"लॉट-आकार त्रुटि: {e}")
        return

    # पिप्स में SL/TP के साथ मार्केट ऑर्डर खोलें
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] ऑर्डर खुला: #{ticket} {lots:.2f} लॉट के साथ")
    except Exception as e:
        print(f"ऑर्डर त्रुटि: {e}")
        return

    print("रणनीति निष्पादन पूरा हुआ!")
```

**शुभ ट्रेडिंग!**
