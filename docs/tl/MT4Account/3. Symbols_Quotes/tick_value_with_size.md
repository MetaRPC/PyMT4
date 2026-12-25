# Tick value at size

> Tick value, tick size, at contract size bawat symbol — ang mga input para sa P/L at risk-based na position sizing.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.tick_value_with_size(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **Payload:** `TickValueWithSizeData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Para sa bawat hininging symbol: ang money value ng isang tick, ang laki ng presyo ng isang tick, at ang contract size (units bawat lot).
* **Bakit kailangan mo ito.** Para gawing pera ang pips — money-per-pip, tantiya ng P/L, at risk-based na lot sizing.
* **Kailan gagamitin.** Kapag kinukuwenta ang position size mula sa dollar/percent risk, o tinatantiya ang halaga ng isang galaw.

---

## 🎯 Layunin

* Tick value (pera bawat tick para sa 1 lot)
* Tick size (pagbabago ng presyo ng isang tick)
* Contract size (units bawat lot)
* Magaan — ang mga numerong kailangan lang para sa sizing

---

## Lagda ng method

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mensahe ng request:**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**Mensahe ng payload:**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // pera bawat tick, 1 lot
  double TradeTickSize = 4;       // pagbabago ng presyo bawat tick
  double TradeContractSize = 5;   // units bawat lot
}
```

---

## 🔽 Input

| Parameter | Type | Paglalarawan |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | Mga symbol na i-query, hal. `["EURUSD", "XAUUSD"]`. |
| `deadline` | datetime, optional | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, optional | I-set para i-abort ang request. |

---

## ⬆️ Output — `TickValueWithSizeData`

`infos` — isang listahan ng `SymbolTickValueWithSizeInfo`:

| Field | Python Type | Paglalarawan |
|-------|-------------|-------------|
| `symbolName` | `str` | Symbol (tandaan ang camelCase) |
| `TradeTickValue` | `float` | Money value ng isang tick, para sa 1 lot (sa deposit currency) |
| `TradeTickSize` | `float` | Pagbabago ng presyo ng isang tick |
| `TradeContractSize` | `float` | Units bawat lot |
| `index` | `int` | Posisyon sa request |

---

## 🧩 Mga tala at tip

* **Ito ang subset ng [symbol_params_many](symbol_params_many.md)** na kailangan para sa sizing — gamitin ito kapag kailangan mo lang ang mga numero ng tick/contract para sa ilang symbol nang sabay-sabay.
* **Pera bawat pip** = `TradeTickValue × (pip_size / TradeTickSize)`, kung saan ang `pip_size` ay 10 × point sa 5/3-digit na FX (kunin ang `Point`/`Digits` mula sa [symbol_params_many](symbol_params_many.md)).
* **Halo-halong case ang mga pangalan ng field.** Ang `symbolName` ay camelCase; ang `TradeTickValue` / `TradeTickSize` / `TradeContractSize` ay PascalCase.
* **Ang mga value ay bawat 1 lot** sa deposit currency ng account — i-multiply sa laki ng lot mo.
* **Nakabatay dito ang MT4Sugar** para sa `calc_lot_by_risk` / `calc_cash_risk`.

---

## 🔗 Mga halimbawa ng paggamit

### 1) Tick value para sa basket

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} tick_value={i.TradeTickValue:.5f} "
              f"tick_size={i.TradeTickSize:.5f} contract={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) Pera bawat pip

I-convert ang tick value sa per-pip value (kailangan ang pip size ng symbol).

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {value:.2f} bawat pip para sa {lots} lot")
    return value
```

### 3) Laki ng lot ayon sa risk

I-size ang posisyon para ang tama ng stop-loss ay magkakahalaga ng fixed na halaga.

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # per-pip para sa 1 lot
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # i-round sa volume step ng broker
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"risk {risk_amount:.2f} @ {sl_pips} pip SL -> {lots:.2f} lot")
    return round(lots, 2)
```

---

## ⚠️ Mga dapat iwasan

* **Halo-halong case ang mga field.** `symbolName` (camelCase) pero `TradeTickValue` (PascalCase) — itugma ang mga ito nang eksakto.
* **Bawat 1 lot.** Tandaang i-scale ayon sa laki ng lot; ipinapalagay ng raw values ang isang lot.
* **Pip vs tick.** Ang tick ay hindi pip. I-convert sa pamamagitan ng pip size ng symbol (`Point`/`Digits` mula sa [symbol_params_many](symbol_params_many.md)).
* **Deposit currency.** Nasa currency na ng account mo ang `TradeTickValue` — hindi kailangan ng FX conversion.

---

## 🧪 Mga mungkahi sa pagsubok

* **Kilalang symbol.** Para sa EURUSD sa USD account, ang `TradeTickValue` ≈ 1.0 para sa 1 lot sa 0.00001 tick size.
* **Batch.** Ang paghiling ng 3 symbol ay nagbabalik ng hanggang 3 `infos`; itugma ayon sa `symbolName`.
* **Sanity ng sizing.** Ang `lot_for_risk(risk=50, sl_pips=50)` sa EURUSD ay nagbabalik ng ~0.10 lot (≈ $1/pip) — ayusin ayon sa aktwal na tick value.

---

## 📚 Tingnan din

* [Mga parameter ng symbol](symbol_params_many.md)
* [Mga Symbol](symbols.md)
* [Account Summary](../1. Account_Information/account_summary.md)

* **Bumalik sa:** [Mga Symbol at Quote — Pangkalahatang-ideya](Symbols_Quotes.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
