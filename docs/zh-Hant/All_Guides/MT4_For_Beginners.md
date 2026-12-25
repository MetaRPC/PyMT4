# MT4 新手入門：交易的第一步

歡迎！本指南專為從未使用過 MetaTrader 4 或進行過交易的完全初學者而寫。我們會帶你瞭解入門所需的一切。

---

## 什麼是 MetaTrader 4（MT4）？

**MetaTrader 4** 是全球數百萬交易者使用的強大交易平台。你可以透過它：

- 交易外匯、股票、商品與加密貨幣
- 使用圖表與指標分析市場
- 執行自動化交易策略
- 即時監控持倉

可以把 MT4 想成進入金融市場的主要交易平台。PyMT4 讓你能用 Python 以程式方式操控這個平台。

---

## 模擬帳戶與真實帳戶：安全起步

### 為什麼要從模擬帳戶開始？

**模擬帳戶**是使用虛擬資金、沒有真實資金風險的練習帳戶。我們**強烈建議**先從模擬帳戶開始，原因如下：

- ✅ **零風險** — 使用虛擬資金練習（通常為 $10,000 至 $100,000）
- ✅ **真實市場條件** — 即時價格與市場行為
- ✅ **熟悉平台** — 在投入真實資金前瞭解 MT4 如何運作
- ✅ **測試程式碼** — 適合開發與測試 PyMT4 應用程式

### 真實帳戶

**真實帳戶**使用真實資金。請在符合下列條件後，再進行真實交易：

- 瞭解 MT4 如何運作
- 已在模擬帳戶充分測試策略
- 瞭解相關風險

---

## 快速開始：建立模擬帳戶

最快的入門方式，是直接透過 MT4 終端機應用程式建立模擬帳戶。

### 步驟 1️⃣：下載並安裝 MT4 終端機

1. 前往 MetaTrader 4 官方網站：[https://www.metatrader4.com/en/download](https://www.metatrader4.com/en/download)

2. 下載適用於你作業系統（Windows/Mac/Linux）的版本

3. 安裝應用程式

---

### 步驟 2️⃣：啟動 MT4 並找到 Navigator 面板

開啟 MetaTrader 4 應用程式後，通常會看到一個彈出視窗，提供：

- 註冊 MQL 社群

- 開立新帳戶或登入既有帳戶

若此彈出視窗沒有自動出現，請找到 **Navigator** 面板。

![Navigator 面板位置](../Guide_Images/1.%20NAV.png)


**尋找 Navigator 面板：**

**Navigator** 面板通常位於畫面**左側**，在 **Market Watch** 面板下方。

**Navigator 面板內**會看到幾個區段：
- Accounts
- Subscriptions
- Indicators
- Expert Advisors
- 以及其他項目

---

### 步驟 3️⃣：開立新的模擬帳戶

1. 在 **Navigator** 面板中找到 **Accounts** 區段
2. 在「Accounts」上**按一下滑鼠右鍵**
3. 從內容功能表選擇 **"Open an account"**

接著會開啟經紀商伺服器搜尋面板。

---

### 步驟 4️⃣：選擇 MetaQuotes 模擬伺服器

在經紀商搜尋視窗中，你會看到可用的 MT4 伺服器清單。

**第一次建立模擬帳戶時，我們使用最簡單的選項：**

- 在清單中尋找 **"MetaQuotes-Demo"** 或 **"MetaQuotes Ltd"**
- 這是 MetaTrader 開發方提供的標準模擬伺服器
- 若沒有立刻看到，請使用頂部搜尋欄尋找

**選擇 MetaQuotes 伺服器**，然後按一下 **Next**。

![MetaQuotes 伺服器選擇](../Guide_Images/2.%20META.png)

---

### 步驟 5️⃣：選擇帳戶類型

下一頁會出現下列選項：

- **Open a new demo account**（最上方選項）
- 登入既有帳戶（模擬或真實）

**選擇 "Open a new demo account"**，然後按一下 **Next**。

![開立新模擬帳戶](../Guide_Images/3.%20OPEN.png)


---

### 步驟 6️⃣：填寫個人資訊

接著會出現要求填寫資料的表單：

- **Name**：名字
- **Last Name**：姓氏
- **Email**：電子郵件地址
- **Phone**：選填（建立模擬帳戶時可略過）
- **Account Type**：選擇偏好的帳戶設定
- **Deposit**：虛擬金額（例如 $10,000）
- **Leverage**：1:100 是合適的起點
- **Currency**：USD、EUR 等

**勾選核取方塊**以同意條款與條件，然後按一下 **Next**。

![個人資訊表單](../Guide_Images/4.%20creator.png)

---

### 步驟 7️⃣：儲存帳戶憑證

MT4 接著會建立模擬帳戶並顯示憑證：

**畫面上顯示的重要憑證：**

- **Login**：帳戶號碼（例如 591129415）
- **Password**：用於交易的主密碼
- **Investor Password**：唯讀密碼（用於監控）
- **Server**：伺服器名稱（例如 "MetaQuotes-Demo"）

**⚠️ 非常重要**：**請立刻儲存這些憑證！** 之後會用到它們來：
- 重新登入 MT4
- 在 `examples/0_common/settings.json` 設定 PyMT4

按一下 **Finish** 完成帳戶建立。

![帳戶憑證](../Guide_Images/5.%20OKK.png)

---

### 步驟 8️⃣：使用憑證設定 PyMT4

建立好 MT4 模擬帳戶後，需要設定 PyMT4 以連線至該帳戶。

1. 開啟 PyMT4 專案
2. 前往 **`examples/0_common/settings.json`**
3. 填入剛才儲存的憑證：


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

**注意事項：**

- **user**：換成你的登入號碼
- **password**：換成你的密碼
- **mt_cluster**：使用 MT4 中顯示的確切伺服器名稱（例如 "MetaQuotes-Demo"）
- **grpc_server**：MetaRPC 閘道位址 — 模擬帳戶請維持原值
- **api_key**：`"TRIAL"` 開箱即可使用（每個 IP 限 1 個終端機）；若要解除限制，請使用 [mrpc.pro/my](https://mrpc.pro/my) 的金鑰

---

### 步驟 9️⃣：確認 MT4 連線

回到 MT4 終端機：

1. MT4 應會自動登入新建立的模擬帳戶
2. 查看終端機視窗**右下角** — 你應該會看到：
   - **綠色連線指示燈**（表示已連線至伺服器）
   - **帳戶餘額**（例如 $10,000）

**現在可以開始測試了！**

---

### 步驟 🔟：開始測試 PyMT4

建立好 MT4 模擬帳戶並設定 `settings.json` 後，就可以開始執行範例：

```bash
# 進入 examples 資料夾
cd examples

# 執行第一個範例
python main.py 1

# 或以互動方式執行
python main.py
```

執行交易操作時，模擬帳戶餘額會相應增加或減少。**請放心嘗試** — 使用的是虛擬資金，沒有真實風險！

PyMT4 執行的所有交易都會即時出現在 MT4 終端機中。

---

## 🧩 瞭解 MT4 密碼類型

MT4 使用**兩種密碼**，兼顧安全性與彈性：

### 主密碼（Main Password）

- 對交易帳戶擁有**完整存取權限**
- 可開倉／平倉、入金／出金、變更設定
- **這是你在註冊帳戶時建立的密碼**
- 此密碼可用於：
  - 交易（包括 PyMT4 應用程式）
  - 變更帳戶設定
  - 出金（真實帳戶）

### 投資人密碼（唯讀密碼）

- 只能**檢視**帳戶
- 可查看交易、餘額、歷史紀錄 — **但不能交易**
- 適用於：
  - 與他人（投資人、朋友）分享交易表現
  - 在沒有操作風險的情況下監控帳戶
  - 稽核與分析工具

**如何取得投資人密碼：**

1. 在 MT4 中開啟 **Tools → Options**
2. 選擇 **Server** 分頁
3. 按一下 "Investor Password" 旁的 **Change**
4. 設定新的投資人密碼

---

## 選擇經紀商（選用）

雖然可以使用 MetaQuotes 模擬伺服器練習，你也可能因下列需求選擇特定經紀商：

- 之後進行真實交易
- 更好的模擬條件（點差、交易商品）
- 特定地區的支援

### 常見 MT4 經紀商：

**注意**：本內容不構成金融建議。選擇經紀商前，請務必自行研究。

- **IC Markets** — 外匯交易熱門選擇，點差較低
- **Pepperstone** — 監管完善，對初學者友善
- **OANDA** — 口碑良好，接受美國客戶
- **XM** — 開戶流程簡單，帳戶類型多樣
- **RoboForex** — 適合自動化交易
- **FxPro** — 模擬交易條件良好

### 選擇時應留意：

- ✅ **監管** — 確認是否受 FCA、ASIC、CySEC 等機構監管

- ✅ **支援 MT4** — 確認提供 MetaTrader 4（而非僅支援 MT5）。

- ✅ **模擬帳戶** — 提供免費且不過期的模擬帳戶（不過模擬帳戶通常維持 30 天，之後會變成未啟用）。

- ✅ **合理點差** — 點差越低，交易成本越低。

- ✅ **客戶支援** — 能以你的語言即時提供支援。

---


---

## 接下來做什麼？

現在你已有模擬帳戶並瞭解基礎，可以繼續：

### 1. 設定 PyMT4

依照主要入門指南，將 PyMT4 連線至 MT4 帳戶：

👉 **[PyMT4 入門指南](GETTING_STARTED.md)**

### 2. 瞭解 API 架構

PyMT4 由低階到高階分成**三個層級**。你可以依需求選擇從哪一層開始：

#### 第 1 層：MT4Account（低階 gRPC 基礎）
👉 **[MT4Account 總覽](../MT4Account/MT4Account.Master.Overview.md)**

- **直接 gRPC 呼叫** MT4 終端機
- **一切的基礎** — 其他層級內部都使用這一層
- 控制力與彈性最高
- 適合：需要精細控制的進階使用者

#### 第 2 層：MT4Service（便利包裝）
👉 **[MT4Service 總覽](../MT4Service/MT4Service.Overview.md)**

- 對 MT4Account gRPC 呼叫進行**包裝方法**
- 簡化錯誤處理與回應解析
- 比直接使用原始 gRPC 更容易上手
- 適合：大多數常見交易情境

#### 第 3 層：MT4Sugar（高階輔助方法）
👉 **[MT4Sugar API 總覽](../MT4Sugar/MT4Sugar.Master.Overview.md)**

- **語法糖**與便利方法
- 可串接操作，並提供聰明的預設值
- 最直覺、最適合初學者
- 適合：快速原型開發與簡單策略

---

## 重要提醒

### 🛡️ 安全性

- **不要把主密碼分享給任何人**
- 監控／分析工具請使用投資人密碼
- 妥善保管憑證（可使用密碼管理工具）

### 📊 風險管理

- 模擬帳戶**沒有真實資金風險**，但仍應養成良好習慣：
  - 一律使用 Stop Loss
  - 每筆交易風險不要超過 1-2%
  - 瞭解部位大小的計算方式

### 🧪 測試

- 所有 PyMT4 程式碼都應**先在模擬帳戶測試**
- 以數週／數月驗證策略，而不是只看幾天
- 模擬交易（demo）不保證實盤結果

### 📚 學習

- 交易需要時間才能學會
- 先專注學習，不要急著獲利
- 可參考課程、書籍與社群

---

## 常用 Python 指令

### 安裝

```bash
# 安裝 PyMT4 套件及其全部相依套件
pip install MetaRpcMT4
```

### 執行範例

```bash
# 先進入 examples 資料夾
cd examples

# 選項 1：依編號執行指定範例
python main.py 1

# 選項 2：互動式選單
python main.py

# 選項 3：直接執行範例檔案
python 1_lowlevel/01_general_operations.py
python 3_sugar/06_sugar_basics.py
```

### 檢查環境

```bash
# 確認 Python 版本（需要 3.8 以上）
python --version
```

---

**準備開始撰寫程式碼了嗎？** 請前往 [入門指南](GETTING_STARTED.md)，將 PyMT4 連線至 MT4 帳戶！

**祝你交易順利！🚀**
