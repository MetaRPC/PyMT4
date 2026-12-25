# Tick மதிப்பு & அளவு

> Symbol வாரியான tick மதிப்பு, tick அளவு மற்றும் contract அளவு — P/L மற்றும் risk அடிப்படையிலான நிலை அளவீட்டிற்கான உள்ளீடுகள்.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.tick_value_with_size(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **Payload:** `TickValueWithSizeData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** கோரப்பட்ட ஒவ்வொரு symbol-க்கும்: ஒரு tick-இன் பண மதிப்பு, ஒரு tick-இன் விலை அளவு, மற்றும் contract அளவு (ஒரு lot-க்கான அலகுகள்).
* **இது ஏன் தேவை.** Pip-களைப் பணமாக மாற்ற — pip-க்கான பணம், P/L மதிப்பீடுகள், மற்றும் risk அடிப்படையிலான lot அளவீடு.
* **எப்போது பயன்படுத்த வேண்டும்.** டாலர்/சதவீத risk-இலிருந்து நிலை அளவைக் கணக்கிடும்போது, அல்லது ஒரு நகர்வை மதிப்பிடும்போது.

---

## 🎯 நோக்கம்

* Tick மதிப்பு (1 lot-க்கு ஒரு tick-க்கான பணம்)
* Tick அளவு (ஒரு tick-இன் விலை மாற்றம்)
* Contract அளவு (ஒரு lot-க்கான அலகுகள்)
* இலகுவானது — அளவீட்டிற்குத் தேவையான எண்கள் மட்டும்

---

## Method கையொப்பம்

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**Payload செய்தி:**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // ஒரு tick-க்கான பணம், 1 lot
  double TradeTickSize = 4;       // ஒரு tick-க்கான விலை மாற்றம்
  double TradeContractSize = 5;   // ஒரு lot-க்கான அலகுகள்
}
```

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | வினவ வேண்டிய symbol-கள், எ.கா. `["EURUSD", "XAUUSD"]`. |
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `TickValueWithSizeData`

`infos` — `SymbolTickValueWithSizeInfo`-களின் பட்டியல்:

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `symbolName` | `str` | Symbol (camelCase-ஐக் கவனியுங்கள்) |
| `TradeTickValue` | `float` | 1 lot-க்கு ஒரு tick-இன் பண மதிப்பு (வைப்பு நாணயத்தில்) |
| `TradeTickSize` | `float` | ஒரு tick-இன் விலை மாற்றம் |
| `TradeContractSize` | `float` | ஒரு lot-க்கான அலகுகள் |
| `index` | `int` | Request-இல் உள்ள நிலை |

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **இது [symbol_params_many](symbol_params_many.md)-இன் உட்கணம்** அளவீட்டிற்குத் தேவையானது — பல symbol-களுக்கான tick/contract எண்கள் மட்டும் தேவைப்படும்போது இதைப் பயன்படுத்துங்கள்.
* **Pip-க்கான பணம்** = `TradeTickValue × (pip_size / TradeTickSize)`, இங்கு `pip_size` என்பது 5/3-digit FX-இல் 10 × point (`Point`/`Digits`-ஐ [symbol_params_many](symbol_params_many.md)-இலிருந்து பெறுங்கள்).
* **புலப் பெயர்கள் கலப்பு எழுத்து.** `symbolName` camelCase; `TradeTickValue` / `TradeTickSize` / `TradeContractSize` PascalCase.
* **மதிப்புகள் 1 lot-க்கு** கணக்கின் வைப்பு நாணயத்தில் — உங்கள் lot அளவால் பெருக்குங்கள்.
* **MT4Sugar இதன் மீது கட்டுகிறது** `calc_lot_by_risk` / `calc_cash_risk`-க்கு.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) கூடைக்கான tick மதிப்பு

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} tick_value={i.TradeTickValue:.5f} "
              f"tick_size={i.TradeTickSize:.5f} contract={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) Pip-க்கான பணம்

Tick மதிப்பை pip-க்கான மதிப்பாக மாற்றுங்கள் (symbol-இன் pip அளவு தேவை).

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {lots} lot-க்கு pip-க்கு {value:.2f}")
    return value
```

### 3) Risk அடிப்படையிலான lot அளவு

Stop-loss தாக்கினால் நிலையான தொகை செலவாகும்படி நிலையை அளவிடுங்கள்.

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # 1 lot-க்கு pip-க்கான மதிப்பு
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # broker-இன் volume step-க்கு வட்டமிடுங்கள்
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"risk {risk_amount:.2f} @ {sl_pips} pip SL -> {lots:.2f} lot")
    return round(lots, 2)
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **கலப்பு எழுத்து புலங்கள்.** `symbolName` (camelCase) ஆனால் `TradeTickValue` (PascalCase) — அவற்றைச் சரியாகப் பொருத்துங்கள்.
* **1 lot-க்கு.** Lot அளவால் அளவிட நினைவில் கொள்ளுங்கள்; மூல மதிப்புகள் ஒரு lot-ஐக் கருதுகின்றன.
* **Pip மற்றும் tick.** Tick ≠ pip. Symbol-இன் pip அளவு வழியாக மாற்றவும் ([symbol_params_many](symbol_params_many.md)-இலிருந்து `Point`/`Digits`).
* **வைப்பு நாணயம்.** `TradeTickValue` ஏற்கனவே உங்கள் கணக்கு நாணயத்தில் உள்ளது — FX மாற்றம் தேவையில்லை.

---

## 🧪 சோதனை பரிந்துரைகள்

* **அறியப்பட்ட symbol.** USD கணக்கில் EURUSD-க்கு, 0.00001 tick அளவில் 1 lot-க்கு `TradeTickValue` ≈ 1.0.
* **தொகுதி.** 3 symbol-களைக் கோரினால் அதிகபட்சம் 3 `infos` திரும்பும்; `symbolName`-ஆல் பொருத்துங்கள்.
* **அளவீட்டு நியாயம்.** EURUSD-இல் `lot_for_risk(risk=50, sl_pips=50)` ~0.10 lot-ஐத் திருப்பி அளிக்கும் (≈ $1/pip) — உண்மையான tick மதிப்புக்கு ஏற்பச் சரிசெய்யவும்.

---

## 📚 மேலும் பார்க்க

* [Symbol அளவுருக்கள்](symbol_params_many.md)
* [Symbol-கள்](symbols.md)
* [கணக்குச் சுருக்கம்](../1. Account_Information/account_summary.md)

* **திரும்ப:** [Symbol-கள் மற்றும் Quote-கள் — மேலோட்டம்](Symbols_Quotes.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
