# सिंबल चयन (Market Watch)

> Market Watch में सिंबल जोड़ें या हटाएँ।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.symbol_select(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **पेलोड:** `SymbolSelectData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** टर्मिनल के Market Watch में सिंबल टॉगल करें (चयन = जोड़ें, अचयन = हटाएँ)।
* **इसकी ज़रूरत क्यों है।** कुछ ब्रोकर सिंबल का भाव या ट्रेड तब तक नहीं देते जब तक वह चुना न गया हो।
* **कब उपयोग करें।** ऐसे सिंबल का भाव/ट्रेड करने से पहले जो अभी Market Watch में न हो।

---

## 🎯 उद्देश्य

* Market Watch में सिंबल जोड़ें
* Market Watch से सिंबल हटाएँ
* `success` के ज़रिए ऑपरेशन की पुष्टि करें

---

## मेथड सिग्नेचर

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = Market Watch में जोड़ें, False = हटाएँ
}
```

**पेलोड संदेश:**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `symbol` | `str` | सिंबल नाम। |
| `select` | `bool` | Market Watch में जोड़ने के लिए `True`, हटाने के लिए `False`। डिफ़ॉल्ट `True`। |
| `deadline` | datetime, वैकल्पिक | gRPC कॉल के लिए निरपेक्ष UTC डेडलाइन। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रद्द करने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `SymbolSelectData`

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `success` | `bool` | यदि चयन/अचयन लागू हुआ तो True |

---

## 🧩 नोट्स और सुझाव

* **भाव/ट्रेड से पहले चुनें** वे सिंबल जो Market Watch में नहीं हैं — कुछ ब्रोकर अचयनित सिंबल के डेटा/ऑर्डर अस्वीकार करते हैं।
* **सफ़ाई के लिए अचयन करें** (`select=False`), लेकिन ऐसा सिंबल न हटाएँ जिसके अभी खुले ऑर्डर या सक्रिय सब्सक्रिप्शन हों।
* **लगभग आइडेम्पोटेंट।** पहले से चुने सिंबल का चयन केवल `success=True` लौटाता है।
* **पहले नाम सत्यापित करें** [symbols](symbols.md) से — अस्तित्वहीन सिंबल का चयन विफल होता है।

---

## 🔗 उपयोग उदाहरण

### 1) सुनिश्चित करें कि सिंबल उपयोग के लिए तैयार है

अपरिचित सिंबल का भाव/ट्रेड करने से पहले कॉल करने वाला हेल्पर।

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"{symbol} चयन नहीं हो सका")
    return res.success

# उपयोग:
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2) जोड़ें फिर हटाएँ

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: bid={q.bid} ask={q.ask}")
    await account.symbol_select(symbol, False)   # सफ़ाई
```

### 3) वॉचलिस्ट तैयार करें

रणनीति को जो कुछ चाहिए, पहले से चुन लें।

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("चयन विफल:", missing)
    return ok
```

---

## ⚠️ सावधानियां

* **अमान्य सिंबल।** अकाउंट पर न होने वाले नाम का चयन विफल होता है (या अपवाद उठाता है) — पहले [symbols](symbols.md) से हल करें।
* **सक्रिय सिंबल अचयन न करें।** खुले ऑर्डर या लाइव स्ट्रीम वाले सिंबल को हटाने से वे बाधित हो सकते हैं।
* **चयन ≠ डेटा गारंटी।** `success=True` का अर्थ है कि यह Market Watch में है; पहला भाव भरते समय अभी भी थोड़ी देर लग सकती है।

---

## 🧪 परीक्षण सुझाव

* **मान्य सिंबल चुनें।** `success=True` लौटाता है; उसके बाद का [quote](quote.md) काम करता है।
* **अचयन।** चुने हुए सिंबल के लिए `select=False` `success=True` लौटाता है।
* **अमान्य नाम।** नकली सिंबल `success=False` लौटाता है या `ApiExceptionMT4` उठाता है।

---

## 📚 यह भी देखें

* [सिंबल](symbols.md)
* [भाव](quote.md)
* [सिंबल पैरामीटर](symbol_params_many.md)

* **वापस जाएँ:** [सिंबल और भाव — अवलोकन](Symbols_Quotes.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
