# सिंबल पैरामीटर

> प्रति-सिंबल नियम पुस्तिका: अंक, लॉट सीमा, स्टॉप्स स्तर, टिक मान, ट्रेड मोड और अधिक — एक सिंबल या सभी के लिए।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.symbol_params_many(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **पेलोड:** `SymbolParamsManyData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** सिंबल की ट्रेडिंग विशिष्टता — वे संख्याएँ जिनकी ऑर्डर का आकार, राउंड और सत्यापन के लिए ज़रूरत होती है।
* **इसकी ज़रूरत क्यों है।** वॉल्यूम/भाव सामान्य करने, ब्रोकर की न्यूनतम स्टॉप दूरी का पालन करने, और प्रति-पिप धन गणना करने के लिए।
* **कब उपयोग करें।** ऑर्डर का आकार तय करने या भेजने से पहले; परिणाम कैश करें और कभी-कभी ताज़ा करें।

---

## 🎯 उद्देश्य

* वॉल्यूम न्यून / अधिकतम / स्टेप / सीमा
* अंक और पॉइंट आकार (परिशुद्धता)
* स्टॉप्स और फ़्रीज़ स्तर (न्यूनतम SL/TP दूरी)
* टिक मान / टिक आकार / कॉन्ट्रैक्ट आकार (P/L गणना)
* ट्रेड मोड, एक्ज़ीक्यूशन मोड, मार्जिन गणना मोड
* स्वैप, मार्जिन, बेस/प्रॉफिट/मार्जिन मुद्राएँ

---

## मेथड सिग्नेचर

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // एक सिंबल; सभी के लिए छोड़ें/खाली रखें
}
```

**पेलोड संदेश:**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo` में 67 फ़ील्ड हैं; ट्रेडिंग से संबंधित नीचे दिए गए हैं।

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `symbol_name` | str, वैकल्पिक | एक सिंबल तक सीमित करें; सभी सिंबल के लिए छोड़ दें। |
| `deadline` | datetime, वैकल्पिक | gRPC कॉल के लिए निरपेक्ष UTC डेडलाइन। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रद्द करने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `SymbolParamsManyData`

`symbol_infos` — `SymbolParamsManyInfo` की सूची। मुख्य फ़ील्ड (PascalCase नामों पर ध्यान दें):

**पहचान और परिशुद्धता**

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `SymbolName` | `str` | सिंबल नाम |
| `Digits` | `int` | भाव के दशमलव स्थान |
| `Point` | `float` | पॉइंट आकार (जैसे 0.00001) |
| `SymDescription` | `str` | मानव-पठनीय विवरण |
| `Path` | `str` | Market Watch पथ/श्रेणी |

**वॉल्यूम (लॉट)**

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | प्रति ऑर्डर न्यून / अधिकतम लॉट |
| `VolumeStep` | `float` | लॉट वृद्धि |
| `VolumeLimit` | `float` | प्रति सिंबल अधिकतम कुल वॉल्यूम (0 = कोई नहीं) |

**ट्रेड नियम**

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | भाव से SL/TP की न्यूनतम दूरी (पॉइंट) |
| `TradeFreezeLevel` | `int` | भाव के पास फ़्रीज़ दूरी (पॉइंट) |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | क्या अनुमत है (पूर्ण / केवल लॉन्ग / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | एक्ज़ीक्यूशन मॉडल |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | मार्जिन गणना मोड |

**P/L और लागत गणना**

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | 1 लॉट के लिए प्रति टिक धन |
| `TradeTickSize` | `float` | एक टिक का भाव परिवर्तन |
| `TradeContractSize` | `float` | प्रति लॉट इकाइयाँ |
| `SwapLong` / `SwapShort` | `float` | स्वैप दरें |
| `MarginInitial` | `float` | प्रति लॉट प्रारंभिक मार्जिन |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | सिंबल मुद्राएँ |

**भाव** (`Bid`, `BidHigh`, `BidLow`, `AskHigh`, `AskLow`, `SessionOpen`, `SessionClose`, …) सुविधा के लिए भी मौजूद हैं।

---

## 🧱 संबंधित enum (proto से)

### `SP_ENUM_SYMBOL_TRADE_MODE` — फ़ील्ड `TradeMode`

| स्थिरांक | मान | अर्थ |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | ट्रेडिंग अक्षम |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | केवल लॉन्ग |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | केवल शॉर्ट |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | केवल क्लोज़ |
| `SYMBOL_TRADE_MODE_FULL` | 4 | पूर्ण पहुँच |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — फ़ील्ड `TradeExeMode`

| स्थिरांक | मान | अर्थ |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | अनुरोध एक्ज़ीक्यूशन |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | तत्काल एक्ज़ीक्यूशन |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | मार्केट एक्ज़ीक्यूशन |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | एक्सचेंज एक्ज़ीक्यूशन |

### `SP_ENUM_TRADE_CALC_MODE` — फ़ील्ड `TradeCalcMode`

| स्थिरांक | मान | अर्थ |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | फ़ॉरेक्स मार्जिन गणना |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | फ़्यूचर्स मार्जिन गणना |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | CFD मार्जिन गणना |

> `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL` आदि के ज़रिए पहुँचें।

---

## 🧩 नोट्स और सुझाव

* **PascalCase फ़ील्ड नाम।** अधिकांश फ़ील्ड `Digits`, `Point`, `VolumeMin`, `TradeMode` हैं — बड़े अक्षरों में, API के अन्य स्थानों के snake_case से अलग।
* **स्टॉप्स स्तर पॉइंट में है, पिप्स में नहीं।** `TradeStopsLevel` पॉइंट में न्यूनतम SL/TP दूरी है — `Point` से रूपांतरित करें (और याद रखें 5-अंकीय सिंबल पर 1 पिप = 10 पॉइंट)।
* **सामान्यीकरण का स्रोत यही है।** `VolumeMin/Max/Step` लॉट राउंड करते हैं; `Digits`/`Point` भाव राउंड करते हैं। MT4Sugar के `normalize_lot` / `normalize_price` इन्हीं पर बने हैं।
* **एक या सभी माँगें।** एक सिंबल के लिए `symbol_name` पास करें; पूरी तालिका लाने के लिए छोड़ दें (बड़ी हो सकती है)।
* **कैश करें।** ये दिन के भीतर शायद ही बदलते हैं — एक बार लाएँ और फिर उपयोग करें, कभी-कभी ताज़ा करें।

---

## 🔗 उपयोग उदाहरण

### 1) ब्रोकर नियमों के अनुसार लॉट सामान्य करें

किसी भी वांछित वॉल्यूम को सही स्टेप पर अनुमत `[min, max]` सीमा में राउंड करें।

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) क्या मेरा SL भाव से पर्याप्त दूर है?

ऑर्डर भेजने से पहले `TradeStopsLevel` के विरुद्ध स्टॉप दूरी सत्यापित करें।

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL बहुत पास: {sl_distance_price:.5f} < न्यूनतम {min_distance:.5f}")
        return False
    return True
```

### 3) एक लॉट के लिए प्रति पिप धन

जोखिम के अनुसार आकार तय करने के लिए एक पिप का P/L मान गणना करें।

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # 5/3-अंकीय सिंबल पर पिप = 10 पॉइंट, अन्यथा 1 पॉइंट
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: {lots} लॉट के लिए प्रति पिप ~{value:.2f} {info.CurrencyProfit}")
    return value
```

---

## ⚠️ सावधानियां

* **PascalCase, snake_case नहीं।** `info.VolumeMin`, `info.volume_min` नहीं — आसान `AttributeError`।
* **पॉइंट बनाम पिप।** `TradeStopsLevel`, `TradeFreezeLevel` और `Point` पॉइंट में हैं; पिप-आधारित SL/TP से तुलना से पहले पिप्स में बदलें।
* **`TradeStopsLevel` 0 हो सकता है।** कुछ ब्रोकर 0 रिपोर्ट करते हैं (कोई न्यूनतम नहीं) — तब SL/TP कहीं भी बैठ सकता है, फिर भी `Digits` तक सामान्य करें।
* **"सभी" के लिए बड़ा पेलोड।** `symbol_name` छोड़ने पर हर सिंबल लौटता है — जब केवल एक चाहिए तो एक माँगें।

---

## 🧪 परीक्षण सुझाव

* **एक सिंबल।** `symbol_params_many("EURUSD").symbol_infos` में एक प्रविष्टि होती है, `SymbolName == "EURUSD"` के साथ।
* **सामान्यीकरण।** `normalize_lot(..., 0.0234)` `[VolumeMin, VolumeMax]` के भीतर `VolumeStep` का गुणज लौटाता है।
* **सभी सिंबल।** `symbol_name` छोड़ने पर कई प्रविष्टियाँ लौटती हैं; प्रत्येक में धनात्मक `Digits` और `VolumeStep` होते हैं।

---

## 📚 यह भी देखें

* [टिक मान और आकार](tick_value_with_size.md)
* [सिंबल](symbols.md)
* [भाव](quote.md)

* **वापस जाएँ:** [सिंबल और भाव — अवलोकन](Symbols_Quotes.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
