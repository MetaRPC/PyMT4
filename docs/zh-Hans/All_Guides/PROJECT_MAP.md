# 🗺️ PyMT4 项目地图

> 以带注释的目录树和链接呈现整个项目。**链接只指向各部分的概览页，不会指向单个方法页面**——打开概览页后，可继续查看其中的方法。

---

## 🧱 三层架构

PyMT4 由三个相互解耦的层构成。你的代码可以从任意一层接入。

| 层级 | 源文件 | 作用 | 概览 |
| ----- | ------ | ---- | ---- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | Service 之上的便捷接口：按 pip 设置 SL/TP、按风险计算仓位、标准化价格和交易量、移动止损 / 保本、批量平仓 / 撤单以及监控器。 | [MT4Sugar 概览](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | 带类型的 facade：易用的签名（字符串 timeframe、mask、排序方式）和已解包的 Python 数据（无需处理原始 proto）。大多数代码使用这一层。 | [MT4Service 概览](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | 底层 gRPC：proto request / reply、连接和 session 管理、自动重连及 streaming。其他功能都构建在这一层之上。 | [MT4Account 概览](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
你的代码  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  MetaRPC gateway → MT4 terminal
```

---

## 🌳 仓库目录结构

- **`PyMT4/`** — 仓库根目录（SDK 各层和可运行的演示项目）
  - **`app/`** — 中层和高层接口
    - `MT4Service.py` — **第 2 层**源文件 → [MT4Service 概览](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — **第 3 层**源文件 → [MT4Sugar 概览](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py`（领域异常）、`rate_limit.py`
  - **`package/MetaRpcMT4/`** — 底层 gRPC 层（随仓库提供）
    - `mt4_account.py` — **第 1 层**源文件 → [MT4Account 概览](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — 生成的 gRPC / protobuf stub（原始协议定义）
  - **`Strategy/`** — 策略库（由 orchestrator 示例导入）
    - **`orchestrator/`** — 五种 orchestrator → [Strategies 概览](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — 策略和风险预设
  - **`examples/`** — 可运行的演示程序（编号菜单），通过 `main.py` 启动
    - `main.py` — 交互式菜单 / CLI 启动器 → [开始使用](GETTING_STARTED.md)
    - **`0_common/`** — 公用辅助工具（`demo_helpers.py`、`progress_bar.py`）和 `settings.json`（你的 MT4 凭据）；protobuf inspector（18）→ [Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [MT4Account 概览](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [MT4Service 概览](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [MT4Sugar 概览](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [Strategies 概览](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [UserCode Sandbox](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — 本文档站点（参见下方文档目录）
  - `mkdocs.yml` — 文档站点配置 · `.github/workflows/` — CI

---

## 📚 文档目录

- **`docs/`**
  - [首页](../index.md) — 入口页
  - **`All_Guides/`** — 指南（开始使用、你的第一个项目、术语表、Sync vs Async、gRPC Streaming、ENUM、返回代码等）；可通过左侧导航或[文档站点](https://metarpc.github.io/PyMT4/)浏览
  - **`MT4Account/`** — 底层 gRPC 文档 → [概览](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)（包含各方法页面）
  - **`MT4Service/`** — 带类型的 facade 文档 → [概览](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)（包含各分组页面）
  - **`MT4Sugar/`** — 便捷 API 文档 → [概览](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)（包含各分组页面）
  - **`Strategies/`** — orchestrator → [概览](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)（包含各策略页面）
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — 资源和主题文件

> `MT4Account/`、`MT4Service/`、`MT4Sugar/` 和 `Strategies/` 文件夹中包含详细页面。此地图按设计只链接到这些部分的**概览页**；每个概览页都提供通往其详细页面的入口。

---

## 🎯 应该使用哪一层？

- **大多数交易应用 → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)。** 按 pip 设置 SL/TP、按风险计算仓位并自动标准化，可避免因报价偏差或交易量无效而被拒单。
- **自定义执行逻辑 → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)。** 当你需要自行管理仓位计算和标准化时，使用带类型的调用。
- **协议级控制 → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)。** 直接处理原始 proto 结构和 streams。
