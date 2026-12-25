# सिंबल

> अकाउंट पर उपलब्ध सिंबल की पूरी सूची — नाम और उनका इंडेक्स।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.symbols(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **पेलोड:** `SymbolsData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** इस अकाउंट पर ब्रोकर द्वारा दिए गए हर इंस्ट्रूमेंट, `(name, index)` जोड़ों के रूप में।
* **इसकी ज़रूरत क्यों है।** रनटाइम पर ट्रेड योग्य सिंबल खोजने और उपयोगकर्ता इनपुट सत्यापित करने के लिए।
* **कब उपयोग करें।** स्टार्टअप पर, सिंबल पिकर बनाते समय, या किसी अज्ञात नाम का भाव/ट्रेड करने से पहले।

---

## 🎯 उद्देश्य

* ब्रोकर से पूरी सिंबल सूची
* उपयोग से पहले सिंबल नाम सत्यापित करना
* अन्य कॉल के लिए लुकअप (नाम → इंडेक्स) बनाना

---

## मेथड सिग्नेचर

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message SymbolsRequest {
}
```

**पेलोड संदेश:**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `deadline` | datetime, वैकल्पिक | gRPC कॉल के लिए निरपेक्ष UTC डेडलाइन। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रद्द करने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `SymbolsData`

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | सभी उपलब्ध सिंबल |

प्रत्येक `SymbolNameInfo`:

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `symbol_name` | `str` | सिंबल नाम (जैसे `"EURUSD"`) |
| `symbol_index` | `int` | ब्रोकर द्वारा दिया गया इंडेक्स |

---

## 🧩 नोट्स और सुझाव

* **फ़ील्ड नाम पर ध्यान दें।** दोहराया गया फ़ील्ड `SymbolNameInfos` है (PascalCase) — `data.SymbolNameInfos`, `symbol_name_infos` नहीं।
* **नाम ब्रोकर के हैं।** सिंबल में सफ़िक्स हो सकते हैं (`EURUSD.m`, `EURUSD-ECN`) — कभी यह न मानें कि सादा `"EURUSD"` मौजूद है; सूची जाँचें।
* **यह कैटलॉग है, नियम नहीं।** लॉट सीमा, अंक और ट्रेड मोड के लिए [symbol_params_many](symbol_params_many.md) उपयोग करें; भाव के लिए [quote](quote.md) उपयोग करें।
* **Market Watch.** कुछ ब्रोकर भाव देने से पहले सिंबल चुनना अनिवार्य करते हैं — देखें [symbol_select](symbol_select.md)।

---

## 🔗 उपयोग उदाहरण

### 1) सूची और गिनती

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"{len(names)} सिंबल, जैसे {names[:8]}")
    return names
```

### 2) क्या सिंबल मौजूद है (सफ़िक्स सहित)?

वांछित सिंबल सत्यापित करें, ब्रोकर सफ़िक्स को सहन करते हुए।

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # बेस सिंबल से शुरू होने वाले पहले नाम पर वापस जाएँ
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"'{wanted}' नहीं मिला; '{matches[0]}' उपयोग हो रहा है")
        return matches[0]
    raise ValueError(f"{wanted!r} से मेल खाता कोई सिंबल नहीं")
```

### 3) नाम → इंडेक्स मैप

ऐसा लुकअप बनाएँ जिसे आप अन्य जगह फिर से उपयोग कर सकें।

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ सावधानियां

* **गलत फ़ील्ड नाम।** यह `SymbolNameInfos` है (बड़ा S, बहुवचन) — `AttributeError` का आम स्रोत।
* **सफ़िक्स।** `"EURUSD"` हार्ड-कोड न करें; सफ़िक्स वाले ब्रोकरों पर टिके रहने के लिए वास्तविक सूची से हल करें।
* **केवल कैटलॉग।** यहाँ भाव या ट्रेडिंग नियम नहीं हैं — [quote](quote.md) / [symbol_params_many](symbol_params_many.md) के साथ जोड़ें।

---

## 🧪 परीक्षण सुझाव

* **खाली नहीं।** कनेक्टेड डेमो अकाउंट पर `SymbolNameInfos` में कई प्रविष्टियाँ होती हैं और नाम अद्वितीय होते हैं।
* **समाधान।** `resolve_symbol("EURUSD")` सूची में मौजूद वास्तविक नाम लौटाता है।
* **मैप अखंडता।** नाम→इंडेक्स मैप की लंबाई सिंबल सूची जितनी ही होती है (कोई डुप्लिकेट नाम नहीं)।

---

## 📚 यह भी देखें

* [भाव](quote.md)
* [सिंबल पैरामीटर](symbol_params_many.md)
* [सिंबल चयन (Market Watch)](symbol_select.md)

* **वापस जाएँ:** [सिंबल और भाव — अवलोकन](Symbols_Quotes.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
