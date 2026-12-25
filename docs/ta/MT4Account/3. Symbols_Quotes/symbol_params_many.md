# Symbol அளவுருக்கள்

> Symbol வாரியான விதிப்புத்தகம்: digits, lot வரம்புகள், stops level, tick மதிப்பு, வர்த்தக முறை மற்றும் பல — ஒரு symbol-க்கு அல்லது அனைத்திற்கும்.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.symbol_params_many(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **Payload:** `SymbolParamsManyData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** Symbol-களுக்கான வர்த்தக விவரக்குறிப்பு — order-களை அளவிட, வட்டமிட மற்றும் சரிபார்க்கத் தேவையான எண்கள்.
* **இது ஏன் தேவை.** Volume/விலையை இயல்பாக்க, broker-இன் குறைந்தபட்ச stop தூரத்தை மதிக்க, மற்றும் pip-க்கு பணத்தைக் கணக்கிட.
* **எப்போது பயன்படுத்த வேண்டும்.** Order-களை அளவிடும் அல்லது அனுப்பும் முன்; முடிவை cache செய்து அவ்வப்போது புதுப்பிக்கவும்.

---

## 🎯 நோக்கம்

* Volume min / max / step / limit
* Digits மற்றும் point அளவு (துல்லியம்)
* Stops & freeze levels (குறைந்தபட்ச SL/TP தூரம்)
* Tick மதிப்பு / tick அளவு / contract அளவு (P/L கணக்கீடு)
* வர்த்தக முறை, execution முறை, margin கணக்கீட்டு முறை
* Swap-கள், margin-கள், base/profit/margin நாணயங்கள்

---

## Method கையொப்பம்

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // ஒரு symbol; அனைத்திற்கும் விடவும்/காலியாக வைக்கவும்
}
```

**Payload செய்தி:**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo`-இல் 67 புலங்கள் உள்ளன; வர்த்தகத்திற்குத் தொடர்புடையவை கீழே.

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `symbol_name` | str, விருப்பமானது | ஒரு symbol-க்கு மட்டும் வரம்பிடுங்கள்; அனைத்து symbol-களுக்கும் விடவும். |
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `SymbolParamsManyData`

`symbol_infos` — `SymbolParamsManyInfo`-களின் பட்டியல். முக்கிய புலங்கள் (PascalCase பெயர்களைக் கவனியுங்கள்):

**அடையாளம் & துல்லியம்**

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `SymbolName` | `str` | Symbol பெயர் |
| `Digits` | `int` | விலை தசம இடங்கள் |
| `Point` | `float` | Point அளவு (எ.கா. 0.00001) |
| `SymDescription` | `str` | மனித விளக்கம் |
| `Path` | `str` | Market Watch பாதை/வகை |

**Volume (lots)**

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | Order-க்கு குறைந்தபட்ச / அதிகபட்ச lots |
| `VolumeStep` | `float` | Lot அதிகரிப்பு |
| `VolumeLimit` | `float` | Symbol-க்கு அதிகபட்ச மொத்த volume (0 = இல்லை) |

**வர்த்தக விதிகள்**

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | விலையிலிருந்து SL/TP-க்கான குறைந்தபட்ச தூரம் (points) |
| `TradeFreezeLevel` | `int` | விலைக்கு அருகில் freeze தூரம் (points) |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | என்ன அனுமதிக்கப்படுகிறது (முழு / long-மட்டும் / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | Execution மாதிரி |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | Margin கணக்கீட்டு முறை |

**P/L & செலவு கணக்கீடு**

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | 1 lot-க்கு ஒரு tick-க்கான பணம் |
| `TradeTickSize` | `float` | ஒரு tick-இன் விலை மாற்றம் |
| `TradeContractSize` | `float` | ஒரு lot-க்கான அலகுகள் |
| `SwapLong` / `SwapShort` | `float` | Swap விகிதங்கள் |
| `MarginInitial` | `float` | ஒரு lot-க்கான ஆரம்ப margin |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | Symbol நாணயங்கள் |

**விலைகள்** (`Bid`, `BidHigh`, `BidLow`, `AskHigh`, `AskLow`, `SessionOpen`, `SessionClose`, …) வசதிக்காகவும் உள்ளன.

---

## 🧱 தொடர்புடைய enum-கள் (proto-இலிருந்து)

### `SP_ENUM_SYMBOL_TRADE_MODE` — புலம் `TradeMode`

| மாறிலி | மதிப்பு | பொருள் |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | வர்த்தகம் முடக்கப்பட்டது |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | Long-கள் மட்டும் |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | Short-கள் மட்டும் |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | மூடல் மட்டும் |
| `SYMBOL_TRADE_MODE_FULL` | 4 | முழு அணுகல் |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — புலம் `TradeExeMode`

| மாறிலி | மதிப்பு | பொருள் |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | Request execution |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | Instant execution |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | Market execution |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | Exchange execution |

### `SP_ENUM_TRADE_CALC_MODE` — புலம் `TradeCalcMode`

| மாறிலி | மதிப்பு | பொருள் |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | Forex margin கணக்கீடு |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | Futures margin கணக்கீடு |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | CFD margin கணக்கீடு |

> `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL` போன்றவற்றை அணுகவும்.

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **PascalCase புலப் பெயர்கள்.** பெரும்பாலான புலங்கள் `Digits`, `Point`, `VolumeMin`, `TradeMode` — API-இன் மற்ற இடங்களில் உள்ள snake_case போல அல்லாமல், பெரிய எழுத்துடன்.
* **Stops level points-இல் உள்ளது, pips-இல் அல்ல.** `TradeStopsLevel` என்பது points-இல் குறைந்தபட்ச SL/TP தூரம் — `Point`-உடன் மாற்றவும் (5-digit symbol-களில் 1 pip = 10 points என்பதை நினைவில் கொள்ளவும்).
* **இது normalization-க்கான மூலம்.** `VolumeMin/Max/Step` lots-ஐ வட்டமிடும்; `Digits`/`Point` விலைகளை வட்டமிடும். MT4Sugar-இன் `normalize_lot` / `normalize_price` இவற்றின் மீது கட்டப்பட்டுள்ளன.
* **ஒன்று அல்லது அனைத்தையும் கோருங்கள்.** ஒரு symbol-க்கு `symbol_name`-ஐ அனுப்புங்கள்; முழு அட்டவணையைப் பெற அதை விடவும் (பெரியதாக இருக்கலாம்).
* **Cache செய்யுங்கள்.** இவை நாள் முழுவதும் அரிதாகவே மாறும் — ஒருமுறை பெற்று மீண்டும் பயன்படுத்துங்கள், அவ்வப்போது புதுப்பிக்கவும்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) Broker விதிகளுக்கு lot-ஐ இயல்பாக்குதல்

விரும்பிய எந்த volume-ஐயும் அனுமதிக்கப்பட்ட `[min, max]` வரம்பில் சரியான step-இல் வட்டமிடுங்கள்.

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) எனது SL விலையிலிருந்து போதுமான தூரத்தில் உள்ளதா?

Order அனுப்பும் முன் `TradeStopsLevel`-க்கு எதிராக stop தூரத்தைச் சரிபார்க்கவும்.

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL மிக அருகில்: {sl_distance_price:.5f} < குறைந்தபட்சம் {min_distance:.5f}")
        return False
    return True
```

### 3) ஒரு lot-க்கு pip-க்கான பணம்

Risk-ஆல் அளவிட ஒரு pip-இன் P/L மதிப்பைக் கணக்கிடுங்கள்.

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # 5/3-digit symbol-களில் pip = 10 points, இல்லையெனில் 1 point
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: {lots} lot-க்கு pip-க்கு ~{value:.2f} {info.CurrencyProfit}")
    return value
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **PascalCase, snake_case அல்ல.** `info.VolumeMin`, `info.volume_min` அல்ல — எளிதான `AttributeError`.
* **Points மற்றும் pips.** `TradeStopsLevel`, `TradeFreezeLevel` மற்றும் `Point` points-இல் உள்ளன; pip அடிப்படையிலான SL/TP-உடன் ஒப்பிடும் முன் pips-ஆக மாற்றவும்.
* **`TradeStopsLevel` 0 ஆக இருக்கலாம்.** சில broker-கள் 0-ஐத் தெரிவிக்கும் (குறைந்தபட்சம் இல்லை) — அப்போது உங்கள் SL/TP எங்கும் இருக்கலாம், ஆனால் இன்னும் `Digits`-க்கு இயல்பாக்குங்கள்.
* **"அனைத்திற்கும்" பெரிய payload.** `symbol_name`-ஐ விட்டால் ஒவ்வொரு symbol-உம் திரும்பும் — ஒன்று மட்டும் தேவைப்படும்போது ஒன்றைக் கோருங்கள்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **ஒற்றை symbol.** `symbol_params_many("EURUSD").symbol_infos`-இல் `SymbolName == "EURUSD"` உடன் ஒரு உள்ளீடு உள்ளது.
* **Normalization.** `normalize_lot(..., 0.0234)` `[VolumeMin, VolumeMax]`-க்குள் `VolumeStep`-இன் பெருக்கத்தைத் திருப்பி அளிக்கும்.
* **அனைத்து symbol-கள்.** `symbol_name`-ஐ விட்டால் பல உள்ளீடுகள் திரும்பும்; ஒவ்வொன்றிலும் நேர்மறை `Digits` மற்றும் `VolumeStep` உள்ளன.

---

## 📚 மேலும் பார்க்க

* [Tick மதிப்பு & அளவு](tick_value_with_size.md)
* [Symbol-கள்](symbols.md)
* [சமீபத்திய Quote](quote.md)

* **திரும்ப:** [Symbol-கள் மற்றும் Quote-கள் — மேலோட்டம்](Symbols_Quotes.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
