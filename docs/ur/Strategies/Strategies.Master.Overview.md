# حکمتِ عملیاں — مرکزی جائزہ

> تیز واقفیت کے لیے ایک صفحہ: PyMT4 کے ساتھ آنے والے تیار **آرکیسٹریٹرز** اور **پری سیٹس**، کسی ایک کا انتخاب کیسے کریں، اور ہر تفصیل کے لنکس۔

---

## ⚠️ صرف تعلیم اور مظاہرے کے لیے

یہاں کے آرکیسٹریٹرز اور پری سیٹس **مظاہراتی مثالیں** ہیں — اپنی حکمتِ عملیاں بنانے کے سانچے، پروڈکشن ٹریڈنگ سسٹم نہیں۔

- سادہ منطق، پورٹ فولیو سطح کے رسک کنٹرول نہیں، اقتصادی کیلنڈر کا انضمام نہیں۔
- **صرف ڈیمو اکاؤنٹس۔** کوڈ کا مطالعہ کریں، ڈیمو پر آزمائیں، لائیو پر غور کرنے سے پہلے اپنا رسک مینجمنٹ شامل کریں۔
- ٹریڈنگ میں نقصان کا بڑا رسک ہوتا ہے؛ آپ اپنے فیصلوں کے ذمہ دار ہیں۔

یہ ریپو میں `Strategy/orchestrator/` اور `Strategy/presets/` کے تحت موجود ہیں، اور [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) سے چلائے جاتے ہیں۔ نمبر والی مثالیں `11`–`16` انہیں چلاتی ہیں۔

---

## 🚦 آرکیسٹریٹرز

ہر آرکیسٹریٹر ایک واحد `async def run_*(service, strategy, risk, ...)` کوروٹین ہے جو
[`StrategyPreset`](./Presets/Presets.md#strategypreset) (کیا/کہاں داخل ہونا ہے) اور
[`RiskPreset`](./Presets/Presets.md#riskpreset) (کتنا رسک / تحفظ) لیتا ہے، اور ایک
`dict` نتیجہ واپس کرتا ہے۔

| آرکیسٹریٹر | انٹری | یہ کیا کرتا ہے | ڈیمو |
|--------------|-------|--------------|------|
| **[مارکیٹ ون شاٹ](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | خودکار SL/TP بریکٹ کے ساتھ مارکیٹ آرڈر کھولیں۔ | `python main.py market` (11) |
| **[بریکٹ + ٹریلنگ](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | بریکٹ کے ساتھ داخلہ؛ قیمت کافی منافع میں آنے پر ٹریلنگ اسٹاپ چالو ہوتا ہے۔ | `python main.py trailing` (12) |
| **[گرڈ DCA (مشترک SL)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | اوسط نکالنے والے داخلوں کا گرڈ جو ایک مشترک اسٹاپ لاس شیئر کرتے ہیں۔ | `python main.py grid` (13) |
| **[OCO اسٹریڈل](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | اوپر buy-stop + نیچے sell-stop؛ ایک ٹرگر ہوتا ہے، دوسرا منسوخ ہوتا ہے (بریک آؤٹ)۔ | `python main.py oco` (14) |
| **[پینڈنگ بریکٹ](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | خودکار بریکٹ کے ساتھ پینڈنگ آرڈر رکھیں، فل کا انتظار کریں۔ | `python main.py pending` (15) |

---

## 🎛️ پری سیٹس

دو چھوٹے dataclass ہر آرکیسٹریٹر کو ترتیب دیتے ہیں (دیکھیں **[پری سیٹس](./Presets/Presets.md)**):

* **`StrategyPreset`** — `symbol`, `use_market`, `entry_price`, `lots`, `magic`, `deviation_pips`, `comment`.
* **`RiskPreset`** — `risk_percent`, `sl_pips`, `tp_pips`, `trailing_pips`, `be_trigger_pips`, `be_plus_pips`.

تیار پری سیٹس اور فیکٹریاں بھی شامل ہیں — `MarketEURUSD`, `LimitEURUSD(price)`, `BreakoutBuy(...)`, `Conservative`, رسک پروفائلز (`ScalperEURUSD()`, `SwingEURUSD()`), فی symbol فیکٹریاں (`strategy_symbols`)، نیز ATR اور سیشن پر مبنی رسک۔ مثال `16` (`python main.py presets`) ان سب کو پرنٹ کرتی ہے۔

---

## 🔌 استعمال کا طریقہ (Python async/await)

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

## 🧭 کون سا آرکیسٹریٹر؟

* **تحفظ کے ساتھ سادہ داخلہ** → [مارکیٹ ون شاٹ](./Orchestrators_EN/MarketOneShot.md)
* **جیتنے والوں کو چلنے دیں** → [بریکٹ + ٹریلنگ](./Orchestrators_EN/BracketTrailing.md)
* **رینج میں اوسط نکالیں** → [گرڈ DCA](./Orchestrators_EN/GridDCA.md)
* **کسی بھی سمت بریک آؤٹ پر ٹریڈ کریں** → [OCO اسٹریڈل](./Orchestrators_EN/OcoStraddle.md)
* **بریکٹ کے ساتھ کسی قیمت پر انتظار کریں** → [پینڈنگ بریکٹ](./Orchestrators_EN/PendingBracket.md)

---

## 📖 متعلقہ دستاویزات

* [MT4Account — مرکزی جائزہ](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — جائزہ](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — مرکزی جائزہ](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [gRPC اسٹریم مینجمنٹ](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [یوزر کوڈ سینڈ باکس](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*محفوظ ٹریڈ کریں، صاف کوڈ لکھیں — اور جو کھولیں اسے ہمیشہ بند کریں۔*
