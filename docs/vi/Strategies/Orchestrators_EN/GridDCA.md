# Grid DCA (common SL)

> Một lưới các lệnh vào trung bình (DCA) cùng dùng **một mức stop-loss chung**.

* **Mã nguồn:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **Điểm vào:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## Chức năng

1. Đặt một chuỗi gồm `steps` lệnh chờ, cách nhau `step_pips`, bắt đầu từ `base_price`
   (giá mid nếu là `None`), theo hướng `side`.
2. Khi các leg khớp (ít nhất `arm_when_filled_at_least`), phương thức quản lý **một stop-loss chung**
   anchored per `sl_anchor`.
3. Chia rủi ro trên toàn lưới (`risk_mode="split_total"`) hoặc áp dụng toàn bộ rủi ro cho từng leg
   (`"per_leg_full"`).
4. Trả về `dict` result.

Dùng để chia nhiều điểm vào theo một biên rủi ro được kiểm soát — phù hợp với thị trường đi ngang hoặc mean-reversion.

---

## Chữ ký

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> mid price
    arm_when_filled_at_least: int = 1,       # manage common SL after N fills
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # tổng rủi ro khi chia
    # ... further tuning knobs
) -> dict
```

---

## Ví dụ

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

> ⚠️ Mức phơi nhiễm tăng khi có nhiều leg khớp — hãy giữ `steps` ở mức vừa phải và đặt SL chung đủ chặt.

---

## 📚 Xem thêm

* [Strategies — Master Overview](../Strategies.Master.Overview.md)
* [Presets](../Presets/Presets.md)
* [OCO Straddle](./OcoStraddle.md) · [Pending Bracket](./PendingBracket.md)
