# 账户摘要（推荐）

> 一次调用获取完整账户快照（balance、equity、margin、杠杆、货币和服务器时间）。

**API 信息：**

* **底层 API：** `MT4Account.account_summary(...)` （定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.AccountHelper`
* **RPC：** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **Payload：** `AccountSummaryData`

## 💬 核心要点

* **功能。**一次调用返回所有关键账户属性。
* **用途。**一次读取 balance/equity/margin 的最高效方式——只需一次往返，而不用为每个字段分别调用。
* **使用时机。**会话开始时（显示账户信息/检查账户状态），以及进行风险判断或下单前。

---

## 🎯 用途

* 读取账户 state 的推荐方式
* 一次往返获取 balance、equity 和 credit
* 登录号、名称、服务器和公司
* 杠杆和交易模式（DEMO/REAL）
* 货币和服务器时间

---

## 方法签名

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request 消息：**

```protobuf
message AccountSummaryRequest {
}
```

**Payload 消息：**

```protobuf
message AccountSummaryData {
  int64 account_login = 1;
  double account_balance = 2;
  double account_equity = 3;
  string account_user_name = 4;
  int64 account_leverage = 5;
  EnumAccountTradeMode account_trade_mode = 6;
  string account_company_name = 7;
  string account_currency = 8;
  Timestamp server_time = 9;
  Timestamp server_time_utc = 15;
  double account_credit = 10;
  bool is_investor = 11;
  int32 utc_server_time_shift_minutes = 12;
  int32 server_utc_offset_seconds = 14;
  double account_margin = 13;
  double account_margin_free = 16;
  double account_margin_level = 17;
  EnumAccountMarginMode account_margin_mode = 18;
  bool account_trade_allowed = 19;
  bool account_trade_expert = 20;
}
```

---

## 🔽 输入

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `AccountSummaryData`

| 字段 | Proto 类型 | Python 类型 | 说明 |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | 账户编号 |
| `account_balance` | double | `float` | 以入金货币计的 balance（不含浮动 P/L） |
| `account_equity` | double | `float` | Equity = balance + 未结订单的浮动 P/L |
| `account_user_name` | string | `str` | 账户持有人 |
| `account_leverage` | int64 | `int` | 杠杆（例如 100 = 1:100） |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL 账户类型 |
| `account_company_name` | string | `str` | 经纪商名称 |
| `account_currency` | string | `str` | 入金币种（例如 USD） |
| `server_time` | Timestamp | `datetime` | 当前服务器时间 |
| `server_time_utc` | Timestamp | `datetime` | 当前服务器时间 in UTC |
| `account_credit` | double | `float` | 以入金货币计的 credit |
| `is_investor` | bool | `bool` | 使用 investor（只读）密码连接时为 True |
| `utc_server_time_shift_minutes` | int32 | `int` | 服务器时间与 UTC 的偏移量（分钟） |
| `server_utc_offset_seconds` | int32 | `int` | 服务器相对 UTC 的偏移量（秒） |
| `account_margin` | double | `float` | 未结订单当前占用的 margin |
| `account_margin_free` | double | `float` | 可用于新订单的 free margin |
| `account_margin_level` | double | `float` | Margin level % = equity / margin × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | margin 计算模式 |
| `account_trade_allowed` | bool | `bool` | 账户是否允许交易 |
| `account_trade_expert` | bool | `bool` | 是否允许 Expert/自动交易 |

---

## 🧱 相关 enum（来自 proto）

### `EnumAccountTradeMode`

| 常量 | 值 | 含义 |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | Demo / 模拟账户 |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | 竞赛账户 |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | 真实（live）账户 |

### `EnumAccountMarginMode`

| 常量 | 值 | 含义 |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | 零售账户，netting 模式 |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | 交易所 margin 模型 |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | 零售账户，hedging 模式（MT4 常见） |

> 在 Python 中通过 pb2 模块访问 enum 值，例如 `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`.

---

## 🧩 注意事项与提示

* **一次调用胜过多次调用。**`account_summary()` 会同时返回 balance、equity、margin、free margin 和 margin level，不需要分别调用多个方法。
* **`balance` 和 `equity`。**Balance 不包含未结订单；equity 则包含它们的浮动 P/L。没有未结订单时两者相等；存在未结订单时，`equity − balance` 就是当前浮动 P/L。
* **金额均以入金币种计价。**所有货币字段都使用 `account_currency`。未经换算，不要与交易品种的报价货币混用。
* **没有未结订单时，`margin_level` 为 0**（margin 为 0 时无法相除，因此返回 0）；与 stop-out 阈值比较前应先检查。
* **服务器时间。**`server_time` / `server_time_utc` 是 Protobuf Timestamp，请使用 `.ToDatetime()`；`server_utc_offset_seconds` 表示经纪商的时区偏移。
* **只读会话。**如果 `is_investor` 为 true（使用 investor 密码），或 `account_trade_allowed` 为 false，交易调用会被拒绝；下单前请先检查这两个字段。

---

## 🔗 使用示例

### 1）会话开始时显示账户信息

机器人连接后打印清晰的账户信息，方便查看日志和确认账户状态。

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

MODE = {
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_DEMO: "DEMO",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_CONTEST: "CONTEST",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL: "REAL",
}

async def print_banner(account):
    s = await account.account_summary()
    floating = s.account_equity - s.account_balance
    print("=" * 52)
    print(f" 账户 #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" 经纪商：{s.account_company_name}")
    print(f" 余额：{s.account_balance:,.2f} {s.account_currency}")
    print(f" 净值：{s.account_equity:,.2f}  (浮动 P/L {floating:+,.2f})")
    print(f" 保证金：已用 {s.account_margin:,.2f} / 可用 {s.account_margin_free:,.2f}")
    print(f" 杠杆 1:{s.account_leverage}")
    print("=" * 52)
```

### 2）下单前的风险检查

只有账户条件允许时才开立新订单——每次下单前都可以调用此检查。

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("此账户不允许交易（只读或已禁用）。")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"可用保证金过低：{s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # 没有未结订单时 margin_level 为 0；只有已占用保证金时才检查该值
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"Margin level 过低：{s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# 用法：
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3）净值 / 回撤监控

定时读取 equity；当相对会话峰值的回撤超过阈值时发出提醒。

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"净值={eq:,.2f} 峰值={peak:,.2f} 回撤={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[ALERT] 回撤 {dd:.2f}% ≥ {max_dd_percent}%——建议降低风险敞口")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ 常见问题

* **这是快照，不是 stream。**净值/保证金反映调用时刻的状态；执行风险检查或下单前应重新读取，不要长期缓存。
* **没有未结订单时 `margin_level` 为 0。**将其与 stop-out/入场阈值比较前，先确认 `account_margin > 0`。
* **注意货币单位。**所有金额字段均使用 `account_currency`；如需将交易品种的 P/L 换算成账户货币，需自行处理。
* **只读/禁用的账户。**如果 `is_investor` 为 True 或 `account_trade_allowed == False`，即使此调用成功，订单仍会被拒绝。

---

## 🧪 测试建议

* **正常流程（模拟账户）。**字段均有值，`account_currency` 不为空；无未结订单时应满足 `equity == balance` 且 `account_margin == 0`。
* **存在未结订单时。**`equity != balance`，`account_margin > 0`，且 `account_margin_level` 应为合理的百分比。
* **风险门槛。**使用模拟摘要（可用保证金过低、investor 会话、禁止交易）对 `can_open()` 进行单元测试，并确认它会拒绝开仓。

---

## 📚 另请参阅

* [交易统计](trade_stats.md)
* [未实现 P/L 极值](trade_unrealized_pl.md)
* [净值曲线](equity_history.md)
* [统计、净值与交易](trade_stats_equity_history.md)

* **返回：**[账户信息 — 概览](Account_Information.Overview.md) · [MT4Account — 总览](../MT4Account.Master.Overview.md)
