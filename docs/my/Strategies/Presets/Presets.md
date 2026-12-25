# Strategy နှင့် Risk Preset များ

> orchestrator တိုင်းကို configure လုပ်သော dataclass အသေးနှစ်ခု၊ ထို့အပြင် အဆင်သင့် preset နှင့် factory များ။

* **မူရင်း:** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **သရုပ်ပြ:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

Orchestrator များသည် `StrategyPreset` တစ်ခု (ဘာကို/ဘယ်မှာ ဝင်မည်) နှင့် `RiskPreset` တစ်ခု
(မည်မျှ risk ယူမည် / ကာကွယ်မည်) ကို လက်ခံသည်:

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

ဘာကို နှင့် ဘယ်မှာ ဝင်မည်။

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = market, False = pending (entry_price လိုအပ်သည်)
    entry_price: float | None = None    # pending-order ဈေးနှုန်း
    lots: float | None = None           # None -> risk အလိုက် အရွယ်အစား သတ်မှတ်
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### အဆင်သင့် / factory များ (`strategy.py`)

| အမည် | ဖော်ပြချက် |
|------|-------------|
| `MarketEURUSD` | Market EURUSD preset (magic 777)။ |
| `LimitEURUSD(price)` | `price` တွင် BUY/SELL LIMIT EURUSD။ |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | breakout ပုံစံ pending preset။ |

### Symbol တစ်ခုချင်း factory များ (`strategy_symbols.py`)

instrument အများအပြားအတွက် limit/breakout factory များ — `LimitGBPUSD(price)`, `LimitXAUUSD(price)`,
`BreakoutGBPUSD`, `BreakoutXAUUSD`, … ထို့အပြင် ၎င်းတို့၏ `REGISTRY` dict တစ်ခု။

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

မည်မျှ risk ယူမည်နှင့် မည်သို့ ကာကွယ်မည်။

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # pip N ခုပြီးနောက် breakeven သို့ ရွှေ့
    be_plus_pips: float | None = None      # breakeven + pip N ခု
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### အဆင်သင့် / profile များ

| အမည် | မူရင်း | ဖော်ပြချက် |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`။ |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | ကျဉ်းသော scalping risk profile များ။ |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | ကျယ်သော swing risk profile များ။ |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### ATR နှင့် session အခြေခံ risk

* **`risk_atr.py`** — stop များသည် မကြာသေးမီ volatility (ATR) နှင့်အတူ အတိုင်းအတာ ပြောင်းသော `RiskPreset` ကို တည်ဆောက်သည်။
* **`risk_session.py`** — trading session အလိုက် risk ကို ချိန်ညှိသည် (ဥပမာ liquidity နည်းသော အချိန်တွင် ပိုကျဉ်းစေသည်)။

---

## ကိုယ်ပိုင် တည်ဆောက်ပါ

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="ကျွန်ုပ်၏ strategy")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 ဆက်လက်ကြည့်ရန်

* [Strategies — အဓိက အကျဉ်းချုပ်](../Strategies.Master.Overview.md)
* [Market တစ်ကြိမ်ဝင်ခြင်း](../Orchestrators_EN/MarketOneShot.md) · [Bracket + Trailing](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — Risk အလိုက် အရွယ်အစား သတ်မှတ်ခြင်း](../../MT4Sugar/4.%20Risk_Sizing.md)
