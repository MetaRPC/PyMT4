# 10 分钟完成你的第一个 Python 项目

> **动手快速入门** — 从零开始创建一个可运行的 MetaTrader 4 与 PyMT4 交易项目。

---

## 第 0 步：获取 API Key

要连接 MetaRPC 端点（`mt4.mrpc.pro:443`），请先获取 API key：
1. 在 [https://mrpc.pro/signup](https://mrpc.pro/signup) 免费注册。
2. 在控制台 [https://mrpc.pro/my](https://mrpc.pro/my) 生成 API token。
3. 将 token 配置到环境变量或连接配置中。

---

## 第 1 步：创建项目

为你的交易机器人创建一个新目录：

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

安装程序包：

```bash
pip install MetaRpcMT4
```

---

## 第 2 步：编写交易代码

创建 `main.py`，粘贴以下完整程序：

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Connect 时会自动生成 Session ID 并完成身份验证
    account = MT4Account(
        user=12345678,            # 你的 MT4 登录账号
        password="your_password",   # 你的 MT4 密码
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # 或使用 mrpc.pro/my 上的个人 key
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # broker 提供的 MT4 服务器名称
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"余额: {summary.account_balance}, 净值: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## 第 3 步：运行程序

运行应用：

```bash
python main.py
```

预期输出（具体数值取决于你的账户）：

```text
余额: 10000.00, 净值: 10000.00
```

---

## 🚀 接下来

恭喜！你已成功与 MetaTrader 4 建立直接的 gRPC 连接。接下来可以：
- 阅读 **[gRPC 流与订阅管理](GRPC_STREAM_MANAGEMENT.md)**，了解如何接收实时 tick。
- 查看 **[API 参考](../MT4Account/MT4Account.Master.Overview.md)**，了解 18 个核心终端方法。
- 在 **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** 中了解高层风险管理和自动标准化功能。
