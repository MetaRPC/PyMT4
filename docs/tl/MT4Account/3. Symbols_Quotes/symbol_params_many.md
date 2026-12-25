# Mga parameter ng symbol

> Ang rulebook bawat symbol: digits, lot limits, stops level, tick value, trade mode, at iba pa — para sa isang symbol o sa lahat.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.symbol_params_many(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **Payload:** `SymbolParamsManyData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Ang trading specification para sa mga symbol — ang mga numerong kailangan mo para mag-size, mag-round, at mag-validate ng order.
* **Bakit kailangan mo ito.** Para i-normalize ang volume/price, sundin ang minimum stop distance ng broker, at kuwentahin ang money-per-pip.
* **Kailan gagamitin.** Bago mag-size o magpadala ng order; i-cache ang resulta at i-refresh paminsan-minsan.

---

## 🎯 Layunin

* Volume min / max / step / limit
* Digits at point size (precision)
* Stops at freeze levels (minimum na distansya ng SL/TP)
* Tick value / tick size / contract size (P/L math)
* Trade mode, execution mode, margin calc mode
* Swaps, margins, base/profit/margin currencies

---

## Lagda ng method

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mensahe ng request:**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // isang symbol; alisin/iwanang empty para sa lahat
}
```

**Mensahe ng payload:**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

May 67 field ang `SymbolParamsManyInfo`; nasa ibaba ang mga may kinalaman sa trading.

---

## 🔽 Input

| Parameter | Type | Paglalarawan |
|-----------|------|-------------|
| `symbol_name` | str, optional | Limitahan sa isang symbol; alisin para sa lahat ng symbol. |
| `deadline` | datetime, optional | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, optional | I-set para i-abort ang request. |

---

## ⬆️ Output — `SymbolParamsManyData`

`symbol_infos` — isang listahan ng `SymbolParamsManyInfo`. Mga pangunahing field (tandaan ang mga pangalang PascalCase):

**Identity at precision**

| Field | Python Type | Paglalarawan |
|-------|-------------|-------------|
| `SymbolName` | `str` | Pangalan ng symbol |
| `Digits` | `int` | Mga decimal place ng presyo |
| `Point` | `float` | Point size (hal. 0.00001) |
| `SymDescription` | `str` | Paglalarawan para sa tao |
| `Path` | `str` | Path/kategorya sa Market Watch |

**Volume (lots)**

| Field | Python Type | Paglalarawan |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | Min / max lots bawat order |
| `VolumeStep` | `float` | Increment ng lot |
| `VolumeLimit` | `float` | Max na kabuuang volume bawat symbol (0 = wala) |

**Mga patakaran sa trade**

| Field | Python Type | Paglalarawan |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | Min na distansya (points) para sa SL/TP mula sa presyo |
| `TradeFreezeLevel` | `int` | Freeze distance (points) malapit sa presyo |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | Ano ang pinapayagan (full / long-only / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | Modelo ng execution |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | Mode ng pagkalkula ng margin |

**P/L at cost math**

| Field | Python Type | Paglalarawan |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | Pera bawat tick para sa 1 lot |
| `TradeTickSize` | `float` | Pagbabago ng presyo ng isang tick |
| `TradeContractSize` | `float` | Units bawat lot |
| `SwapLong` / `SwapShort` | `float` | Mga swap rate |
| `MarginInitial` | `float` | Initial margin bawat lot |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | Mga currency ng symbol |

**Mga presyo** (`Bid`, `BidHigh`, `BidLow`, `AskHigh`, `AskLow`, `SessionOpen`, `SessionClose`, …) ay kasama rin para sa kaginhawaan.

---

## 🧱 Mga kaugnay na enum (mula sa proto)

### `SP_ENUM_SYMBOL_TRADE_MODE` — field `TradeMode`

| Constant | Value | Kahulugan |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | Naka-disable ang trading |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | Longs lang |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | Shorts lang |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | Close lang |
| `SYMBOL_TRADE_MODE_FULL` | 4 | Buong access |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — field `TradeExeMode`

| Constant | Value | Kahulugan |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | Request execution |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | Instant execution |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | Market execution |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | Exchange execution |

### `SP_ENUM_TRADE_CALC_MODE` — field `TradeCalcMode`

| Constant | Value | Kahulugan |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | Forex margin calc |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | Futures margin calc |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | CFD margin calc |

> I-access sa pamamagitan ng `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL`, atbp.

---

## 🧩 Mga tala at tip

* **Mga pangalan ng field na PascalCase.** Karamihan sa field ay `Digits`, `Point`, `VolumeMin`, `TradeMode` — naka-capitalize, hindi gaya ng snake_case sa ibang bahagi ng API.
* **Ang stops level ay nasa points, hindi pips.** Ang `TradeStopsLevel` ang minimum na distansya ng SL/TP sa points — i-convert gamit ang `Point` (at tandaan na 1 pip = 10 points sa 5-digit na symbol).
* **Ito ang pinagmulan ng normalization.** Ang `VolumeMin/Max/Step` ang nagra-round ng lots; ang `Digits`/`Point` ang nagra-round ng presyo. Ang `normalize_lot` / `normalize_price` ng MT4Sugar ay nakabatay dito.
* **Humiling ng isa o lahat.** Ipasa ang `symbol_name` para sa iisang symbol; alisin ito para kunin ang buong table (maaaring malaki).
* **I-cache ito.** Bihirang magbago ang mga ito sa loob ng araw — kunin nang isang beses at gamitin ulit, at i-refresh paminsan-minsan.

---

## 🔗 Mga halimbawa ng paggamit

### 1) I-normalize ang lot ayon sa mga patakaran ng broker

I-round ang anumang nais na volume papunta sa pinapayagang range na `[min, max]` sa tamang step.

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) Sapat ba ang layo ng SL ko mula sa presyo?

I-validate ang stop distance laban sa `TradeStopsLevel` bago magpadala ng order.

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"Masyadong malapit ang SL: {sl_distance_price:.5f} < min {min_distance:.5f}")
        return False
    return True
```

### 3) Pera bawat pip para sa isang lot

Kuwentahin ang P/L value ng isang pip para sa sizing ayon sa risk.

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # pip = 10 points sa 5/3-digit na symbol, kung hindi 1 point
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: ~{value:.2f} {info.CurrencyProfit} bawat pip para sa {lots} lot")
    return value
```

---

## ⚠️ Mga dapat iwasan

* **PascalCase, hindi snake_case.** `info.VolumeMin`, hindi `info.volume_min` — madaling magdulot ng `AttributeError`.
* **Points vs pips.** Ang `TradeStopsLevel`, `TradeFreezeLevel`, at `Point` ay nasa points; i-convert sa pips bago ikumpara sa SL/TP na nakabatay sa pip.
* **Maaaring 0 ang `TradeStopsLevel`.** May ilang broker na nag-uulat ng 0 (walang minimum) — maaaring ilagay ang SL/TP kahit saan, pero i-normalize pa rin sa `Digits`.
* **Malaking payload para sa "all".** Ang pag-alis ng `symbol_name` ay nagbabalik ng bawat symbol — humiling ng isa kapag isa lang ang kailangan mo.

---

## 🧪 Mga mungkahi sa pagsubok

* **Iisang symbol.** Ang `symbol_params_many("EURUSD").symbol_infos` ay may isang entry na may `SymbolName == "EURUSD"`.
* **Normalization.** Ang `normalize_lot(..., 0.0234)` ay nagbabalik ng multiple ng `VolumeStep` sa loob ng `[VolumeMin, VolumeMax]`.
* **Lahat ng symbol.** Ang pag-alis ng `symbol_name` ay nagbabalik ng maraming entry; bawat isa ay may positibong `Digits` at `VolumeStep`.

---

## 📚 Tingnan din

* [Tick value at size](tick_value_with_size.md)
* [Mga Symbol](symbols.md)
* [Quote](quote.md)

* **Bumalik sa:** [Mga Symbol at Quote — Pangkalahatang-ideya](Symbols_Quotes.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
