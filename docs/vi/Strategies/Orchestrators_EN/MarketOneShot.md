# Market One-Shot

> Mở một lệnh thị trường với bracket SL/TP tự động — orchestrator đơn giản nhất.

* **Mã nguồn:** `Strategy/orchestrator/market_one_shot.py`
* **Điểm vào:** `run_market_one_shot(service, strategy, risk) -> dict`
* **Demo:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## Chức năng

1. Đọc `StrategyPreset` (symbol, lots, magic) và `RiskPreset` (SL/TP tính theo pip).
2. Opens a **market** order via MT4Sugar.
3. Gắn bracket — stop-loss và take-profit được tính từ số pip trong preset rủi ro.
4. Trả về `dict` mô tả lệnh đã mở và kết quả.

Dùng khi bạn muốn vào một lệnh thị trường có bảo vệ chỉ bằng một lần gọi.

---

## Chữ ký

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| Parameter | Kiểu | Mô tả |
|-----------|------|-------------|
| `svc` | `MT4Service` | Service đã kết nối (hoặc dùng `service.sugar` bên trong). |
| `strategy` | `StrategyPreset` | `symbol`, `lots`, `magic`, `deviation_pips`, `comment`. `use_market=True`. |
| `risk` | `RiskPreset` | `risk_percent`, `sl_pips`, `tp_pips` — tính khối lượng và bracket. |

**Giá trị trả về:** `dict` chứa kết quả (ticket và các key do orchestrator cung cấp).

---

## Ví dụ

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("result keys:", list(result.keys()))
```

> Nếu bỏ qua `lots` trong `StrategyPreset`, MT4Sugar có thể tính khối lượng dựa trên `risk_percent` + `sl_pips` thông qua `calc_lot_by_risk`.

---

## 📚 Xem thêm

* [Strategies — Master Overview](../Strategies.Master.Overview.md)
* [Presets](../Presets/Presets.md)
* [Bracket + Trailing](./BracketTrailing.md) · [Pending Bracket](./PendingBracket.md)
