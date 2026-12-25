# Strategies — Pangkalahatang-ideya

> Isang page para mabilis kang maka-orient: ang mga handang **orchestrator** at **preset** na kasama sa PyMT4, kung paano pumili ng isa, at mga link sa bawat spec.

---

## ⚠️ Para sa edukasyon at demonstrasyon lamang

Ang mga orchestrator at preset dito ay **mga halimbawa para sa demonstrasyon** — mga template para buuin ang sarili mong mga strategy, hindi mga production trading system.

- Pinasimpleng logic, walang portfolio-level na risk control, walang economic-calendar integration.
- **Demo account lamang.** Pag-aralan ang code, mag-test sa demo, at magdagdag ng sarili mong risk management bago isaalang-alang ang anumang live.
- May malaking panganib ng pagkalugi ang trading; ikaw ang responsable sa iyong mga desisyon.

Nasa repo ang mga ito sa ilalim ng `Strategy/orchestrator/` at `Strategy/presets/`, at pinapatakbo ng [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md). Ang mga numbered example na `11`–`16` ang nagpapatakbo sa kanila.

---

## 🚦 Mga Orchestrator

Ang bawat orchestrator ay iisang `async def run_*(service, strategy, risk, ...)` coroutine na
tumatanggap ng [`StrategyPreset`](./Presets/Presets.md#strategypreset) (ano/saan papasok) at
[`RiskPreset`](./Presets/Presets.md#riskpreset) (gaano karami ang iri-risk / poprotektahan), at nagbabalik ng
resultang `dict`.

| Orchestrator | Entry | Ano ang ginagawa | Demo |
|--------------|-------|--------------|------|
| **[Market One-Shot](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | Magbukas ng market order na may automatic na SL/TP bracket. | `python main.py market` (11) |
| **[Bracket + Trailing](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | Entry na may bracket; bubukas ang trailing stop kapag sapat na ang layo ng presyo sa kita. | `python main.py trailing` (12) |
| **[Grid DCA (karaniwang SL)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | Grid ng mga averaging entry na iisa ang stop-loss. | `python main.py grid` (13) |
| **[OCO Straddle](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | Buy-stop sa itaas + sell-stop sa ibaba; kapag nag-trigger ang isa, kinakansela ang isa (breakout). | `python main.py oco` (14) |
| **[Pending Bracket](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | Maglagay ng pending order na may automatic na bracket, at hintayin ang fill. | `python main.py pending` (15) |

---

## 🎛️ Mga Preset

Dalawang maliit na dataclass ang nagko-configure sa bawat orchestrator (tingnan ang **[Mga Preset](./Presets/Presets.md)**):

* **`StrategyPreset`** — `symbol`, `use_market`, `entry_price`, `lots`, `magic`, `deviation_pips`, `comment`.
* **`RiskPreset`** — `risk_percent`, `sl_pips`, `tp_pips`, `trailing_pips`, `be_trigger_pips`, `be_plus_pips`.

May kasama ring mga handang preset at factory — `MarketEURUSD`, `LimitEURUSD(price)`, `BreakoutBuy(...)`, `Conservative`, mga risk profile (`ScalperEURUSD()`, `SwingEURUSD()`), mga factory bawat symbol (`strategy_symbols`), plus ATR- at session-based na risk. Ipi-print silang lahat ng example `16` (`python main.py presets`).

---

## 🔌 Pattern ng paggamit (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)

    strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
    risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

    result = await run_market_one_shot(service, strategy, risk)
    print(result)

    await account.channel.close()

asyncio.run(main())
```

---

## 🧭 Aling orchestrator?

* **Simpleng entry na may proteksyon** → [Market One-Shot](./Orchestrators_EN/MarketOneShot.md)
* **Hayaan tumakbo ang mga panalo** → [Bracket + Trailing](./Orchestrators_EN/BracketTrailing.md)
* **Mag-average papasok sa isang range** → [Grid DCA](./Orchestrators_EN/GridDCA.md)
* **I-trade ang breakout sa alinmang direksyon** → [OCO Straddle](./Orchestrators_EN/OcoStraddle.md)
* **Maghintay sa isang presyo na may bracket** → [Pending Bracket](./Orchestrators_EN/PendingBracket.md)

---

## 📖 Kaugnay na Dokumentasyon

* [MT4Account — Pangkalahatang-ideya](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — Pangkalahatang-ideya](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — Pangkalahatang-ideya](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [Pamamahala ng gRPC Stream](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [Gabay sa User Code Sandbox](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*Mag-trade nang ligtas, mag-code nang malinis — at laging isara ang binuksan mo.*
