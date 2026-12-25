# Pending Bracket

> Đặt lệnh chờ tại mức giá đã chọn với bracket SL/TP tự động, sau đó chờ lệnh khớp.

* **Mã nguồn:** `Strategy/orchestrator/pending_bracket.py`
* **Điểm vào:** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **Demo:** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## Chức năng

1. Đặt lệnh **pending** (limit/stop) tại `strategy.entry_price` với bracket lấy từ
   rủi ro preset.
2. Chờ lệnh khớp tối đa `timeout_s`.
3. Trả về `dict` result (filled / still pending / timed out).

Dùng cho kiểu vào lệnh "đặt giá trước và chờ thị trường đi tới mức đó".

---

## Chữ ký

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # thời gian tối đa chờ khớp
) -> dict
```

| Parameter | Kiểu | Mô tả |
|-----------|------|-------------|
| `svc` | `MT4Service` | Connected service. |
| `strategy` | `StrategyPreset` | `use_market=False`, `entry_price` set (the pending price), `lots`, `magic`. |
| `risk` | `RiskPreset` | `sl_pips` / `tp_pips` cho bracket. |
| `timeout_s` | `int` | Hủy/dừng chờ sau số giây này. |

---

## Ví dụ

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # BUY LIMIT thấp hơn giá thị trường khoảng 30 pip

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("result keys:", list(result.keys()))
```

> Trong demo ngắn, lệnh LIMIT thường chưa khớp — hãy dùng `timeout_s` ngắn và dọn lệnh chờ bằng [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md).

---

## 📚 Xem thêm

* [Strategies — Master Overview](../Strategies.Master.Overview.md)
* [Presets](../Presets/Presets.md)
* [Market One-Shot](./MarketOneShot.md) · [OCO Straddle](./OcoStraddle.md)
