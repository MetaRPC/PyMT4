# Protobuf Inspector - 交互式类型浏览工具

> **用于浏览 MT4 gRPC API 中 Protobuf 类型、字段、enum 和数据结构的交互式开发工具**

---

## 🏛️ 工具功能

Protobuf Inspector 是一个**交互式命令行工具**，帮助你了解 MT4 gRPC API 的结构：

- 交互式搜索类型、字段和 enum
- 检查 Protobuf 消息结构
- 按字段查找：确定哪些类型包含指定字段
- 按字段类型查找：根据数据类型（double、string、enum 等）搜索字段
- 浏览 enum 值：查看所有可能的 enum 值
- 跟踪 enum 用法：查找指定 enum 的使用位置
- 使用筛选条件浏览类型
- 导出 JSON：导出类型结构以供编写文档
- 统计信息：字段类型、enum 数量和汇总指标

该工具**离线运行**，读取生成的 `MetaRpcMT4` Protobuf 描述符，因此无需连接 MT4。

---

## 🏁 快速开始

### 运行 Inspector

```bash
cd examples
python main.py inspect
```

随后会显示交互式提示符：

```
===========================================================
MT4 PROTOBUF TYPES INSPECTOR
===========================================================

  Discovered 193 protobuf message types
  Discovered 18 enum types

  Type 'help' to see available commands
  Type 'list' to see all types
===========================================================

>
```

---

## 🧰 可用命令

| 命令 | 说明 | 示例 |
|---------|-------------|---------|
| `list` or `ls` | 显示所有可用的 Protobuf 类型 | `list` |
| `list --request` | 仅显示 Request 类型 | `list --request` |
| `list --reply` | 仅显示 Reply 类型 | `list --reply` |
| `<TypeName>` | 检查指定类型的结构 | `OpenedOrderInfo` |
| `search <text>` or `find <text>` | 搜索名称中包含指定文本的类型 | `search Order` |
| `field <name>` | 查找包含指定字段的所有类型 | `field ticket` |
| `findtype <type>` | 查找指定类型的所有字段 | `findtype double` |
| `enum <name>` | 显示 enum 的所有值 | `enum OrderSendOperationType` |
| `whereenum <name>` | 查找 enum 的使用位置 | `whereenum OpenedOrderType` |
| `export <TypeName>` | 将类型结构导出为 JSON | `export OrderSendData` |
| `stats` | 显示详细统计信息 | `stats` |
| `help` or `?` | 显示帮助信息 | `help` |
| `exit` / `quit` / `q` | 退出 Inspector | `exit` |

---

## 实用示例

### 示例 1：查看类型的字段

**命令：**
```
> OpenedOrderInfo
```

**输出：**
```
TYPE: OpenedOrderInfo
===========================================================
FIELDS (19):
-----------------------------------------------------------
  #  1 comment                        : string
  #  2 commision                      : double
  #  3 expiration_time                : Timestamp
  #  4 lots                           : double
  #  5 magic_number                   : int32
  #  6 open_price                     : double
  #  7 profit                         : double
  #  8 stop_loss                      : double
  #  9 swap                           : double
  # 10 symbol                         : string
  # 11 take_profit                    : double
  # 12 ticket                         : int32
  # 13 position_index                 : int32
  # 14 order_type                     : OpenedOrderType
  # 15 sort_index                     : int32
  # 16 open_time                      : Timestamp
  # 17 account_login                  : int64
  # 18 expiration_time_utc            : Timestamp
  # 19 open_time_utc                  : Timestamp
```

---

### 示例 2：查找包含 `ticket` 字段的类型

**命令：**
```
> field ticket
```

**输出：**
```
EXACT MATCH: field 'ticket' found in:
-----------------------------------------------------------
    1. HistoryOrderInfo
    2. OnOpenedOrdersProfitOrderInfo
    3. OnTradeOrderInfo
    4. OpenedOrderInfo
    5. OrderSendData
    6. TradeHistoryItemData
    7. TradeUnrealizedExtremaData
```

---

### 示例 3：查看订单操作 enum 的值

MT4 针对不同场景使用不同的订单操作 enum。下面是用于**发送**订单的 enum：

**命令：**
```
> enum OrderSendOperationType
```

**输出：**
```
ENUM: OrderSendOperationType
===========================================================
  OC_OP_BUY                                = 0
  OC_OP_SELL                               = 1
  OC_OP_BUYLIMIT                           = 2
  OC_OP_SELLLIMIT                          = 3
  OC_OP_BUYSTOP                            = 4
  OC_OP_SELLSTOP                           = 5
```

下面是**未结订单 / 历史订单**中返回的 enum：

**命令：**
```
> enum OpenedOrderType
```

**输出：**
```
ENUM: OpenedOrderType
===========================================================
  OO_OP_BUY                                = 0
  OO_OP_SELL                               = 1
  OO_OP_BUYLIMIT                           = 2
  OO_OP_SELLLIMIT                          = 3
  OO_OP_BUYSTOP                            = 4
  OO_OP_SELLSTOP                           = 5
  OO_OP_BALANCE                            = 6
  OO_OP_CREDIT                             = 7
```

**注意：**流式事件中还会使用 `SUB_ORDER_OPERATION_TYPE`（`SUB_OP_*`）。请参阅 [ENUM 使用参考](ENUMS_USAGE_REFERENCE.md)。

---

### 示例 4：查找所有与 Order 相关的类型

**命令：**
```
> search Order
```

**输出：**
```
FOUND 32 TYPES MATCHING 'Order':
-----------------------------------------------------------
    1. HistoryOrderInfo
    2. OnOpenedOrdersProfitData
    3. OnOpenedOrdersProfitOrderInfo
    ...
   11. OpenedOrderInfo
   12. OpenedOrdersData
   ...
   27. OrderSendData
   28. OrderSendReply
   29. OrderSendRequest
   30. OrdersHistoryData
   31. OrdersHistoryReply
   32. OrdersHistoryRequest
```

---

### 示例 5：显示所有可用类型

**命令：**
```
> list
```

**输出（按类别分组）：**
```
AVAILABLE PROTOBUF TYPES (193)
-----------------------------------------------------------

[Request] (55 types):
    1. AccountSummaryRequest
    2. ConnectExRequest
    ...
   38. OrderSendRequest
   39. OrdersHistoryRequest
   ...

[Reply] (59 types):
    ...

[Data] (53 types):
    ...

[Info] (12 types):
    ...

[Other] (14 types):
    ...
```

---

### 示例 6：查找 enum 的使用位置

**命令：**
```
> whereenum OpenedOrderType
```

**输出：**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### 示例 7：将类型导出为 JSON

**命令：**
```
> export OrderSendData
```

**输出：**
```json
{
  "type_name": "OrderSendData",
  "full_name": "mt4_term_api.OrderSendData",
  "fields": [
    { "number": 1, "name": "ticket",        "type": "int32",     "label": "optional" },
    { "number": 2, "name": "volume",        "type": "double",    "label": "optional" },
    { "number": 3, "name": "price",         "type": "double",    "label": "optional" },
    { "number": 4, "name": "open_time",     "type": "Timestamp", "label": "optional" },
    { "number": 5, "name": "open_time_utc", "type": "Timestamp", "label": "optional" }
  ]
}
```

---

### 示例 8：查看统计信息

**命令：**
```
> stats
```

**输出：**
```
PROTOBUF INSPECTOR STATISTICS
===========================================================

Message Types: 193 total
-----------------------------------------------------------
  Request         :  55 types
  Reply           :  59 types
  Data            :  53 types
  Info            :  12 types
  Other           :  14 types

Enum Types: 18 total
-----------------------------------------------------------
  Total enum values  : 99

  Top 5 largest enums:
    EnumOpenTerminalChartWithEaChatPeriod    :  22 values
    ENUM_QUOTE_HISTORY_TIMEFRAME             :   9 values
    OpenedOrderType                          :   8 values
    EnumOrderHistorySortType                 :   6 values
    OrderSendOperationType                   :   6 values

Field Types: 108 distinct types
-----------------------------------------------------------
  Top 10 most common field types:
    string               : 217 fields
    double               : 173 fields
    timestamp            :  73 fields
    int32                :  65 fields
    error                :  45 fields
    bool                 :  42 fields
    int64                :  38 fields
    uint64               :  16 fields
    uint32               :  13 fields
    ontradeorderinfo     :   5 fields

Total Fields: 816
===========================================================
```

---

## ℹ️ 覆盖范围

运行 Inspector 时，可以查看：

- **消息类型：**193 种（全部 MetaRpcMT4 gRPC 消息类型）
- **Enum：**18 种（共 99 个 enum 值）
- **字段：**所有类型中共 816 个
- **字段类型：**108 种不同的 Protobuf 类型

---

## 常用 Enum

| Enum 名称 | 说明 | 值数量 |
|-----------|-------------|--------|
| `OrderSendOperationType` | `order_send` 的操作类型（`OC_OP_*`） | 6 |
| `OpenedOrderType` | 未结订单 / 历史订单中的操作类型（`OO_OP_*`，含 BALANCE/CREDIT） | 8 |
| `SUB_ORDER_OPERATION_TYPE` | 流式事件中的操作类型（`SUB_OP_*`） | 6 |
| `OrderCloseDeleteMode` | 平市价单或删挂单（`OCD_*`） | 2 |
| `EnumOpenedOrderSortType` | `opened_orders` 的排序方式 | 4 |
| `EnumOrderHistorySortType` | `orders_history` 的排序方式 | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | `quote_history` 的周期 | 9 |
| `EnumAccountTradeMode` | 账户类型：DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | 保证金计算模式 | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 品种交易权限（来自 `symbol_params_many`） | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 流式事件组（OrderProfit / OrderUpdate） | 2 |

各方法使用哪些 enum，请参阅 [ENUM 使用参考](ENUMS_USAGE_REFERENCE.md)。

---

## 功能

| 功能 | 说明 |
|---------|-------------|
| **不区分大小写的搜索** | `search Order` = `search order` |
| **字段部分匹配** | `field profit` finds `profit` and `take_profit` |
| **类型分类** | Shows `[Request]`, `[Reply]`, `[Data]`, `[Info]`, `[Other]` tags |
| **按类别筛选** | `list --request`, `list --reply` |
| **按字段类型搜索** | `findtype double` finds all double fields |
| **跟踪 enum 用法** | `whereenum <name>` 显示 enum 的使用位置 |
| **导出 JSON** | `export <TypeName>` 输出结构化 JSON |
| **详细统计** | `stats` 显示汇总指标 |
| **Protobuf 字段编号** | 显示每个字段对应的 `#N` 编号 |
| **智能错误消息** | 找不到类型时提供其他建议 |

---

## 实现细节

Protobuf Inspector 使用 Python reflection 来：

1. 在启动时注册所有 Protobuf 类型
2. 建立内存索引（字段名 → 类型、字段类型 → 字段、enum → 使用位置）
3. 提供即时搜索和查询
4. 连同完整元数据一起导出为 JSON

**源文件：** `examples/0_common/16_protobuf_inspector.py`

**扫描的模块：**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2`（流式事件）
- `mt4_term_api_connection_pb2`（连接管理）

---

## 技术说明

- **无需连接 MT4**——完全离线运行，只检查类型定义。
- **即时搜索**——使用内存索引快速查找。
- **仅用于开发**——不面向生产环境。
- **Python reflection**——使用 Protobuf 的 `DESCRIPTOR` API 进行内省。
- **导出 JSON**——可与外部文档工具配合使用。

---

## 何时使用此工具

**适合使用 Inspector 的场景：**

- 学习 MT4 gRPC API 结构
- 调试“找不到字段”错误
- 浏览可用的 Protobuf 类型
- 查询 enum 值
- 查找 API 调用对应的 Request/Response 类型
- 编写代码前了解消息结构

**不适用于：**

- 检查运行时数据（请改用 debugger）
- 生产代码（这是开发工具）
- 测试 API 连通性（请改用模拟账户连接）

---

## 快速上手流程

```bash
# 1. 启动 Inspector
cd examples
python main.py inspect

# 2. 浏览可用类型
> list

# 3. 搜索所需内容
> search Order

# 4. 检查类型
> OpenedOrderInfo

# 5. 查看 enum 值
> enum OrderSendOperationType

# 6. 查找包含指定字段的类型
> field ticket

# 7. 按类型查找字段
> findtype double

# 8. 查看 enum 用法
> whereenum OpenedOrderType

# 9. 查看详细统计
> stats

# 10. 导出为 JSON
> export OrderSendData
```

---

## 故障排查

**问：找不到类型**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**答：**这是 MT5 风格的类型名称，在 MT4 中不存在。可以使用 `search` 和部分名称（例如 `search Order`）查找正确的 MT4 类型。

---

**问：`*Request`、`*Reply`、`*Data` 和 `*Info` 类型有什么区别？**

- `*Request`——API 方法的输入（你发送的内容）
- `*Reply`——完整响应封装（包含 `data` 或 `error`）
- `*Data`——Reply 中的有效载荷（例如 `OrderSendData`、`AccountSummaryData`）
- `*Info`——有效载荷中的结构化记录（例如 `OpenedOrderInfo`、`HistoryOrderInfo`）

---

**问：哪些字段是 double，哪些是 int32？**

```
> findtype double    # prices, volumes, profits
> findtype int32     # tickets, magic numbers, indices
> findtype string    # symbols, comments
```

---

## 总结

使用 MT4 gRPC API 时，可以先用 Protobuf Inspector 来：

1. **发现**可用类型及其结构
2. **了解**消息字段名称和类型
3. **排查**字段名称和类型问题
4. **核实**enum 值及其用法
5. 为团队**导出** JSON 文档

**提示：**随时输入 `help` 查看命令参考。

---

## 下一步

- 运行 `python main.py inspect` 并开始浏览。
- API 文档请参阅 [MT4Account API 参考](../MT4Account/MT4Account.Master.Overview.md)。
- enum 与方法的对应关系请参阅 [ENUM 使用参考](ENUMS_USAGE_REFERENCE.md)。
- 编码示例请参阅[用户代码沙盒指南](USERCODE_SANDBOX_GUIDE.md)。
