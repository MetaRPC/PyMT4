# 品种列表

> 账户可用的全部品种——包括名称和对应索引。

**API 信息：**

* **底层 API：** `MT4Account.symbols(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.MarketInfo`
* **RPC：** `Symbols(SymbolsRequest) -> SymbolsReply`
* **Payload：** `SymbolsData`

## 💬 要点速览

* **功能。**列出经纪商为此账户提供的所有交易品种，并以 `(name, index)` 对的形式返回。
* **用途。**在运行时发现可交易品种，并验证用户输入。
* **适用时机。**程序启动时、构建品种选择列表时，或在获取报价/交易前核对未知名称时。

---

## 🎯 用途

* 获取经纪商提供的完整品种列表
* 使用品种前验证其名称
* 构建供其他调用使用的查询表（名称 → 索引）

---

## 方法签名

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message SymbolsRequest {
}
```

**Payload 消息：**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `SymbolsData`

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | 所有可用的交易品种 |

每个 `SymbolNameInfo` 包含：

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `symbol_name` | `str` | 品种名称（例如 `"EURUSD"`） |
| `symbol_index` | `int` | 经纪商分配的索引 |

---

## 🧩 注意事项与提示

* **注意字段名称。**重复字段名是 `SymbolNameInfos`（PascalCase），应使用 `data.SymbolNameInfos`，而不是 `symbol_name_infos`。
* **名称由经纪商决定。**品种名可能带后缀（如 `EURUSD.m`、`EURUSD-ECN`）；不要假定一定存在不带后缀的 `"EURUSD"`，应先检查列表。
* **这里只提供品种目录，不包含交易规则。**手数限制、小数位数和交易模式请查阅 [symbol_params_many](symbol_params_many.md)；价格请查阅 [quote](quote.md)。
* **Market Watch。**部分经纪商要求先将品种添加到 Market Watch，才能查询报价；参见 [symbol_select](symbol_select.md)。

---

## 🔗 使用示例

### 1）列出品种并统计数量

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"共找到 {len(names)} 个品种，例如：{names[:8]}")
    return names
```

### 2）检查品种是否存在（允许后缀）

验证目标品种名称，并兼容经纪商添加的后缀。

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # 回退到第一个以基础品种名开头的名称
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"未找到 '{wanted}'；将使用 '{matches[0]}'")
        return matches[0]
    raise ValueError(f"找不到与 {wanted!r} 匹配的品种")
```

### 3）建立名称 → 索引映射

创建一个可在其他地方重复使用的查询表。

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ 常见问题

* **字段名称写错。**正确名称是 `SymbolNameInfos`（S 大写，且为复数），这是常见的 `AttributeError` 原因。
* **品种名带后缀。**不要把 `"EURUSD"` 写死；应在实际列表中解析名称，以兼容经纪商使用的后缀。
* **这里只是品种目录。**此处不包含价格或交易规则；需搭配 [quote](quote.md) / [symbol_params_many](symbol_params_many.md) 使用。

---

## 🧪 测试建议

* **列表非空。**连接模拟账户后，`SymbolNameInfos` 应包含多个条目，且品种名称不重复。
* **名称解析。**`resolve_symbol("EURUSD")` 应返回列表中实际存在的名称。
* **映射完整性。**名称到索引的映射长度应与品种列表一致（名称没有重复）。

---

## 📚 另请参阅

* [最新报价](quote.md)
* [品种参数](symbol_params_many.md)
* [选择品种（Market Watch）](symbol_select.md)

* **返回：**[品种与报价概览](Symbols_Quotes.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
