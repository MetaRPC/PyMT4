# Symbol-கள்

> கணக்கில் கிடைக்கும் symbol-களின் முழுப் பட்டியல் — பெயர்களும் அவற்றின் index-உம்.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.symbols(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **Payload:** `SymbolsData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** இந்தக் கணக்கில் broker வழங்கும் ஒவ்வொரு instrument-உம், `(name, index)` இணைகளாக.
* **இது ஏன் தேவை.** இயக்க நேரத்தில் வர்த்தகம் செய்யக்கூடிய symbol-களைக் கண்டறியவும், பயனர் உள்ளீட்டைச் சரிபார்க்கவும்.
* **எப்போது பயன்படுத்த வேண்டும்.** தொடக்கத்தில், symbol தேர்விகளை உருவாக்கும்போது, அல்லது தெரியாத பெயருக்கு quote/வர்த்தகம் செய்யும் முன்.

---

## 🎯 நோக்கம்

* Broker-இலிருந்து முழு symbol பட்டியல்
* பயன்படுத்தும் முன் symbol பெயரைச் சரிபார்த்தல்
* பிற அழைப்புகளுக்கான தேடல் அட்டவணை (பெயர் → index) உருவாக்குதல்

---

## Method கையொப்பம்

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message SymbolsRequest {
}
```

**Payload செய்தி:**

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

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `SymbolsData`

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | கிடைக்கும் அனைத்து symbol-கள் |

ஒவ்வொரு `SymbolNameInfo`:

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `symbol_name` | `str` | Symbol பெயர் (எ.கா. `"EURUSD"`) |
| `symbol_index` | `int` | Broker ஒதுக்கிய index |

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **புலப் பெயரைக் கவனியுங்கள்.** மீண்டும் வரும் புலம் `SymbolNameInfos` (PascalCase) — `data.SymbolNameInfos`, `symbol_name_infos` அல்ல.
* **பெயர்கள் broker-இனுடையவை.** Symbol-களில் பின்னொட்டுகள் இருக்கலாம் (`EURUSD.m`, `EURUSD-ECN`) — வெறும் `"EURUSD"` உள்ளது என ஒருபோதும் கருத வேண்டாம்; பட்டியலைச் சரிபார்க்கவும்.
* **இது பட்டியல், விதிகள் அல்ல.** Lot வரம்புகள், digits மற்றும் வர்த்தக முறைக்கு [symbol_params_many](symbol_params_many.md)-ஐப் பயன்படுத்துங்கள்; விலைகளுக்கு [quote](quote.md)-ஐப் பயன்படுத்துங்கள்.
* **Market Watch.** சில broker-கள் quote செய்வதற்கு முன் symbol தேர்ந்தெடுக்கப்பட வேண்டும் எனக் கோரும் — [symbol_select](symbol_select.md)-ஐப் பார்க்கவும்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) பட்டியலிட்டு எண்ணுதல்

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"{len(names)} symbol-கள், எ.கா. {names[:8]}")
    return names
```

### 2) Symbol உள்ளதா (பின்னொட்டுகளை அனுமதித்து)?

விரும்பிய symbol-ஐச் சரிபார்க்கவும்; broker பின்னொட்டுகளைப் பொறுத்துக்கொள்ளவும்.

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # அடிப்படை symbol-உடன் தொடங்கும் முதல் பெயருக்குத் திரும்புங்கள்
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"'{wanted}' கிடைக்கவில்லை; '{matches[0]}' பயன்படுத்தப்படுகிறது")
        return matches[0]
    raise ValueError(f"{wanted!r}-உடன் பொருந்தும் symbol இல்லை")
```

### 3) பெயர் → index வரைபடம்

மற்ற இடங்களில் மீண்டும் பயன்படுத்தக்கூடிய தேடல் அட்டவணையை உருவாக்குங்கள்.

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **தவறான புலப் பெயர்.** இது `SymbolNameInfos` (பெரிய S, பன்மை) — பொதுவான `AttributeError` காரணம்.
* **பின்னொட்டுகள்.** `"EURUSD"`-ஐ hard-code செய்ய வேண்டாம்; பின்னொட்டுகளைப் பயன்படுத்தும் broker-களிலும் நிலைக்க, உண்மையான பட்டியலுடன் தீர்க்கவும்.
* **பட்டியல் மட்டும்.** இங்கு விலைகளோ வர்த்தக விதிகளோ இல்லை — [quote](quote.md) / [symbol_params_many](symbol_params_many.md)-உடன் இணைத்துப் பயன்படுத்துங்கள்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **காலியாக இல்லை.** இணைக்கப்பட்ட demo கணக்கில், `SymbolNameInfos`-இல் பல உள்ளீடுகள் உள்ளன, பெயர்கள் தனித்துவமானவை.
* **தீர்வு.** `resolve_symbol("EURUSD")` பட்டியலில் உள்ள உண்மையான பெயரைத் திருப்பி அளிக்கிறது.
* **வரைபட ஒருமைப்பாடு.** பெயர்→index வரைபடத்தின் நீளம் symbol பட்டியலின் நீளத்திற்குச் சமம் (நகல் பெயர்கள் இல்லை).

---

## 📚 மேலும் பார்க்க

* [சமீபத்திய Quote](quote.md)
* [Symbol அளவுருக்கள்](symbol_params_many.md)
* [Symbol தேர்வு (Market Watch)](symbol_select.md)

* **திரும்ப:** [Symbol-கள் மற்றும் Quote-கள் — மேலோட்டம்](Symbols_Quotes.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
