# 开始使用 PyMT4

> **快速配置与概览** — 几分钟内即可使用 PyMT4（面向 MetaTrader 4 的 Python 工具）开始自动化交易。

---

## 🎯 PyMT4 是什么？

**PyMT4** 是一款面向生产环境、带类型安全保障的 Python 客户端库，可通过高性能 **gRPC** 与 **MetaTrader 4** 终端交互。它免去了复杂的 C++ DLL 封装，并提供直接、可靠的程序化交易能力。

### 🌟 主要优势
- **高吞吐量**：使用原生 gRPC streaming，价格 tick 和交易执行延迟可低于毫秒级。
- **三层架构**：底层 gRPC（`MT4Account`）、带类型的封装方法（`MT4Service`）和高层便捷接口（`MT4Sugar`）。
- **可靠连接**：自动重连、指数退避，以及透明的 channel 恢复。
- **面向生产环境**：已在机构账户、对冲基金系统和自动化零售交易机器人中完成验证。

---

## 📦 安装

使用常见的 Python 包管理器安装 PyMT4：

```bash
pip install MetaRpcMT4
```

---

## 🔑 API Key 与身份验证

连接 MetaRPC 生产端点（`mt4.mrpc.pro:443`）需要 API key：

1. **注册账号**：前往 [https://mrpc.pro/signup](https://mrpc.pro/signup) 免费注册。
2. **生成 API Key**：登录 MetaRPC Portal 控制台 [https://mrpc.pro/my](https://mrpc.pro/my)，进入 **API Keys**，生成并复制个人 API token。
3. **配置连接**：在连接配置中，连同服务器地址（`mt4.mrpc.pro:443`）一起传入 API key / token。

---

## 🆔 自动管理 Account ID 与身份验证

MetaRPC 端点需要身份验证并管理 session：
1. **`APIKey`**：从 [https://mrpc.pro/my](https://mrpc.pro/my) 获取的个人身份验证 token（先在 [https://mrpc.pro/signup](https://mrpc.pro/signup) 注册）。该 token 会放在 `APIKey` header 中发送。
2. **`id`**：调用 `Connect` / `ConnectEx` 后返回的 terminal session GUID（`terminalInstanceGuid`）。

> 💡 **自动处理**：连接时无需调用 `GetId`，也无需提供 `id` header。服务器会在连接成功后自动生成 session GUID 并返回给调用方。SDK 会自动保存这个 session ID，并在后续所有请求和 streaming 订阅中，与 `APIKey` 一起附加发送。

## 🔌 最简连接示例

下面演示如何初始化 `MT4Account`、连接 MetaTrader 终端并读取账户余额：

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(f"余额: {summary.account_balance}, 净值: {summary.account_equity}")
```

---

## 🗺️ 文档阅读路线

建议按以下顺序阅读，以便充分了解 PyMT4：

1. **[你的第一个项目](Your_First_Project.md)** — 10 分钟内构建并运行一个完整项目。
2. **[项目地图](PROJECT_MAP.md)** — 了解三个架构层及其交互流程。
3. **[术语表](GLOSSARY.md)** — MetaTrader 4 和算法交易的核心术语。
4. **[MT4 入门](MT4_For_Beginners.md)** — 逐步了解终端设置和模拟账户。
5. **[gRPC Streaming](GRPC_STREAM_MANAGEMENT.md)** — 订阅 tick、交易事件、订单 ticket 和盈亏更新。
6. **[返回代码](RETURN_CODES_REFERENCE.md)** — broker 和 gateway 返回代码完整参考。
