# 用户代码沙盒指南

## 这是什么？

这是你在 Python 中编写自定义 MT4 交易代码的**沙盒**。连接已经配置好，你只需要编写交易逻辑！

## 🏁 快速开始

1. **已接入 main.py**
   - 打开 `examples/main.py`
   - 第 **17** 项（“你的沙盒”）可以直接使用

2. **打开 `examples/5_usercode/17_usercode.py`**
   - 在 `run_user_code(account, service, sugar)` 中编写代码，或取消示例代码的注释

3. **运行：**
   ```bash
   cd examples
   python main.py usercode
   ```

完成！运行代码时会自动使用已经建立的 MT4 连接。

## 使用方法

沙盒会在 `run_user_code(account, service, sugar)` 中提供三个已准备好的对象：

- `account` - 底层 gRPC 客户端（`MT4Account`）
- `service` - 类型化 facade（`MT4Service`）
- `sugar` - 高层辅助方法（`MT4Sugar`）

### 选项 1：取消示例代码的注释

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD：Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

删除行首的 `#` 即可启用。

### 选项 2：编写自己的代码

```python
# =================================================================
# 在此编写代码
# =================================================================

# 在此编写交易策略……

# =================================================================
```

## 可用命令

```bash
# 从 examples 目录运行
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## 已配置内容

+ **连接** - 已通过 gRPC 连接 MT4 终端
+ **配置** - 已从 `examples/0_common/settings.json` 加载
+ **account** - 底层 gRPC 客户端（`MT4Account`）
+ **service** - 类型化 facade（`MT4Service`）
+ **sugar** - 高层 Sugar API（`MT4Sugar`）
+ **async/await** - 所有方法均为异步方法

## 🧩 可以混用不同层级的 API 吗？

**可以！** 这三个对象共用同一个连接：

```python
# 底层（直接使用 gRPC Protobuf）
summary = await account.account_summary()
balance_pb = summary.account_balance

# 中层（MT4Service）- 通过 facade 使用相同的 Protobuf 对象
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# 高层（MT4Sugar）- 便捷辅助方法
q = await sugar.last_quote("EURUSD")
```

- `account` - 用于完整控制（gRPC Protobuf）
- `service` - 封装 MT4Account 的类型化 facade
- `sugar` - 用于最简洁的单行调用

## 快速参考

### 获取账户信息

```python
# 账户状态来自 account_summary()（Protobuf 对象）
summary = await service.account_summary()
print(f"余额：{summary.account_balance:.2f} {summary.account_currency}")
print(f"净值：{summary.account_equity:.2f}")
print(f"可用保证金：{summary.account_margin_free:.2f}")
```

### 获取当前价格

```python
# Sugar API
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD：Bid={q['bid']:.5f}，Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# Service API
tick = await service.quote("EURUSD")
print(f"EURUSD Bid：{tick.bid:.5f}，Ask：{tick.ask:.5f}")
```

### 开立市价单

```python
# Sugar API（lots 只能作为关键字参数传入）
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"订单已开立：#{ticket}")
except Exception as e:
    print(f"订单失败：{e}")

# 以 pips 设置 SL/TP
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# 根据风险计算手数（风险 2%，SL 为 50 pips）
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### 下挂单

```python
# 以指定价格下 Buy Limit，并按 pips 设置 SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# 指定绝对价格下 Buy Stop
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# 指定 SL/TP 绝对价格下 Sell Limit
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### 列出未结订单

```python
# Sugar API - 返回字典列表
orders = await sugar.find_orders(symbol="EURUSD")
print(f"未结订单：{len(orders)}")
for o in orders:
    print(o)

# Service API - 底层 Protobuf
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} 手，盈亏：{o.profit:.2f}")
```

### 平仓或删除订单

```python
# 平掉指定市价单，或删除指定挂单
await sugar.close(ticket)

# 平掉某个品种的所有订单
await sugar.close_all(symbol="EURUSD")

# 平掉所有品种的订单
await sugar.close_all()

# 仅取消挂单
await sugar.cancel_pendings(symbol="EURUSD")
```

### 修改订单

```python
# 按绝对价格修改 SL/TP
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# 按相对于入场价的 pips 数修改 SL/TP
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### 计算手数

```python
# 根据风险计算手数
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"风险 2%、SL 为 20 pips 时的手数：{lots:.2f}")

# 使用计算出的手数
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ 错误处理

PyMT4 通过 **Python exception** 报告失败（不像 MT5 那样提供 `returned_code` 供轮询）。订单辅助方法成功时会返回 **ticket 编号**。

- 服务器错误会使 `MT4Account` 抛出 `ApiExceptionMT4`；如果在连接前调用方法，则会抛出 `ConnectExceptionMT4`。
- `MT4Sugar` 会抛出 `MT4Error` 的子类，例如 `OrderRejected`、`ModifyRejected`、`ConnectivityError` 和 `RateLimitExceeded`。

### 推荐写法

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] 订单已开立：#{ticket}")
except OrderRejected as e:
    print(f"[X] 订单被拒绝：{e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] 错误：{e}")
```

## 📝 文档

- [MT4Account API 参考](../MT4Account/MT4Account.Master.Overview.md) - 底层 API（18 个核心方法）
- [MT4Service 概览](../MT4Service/MT4Service.Overview.md) - 类型化 facade 和交易辅助方法
- [MT4Sugar 参考](../MT4Sugar/MT4Sugar.Master.Overview.md) - 高层 Sugar API（约 60 个方法）
- [ENUM 使用参考](ENUMS_USAGE_REFERENCE.md) - 集中查看所有 ENUM
- [返回码参考](RETURN_CODES_REFERENCE.md) - 错误码和返回码

## 🔑 配置

### settings.json

编辑 `examples/0_common/settings.json`：

```json
{
  "user": 591129415,
  "password": "YourPassword",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

### 环境变量覆盖设置

设置以下环境变量后，`examples/0_common/demo_helpers.py` 会使用它们覆盖文件中的值（适用于 CI，或无需修改 JSON 就切换服务器）：

```bash
# Linux/Mac 环境
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell 环境
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## 提示

1. **从简单开始**——每次只取消一个示例的注释
2. **使用 Sugar API**——`buy_market(..., sl_pips=, tp_pips=)` 和 `calc_lot_by_risk()` 比底层调用简单
3. **处理 exception**——用 `try/except` 包裹交易调用
4. **先在模拟账户测试**——确认当前使用的是模拟账户
5. **阅读文档**——[RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) 介绍了错误码
6. **使用 async/await**——所有方法都是异步方法
7. **使用类型提示**——借助 IDE 自动补全
8. **查看示例**——`examples/` 目录中包含一整套可运行的示例

## 常见错误

[X] **忘记使用 await**
```python
q = sugar.last_quote("EURUSD")  # DON'T forget await!
```

[+] **始终使用 await**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **将 lots 作为位置参数传入**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots is keyword-only!
```

[+] **将 lots 作为关键字参数传入**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **没有处理 exception**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # no try/except!
```

[+] **始终处理 exception**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"订单已开立：#{ticket}")
except Exception as e:
    print(f"错误：{e}")
```

## 获取帮助

- **Protobuf 类型**：所有 Protobuf 定义都在 `package/MetaRpcMT4/` 目录中
- **错误码**：请参阅 [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md)
- **示例**：可在 `examples/` 目录中查看可运行代码
- **API 文档**：请查看 API 参考章节

## 示例：完整的沙盒函数

此示例对应 `examples/5_usercode/17_usercode.py` 中实际的 `run_user_code(account, service, sugar)`。连接已经建立，你只需添加自己的逻辑：

```python
async def run_user_code(account, service, sugar):
    """沙盒入口。`account`、`service` 和 `sugar` 均已连接并准备就绪。"""

    # 账户状态
    try:
        summary = await service.account_summary()
        print(f"余额：{summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"余额查询错误：{e}")
        return

    # 根据风险计算手数 (1% with 50-pip SL)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"手数计算错误：{e}")
        return

    # 开立市价单，并按 pips 设置 SL/TP
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] 订单已开立：#{ticket}，手数为 {lots:.2f}")
    except Exception as e:
        print(f"订单错误：{e}")
        return

    print("策略执行完毕！")
```

**祝交易顺利！**
