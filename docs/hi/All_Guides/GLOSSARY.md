# PyMT4 शब्दावली

> प्रोजेक्ट-विशिष्ट शब्द और अवधारणाएं। यह शब्दावली PyMT4 की आर्किटेक्चर, घटकों और कोडबेस में प्रयुक्त ट्रेडिंग ऑटोमेशन शब्दावली को कवर करती है।

---

## 🏗️ आर्किटेक्चर शब्द

### तीन-स्तरीय आर्किटेक्चर

PyMT4 का मूल डिज़ाइन पैटर्न, तीन अमूर्तता स्तरों के साथ:

- **स्तर 1 (MT4Account):** MT4 टर्मिनल के साथ लो-लेवल gRPC संचार
- **स्तर 2 (MT4Service):** MT4Account पर टाइप्ड फ़साड, सुविधाजनक ट्रेड सहायक के साथ
- **स्तर 3 (MT4Sugar):** तैयार पैटर्न के साथ हाई-लेवल एक-पंक्ति API

---

### MT4Account

**🔹 स्तर 1 - लो-लेवल API**

gRPC प्रोटोकॉल के ज़रिए MT4 टर्मिनल तक सीधी पहुँच देने वाली आधार लेयर।

**मुख्य विशेषताएं:**

- MT4 टर्मिनल पर raw gRPC कॉल
- स्वचालित पुनःकनेक्शन के साथ अंतर्निहित कनेक्शन स्थिरता (`execute_with_reconnect`)
- protobuf Request/Response ऑब्जेक्ट के साथ काम करती है
- पूरा नियंत्रण, अधिकतम जटिलता
- **18 मुख्य API मेथड** (अकाउंट, ऑर्डर, हिस्ट्री, सिंबल/भाव, ट्रेडिंग, स्ट्रीमिंग) तथा कनेक्शन और स्ट्रीम सहायक
- protobuf Data ऑब्जेक्ट लौटाती है
- टर्मिनल सेशन GUID (`terminalInstanceGuid`) के ज़रिए सेशन प्रबंधन

**कब उपयोग करें:** उन्नत उपयोगकर्ता जिन्हें सूक्ष्म नियंत्रण, कस्टम इंटीग्रेशन या कस्टम रैपर बनाना हो।

**स्थान:** `package/MetaRpcMT4/mt4_account.py` (~1200 पंक्तियां)

**दस्तावेज़:** [MT4Account API संदर्भ](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 स्तर 2 - टाइप्ड फ़साड**

मध्य लेयर जो proto के दोहराव वाले कोड के बिना सरल मेथड सिग्नेचर देती है।

**मुख्य विशेषताएं:**

- **MT4Account के सभी 18 ऑपरेशन** एक-से-एक लपेटती है (वही नाम: `account_summary`, `opened_orders`, `orders_history`, `order_send`, `quote`, …)
- सुविधाजनक **ट्रेड सहायक** जोड़ती है: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`, `close`, `close_by`, `close_partial`, `modify_sl_tp`
- साझा ऑर्डर डिफ़ॉल्ट के लिए `order_send_with_defaults` / `set_trade_defaults`
- `service.sugar` प्रॉपर्टी के ज़रिए हाई-लेवल लेयर उपलब्ध कराती है
- मुख्य उद्देश्य: वह आर्किटेक्चरल मिडलवेयर लेयर जिस पर MT4Sugar बनी है

**कब उपयोग करें:** कस्टम रणनीतियां बनाना जिन्हें Sugar से अधिक नियंत्रण चाहिए, लेकिन MT4Account जितना दोहराव वाला कोड नहीं।

**स्थान:** `app/MT4Service.py` (~985 पंक्तियां)

**दस्तावेज़:** [MT4Service अवलोकन](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 स्तर 3 - सुविधाजनक API**

सामान्य ट्रेडिंग ऑपरेशन के लिए हाई-लेवल API।

**मुख्य विशेषताएं:**

- असिंक्रोनस कॉन्टेक्स्ट-मैनेजर समर्थन (`async with MT4Sugar(service) as sugar`)
- पिप्स-प्रथम सहायक (`sl_pips` / `tp_pips`, `pips_to_price`, `price_to_pips`)
- एकीकृत ऑर्डर एंट्री (`place_order`) स्मार्ट डिफ़ॉल्ट के साथ (`set_defaults` / `with_defaults`)
- एक-पंक्ति ऑपरेशन और बैकग्राउंड वॉचर
- हर जगह टाइप हिंट
- **~60 हाई-लेवल मेथड**
- अधिकांश उपयोग मामलों के लिए **सर्वोत्तम शुरुआती बिंदु**

**मुख्य फ़ीचर:**

- `buy_market(symbol, lots=...)` - एक पंक्ति में मार्केट ऑर्डर खोलना
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - जोखिम के अनुसार स्वचालित लॉट आकार
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - पिप्स में SL/TP के साथ खोलना
- `set_trailing_stop(ticket, distance_pips=...)` - सर्वर-साइड शैली की ट्रेलिंग
- `close_all(symbol=...)` - सामूहिक बंद / आपातकालीन निकास

**कब उपयोग करें:** तेज़ विकास, प्रोटोटाइपिंग, सरल रणनीतियां, त्वरित स्क्रिप्ट।

**स्थान:** `app/MT4Sugar.py` (~2230 पंक्तियां)

**दस्तावेज़:** [MT4Sugar संदर्भ](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 Python-विशिष्ट अवधारणाएं

### Async/Await पैटर्न
Python का अंतर्निहित असिंक्रोनस प्रोग्रामिंग मॉडल।

**PyMT4 के सभी मेथड async हैं:**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # बनाएं और कनेक्ट करें
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # सभी async ऑपरेशन के लिए 'await' उपयोग करना आवश्यक है
    summary = await account.account_summary()
    print(f"बैलेंस: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# async फ़ंक्शन चलाएं
asyncio.run(main())
```

**async क्यों?**

- gRPC कॉल के लिए नॉन-ब्लॉकिंग I/O
- कई ऑपरेशन के लिए बेहतर प्रदर्शन
- स्ट्रीमिंग डेटा कुशलता से संभाल सकता है
- नेटवर्क ऑपरेशन के लिए मानक Python पैटर्न

**दस्तावेज़:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### डेटाक्लास
Python के संरचित डेटा कंटेनर।

**Strategy लेयर साफ़, टाइप्ड कॉन्फ़िगरेशन के लिए `@dataclass` प्रीसेट उपयोग करती है:**
```python
from dataclasses import dataclass

@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True
    entry_price: float | None = None
    lots: float | None = None
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None

@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None
    be_plus_pips: float | None = None
```

> अकाउंट डेटा (`account_summary`) **protobuf ऑब्जेक्ट** के रूप में आता है, डेटाक्लास के रूप में नहीं।
> इसके टाइप्ड फ़ील्ड सीधे एक्सेस करें:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**डेटाक्लास के लाभ:**

- IDE ऑटोकम्प्लीट के लिए टाइप हिंट
- साफ़ एट्रिब्यूट एक्सेस (dict कुंजी नहीं)
- स्वचालित `__repr__` और `__eq__`

---

### असिंक्रोनस जनरेटर
डेटा को असिंक्रोनस रूप से स्ट्रीम करने का Python तरीका।

**लो-लेवल स्ट्रीमिंग मेथड असिंक्रोनस जनरेटर लौटाते हैं:**
```python
# स्ट्रीमिंग एक असिंक्रोनस जनरेटर लौटाती है
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # कभी भी break कर सकते हैं
    if some_condition:
        break

# लूप समाप्त होने पर स्वचालित सफ़ाई
```

**महत्वपूर्ण नियम:**

- डेटा उपभोग के लिए `async for` उपयोग करें
- break करने पर जनरेटर अपने आप रुक जाता है
- मैन्युअल सफ़ाई की ज़रूरत नहीं

**टाइमआउट के साथ उदाहरण:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("प्रोसेसिंग टाइमआउट")
```

---

### अकाउंट स्थिति पढ़ना
MT4Sugar बैलेंस/इक्विटी को प्रॉपर्टी के रूप में **उपलब्ध नहीं** कराता। अकाउंट स्थिति
`account_summary()` से आती है (Service या Account के ज़रिए), जो protobuf ऑब्जेक्ट लौटाता है:

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

लाइव भाव के लिए Sugar भाव सहायक उपयोग करें:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # पिप्स में स्प्रेड
```

---

### कॉन्टेक्स्ट मैनेजर
संसाधनों की स्वचालित सफ़ाई के लिए Python पैटर्न।

**MT4Sugar `async with` का समर्थन करता है:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)

service = MT4Service(account)

# कॉन्टेक्स्ट मैनेजर के साथ sugar उपयोग करें
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# मैन्युअल चैनल सफ़ाई फिर भी अनुशंसित है
await account.channel.close()
```

**context manager क्यों?**

- साफ़ कोड संरचना
- मानक Python पैटर्न
- सीमित दायरे में संसाधन उपयोग

**महत्वपूर्ण: मैन्युअल चैनल सफ़ाई**

`account.channel` MT4 टर्मिनल से gRPC कनेक्शन है। यह करने के लिए `await account.channel.close()` कॉल करें:

- स्थायी gRPC कनेक्शन बंद करना
- नेटवर्क संसाधन मुक्त करना
- कनेक्शन लीक रोकना

**उचित सफ़ाई के साथ अनुशंसित पैटर्न:**

```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )

    service = MT4Service(account)
    sugar = service.sugar

    # यहाँ काम करें
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # हमेशा सफ़ाई करें
```

---

## 📦 तकनीकी अवधारणाएं

### नॉर्मलाइज़ेशन
ट्रेडिंग पैरामीटर को ब्रोकर आवश्यकताओं के अनुसार समायोजित करना।

**क्या नॉर्मलाइज़ होता है:**

- **वॉल्यूम (लॉट):** ब्रोकर के वॉल्यूम स्टेप पर राउंड (जैसे 0.01)
- **भाव:** सिंबल के अंक/टिक आकार पर राउंड (जैसे EURUSD के लिए 5 दशमलव)

**PyMT4 में:** MT4Sugar स्पष्ट सहायक देता है ताकि आपको अनुमान न लगाना पड़े:

```python
# लॉट आकार को ब्रोकर के वॉल्यूम स्टेप पर राउंड करें
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# भाव को सिंबल के अंकों पर राउंड करें
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# सिंबल के लिए Point / pip आकार
point = await sugar.point("EURUSD")       # जैसे 0.00001 (5-अंकीय ब्रोकर)
pip   = await sugar.pip_size("EURUSD")    # जैसे 0.0001
```

> `buy_market` / `buy_limit` / … लॉट और भाव आंतरिक रूप से नॉर्मलाइज़ करते हैं, इसलिए मैन्युअल
> नॉर्मलाइज़ेशन केवल आपके अपने गणनाओं के लिए आवश्यक है।

---

### जोखिम-आधारित लॉट गणना
निश्चित लॉट आकार के बजाय अकाउंट जोखिम के आधार पर पोज़िशन आकार निकालना।

**मेथड (MT4Sugar):**

```python
# दिए गए % जोखिम और पिप्स में SL दूरी के लिए लॉट आकार
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# जोखिम-आधारित लॉट से खोलें
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# दिए गए लॉट + SL दूरी के लिए मौद्रिक जोखिम
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**उपयोग मामला:** सभी ट्रेड में सुसंगत जोखिम प्रबंधन।

---

### Points बनाम Pips
**Point:** किसी सिंबल की सबसे छोटी भाव गति (1 टिक)।

**Pip:** पारंपरिक फ़ॉरेक्स इकाई (अधिकांश जोड़ों के लिए 0.0001)।

**संबंध:**

- **5-अंकीय ब्रोकर:** 1 pip = 10 points (EURUSD: 1.10000 → 1.10010 = 1 pip)
- **3-अंकीय ब्रोकर:** 1 pip = 10 points (USDJPY: 110.000 → 110.010 = 1 pip)

**PyMT4 में:** MT4Sugar **पिप्स-प्रथम** है — हाथ से गणना के बजाय सहायक से बदलें:

```python
# pip आकार / point आकार
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# पिप्स <-> निरपेक्ष भाव अंतर बदलें
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### पिप्स-आधारित ऑर्डर एंट्री
पिप्स में व्यक्त SL/TP के साथ ऑर्डर खोलना (फ़ॉरेक्स ट्रेडरों के लिए परिचित)।

**मेथड (MT4Sugar):**

```python
# पिप्स में SL/TP के साथ मार्केट ऑर्डर
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# पेंडिंग ऑर्डर: निरपेक्ष भाव + पिप्स में SL/TP
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> pip वेरिएंट के बजाय निरपेक्ष `sl_price=` / `tp_price=` भी पास कर सकते हैं।

---

### ट्रेलिंग स्टॉप
गतिशील Stop Loss जो मुनाफ़े की दिशा में भाव का अनुसरण करता है।

**PyMT4 में:** MT4Sugar आपके लिए बैकग्राउंड ट्रेलिंग वर्कर चलाता है:

```python
# ट्रेलिंग शुरू करें: SL को भाव से ~20 पिप्स पीछे रखें, 5-पिप स्टेप में अपडेट करें
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# उस टिकट की ट्रेलिंग रोकें
await sugar.unset_trailing_stop(ticket)
```

**उपयोग मामला:** ट्रेंडिंग बाज़ारों में मुनाफ़ा लॉक करना।

---

### ब्रेकईवन
जोखिम समाप्त करने के लिए Stop Loss को एंट्री भाव पर (या उससे आगे) ले जाना।

**मेथड (MT4Sugar):**
```python
# एंट्री भाव से ब्रेकईवन भाव निकालें (सिंक सहायक — await नहीं)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# ऑर्डर पर्याप्त मुनाफ़े में आने पर SL को स्वचालित रूप से ब्रेकईवन पर ले जाएं
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# या SL को मैन्युअल रूप से निरपेक्ष भाव पर ले जाएं
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### हेजिंग
वर्तमान लाभ/हानि स्तर लॉक करने के लिए विपरीत ऑर्डर खोलना।

**कार्यान्वयन:**
```python
# मुख्य ऑर्डर
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... भाव आपके विरुद्ध चलता है ...

# हेज
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**चेतावनी:** सभी ब्रोकर/नियम हेजिंग की अनुमति नहीं देते। अमेरिकी ब्रोकर आमतौर पर इसका समर्थन नहीं करते।

---

### पेंडिंग ऑर्डर
वह ऑर्डर जो भाव निर्दिष्ट स्तर पर पहुँचने पर स्वचालित रूप से निष्पादित होता है।

**प्रकार:**

- **BUY LIMIT:** वर्तमान से **नीचे** भाव पर खरीदें (पुलबैक, फिर ऊपर की अपेक्षा)
- **SELL LIMIT:** वर्तमान से **ऊपर** भाव पर बेचें (रैली, फिर नीचे की अपेक्षा)
- **BUY STOP:** वर्तमान से **ऊपर** भाव पर खरीदें (ऊपर की ओर ब्रेकआउट)
- **SELL STOP:** वर्तमान से **नीचे** भाव पर बेचें (नीचे की ओर ब्रेकआउट)

**मेथड (MT4Sugar):**
```python
# SL/TP के बिना Buy limit
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# पिप्स में SL/TP के साथ Buy limit
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# निरपेक्ष SL/TP के साथ Sell stop
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# पेंडिंग ऑर्डर रद्द करें (वैकल्पिक रूप से सिंबल/magic से फ़िल्टर)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 gRPC और प्रोटोकॉल शब्द

### gRPC
HTTP/2 का उपयोग करने वाला उच्च-प्रदर्शन RPC (Remote Procedure Call) फ़्रेमवर्क।

**PyMT4 में:**

- MT4Account स्तर MetaRPC गेटवे को gRPC अनुरोध भेजता है
- सभी ऑपरेशन के लिए Request/Response पैटर्न
- नॉन-ब्लॉकिंग कॉल के लिए Async/await

**कनेक्शन सेटअप:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)
```

**दस्तावेज़:** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers - Google का भाषा-निरपेक्ष डेटा सीरियलाइज़ेशन फ़ॉर्मैट।

**PyMT4 में:**

- सभी MT4Account मेथड protobuf Request/Response संदेश उपयोग करते हैं
- `MetaRpcMT4.mt4_term_api_*_pb2` मॉड्यूल में जनरेट होते हैं
- कुशल बाइनरी सीरियलाइज़ेशन, टाइप-सुरक्षित संदेश संरचनाएं

**उदाहरण:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ENUM मान जनरेट किए गए pb2 मॉड्यूल पर रहते हैं
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account protobuf Data ऑब्जेक्ट लौटाता है। MT4Service और MT4Sugar आमतौर पर ज़रूरी भागों को
> सादे Python प्रकारों (float, int, dict, int ticket) में खोल देते हैं।

---

### Return Codes और त्रुटियां
PyMT4 में ट्रेड विफलताएं कैसे सामने आती हैं।

- **MT4Account** सर्वर त्रुटि लौटाने पर `ApiExceptionMT4` उठाता है, और
  कनेक्ट करने से पहले मेथड कॉल करने पर `ConnectExceptionMT4` उठाता है।
- **MT4Sugar** संरचित विवरण के साथ `MT4Error` उपवर्ग उठाता है (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`)।
- ऑर्डर सहायक सफलता पर **टिकट संख्या** (`int`) लौटाते हैं।

**उदाहरण:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"ट्रेड सफल! टिकट: {ticket}")
except OrderRejected as e:
    print(f"ऑर्डर अस्वीकृत: {e}")
except ApiExceptionMT4 as e:
    print(f"सर्वर त्रुटि: {e}")
```

**दस्तावेज़:** [Return Codes संदर्भ](RETURN_CODES_REFERENCE.md)

---

### 📡 स्ट्रीमिंग पैटर्न
रीयल-टाइम डेटा स्ट्रीम।

**लो-लेवल (MT4Account पर असिंक्रोनस जनरेटर):**
```python
# टिक डेटा स्ट्रीम करें
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # स्वचालित सफ़ाई

# ट्रेड इवेंट स्ट्रीम करें
async for ev in account.on_trade():
    print(f"प्रकार: {ev.type}")

# खुले-ऑर्डर P&L अपडेट स्ट्रीम करें
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**हाई-लेवल (MT4Sugar पर कॉलबैक वॉचर):**
```python
# कॉलबैक पंजीकृत करें; watch id लौटाता है
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... बाद में ...
await sugar.unwatch(watch_id)
```

**टाइमआउट के साथ (Python 3.11+):**
```python
import asyncio

async with asyncio.timeout(60):  # अधिकतम 60 सेकंड
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**दस्तावेज़:** [gRPC स्ट्रीम प्रबंधन](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ ट्रेडिंग शब्द

### बुनियादी ट्रेडिंग शब्द

MT4 के साथ काम करने से पहले हर ट्रेडर को समझने योग्य मूल ट्रेडिंग अवधारणाएं।

| शब्द | विवरण | उदाहरण / विवरण |
|------|-------------|-------------------|
| **Bid** | वह भाव जिस पर ब्रोकर आपसे **खरीदता** है (आप Bid पर **बेचते** हैं) | EURUSD Bid: 1.10000 |
| **Ask** | वह भाव जिस पर ब्रोकर आपको **बेचता** है (आप Ask पर **खरीदते** हैं) | EURUSD Ask: 1.10002 |
| **Spread** | Ask और Bid का अंतर (ब्रोकर का कमीशन) | Ask 1.10002 − Bid 1.10000 = 2 पिप्स स्प्रेड |
| **Long / Buy** | BUY ऑर्डर खोलना (भाव ऊपर जाने पर मुनाफ़ा) | 1.10000 पर EURUSD खरीदें, 1.10050 पर बंद करें = +50 पिप्स |
| **Short / Sell** | SELL ऑर्डर खोलना (भाव नीचे जाने पर मुनाफ़ा) | 1.10000 पर EURUSD बेचें, 1.09950 पर बंद करें = +50 पिप्स |
| **Order** | अकाउंट पर एक ट्रेड — मार्केट या पेंडिंग (MT4 में एक ही ऑर्डर सूची है) | 1.10000 पर BUY 0.1 लॉट EURUSD |
| **Market Order** | वर्तमान भाव पर तुरंत निष्पादित होने वाला ऑर्डर | वर्तमान Ask भाव पर BUY EURUSD |
| **Pending Order** | भाव किसी स्तर पर पहुँचने पर स्वचालित रूप से ट्रिगर होने वाला ऑर्डर | 1.09950 पर BUY LIMIT |
| **Lot / Volume** | पोज़िशन आकार (1 लॉट = आधार मुद्रा की 100,000 इकाइयां) | 0.01 लॉट = 1,000 इकाइयां (माइक्रो लॉट) |
| **Stop Loss (SL)** | हानि सीमित करने के लिए स्वचालित निकास का भाव स्तर | 1.09950 पर SL हानि को 50 पिप्स तक सीमित करता है |
| **Take Profit (TP)** | मुनाफ़ा लेने के लिए स्वचालित निकास का भाव स्तर | 1.10050 पर TP 50 पिप्स मुनाफ़ा लॉक करता है |
| **Pip** | भाव गति की मानक इकाई (अधिकांश फ़ॉरेक्स के लिए 0.0001) | EURUSD: 1.10000 → 1.10010 = 1 pip |
| **Point** | सबसे छोटी भाव गति (1 टिक) | 5-अंकीय ब्रोकर के लिए: 1 pip = 10 points |
| **Leverage** | ब्रोकर से उधार लिया गया पूंजी (जैसे 1:100) | 1:100 पर $1,000 मार्जिन से $100,000 नियंत्रित करें |
| **Margin** | खुले ऑर्डर के लिए जमानत के रूप में बंद धनराशि | 1:100 पर 1 लॉट EURUSD ≈ $1,000 मार्जिन |
| **Free Margin** | नए ऑर्डर खोलने के लिए उपलब्ध धनराशि | इक्विटी − मार्जिन |
| **Balance** | खुले ऑर्डर को ध्यान में रखे बिना अकाउंट धनराशि | प्रारंभिक जमा + बंद ट्रेड का P/L |
| **Equity** | अकाउंट का वर्तमान मूल्य (बैलेंस ± फ़्लोटिंग P/L) | बैलेंस $10,000 + फ़्लोटिंग $500 = इक्विटी $10,500 |
| **Floating P/L** | खुले ऑर्डर का अवास्तविक लाभ/हानि | ऑर्डर अभी +$50 (अभी बंद नहीं हुआ) |
| **Margin Level** | इक्विटी और मार्जिन का अनुपात (%) | इक्विटी $10,500 / मार्जिन $1,000 = 1050% |
| **Margin Call** | Margin Level सीमा से नीचे गिरने पर चेतावनी | ब्रोकर 100% Margin Level पर चेतावनी देता है |
| **Stop Out** | Margin Level गंभीर रूप से कम होने पर जबरन बंद | ब्रोकर ~50% Margin Level पर ऑर्डर बंद करता है |
| **Drawdown** | चरम बैलेंस/इक्विटी से गिरावट | चरम $11,000 → $10,000 = $1,000 ड्रॉडाउन |
| **Slippage** | अपेक्षित और निष्पादित भाव का अंतर | अनुरोध 1.10000, फ़िल 1.10003 = 3 pts स्लिपेज |

**API उपयोग के लिए महत्वपूर्ण:**

```python
# भाव
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# अकाउंट स्थिति
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# खुले ऑर्डर
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# ऑर्डर बंद करें
await sugar.close(buy_ticket)

# SL/TP संशोधित करें (निरपेक्ष भाव)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### जोखिम राशि
Stop Loss लगने पर आप जितनी अकाउंट राशि जोखिम में डालने को तैयार हैं।

**इसमें उपयोग:**

```python
# 50-पिप SL के साथ 2% जोखिम के लिए लॉट आकार
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# जोखिम-आधारित लॉट से खोलें
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### ग्रिड ट्रेडिंग
वर्तमान भाव के आसपास समान अंतराल पर कई पेंडिंग ऑर्डर लगाने की रणनीति।

**यह कैसे काम करता है:**

1. वर्तमान भाव के नीचे Buy Limit ऑर्डर लगाएं (जैसे हर 20 पिप्स)
2. वर्तमान भाव के ऊपर Sell Limit ऑर्डर लगाएं (जैसे हर 20 पिप्स)
3. भाव के दोलन पर ऑर्डर ट्रिगर होते हैं और TP पर बंद होते हैं
4. रेंजिंग बाज़ारों में सबसे अच्छा काम करता है

**कार्यान्वयन:**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Ask के नीचे Buy Limit
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Bid के ऊपर Sell Limit
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> प्रोजेक्ट तैयार `grid_dca` ऑर्केस्ट्रेटर के साथ आता है — रणनीति दस्तावेज़ देखें।

**चेतावनी:** उच्च अस्थिरता कई ऑर्डर ट्रिगर कर सकती है, जिससे एक्सपोज़र बढ़ता है।

---

### स्कैल्पिंग
छोटे मुनाफ़े (5–25 पिप्स) और तंग स्टॉप (10–20 पिप्स) वाली तेज़ रणनीति।

**कार्यान्वयन:**
```python
# 10-पिप SL, 15-पिप TP के साथ स्कैल्प
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### न्यूज़ ट्रेडिंग (OCO स्ट्रैडल)
बड़ी न्यूज़ घटना से पहले भाव के दोनों ओर स्टॉप ऑर्डर लगाना।

**कार्यान्वयन:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 पिप्स

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... एक पक्ष ट्रिगर होने के बाद, शेष पेंडिंग ऑर्डर हटाएं ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> प्रोजेक्ट तैयार `oco_straddle` ऑर्केस्ट्रेटर के साथ आता है — रणनीति दस्तावेज़ देखें।

**चेतावनी:** न्यूज़ के दौरान स्लिपेज दोनों ऑर्डर ट्रिगर कर सकता है।

---

### वॉल्यूम सीमाएं
ऑर्डर आकार पर ब्रोकर प्रतिबंध (न्यूनतम / अधिकतम / स्टेप)।

**PyMT4 में:** `normalize_lot` किसी भी मान को ब्रोकर की अनुमत सीमा और स्टेप में बैठाता है:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (स्टेप 0.01)
```

कच्चा न्यूनतम/अधिकतम/स्टेप MT4Account स्तर पर `symbol_params_many` से आता है, यदि आपको
वे स्पष्ट रूप से चाहिए।

---

## 🔑 कॉन्फ़िगरेशन शब्द

### सेटिंग्स फ़ाइल
उदाहरण कनेक्शन सेटिंग्स `examples/0_common/settings.json` से पढ़ते हैं:

```json
{
  "user": 12345678,
  "password": "YOUR_MT4_PASSWORD",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

`examples/0_common/demo_helpers.py` यह फ़ाइल लोड करता है और दो एनवायरनमेंट
वेरिएबल भी मानता है, जो सेट होने पर फ़ाइल को ओवरराइड करते हैं:

```bash
MRPC_API_KEY=mrpc_live_...        # api_key को ओवरराइड करता है
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # grpc_server को ओवरराइड करता है
```

**Python में लोड करें:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **वास्तविक क्रेडेंशियल कभी कमिट न करें।** कमिट की गई `settings.json` में
> प्लेसहोल्डर होते हैं; `.terminal_id` git-ignored है।

---

## क्रॉस-कंपोनेंट शब्द

### बैच ऑपरेशन
एक साथ कई ऑर्डर पर कोई क्रिया चलाना।

**मेथड (MT4Sugar):**
```python
# सभी खुले ऑर्डर बंद करें (वैकल्पिक फ़िल्टर के साथ)
await sugar.close_all()                    # सब कुछ
await sugar.close_all(symbol="EURUSD")     # सिंबल के अनुसार
await sugar.close_all(only_profit=True)    # केवल लाभ वाले

# पेंडिंग ऑर्डर रद्द करें
await sugar.cancel_pendings(symbol="EURUSD")
```

**उपयोग मामला:** आपातकालीन निकास, सेशन-अंत सफ़ाई, रणनीति रीसेट।

---

### 📝 हिस्ट्री क्वेरी
विश्लेषण के लिए पिछले ऑर्डर प्राप्त करना।

**लो-लेवल (MT4Account):**
```python
from datetime import datetime, timedelta, timezone
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

to_time = datetime.now(timezone.utc)
from_time = to_time - timedelta(days=30)

history = await account.orders_history(
    sort_mode=account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time=from_time,
    to_time=to_time,
    page_number=0,
    items_per_page=100,
)
```

**हाई-लेवल (MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**उपयोग मामला:** प्रदर्शन विश्लेषण, ट्रेड लॉग, रणनीति सत्यापन।

---

### शैक्षिक प्रोजेक्ट

PyMT4 उदाहरण और सहायक शैक्षिक सामग्री और API प्रदर्शन हैं, प्रोडक्शन ट्रेडिंग सिस्टम **नहीं**।

**निहितार्थ:**

- कोड और पैटर्न का अध्ययन करें ✅
- अपनी ज़रूरत के अनुसार बदलें ✅
- डेमो अकाउंट पर टेस्ट करें ✅
- अपनी रणनीतियों के टेम्पलेट के रूप में उपयोग करें ✅
- वास्तविक धन के साथ ज्यों का त्यों उपयोग न करें ❌
- प्रोडक्शन-स्तर के जोखिम प्रबंधन की अपेक्षा न करें ❌

**याद रखें:** ये शैक्षिक उदाहरण हैं, युद्ध-परीक्षित प्रोडक्शन सिस्टम नहीं।

---

## Python-विशिष्ट पैटर्न

### अपवाद हैंडलिंग
API त्रुटियों के लिए Python की त्रुटि-हैंडलिंग व्यवस्था।

**कनेक्शन / API अपवाद:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"कनेक्शन विफल: {e}")
except ApiExceptionMT4 as e:
    print(f"API त्रुटि: {e}")
```

**ट्रेडिंग-ऑपरेशन त्रुटियां (Sugar लेयर):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"ऑर्डर खुला: टिकट {ticket}")
except OrderRejected as e:
    print(f"ऑर्डर अस्वीकृत: {e}")
except MT4Error as e:
    print(f"SDK त्रुटि: {e}")
```

---

### टाइप हिंट
बेहतर IDE समर्थन के लिए Python की वैकल्पिक स्टैटिक टाइपिंग।

**PyMT4 का सारा कोड टाइप हिंट उपयोग करता है:**
```python
from typing import Optional

async def buy_market(
    self,
    symbol: str | None = None,
    *,
    lots: float | None = None,
    sl_pips: float | None = None,
    tp_pips: float | None = None,
) -> int:
    """BUY मार्केट ऑर्डर खोलें। टिकट संख्या लौटाता है।"""
    ...
```

**लाभ:**

- IDE ऑटोकम्प्लीट
- स्टैटिक टाइप जाँच (mypy)
- रनटाइम से पहले त्रुटियां पकड़ना

---

### 🧱 एनम
protobuf मानों के लिए नामित स्थिरांक।

**PyMT4 enums जनरेट किए गए `mt4_term_api_*_pb2` मॉड्यूल पर रहते हैं:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# ऑर्डर ऑपरेशन (order_send द्वारा उपयोग)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# हिस्ट्री सॉर्ट मोड
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> Sugar स्तर पर आप enums को सीधे शायद ही छूते हैं — आप `"buy"` / `"sell"`,
> पिप दूरियां और भाव पास करते हैं, और SDK उन्हें सही enum मानों से मैप करता है।

**दस्तावेज़:** [Enums उपयोग संदर्भ](ENUMS_USAGE_REFERENCE.md)

---

## यह भी देखें

- **[MT4Account API संदर्भ](../MT4Account/MT4Account.Master.Overview.md)** - लो-लेवल API संदर्भ
- **[MT4Service अवलोकन](../MT4Service/MT4Service.Overview.md)** - टाइप्ड फ़साड API
- **[MT4Sugar संदर्भ](../MT4Sugar/MT4Sugar.Master.Overview.md)** - हाई-लेवल Sugar API
- **[gRPC स्ट्रीम प्रबंधन](GRPC_STREAM_MANAGEMENT.md)** - स्ट्रीमिंग सब्सक्रिप्शन गाइड
- **[Return Codes संदर्भ](RETURN_CODES_REFERENCE.md)** - Return codes संदर्भ
- **[उपयोगकर्ता कोड सैंडबॉक्स गाइड](USERCODE_SANDBOX_GUIDE.md)** - कस्टम कोड कैसे लिखें
- **[आपका पहला प्रोजेक्ट](Your_First_Project.md)** - सेटअप और त्वरित शुरुआत गाइड
- **[Enums उपयोग संदर्भ](ENUMS_USAGE_REFERENCE.md)** - सभी उपलब्ध enums
- **[Protobuf Inspector गाइड](PROTOBUF_INSPECTOR_GUIDE.md)** - protobuf प्रकार एक्सप्लोर करें

---

"सुरक्षित ट्रेड करें, साफ़ कोड लिखें, और आपके async फ़ंक्शन हमेशा सहजता से await करें।"
