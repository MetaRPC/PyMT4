# MT4 新手入门：交易第一步

欢迎！本指南面向从未接触过 MetaTrader 4 或交易的初学者，将带你了解入门所需的基础知识。

---

## 什么是 MetaTrader 4（MT4）？

**MetaTrader 4** 是一款功能强大的交易平台，全球有数百万交易者在使用。你可以通过它：

- 交易外汇、股票、商品和加密货币
- 使用图表和指标分析市场
- 执行自动化交易策略
- 实时监控持仓

可以把 MT4 想象成进入金融市场的“驾驶舱”。PyMT4 让你能够使用 Python 以编程方式操作它。

---

## 模拟账户与真实账户：安全起步

### 为什么要从模拟账户开始？

**模拟账户**使用虚拟资金进行练习，没有真实资金风险。我们**强烈建议**先从模拟账户开始，原因如下：

- ✅ **没有资金风险**——使用虚拟资金练习（通常为 $10,000 至 $100,000）
- ✅ **真实市场环境**——实时价格和市场行为
- ✅ **熟悉平台**——在投入真实资金前了解 MT4 的运作方式
- ✅ **测试代码**——适合开发和测试 PyMT4 应用

### 真实账户

**真实账户**使用真实资金。请在满足以下条件后再进行真实交易：

- 了解 MT4 的运作方式
- 已在模拟账户中充分测试策略
- 了解相关风险

---

## 快速开始：创建模拟账户

最快的入门方式是直接通过 MT4 终端应用创建模拟账户。

### 步骤 1️⃣：下载并安装 MT4 终端

1. 访问 MetaTrader 4 官方网站： [https://www.metatrader4.com/en/download](https://www.metatrader4.com/en/download)

2. 下载适用于你操作系统（Windows/Mac/Linux）的版本

3. 安装应用程序

---

### 步骤 2️⃣：启动 MT4 并找到 Navigator 面板

打开 MetaTrader 4 应用后，通常会看到一个弹出窗口，提供以下选项：

- 注册 MQL 社区账号

- 开立新账户或登录现有账户

如果没有自动出现此弹窗，请找到 **Navigator** 面板。

![Navigator 面板位置](../Guide_Images/1.%20NAV.png)


**查找 Navigator 面板：**

**Navigator** 面板通常位于屏幕**左侧**，在 **Market Watch** 面板下方。

**Navigator 面板中**包含多个分区：
- Accounts
- Subscriptions
- Indicators
- Expert Advisors
- 以及其他项目

---

### 步骤 3️⃣：开立新的模拟账户

1. 在 **Navigator** 面板中找到 **Accounts** 分区
2. 在“Accounts”上**单击鼠标右键**
3. 在上下文菜单中选择 **“Open an account”**

随后会打开经纪商服务器搜索面板。

---

### 步骤 4️⃣：选择 MetaQuotes 模拟服务器

在经纪商搜索窗口中，你会看到可用的 MT4 服务器列表。

**首次创建模拟账户时，我们选择最简单的方式：**

- 在列表中查找 **“MetaQuotes-Demo”** 或 **“MetaQuotes Ltd”**
- 这是 MetaTrader 开发方提供的标准模拟服务器
- 如果列表中没有立即显示，请使用顶部的搜索框查找

**选择 MetaQuotes 服务器**，然后单击 **Next**。

![MetaQuotes 服务器选择](../Guide_Images/2.%20META.png)

---

### 步骤 5️⃣：选择账户类型

在下一页中，你会看到以下选项：

- **Open a new demo account**（顶部选项）
- 登录现有账户（模拟账户或真实账户）

**选择“Open a new demo account”（创建新的模拟账户）**，然后单击 **Next**。

![开立新模拟账户](../Guide_Images/3.%20OPEN.png)


---

### 步骤 6️⃣：填写个人信息

接下来会显示个人信息表单：

- **Name**：名字
- **Last Name**：姓氏
- **Email**：电子邮箱地址
- **Phone**：选填（创建模拟账户时可以跳过）
- **Account Type**：选择所需的账户设置
- **Deposit**：虚拟入金金额（例如 $10,000）
- **Leverage**：建议初次使用 1:100
- **Currency**：USD、EUR 等

**勾选复选框**以同意条款和条件，然后单击 **Next**。

![个人信息表单](../Guide_Images/4.%20creator.png)

---

### 步骤 7️⃣：保存账户凭据

MT4 随后会创建模拟账户并显示账户凭据：

**请记下以下重要信息：**

- **Login**：账户号码（例如 591129415）
- **Password**：用于交易的主密码
- **Investor Password**：只读密码（用于查看账户）
- **Server**：服务器名称（例如“MetaQuotes-Demo”）

**⚠️ 非常重要**：请**立即保存这些凭据**！后续需要用它们来：
- 重新登录 MT4
- 在 `examples/0_common/settings.json` 中配置 PyMT4

单击 **Finish** 完成账户创建。

![账户凭据](../Guide_Images/5.%20OKK.png)

---

### 步骤 8️⃣：使用账户凭据配置 PyMT4

创建好 MT4 模拟账户后，需要配置 PyMT4 以连接该账户。

1. 打开 PyMT4 项目
2. 打开 **`examples/0_common/settings.json`**
3. 填入刚才保存的账户凭据：


```json
{
  "user": 591129415,
  "password": "YourPasswordHere",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

**注意事项：**

- **user**：替换为你的登录账号
- **password**：替换为你的密码
- **mt_cluster**：填写 MT4 中显示的准确服务器名称（例如“MetaQuotes-Demo”）
- **grpc_server**：MetaRPC 网关地址；模拟账户可保持默认值
- **api_key**：`"TRIAL"` 开箱即可使用（每个 IP 限制 1 个终端）；如需解除限制，请使用 [mrpc.pro/my](https://mrpc.pro/my) 中的密钥

---

### 步骤 9️⃣：确认 MT4 连接

返回 MT4 终端：

1. MT4 应会自动登录新创建的模拟账户
2. 查看终端窗口的**右下角**，应该能看到：
   - **绿色连接指示灯**（表示已连接到服务器）
   - **账户余额**（例如 $10,000）

**现在可以开始测试了！**

---

### 步骤 🔟：开始测试 PyMT4

创建好 MT4 模拟账户并配置好 `settings.json` 后，就可以运行示例了：

```bash
# 进入 examples 目录
cd examples

# 运行第一个示例
python main.py 1

# 或以交互方式运行
python main.py
```

执行交易操作后，模拟账户的余额会相应增加或减少。**可以放心尝试**——使用的是虚拟资金，没有真实资金风险！

PyMT4 执行的所有交易都会实时显示在 MT4 终端中。

---

## 🧩 了解 MT4 密码类型

MT4 使用**两种密码**，兼顾安全性和使用灵活性：

### 主密码（Master Password）

- 对交易账户拥有**完整访问权限**
- 可以开仓、平仓、入金、出金和更改设置
- **这是你注册账户时创建的密码**
- 此密码可用于：
  - 交易（包括 PyMT4 应用）
  - 更改账户设置
  - 出金（真实账户）

### 投资者密码（只读密码）

- 只能**查看**账户
- 可以查看交易、余额和历史记录，**但不能交易**
- 适用于：
  - 与他人（投资者、朋友）分享交易表现
  - 只查看账户而不进行操作
  - 审计和分析工具

**查看或设置投资者密码：**

1. 在 MT4 中打开 **Tools → Options**
2. 选择 **Server** 选项卡
3. 单击“Investor Password”旁边的 **Change**
4. 设置新的投资者密码

---

## 选择经纪商（可选）

虽然可以使用 MetaQuotes 模拟服务器练习，但你也可以根据以下需求选择特定经纪商：

- 以后进行真实交易
- 更好的模拟交易条件（点差、交易品种）
- 特定地区的服务支持

### 常见 MT4 经纪商：

**注意**：本内容不构成金融建议。选择经纪商前，请务必自行调查。

- **IC Markets** - 外汇交易热门选择，点差较低
- **Pepperstone** - 监管完善，对初学者较友好
- **OANDA** - 口碑良好，接受美国客户
- **XM** - 开户流程简单，账户类型多样
- **RoboForex** - 适合自动化交易
- **FxPro** - 模拟交易条件良好

### 选择时应关注：

- ✅ **监管情况**——确认是否受 FCA、ASIC、CySEC 等机构监管

- ✅ **支持 MT4**——确认提供 MetaTrader 4，而非仅支持 MT5

- ✅ **模拟账户**——提供免费且不过期的模拟账户（不过模拟账户通常在 30 天后会失效）

- ✅ **点差合理**——点差越低，交易成本越低。

- ✅ **客户支持**——能以你的语言及时提供支持。

---


---

## 接下来做什么？

现在你已经创建了模拟账户并了解基础知识，可以继续：

### 1. 配置 PyMT4

按照入门指南，将 PyMT4 连接到 MT4 账户：

👉 **[PyMT4 入门指南](GETTING_STARTED.md)**

### 2. 了解 API 架构

PyMT4 分为从底层到高层的**三个层级**。你可以根据需求选择从哪一层开始：

#### 第 1 层：MT4Account（底层 gRPC 基础）
👉 **[MT4Account 概览](../MT4Account/MT4Account.Master.Overview.md)**

- 直接通过 **gRPC 调用**访问 MT4 终端
- **整个架构的基础**——其他层级的内部实现都基于它
- 控制能力和灵活性最高
- 适合：需要精细控制的高级用户

#### 第 2 层：MT4Service（便捷封装）
👉 **[MT4Service 概览](../MT4Service/MT4Service.Overview.md)**

- 对 MT4Account gRPC 调用进行**封装**
- 简化 error-handling 和响应解析
- 比直接使用原始 gRPC 更容易上手
- 适合：大多数常见交易场景

#### 第 3 层：MT4Sugar（高层辅助方法）
👉 **[MT4Sugar API 概览](../MT4Sugar/MT4Sugar.Master.Overview.md)**

- **语法糖**和便捷方法
- 支持链式操作，并提供合理的默认值
- 最直观、最适合初学者
- 适合：快速原型开发和简单策略

---

## 重要提醒

### 🛡️ 安全

- **不要向任何人透露主密码**
- 使用投资者密码进行监控或分析
- 妥善保管账户凭据（可使用密码管理器）

### 📊 风险管理

- 模拟账户**没有真实资金风险**，但仍要养成良好习惯：
  - 始终设置 Stop Loss
  - 每笔交易的风险不要超过 1–2%
  - 理解仓位大小的计算方式

### 🧪 测试

- 所有 PyMT4 代码都应**先在模拟账户中测试**
- 应以数周或数月为周期验证策略，而不是只看几天
- 模拟交易的结果不保证真实交易也能取得相同表现

### 📚 学习

- 交易需要持续学习，入门并不容易
- 先专注学习，不要急于盈利
- 可以参考课程、书籍和社区

---

## 常用 Python 命令

### 安装

```bash
# 安装 PyMT4 包及其全部依赖
pip install MetaRpcMT4
```

### 运行示例

```bash
# 先进入 examples 目录
cd examples

# 选项 1：按编号运行指定示例
python main.py 1

# 选项 2：打开交互菜单
python main.py

# 选项 3：直接运行示例文件
python 1_lowlevel/01_general_operations.py
python 3_sugar/06_sugar_basics.py
```

### 检查环境

```bash
# 查看 Python 版本（需要 3.8 或更高版本）
python --version
```

---

**准备开始编写代码了吗？** 请阅读[入门指南](GETTING_STARTED.md)，将 PyMT4 连接到 MT4 账户！

**祝你的交易之旅顺利！🚀**
