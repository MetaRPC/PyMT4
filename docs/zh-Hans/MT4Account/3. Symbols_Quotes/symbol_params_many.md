# 品种参数

> 每个品种的交易规则：小数位数、手数限制、止损级别、Tick 价值、交易模式等；可查询单个或全部品种。

**API 信息：**

* **底层 API：** `MT4Account.symbol_params_many(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.AccountHelper`
* **RPC：** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **Payload：** `SymbolParamsManyData`

## 💬 要点速览

* **功能。**返回品种的交易规格，其中包含计算仓位、取整和验证订单所需的数据。
* **用途。**规范化交易量/价格，遵守经纪商的最小止损距离，并计算每 pip 的金额。
* **适用时机。**计算仓位或发送订单前调用；缓存结果，并定期刷新。

---

## 🎯 用途

* 最小/最大交易量、步长和总量限制
* 小数位数和 Point 大小（精度）
* Stops 和 Freeze 级别（SL/TP 最小距离）
* Tick 价值、Tick 大小和合约大小（P/L 计算）
* 交易模式、执行模式和保证金计算模式
* Swap、保证金、基础货币/盈利货币/保证金货币

---

## 方法签名

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // 查询一个品种；省略或留空则查询全部
}
```

**Payload 消息：**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo` 有 67 个字段；下面列出与交易相关的字段。

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `symbol_name` | str，可选 | 只查询一个品种；省略则查询全部品种。 |
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `SymbolParamsManyData`

`symbol_infos` 是 `SymbolParamsManyInfo` 列表。主要字段如下（注意字段名采用 PascalCase）：

**标识与精度**

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `SymbolName` | `str` | 品种名称 |
| `Digits` | `int` | 价格小数位数 |
| `Point` | `float` | Point 大小（例如 0.00001） |
| `SymDescription` | `str` | 品种说明 |
| `Path` | `str` | Market Watch 中的路径/类别 |

**交易量（手数）**

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | 单笔订单的最小/最大手数 |
| `VolumeStep` | `float` | 手数递增步长 |
| `VolumeLimit` | `float` | 单个品种允许的总交易量上限（0 = 无限制） |

**交易规则**

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | SL/TP 与当前价格之间的最小距离（points） |
| `TradeFreezeLevel` | `int` | 当前价格附近的冻结距离（points） |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | 允许的交易方式（全部/仅做多等） |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 订单执行模式 |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | 保证金计算模式 |

**P/L 与成本计算**

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | 1 手每个 Tick 的金额 |
| `TradeTickSize` | `float` | 每个 Tick 对应的价格变动 |
| `TradeContractSize` | `float` | 每手对应的单位数 |
| `SwapLong` / `SwapShort` | `float` | Swap 费率 |
| `MarginInitial` | `float` | 每手初始保证金 |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | 品种相关货币 |

**价格**字段也包括 `Bid`、`BidHigh`、`BidLow`、`AskHigh`、`AskLow`、`SessionOpen`、`SessionClose` 等，方便使用。

---

## 🧱 相关 enum（来自 proto）

### `SP_ENUM_SYMBOL_TRADE_MODE` — 字段 `TradeMode`

| 常量 | 值 | 含义 |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | 禁止交易 |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | 只允许做多 |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | 只允许做空 |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | 只允许平仓 |
| `SYMBOL_TRADE_MODE_FULL` | 4 | 完全开放 |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — 字段 `TradeExeMode`

| 常量 | 值 | 含义 |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | Request 执行 |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | 即时执行 |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | 市价执行 |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | 交易所执行 |

### `SP_ENUM_TRADE_CALC_MODE` — 字段 `TradeCalcMode`

| 常量 | 值 | 含义 |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | Forex 保证金计算 |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | Futures 保证金计算 |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | CFD 保证金计算 |

> 通过 `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL` 等方式访问。

---

## 🧩 注意事项与提示

* **字段名采用 PascalCase。**大多数字段名为 `Digits`、`Point`、`VolumeMin`、`TradeMode`，首字母大写，与 API 其他位置的 snake_case 不同。
* **Stops 级别的单位是 points，不是 pips。**`TradeStopsLevel` 表示 SL/TP 与价格之间的最小 points 距离；应结合 `Point` 换算（5 位小数的品种上，1 pip = 10 points）。
* **此方法是规范化参数的来源。**`VolumeMin/Max/Step` 用于取整手数，`Digits`/`Point` 用于取整价格。MT4Sugar 的 `normalize_lot` / `normalize_price` 基于这些参数实现。
* **可查询一个或全部品种。**传入 `symbol_name` 查询单个品种；省略该参数会获取完整表格（数据可能较多）。
* **缓存结果。**这些参数在日内很少变化；读取后重复使用，并偶尔刷新。

---

## 🔗 使用示例

### 1）按经纪商规则规范化手数

将目标交易量调整到允许的 `[min, max]` 范围，并符合手数步长。

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2）SL 与价格的距离够不够？

发送订单前，根据 `TradeStopsLevel` 验证止损距离。

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL 太近：{sl_distance_price:.5f} < 最小距离 {min_distance:.5f}")
        return False
    return True
```

### 3）计算每手每 pip 的金额

计算一个 pip 对 P/L 的影响，用于按风险确定仓位。

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # 3 位/5 位小数的品种上，1 pip = 10 points；其他情况为 1 point
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: 每 {lots} 手每 pip 约 {value:.2f} {info.CurrencyProfit}")
    return value
```

---

## ⚠️ 常见问题

* **使用 PascalCase，而不是 snake_case。**应写 `info.VolumeMin`，而不是 `info.volume_min`；写错容易触发 `AttributeError`。
* **区分 points 和 pips。**`TradeStopsLevel`、`TradeFreezeLevel` 和 `Point` 的单位都是 points；与按 pip 计算的 SL/TP 比较前要先换算。
* **`TradeStopsLevel` 可能为 0。**某些经纪商会返回 0（表示没有最小距离）；此时 SL/TP 可设在任意距离，但仍应按 `Digits` 规范化价格。
* **查询“全部”会返回较大的数据。**省略 `symbol_name` 会返回所有品种；只需一个品种时请明确传入名称。

---

## 🧪 测试建议

* **单个品种。**`symbol_params_many("EURUSD").symbol_infos` 应包含一条记录，且 `SymbolName == "EURUSD"`。
* **规范化。**`normalize_lot(..., 0.0234)` 应返回 `[VolumeMin, VolumeMax]` 范围内、符合 `VolumeStep` 的倍数。
* **所有品种。**省略 `symbol_name` 应返回多条记录；每条记录的 `Digits` 和 `VolumeStep` 都应为正数。

---

## 📚 另请参阅

* [Tick 价值与大小](tick_value_with_size.md)
* [品种列表](symbols.md)
* [最新报价](quote.md)

* **返回：**[品种与报价概览](Symbols_Quotes.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
