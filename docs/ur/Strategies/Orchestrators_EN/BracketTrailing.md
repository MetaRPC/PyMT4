# بریکٹ + ٹریلنگ ایکٹیویشن

> SL/TP بریکٹ کے ساتھ داخل ہوں؛ **ٹریلنگ اسٹاپ تبھی چالو ہوتا ہے** جب ٹریڈ کافی منافع میں ہو۔

* **ماخذ:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **انٹری:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **ڈیمو:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## یہ کیا کرتا ہے

1. `StrategyPreset` کے مطابق (مارکیٹ یا پینڈنگ) بریکٹ کے ساتھ آرڈر کھولتا ہے۔
2. پوزیشن کا منافع pips میں پول کرتا ہے۔
3. جب منافع `activate_trailing_at_pips` تک پہنچے تو `trailing_distance_pips` پر ٹریلنگ اسٹاپ **فعال** کرتا ہے
   (اگر نہ دیا ہو تو `risk.trailing_pips` استعمال ہوتا ہے)، اور
   `trailing_step_pips` قدموں میں ٹریل کرتا ہے۔
4. `dict` نتیجہ واپس کرتا ہے۔

اسے کھلے منافع کے تحفظ اور جیتنے والوں کو چلنے دینے کے لیے استعمال کریں، بغیر پہلے pip سے ٹریلنگ کے۔

---

## دستخط

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" یا "sell"
    activate_trailing_at_pips: float = 12.0,        # ٹریلنگ چالو ہونے سے پہلے درکار منافع
    trailing_distance_pips: float | None = None,    # ٹریل فاصلہ؛ ورنہ rp.trailing_pips
    trailing_step_pips: float = 1.0,                # ٹریل قدم
    wait_fill_timeout_s: int = 1200,                # پینڈنگ فل کا ٹائم آؤٹ
    max_spread_pips: float | None = None,           # اختیاری اسپریڈ گارڈ
    poll_interval_s: float = 1.0,                   # منافع پول سائیکل
) -> dict
```

---

## مثال

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # +12 pips کے بعد ٹریلنگ شروع کریں
    trailing_step_pips=1,
)
```

> ٹریلنگ MT4Sugar کے [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) سے ہوتی ہے؛ بریکٹ کے SL/TP `RiskPreset` سے آتے ہیں۔

---

## 📚 یہ بھی دیکھیں

* [حکمتِ عملیاں — مرکزی جائزہ](../Strategies.Master.Overview.md)
* [پری سیٹس](../Presets/Presets.md)
* [مارکیٹ ون شاٹ](./MarketOneShot.md) · [پینڈنگ بریکٹ](./PendingBracket.md)
