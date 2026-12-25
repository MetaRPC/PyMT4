# MT4 错误与返回码参考（Python）

## 🛡️ MT4 如何报告错误

与 MT5 不同（MT5 会在每次交易结果中返回数字型 `returned_code` / `TRADE_RETCODE_*`），**MT4 会通过 Python exception 报告失败**。交易调用要么：

- **成功**——返回数据（例如 `order_send` 返回 ticket）；要么
- **失败**——抛出携带结构化错误信息的 exception。

> PyMT4 中**没有** `returned_code` 字段，也**没有** `TRADE_RETCODE_*` 常量。传统 MQL4 错误码定义在 `MqlErrorCode` enum 中（见下文）。

### 快速示例

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ 订单已开立：#{ticket}")
except ApiExceptionMT4 as e:
    # e.error 是结构化的 Protobuf Error
    print(f"✗ 交易失败：{e.error.mql_error_description} "
          f"（代码 {e.error.mql_error_int_code}）")
```

**要点：**没有抛出 exception 就表示交易已执行；如果抛出了 exception，其中会说明失败*原因*。

---

## 错误码从哪里来？

这些错误码是标准的 **MQL4 错误码**，定义在 `package/MetaRpcMT4/mrpc_mt4_error_pb2.py` 中的 Protobuf enum `MqlErrorCode` 里。错误码由交易服务器返回，与 MQL4 EA 中 `GetLastError()` 返回的代码一致。

---

## API 如何呈现错误

### 底层 —— `MT4Account`

`MT4Account` 会抛出两种 exception（定义于 `MetaRpcMT4.mt4_account`）：

| Exception | 触发条件 |
|-----------|------|
| `ConnectExceptionMT4` | 在调用 `connect_by_server_name` / `connect_by_host_port` 建立连接之前调用了方法 |
| `ApiExceptionMT4` | 服务器针对请求返回了错误 |

`ApiExceptionMT4.error` 是一个 Protobuf `Error` 消息，包含以下字段：

| 字段 | 类型 | 含义 |
|-------|------|---------|
| `type` | `ErrorType` | 高层错误类别：`MRPC`、`MRPC_VALIDATION`、`MRPC_TIMEOUT`、`TERMINAL_API_TIMEOUT` 等 |
| `error_code` | `string` | 网关错误码（例如 `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`） |
| `error_message` | `string` | 便于阅读的网关错误消息 |
| `mql_error_code` | `MqlErrorCode` | MQL4 错误符号名（例如 `ERR_NOT_ENOUGH_MONEY`） |
| `mql_error_int_code` | `int` | 数字型 MQL4 错误码（例如 `134`） |
| `mql_error_description` | `string` | MQL4 错误说明 |
| `stack_trace` | `string` | 服务器端堆栈跟踪信息（用于诊断） |
| `command_type_name` | `string` | 产生该错误的 RPC 名称 |

### 高层 —— `MT4Service` / `MT4Sugar`

Sugar 层会将后端错误转换为 `app/Helper/errors.py` 中定义的领域 exception：

| Exception | 对应的失败场景 |
|-----------|-------------------------|
| `OrderRejected` | `order_send` / `place_order` 失败 |
| `ModifyRejected` | `order_modify` / `order_close_delete` / `order_close_by` 失败 |
| `ConnectivityError` | 重新连接、会话或握手问题 |
| `RateLimitExceeded` | 触发客户端限速保护 |
| `MT4Error` | 基类 / 其他错误 |

每个 `MT4Error` 都可以包含 `.code` 和 `.details` 属性，其消息中会封装原始底层错误。

---

## MQL4 错误码（`MqlErrorCode`）

### 交易服务器与常见错误码

| 代码 | 常量 | 含义 |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | 无错误（成功） |
| **1** | `ERR_NO_RESULT` | 无错误，但结果未知 |
| **2** | `ERR_COMMON_ERROR` | 常见错误 |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | 交易参数无效 |
| **4** | `ERR_SERVER_BUSY` | 交易服务器正忙 |
| **5** | `ERR_OLD_VERSION` | 终端版本过旧 |
| **6** | `ERR_NO_CONNECTION` | 未连接到交易服务器 |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | 权限不足 |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | 请求过于频繁 |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | 交易操作异常 |
| **64** | `ERR_ACCOUNT_DISABLED` | 账户已禁用 |
| **65** | `ERR_INVALID_ACCOUNT` | 账户无效 |
| **128** | `ERR_TRADE_TIMEOUT` | 交易超时 |
| **129** | `ERR_INVALID_PRICE` | 价格无效 |
| **130** | `ERR_INVALID_STOPS` | 止损或止盈价位无效（距离当前价格过近） |
| **131** | `ERR_INVALID_TRADE_VOLUME` | 交易量无效 |
| **132** | `ERR_MARKET_CLOSED` | 市场已关闭 |
| **133** | `ERR_TRADE_DISABLED` | 交易已禁用 |
| **134** | `ERR_NOT_ENOUGH_MONEY` | 资金不足 |
| **135** | `ERR_PRICE_CHANGED` | 价格已变化 |
| **136** | `ERR_OFF_QUOTES` | 无报价（没有可用价格） |
| **137** | `ERR_BROKER_BUSY` | 经纪商正忙 |
| **138** | `ERR_REQUOTE` | 重新报价 |
| **139** | `ERR_ORDER_LOCKED` | 订单已锁定 |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | 仅允许做多 |
| **141** | `ERR_TOO_MANY_REQUESTS` | 请求过多 |
| **145** | `ERR_TRADE_MODIFY_DENIED` | 修改被拒绝（订单价位距离市场过近） |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | 交易上下文正忙 |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | 经纪商拒绝设置到期时间 |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | 未结订单或挂单数量过多 |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | 禁止对冲 |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | 违反 FIFO 规则 |

> **4000 及以上**的代码（`ERR_NO_MQLERROR`、`ERR_ZERO_DIVIDE` 等）是 MQL4 *运行时*错误，在 API 交易中很少出现。该 enum 共包含 112 个值；如需完整列表，请检查 `mrpc_mt4_error_pb2` 中的 `MqlErrorCode`。

---

## 检查错误信息

### 底层（`MT4Account`）

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ 订单 #{result.ticket}，成交价 {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("资金不足——请减少交易量或增加保证金")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("市场已关闭——请在交易时段内重试")
    else:
        print(f"交易失败：{e.error.mql_error_description}（代码 {code}）")
```

### 高层（`MT4Sugar`）

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ 订单 #{ticket} 已开立")
except OrderRejected as e:
    print(f"订单被拒绝：{e}")      # 消息中包含服务器返回的 error
    print(f"详细信息：{e.details}")     # payload（品种、手数等）
except MT4Error as e:
    print(f"SDK 错误：{e}")
```

---

## 重试暂时性错误

有些错误码属于**暂时性错误**，可以安全重试（建议每次重试前短暂等待）：

`ERR_SERVER_BUSY` (4), `ERR_NO_CONNECTION` (6), `ERR_TOO_FREQUENT_REQUESTS` (8),
`ERR_TRADE_TIMEOUT` (128), `ERR_PRICE_CHANGED` (135), `ERR_OFF_QUOTES` (136),
`ERR_BROKER_BUSY` (137), `ERR_REQUOTE` (138), `ERR_TRADE_CONTEXT_BUSY` (146),
`ERR_TOO_MANY_REQUESTS` (141).

```python
import asyncio
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

RETRYABLE = {
    err_pb2.MqlErrorCode.ERR_SERVER_BUSY,
    err_pb2.MqlErrorCode.ERR_NO_CONNECTION,
    err_pb2.MqlErrorCode.ERR_TOO_FREQUENT_REQUESTS,
    err_pb2.MqlErrorCode.ERR_TRADE_TIMEOUT,
    err_pb2.MqlErrorCode.ERR_PRICE_CHANGED,
    err_pb2.MqlErrorCode.ERR_OFF_QUOTES,
    err_pb2.MqlErrorCode.ERR_BROKER_BUSY,
    err_pb2.MqlErrorCode.ERR_REQUOTE,
    err_pb2.MqlErrorCode.ERR_TRADE_CONTEXT_BUSY,
}

async def buy_with_retry(sugar, symbol, lots, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return await sugar.buy_market(symbol, lots=lots)
        except ApiExceptionMT4 as e:
            if e.error.mql_error_int_code in RETRYABLE and attempt < max_retries:
                await asyncio.sleep(attempt)   # 1s, 2s, …
                continue
            raise
    raise RuntimeError(f"failed after {max_retries} attempts")
```

**永久性**错误（不要重试）： `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133). 请修正请求或相关条件。

---

## 最佳实践

### ✅ 建议这样做

1. **使用 `try/except` 包裹交易调用**——MT4 通过 exception 报告失败。
2. **检查 `e.error.mql_error_int_code`**，根据具体原因分支处理。
3. **使用 `MqlErrorCode` enum**，不要直接写 magic number（写 `ERR_NOT_ENOUGH_MONEY`，而不是 `134`）。
4. **仅对暂时性错误码进行重试**，并在重试间稍作等待。

### ❌ 避免这样做

1. **不要轮询 `returned_code`**——MT4 没有这个字段；返回 ticket 就表示操作成功。
2. **不要重试永久性错误**（资金不足、止损止盈价位无效、市场关闭）。
3. **不要静默吞掉 exception**——记录 `e.error.mql_error_description`。

---

## 快速参考表

| 类别 | 代码 | 处理方式 |
|----------|-------|--------|
| **成功** | 0（`ERR_NO_ERROR`）且返回了 ticket | 继续执行 |
| **暂时性错误** | 4、6、8、128、135、136、137、138、141、146 | 等待后重试 |
| **请求无效** | 3、129、130、131 | 修正参数 |
| **交易限制** | 132、133、140、149、150 | 检查交易条件 |
| **数量限制** | 134、148 | 减少交易量或平掉订单 |
| **账户 / 权限** | 7、64、65 | 检查账户和权限 |

---

## 另请参阅

- [ENUM 使用参考](ENUMS_USAGE_REFERENCE.md) - 所有 Protobuf enum
- [MT4Account API 参考](../MT4Account/MT4Account.Master.Overview.md) - 底层 API
- [用户代码沙盒指南](USERCODE_SANDBOX_GUIDE.md) - 实际使用中的 error-handling 模式
