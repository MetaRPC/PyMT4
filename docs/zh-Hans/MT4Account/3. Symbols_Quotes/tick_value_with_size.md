# Tick 价值与大小

> 获取每个品种的 Tick 价值、Tick 大小和合约大小，用于计算 P/L 和按风险确定仓位。

**API 信息：**

* **底层 API：** `MT4Account.tick_value_with_size(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.AccountHelper`
* **RPC：** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **Payload：** `TickValueWithSizeData`

## 💬 要点速览

* **功能。**针对每个请求的品种，返回一个 Tick 的货币价值、一个 Tick 对应的价格变动，以及合约大小（每手单位数）。
* **用途。**将 pip 换算成金额，用于计算每 pip 的价值、估算 P/L，以及按风险确定手数。
* **适用时机。**根据固定金额/百分比风险计算仓位，或估算价格变动价值时使用。

---

## 🎯 用途

* Tick 价值（1 手每个 Tick 的金额）
* Tick 大小（一个 Tick 的价格变动）
* 合约大小（每手单位数）
* 仅返回仓位计算所需的精简数据

---

## 方法签名

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**Payload 消息：**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // 1 手每个 Tick 的金额
  double TradeTickSize = 4;       // 每个 Tick 对应的价格变动
  double TradeContractSize = 5;   // 每手单位数
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | 要查询的品种，例如 `["EURUSD", "XAUUSD"]`。 |
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `TickValueWithSizeData`

`infos` 是 `SymbolTickValueWithSizeInfo` 列表：

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `symbolName` | `str` | 品种名称（注意是 camelCase） |
| `TradeTickValue` | `float` | 1 手每个 Tick 的货币价值（账户存款货币） |
| `TradeTickSize` | `float` | 一个 Tick 对应的价格变动 |
| `TradeContractSize` | `float` | 每手单位数 |
| `index` | `int` | 该品种在请求中的位置 |

---

## 🧩 注意事项与提示

* **这是 [symbol_params_many](symbol_params_many.md) 的精简子集，**适合一次查询多个品种、且只需要 Tick/合约相关参数来计算仓位时使用。
* **每 pip 的金额** = `TradeTickValue × (pip_size / TradeTickSize)`；对于 3 位/5 位小数的外汇品种，`pip_size` 为 10 × point。可从 [symbol_params_many](symbol_params_many.md) 获取 `Point`/`Digits`。
* **字段名大小写混用。**`symbolName` 是 camelCase；`TradeTickValue` / `TradeTickSize` / `TradeContractSize` 是 PascalCase。
* **数值均按 1 手计算，**货币单位为账户存款货币；应按实际手数乘以相应倍数。
* **MT4Sugar 基于此方法，**实现 `calc_lot_by_risk` / `calc_cash_risk`。

---

## 🔗 使用示例

### 1）查询一组品种的 Tick 参数

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} Tick价值={i.TradeTickValue:.5f} "
              f"Tick大小={i.TradeTickSize:.5f} 合约大小={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2）计算每 pip 的金额

将 Tick 价值换算成每 pip 的价值（需要该品种的 pip 大小）。

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {lots} 手每 pip 价值 {value:.2f}")
    return value
```

### 3）按风险计算手数

计算仓位，使触发止损时的亏损不超过指定金额。

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # 1 手每 pip 的价值
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # 按经纪商规定的交易量步长取整
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"风险 {risk_amount:.2f}，SL {sl_pips} pip → {lots:.2f} 手")
    return round(lots, 2)
```

---

## ⚠️ 常见问题

* **字段大小写混用。**`symbolName`（camelCase），而 `TradeTickValue` 是 PascalCase；必须按原样使用。
* **数值按 1 手计算。**原始值以 1 手为基准，记得按实际手数换算。
* **pip 不等于 Tick。**应使用品种 pip 大小换算（`Point`/`Digits` 可从 [symbol_params_many](symbol_params_many.md) 获取）。
* **存款货币。**`TradeTickValue` 已使用账户货币，无需再次进行外汇换算。

---

## 🧪 测试建议

* **已知品种。**USD 账户中的 EURUSD，若 Tick 大小为 0.00001，则 1 手的 `TradeTickValue` 约为 1.0。
* **批量查询。**请求 3 个品种时最多返回 3 条 `infos`；按 `symbolName` 匹配。
* **手数合理性。**EURUSD 上调用 `lot_for_risk(risk=50, sl_pips=50)` 应返回约 0.10 手（约 $1/pip）；具体数值需根据实际 Tick 价值调整。

---

## 📚 另请参阅

* [品种参数](symbol_params_many.md)
* [品种列表](symbols.md)
* [账户摘要](../1. Account_Information/account_summary.md)

* **返回：**[品种与报价概览](Symbols_Quotes.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
