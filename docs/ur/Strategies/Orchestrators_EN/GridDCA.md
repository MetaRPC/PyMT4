# گرڈ DCA (مشترک SL)

> اوسط نکالنے (DCA) والے داخلوں کا گرڈ جو سب **ایک مشترک اسٹاپ لاس** شیئر کرتے ہیں۔

* **ماخذ:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **انٹری:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **ڈیمو:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## یہ کیا کرتا ہے

1. `base_price` سے (`None` ہو تو مڈ قیمت) `side` سمت میں `steps` پینڈنگ آرڈرز کی سیڑھی رکھتا ہے، جو `step_pips` کے فاصلے پر ہوں۔
2. جیسے لیگز فل ہوں (کم از کم `arm_when_filled_at_least`)، **ایک مشترک اسٹاپ لاس** سنبھالتا ہے
   جو `sl_anchor` کے مطابق طے ہوتا ہے۔
3. رسک کو گرڈ پر تقسیم کرتا ہے (`risk_mode="split_total"`) یا ہر لیگ پر پورا رسک لیتا ہے
   (`"per_leg_full"`)۔
4. `dict` نتیجہ واپس کرتا ہے۔

اسے ایک واحد، کنٹرول شدہ رسک کی حد کے ساتھ حرکت میں اوسط نکالنے کے لیے استعمال کریں — رینجز / اوسط کی طرف واپسی میں بہترین۔

---

## دستخط

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> مڈ قیمت
    arm_when_filled_at_least: int = 1,       # N فل کے بعد مشترک SL سنبھالیں
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # تقسیم کرتے وقت کل رسک
    # ... مزید ٹیوننگ اختیارات
) -> dict
```

---

## مثال

```python
from Strategy.orchestrator import run_grid_dca_common_sl
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=False, lots=0.01, magic=103)
risk = RiskPreset(risk_percent=2.0, sl_pips=60, tp_pips=40)

result = await run_grid_dca_common_sl(
    service, strategy, risk,
    side="buy", steps=5, step_pips=10,
    risk_mode="split_total", risk_total_percent=2.0,
)
```

> ⚠️ جیسے زیادہ لیگز فل ہوں گرڈز ایکسپوژر بڑھاتے ہیں — `steps` معتدل رکھیں اور مشترک SL تنگ رکھیں۔

---

## 📚 یہ بھی دیکھیں

* [حکمتِ عملیاں — مرکزی جائزہ](../Strategies.Master.Overview.md)
* [پری سیٹس](../Presets/Presets.md)
* [OCO اسٹریڈل](./OcoStraddle.md) · [پینڈنگ بریکٹ](./PendingBracket.md)
