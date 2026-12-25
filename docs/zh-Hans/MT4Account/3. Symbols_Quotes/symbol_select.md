# 选择品种（Market Watch）

> 将品种添加到 Market Watch，或从中移除。

**API 信息：**

* **底层 API：** `MT4Account.symbol_select(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.MarketInfo`
* **RPC：** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **Payload：** `SymbolSelectData`

## 💬 要点速览

* **功能。**在终端的 Market Watch 中添加或移除品种（select = 添加，deselect = 移除）。
* **用途。**某些经纪商要求先选择品种，之后才会提供报价或允许交易。
* **适用时机。**查询报价或交易前，先确认可能尚未出现在 Market Watch 中的品种已被选中。

---

## 🎯 用途

* 将品种添加到 Market Watch
* 从 Market Watch 中移除品种
* 通过 `success` 确认操作结果

---

## 方法签名

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = 添加到 Market Watch，False = 移除
}
```

**Payload 消息：**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `symbol` | `str` | 品种名称。 |
| `select` | `bool` | `True` 表示添加到 Market Watch，`False` 表示移除。默认值为 `True`。 |
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `SymbolSelectData`

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `success` | `bool` | 成功添加或移除时为 True |

---

## 🧩 注意事项与提示

* **查询报价或交易前先选择品种。**如果品种尚未加入 Market Watch，某些经纪商会拒绝提供数据或处理订单。
* **可通过 `select=False` 移除品种以整理列表，**但不要移除仍有未结订单或活动订阅的品种。
* **操作基本具备幂等性。**重复选择已选中的品种仍会返回 `success=True`。
* **先验证名称，**可使用 [symbols](symbols.md)；选择不存在的品种会失败。

---

## 🔗 使用示例

### 1）确保品种可用

在查询陌生品种的报价或进行交易前调用此辅助函数。

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"无法选择品种 {symbol}")
    return res.success

# 用法：
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2）添加后再移除

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: Bid={q.bid} Ask={q.ask}")
    await account.symbol_select(symbol, False)   # 清理
```

### 3）准备自选列表

提前选择策略所需的所有品种。

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("选择失败：", missing)
    return ok
```

---

## ⚠️ 常见问题

* **品种名称无效。**选择账户中不存在的名称会失败（或抛出异常）；请先通过 [symbols](symbols.md) 确认实际名称。
* **不要移除仍在使用的品种。**移除仍有未结订单或实时 stream 的品种可能影响这些订单或订阅。
* **选择成功不代表数据立即可用。**`success=True` 表示品种已加入 Market Watch；首个报价可能会稍有延迟，等待数据加载。

---

## 🧪 测试建议

* **选择有效品种。**应返回 `success=True`；随后调用 [quote](quote.md) 应能正常获取报价。
* **移除品种。**对已选中的品种传入 `select=False`，应返回 `success=True`。
* **无效名称。**传入不存在的品种应返回 `success=False` 或抛出 `ApiExceptionMT4`。

---

## 📚 另请参阅

* [品种列表](symbols.md)
* [最新报价](quote.md)
* [品种参数](symbol_params_many.md)

* **返回：**[品种与报价概览](Symbols_Quotes.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
