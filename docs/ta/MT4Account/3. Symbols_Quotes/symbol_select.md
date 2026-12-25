# Symbol தேர்வு (Market Watch)

> ஒரு symbol-ஐ Market Watch-இல் சேர்க்கவும், அல்லது அதிலிருந்து நீக்கவும்.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.symbol_select(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **Payload:** `SymbolSelectData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** Terminal-இன் Market Watch-இல் ஒரு symbol-ஐ மாற்றுதல் (select = சேர், deselect = நீக்கு).
* **இது ஏன் தேவை.** சில broker-கள் symbol தேர்ந்தெடுக்கப்படும் வரை quote செய்யவோ வர்த்தகம் செய்யவோ அனுமதிக்காது.
* **எப்போது பயன்படுத்த வேண்டும்.** இன்னும் Market Watch-இல் இல்லாமல் இருக்கக்கூடிய symbol-க்கு quote/வர்த்தகம் செய்யும் முன்.

---

## 🎯 நோக்கம்

* Market Watch-இல் ஒரு symbol-ஐச் சேர்த்தல்
* Market Watch-இலிருந்து ஒரு symbol-ஐ நீக்குதல்
* `success` வழியாக செயல்பாட்டை உறுதிப்படுத்துதல்

---

## Method கையொப்பம்

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = Market Watch-இல் சேர், False = நீக்கு
}
```

**Payload செய்தி:**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `symbol` | `str` | Symbol பெயர். |
| `select` | `bool` | Market Watch-இல் சேர்க்க `True`, நீக்க `False`. இயல்பு `True`. |
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `SymbolSelectData`

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `success` | `bool` | select/deselect பயன்படுத்தப்பட்டால் True |

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **Quote/வர்த்தகத்திற்கு முன் தேர்ந்தெடுங்கள்** Market Watch-இல் இல்லாத symbol-களை — சில broker-கள் தேர்ந்தெடுக்கப்படாத symbol-களுக்கான தரவு/order-களை நிராகரிக்கும்.
* **சுத்தம் செய்ய deselect செய்யுங்கள்** (`select=False`), ஆனால் திறந்த order-கள் அல்லது செயலில் உள்ள subscription-கள் உள்ள symbol-ஐ நீக்க வேண்டாம்.
* **ஏறக்குறைய idempotent.** ஏற்கனவே தேர்ந்தெடுக்கப்பட்ட symbol-ஐத் தேர்ந்தெடுத்தால் `success=True` மட்டும் திரும்பும்.
* **முதலில் பெயரைச் சரிபார்க்கவும்** [symbols](symbols.md)-உடன் — இல்லாத symbol-ஐத் தேர்ந்தெடுத்தால் தோல்வியடையும்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) Symbol பயன்படுத்தத் தயாராக உள்ளதை உறுதிப்படுத்துதல்

தெரியாத symbol-க்கு quote/வர்த்தகம் செய்யும் முன் அழைக்கும் helper.

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"{symbol}-ஐத் தேர்ந்தெடுக்க முடியவில்லை")
    return res.success

# பயன்பாடு:
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2) சேர்த்து பின் நீக்குதல்

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: bid={q.bid} ask={q.ask}")
    await account.symbol_select(symbol, False)   # சுத்தம் செய்
```

### 3) Watchlist-ஐத் தயார்படுத்துதல்

Strategy-க்குத் தேவையான அனைத்தையும் முன்கூட்டியே தேர்ந்தெடுங்கள்.

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("தேர்ந்தெடுக்க முடியவில்லை:", missing)
    return ok
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **தவறான symbol.** கணக்கில் இல்லாத பெயரைத் தேர்ந்தெடுத்தால் தோல்வியடையும் (அல்லது exception எழுப்பும்) — முதலில் [symbols](symbols.md)-உடன் தீர்க்கவும்.
* **செயலில் உள்ள symbol-களை deselect செய்ய வேண்டாம்.** திறந்த order-கள் அல்லது நேரடி stream-கள் உள்ள symbol-ஐ நீக்கினால் அவை இடையூறடையலாம்.
* **தேர்வு ≠ தரவு உத்தரவாதம்.** `success=True` என்றால் அது Market Watch-இல் உள்ளது; முதல் quote நிரம்பும் வரை ஒரு கணம் தாமதமாகலாம்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **செல்லுபடியாகும் symbol-ஐத் தேர்ந்தெடுத்தல்.** `success=True` திரும்பும்; அடுத்த [quote](quote.md) வேலை செய்யும்.
* **Deselect.** தேர்ந்தெடுக்கப்பட்ட symbol-க்கு `select=False` `success=True` திருப்பி அளிக்கும்.
* **தவறான பெயர்.** போலியான symbol `success=False` திருப்பி அளிக்கும் அல்லது `ApiExceptionMT4` எழுப்பும்.

---

## 📚 மேலும் பார்க்க

* [Symbol-கள்](symbols.md)
* [சமீபத்திய Quote](quote.md)
* [Symbol அளவுருக்கள்](symbol_params_many.md)

* **திரும்ப:** [Symbol-கள் மற்றும் Quote-கள் — மேலோட்டம்](Symbols_Quotes.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
