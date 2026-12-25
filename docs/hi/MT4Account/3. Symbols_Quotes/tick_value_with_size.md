# टिक मान और आकार

> प्रति सिंबल टिक मान, टिक आकार और कॉन्ट्रैक्ट आकार — P/L और जोखिम-आधारित पोज़िशन आकार के इनपुट।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.tick_value_with_size(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **पेलोड:** `TickValueWithSizeData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** प्रत्येक अनुरोधित सिंबल के लिए: एक टिक का धन मान, एक टिक का भाव आकार, और कॉन्ट्रैक्ट आकार (प्रति लॉट इकाइयाँ)।
* **इसकी ज़रूरत क्यों है।** पिप्स को धन में बदलने के लिए — प्रति-पिप धन, P/L अनुमान, और जोखिम-आधारित लॉट आकार।
* **कब उपयोग करें।** डॉलर/प्रतिशत जोखिम से पोज़िशन आकार गणना करते समय, या किसी चाल का मूल्यांकन करते समय।

---

## 🎯 उद्देश्य

* टिक मान (1 लॉट के लिए प्रति टिक धन)
* टिक आकार (एक टिक का भाव परिवर्तन)
* कॉन्ट्रैक्ट आकार (प्रति लॉट इकाइयाँ)
* हल्का — आकार तय करने के लिए केवल आवश्यक संख्याएँ

---

## मेथड सिग्नेचर

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**पेलोड संदेश:**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // प्रति टिक धन, 1 लॉट
  double TradeTickSize = 4;       // प्रति टिक भाव परिवर्तन
  double TradeContractSize = 5;   // प्रति लॉट इकाइयाँ
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | क्वेरी करने वाले सिंबल, जैसे `["EURUSD", "XAUUSD"]`। |
| `deadline` | datetime, वैकल्पिक | gRPC कॉल के लिए निरपेक्ष UTC डेडलाइन। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रद्द करने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `TickValueWithSizeData`

`infos` — `SymbolTickValueWithSizeInfo` की सूची:

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `symbolName` | `str` | सिंबल (camelCase पर ध्यान दें) |
| `TradeTickValue` | `float` | एक टिक का धन मान, 1 लॉट के लिए (जमा मुद्रा में) |
| `TradeTickSize` | `float` | एक टिक का भाव परिवर्तन |
| `TradeContractSize` | `float` | प्रति लॉट इकाइयाँ |
| `index` | `int` | अनुरोध में स्थिति |

---

## 🧩 नोट्स और सुझाव

* **यह [symbol_params_many](symbol_params_many.md) का वह उपसमुच्चय है** जिसकी आकार तय करने के लिए ज़रूरत है — जब कई सिंबल के लिए केवल टिक/कॉन्ट्रैक्ट संख्याएँ एक साथ चाहिए, तब इसका उपयोग करें।
* **प्रति पिप धन** = `TradeTickValue × (pip_size / TradeTickSize)`, जहाँ `pip_size` 5/3-अंकीय FX पर 10 × पॉइंट है (`Point`/`Digits` [symbol_params_many](symbol_params_many.md) से लें)।
* **फ़ील्ड नाम मिश्रित केस हैं।** `symbolName` camelCase है; `TradeTickValue` / `TradeTickSize` / `TradeContractSize` PascalCase हैं।
* **मान प्रति 1 लॉट हैं** अकाउंट की जमा मुद्रा में — अपने लॉट आकार से गुणा करें।
* **MT4Sugar इस पर बना है** `calc_lot_by_risk` / `calc_cash_risk` के लिए।

---

## 🔗 उपयोग उदाहरण

### 1) बास्केट के लिए टिक मान

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} tick_value={i.TradeTickValue:.5f} "
              f"tick_size={i.TradeTickSize:.5f} contract={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) प्रति पिप धन

टिक मान को प्रति-पिप मान में बदलें (सिंबल का पिप आकार चाहिए)।

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {lots} लॉट के लिए प्रति पिप {value:.2f}")
    return value
```

### 3) जोखिम-आधारित लॉट आकार

पोज़िशन का आकार ऐसा रखें कि स्टॉप-लॉस लगने पर निश्चित राशि खर्च हो।

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # 1 लॉट के लिए प्रति-पिप
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # ब्रोकर के वॉल्यूम स्टेप पर राउंड करें
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"जोखिम {risk_amount:.2f} @ {sl_pips} पिप SL -> {lots:.2f} लॉट")
    return round(lots, 2)
```

---

## ⚠️ सावधानियां

* **मिश्रित-केस फ़ील्ड।** `symbolName` (camelCase) लेकिन `TradeTickValue` (PascalCase) — इन्हें ठीक से मिलाएँ।
* **प्रति 1 लॉट।** लॉट आकार से स्केल करना याद रखें; कच्चे मान एक लॉट मानते हैं।
* **पिप बनाम टिक।** टिक ≠ पिप। सिंबल के पिप आकार से रूपांतरित करें (`Point`/`Digits` [symbol_params_many](symbol_params_many.md) से)।
* **जमा मुद्रा।** `TradeTickValue` पहले से आपके अकाउंट मुद्रा में है — FX रूपांतरण की ज़रूरत नहीं।

---

## 🧪 परीक्षण सुझाव

* **ज्ञात सिंबल।** USD अकाउंट पर EURUSD के लिए, 0.00001 टिक आकार पर 1 लॉट हेतु `TradeTickValue` ≈ 1.0।
* **बैच।** 3 सिंबल माँगने पर अधिकतम 3 `infos` लौटते हैं; `symbolName` से मिलाएँ।
* **आकार जाँच।** EURUSD पर `lot_for_risk(risk=50, sl_pips=50)` ~0.10 लॉट लौटाता है (≈ $1/पिप) — वास्तविक टिक मान के अनुसार समायोजित करें।

---

## 📚 यह भी देखें

* [सिंबल पैरामीटर](symbol_params_many.md)
* [सिंबल](symbols.md)
* [अकाउंट सारांश](../1. Account_Information/account_summary.md)

* **वापस जाएँ:** [सिंबल और भाव — अवलोकन](Symbols_Quotes.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
