# PyMT4 詞彙表

> 專案專用的術語與概念。本詞彙表涵蓋 PyMT4 架構、元件，以及整個程式碼庫中使用的交易自動化用語。

---

## 🏗️ 架構術語

### 三層架構

PyMT4 的核心設計模式，包含三個抽象層級：

- **第 1 層（MT4Account）：** 透過 gRPC 與 MT4 終端機進行低階通訊
- **第 2 層（MT4Service）：** 建立在 MT4Account 之上的具型別包裝層，並提供便利的交易輔助方法
- **第 3 層（MT4Sugar）：** 高階單行程式 API，內建現成操作模式

---

### MT4Account

**🔹 第 1 層 - 低階 API**

基礎層，透過 gRPC 通訊協定直接存取 MT4 終端機。

**主要特點：**

- 直接向 MT4 終端機發出原生 gRPC 呼叫
- 內建連線韌性，可自動重新連線（`execute_with_reconnect`）
- 使用 protobuf Request/Response 物件
- 控制能力最完整，複雜度也最高
- **18 個核心 API 方法**（帳戶、訂單、歷史、商品／報價、交易、串流），另加連線與串流輔助方法
- 傳回 protobuf Data 物件
- 透過終端機工作階段 GUID（`terminalInstanceGuid`）管理工作階段

**適用時機：** 需要精細控制、自訂整合，或自行撰寫包裝層的進階使用者。

**位置：** `package/MetaRpcMT4/mt4_account.py`（約 1200 行）

**文件：** [MT4Account API 參考](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 第 2 層 - 具型別包裝層**

中間層，提供簡化的方法簽章，免去 proto 樣板程式碼。

**主要特點：**

- 一對一包裝 **全部 18 個 MT4Account 操作**（名稱相同：`account_summary`、`opened_orders`、`orders_history`、`order_send`、`quote` 等）
- 新增便利的**交易輔助方法**：`buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`、`close`、`close_by`、`close_partial`、`modify_sl_tp`
- 以 `order_send_with_defaults` / `set_trade_defaults` 設定共用的訂單預設值
- 透過 `service.sugar` 屬性公開高階層
- 主要用途：作為 MT4Sugar 所建構其上的架構中介層

**適用時機：** 撰寫自訂策略時，需要比 Sugar 更多的控制能力，同時希望減少 MT4Account 的樣板程式碼。

**位置：** `app/MT4Service.py`（約 985 行）

**文件：** [MT4Service 總覽](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 第 3 層 - 便利 API**

用於常見交易操作的高階 API。

**主要特點：**

- 支援非同步內容管理器（`async with MT4Sugar(service) as sugar`）
- 以 pips 為優先的輔助方法（`sl_pips` / `tp_pips`、`pips_to_price`、`price_to_pips`）
- 統一的下單入口（`place_order`），並提供智慧預設值（`set_defaults` / `with_defaults`）
- 單行操作與背景監看器
- 全面提供型別提示
- **約 60 個高階方法**
- 對大多數使用情境而言，**最適合從這裡開始**

**主要功能：**

- `buy_market(symbol, lots=...)` - 一行程式碼即可開立市價單
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - 依風險自動計算手數
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - 以 pips 設定 SL/TP 後開倉
- `set_trailing_stop(ticket, distance_pips=...)` - 類似伺服器端的移動停損
- `close_all(symbol=...)` - 批次平倉／緊急出場

**適用時機：** 快速開發、原型驗證、簡單策略與臨時腳本。

**位置：** `app/MT4Sugar.py`（約 2230 行）

**文件：** [MT4Sugar 參考](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 Python 專屬概念

### Async/Await 模式
Python 內建的非同步程式設計模型。

**PyMT4 中的所有方法都是 async：**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # 建立物件並連線
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # 所有非同步操作都必須使用 await
    summary = await account.account_summary()
    print(f"餘額：{summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# 執行非同步函式
asyncio.run(main())
```

**為何使用 async？**

- gRPC 呼叫採用非阻塞 I/O
- 多個操作可獲得較佳效能
- 能有效率地處理串流資料
- Python 網路操作的標準模式

**文件：** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclasses
Python 用來組織結構化資料的容器。

**Strategy 層使用 `@dataclass` 預設組合**，以便清楚定義具型別的設定：
```python
from dataclasses import dataclass

@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True
    entry_price: float | None = None
    lots: float | None = None
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None

@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None
    be_plus_pips: float | None = None
```

> 帳戶資料（`account_summary`）傳回的是 **protobuf 物件**，而不是 dataclass。
> 可直接存取其具型別的欄位：

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**Dataclass 的優點：**

- 提供型別提示，便於 IDE 自動完成
- 可直接存取屬性（無需使用 dict 鍵）
- 自動實作 `__repr__` 與 `__eq__`

---

### Async Generators
Python 以非同步方式串流資料的做法。

**低階串流方法會傳回 async generator：**
```python
# 串流方法會傳回 async generator
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid：{tick.bid}，Ask：{tick.ask}")

    # 可以隨時跳出迴圈
    if some_condition:
        break

# 離開迴圈時自動清理
```

**重要規則：**

- 使用 `async for` 接收資料
- 使用 break 離開時，generator 會自動停止
- 無需手動清理

**含逾時的範例：**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("處理逾時")
```

---

### 讀取帳戶狀態
MT4Sugar **不會**將餘額／淨值作為屬性公開。帳戶狀態來自
`account_summary()`（經由 Service 或 Account），該方法會傳回 protobuf 物件：

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

若要取得即時價格，請使用 Sugar 的報價輔助方法：

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # 以 pips 表示的點差
```

---

### Context Managers
Python 用來自動清理資源的模式。

**MT4Sugar 支援 `async with`：**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)

service = MT4Service(account)

# 使用 context manager 管理 sugar
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# 仍建議手動清理 channel
await account.channel.close()
```

**為何使用 context manager？**

- 程式碼結構更清楚
- Python 的標準模式
- 將資源使用限制在指定範圍內

**重要：手動清理 channel**

`account.channel` 是連到 MT4 終端機的 gRPC 連線。呼叫 `await account.channel.close()` 可以：

- 關閉持續存在的 gRPC 連線
- 釋放網路資源
- 避免連線洩漏

**建議搭配正確清理的寫法：**

```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )

    service = MT4Service(account)
    sugar = service.sugar

    # 在此執行操作
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # 一律執行清理
```

---

## 📦 技術概念

### 正規化
依經紀商要求調整交易參數。

**會被正規化的項目：**

- **交易量（手數）：** 依經紀商的交易量步進值取整（例如 0.01）
- **價格：** 依商品的小數位數／tick size 取整（例如 EURUSD 為 5 位小數）

**在 PyMT4 中：** MT4Sugar 提供明確的輔助方法，不必自行猜測：

```python
# 依經紀商的交易量步長正規化手數
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# 依商品的小數位數正規化價格
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# 取得商品的 point / pip 大小
point = await sugar.point("EURUSD")       # 例如 0.00001（5 位報價經紀商）
pip   = await sugar.pip_size("EURUSD")    # 例如 0.0001
```

> `buy_market` / `buy_limit` / … 會在內部正規化手數與價格，因此只有自行計算時才需要手動正規化。

---

### 依風險計算手數
依帳戶風險計算部位大小，而不是使用固定手數。

**方法（MT4Sugar）：**

```python
# 依風險百分比與 SL 的 pip 距離計算手數
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# 使用依風險計算出的手數開倉
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# 依手數與 SL 距離計算貨幣風險
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**使用情境：** 讓所有交易維持一致的風險管理。

---

### Point 與 Pip
**Point：** 商品的最小價格變動（1 tick）。

**Pip：** 外匯傳統計價單位（大多數貨幣對為 0.0001）。

**換算關係：**

- **5 位報價經紀商：** 1 pip = 10 points（EURUSD：1.10000 → 1.10010 = 1 pip）
- **3 位報價經紀商：** 1 pip = 10 points（USDJPY：110.000 → 110.010 = 1 pip）

**在 PyMT4 中：** MT4Sugar **以 pips 為優先** — 請用輔助方法換算，不必手算：

```python
# pip 大小 / point 大小
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# 在 pips 與絕對價格差之間換算
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### 依 Pip 下單
以 pips 表示 SL/TP 來開立訂單（外匯交易者熟悉的方式）。

**方法（MT4Sugar）：**

```python
# 以 pip 設定 SL/TP 的市價單
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# 掛單：絕對價格 + 以 pip 設定 SL/TP
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> 也可以傳入絕對價格 `sl_price=` / `tp_price=`，而不使用 pip 參數。

---

### Trailing Stop
會朝獲利方向跟隨價格移動的動態 Stop Loss。

**在 PyMT4 中：** MT4Sugar 會在背景為你執行移動停損工作：

```python
# 啟動移動停損：讓 SL 保持在價格後方約 20 pips，每次以 5 pips 調整
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# 停止追蹤該 ticket
await sugar.unset_trailing_stop(ticket)
```

**使用情境：** 在趨勢行情中鎖定利潤。

---

### Breakeven
將 Stop Loss 移到進場價（或越過進場價），以消除風險。

**方法（MT4Sugar）：**
```python
# 依進場價計算損益兩平價（同步輔助方法，無需 await）
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# 訂單獲利達到足夠幅度後，自動將 SL 移至損益兩平
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# 或手動將 SL 移至絕對價格
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### Hedging
開立反向訂單，以鎖定目前的盈虧水準。

**實作方式：**
```python
# 主訂單
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ……價格朝不利方向變動……

# 對沖
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**警告：** 並非所有經紀商／法規都允許對沖。美國經紀商通常不支援對沖。

---

### Pending Order
價格到達指定水準時自動執行的訂單。

**類型：**

- **BUY LIMIT：** 以低於目前價格的價位買入（預期先回檔再上漲）
- **SELL LIMIT：** 以高於目前價格的價位賣出（預期先上漲再回落）
- **BUY STOP：** 以高於目前價格的價位買入（向上突破）
- **SELL STOP：** 以低於目前價格的價位賣出（向下突破）

**方法（MT4Sugar）：**
```python
# 下 Buy Limit，不設定 SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# 下 Buy Limit，並以 pip 設定 SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# 下 Sell Stop，並指定 SL/TP 絕對價格
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# 取消掛單（可依商品或 magic 篩選）
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 gRPC 與通訊協定術語

### gRPC
使用 HTTP/2 的高效能 RPC（遠端程序呼叫）框架。

**在 PyMT4 中：**

- MT4Account 層會向 MetaRPC 閘道傳送 gRPC 請求
- 所有操作都採用 Request/Response 模式
- 使用 async/await 進行非阻塞呼叫

**連線設定：**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)
```

**文件：** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers — Google 推出、與程式語言無關的資料序列化格式。

**在 PyMT4 中：**

- 所有 MT4Account 方法都使用 protobuf Request/Response 訊息
- 產生到 `MetaRpcMT4.mt4_term_api_*_pb2` 模組中
- 高效率的二進位序列化，以及型別安全的訊息結構

**範例：**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ENUM 值定義在產生的 pb2 模組中
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account 會傳回 protobuf Data 物件。MT4Service 與 MT4Sugar 會取出你通常需要的部分，並轉成一般 Python 型別（float、int、dict、整數 ticket）。

---

### 傳回碼與錯誤
PyMT4 中交易失敗的呈現方式。

- 伺服器傳回錯誤時，**MT4Account** 會引發 `ApiExceptionMT4`；若在連線前呼叫方法，則會引發
  `ConnectExceptionMT4`。
- **MT4Sugar** 會引發 `MT4Error` 子類別（`OrderRejected`、`ModifyRejected`、
  `ConnectivityError`、`RateLimitExceeded`），並附帶結構化詳細資訊。
- 訂單輔助方法成功時會傳回 **ticket 編號**（`int`）。

**範例：**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"交易成功！Ticket：{ticket}")
except OrderRejected as e:
    print(f"訂單被拒絕：{e}")
except ApiExceptionMT4 as e:
    print(f"伺服器錯誤：{e}")
```

**文件：** [傳回碼參考](RETURN_CODES_REFERENCE.md)

---

### 📡 串流模式
即時資料串流。

**低階（MT4Account 上的 async generator）：**
```python
# 串流 tick 資料
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid：{tick.bid}，Ask：{tick.ask}")
    if should_stop:
        break  # 自動清理

# 串流交易事件
async for ev in account.on_trade():
    print(f"類型：{ev.type}")

# 串流未結訂單損益更新
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**高階（MT4Sugar 上的回呼監看器）：**
```python
# 註冊回呼；傳回 watch id
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ……稍後……
await sugar.unwatch(watch_id)
```

**含逾時（Python 3.11+）：**
```python
import asyncio

async with asyncio.timeout(60):  # 最多 60 秒
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**文件：** [gRPC 串流管理](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ 交易術語

### 基本交易術語

每位交易者在使用 MT4 之前都必須了解的核心交易概念。

| 術語 | 說明 | 範例／詳情 |
|------|-------------|-------------------|
| **Bid** | 經紀商向你**買入**的價格（你以 Bid **賣出**） | EURUSD Bid: 1.10000 |
| **Ask** | 經紀商向你**賣出**的價格（你以 Ask **買入**） | EURUSD Ask: 1.10002 |
| **Spread** | Ask 與 Bid 之間的差額（經紀商的佣金） | Ask 1.10002 − Bid 1.10000 = 2 pips spread |
| **Long / Buy** | 開立 BUY 訂單（價格上漲時獲利） | 以 1.10000 買入 EURUSD，於 1.10050 平倉 = +50 pips |
| **Short / Sell** | 開立 SELL 訂單（價格下跌時獲利） | 以 1.10000 賣出 EURUSD，於 1.09950 平倉 = +50 pips |
| **Order** | 帳戶上的一筆交易 — 市價單或掛單（MT4 只有單一訂單清單） | BUY 0.1 lot EURUSD at 1.10000 |
| **Market Order** | 以目前價格立即執行的訂單 | 以目前 Ask 價格買入 EURUSD |
| **Pending Order** | 價格到達指定水準時自動觸發的訂單 | BUY LIMIT at 1.09950 |
| **Lot / Volume** | 部位大小（1 手 = 100,000 單位基礎貨幣） | 0.01 lot = 1,000 units (micro lot) |
| **Stop Loss (SL)** | 自動限制虧損出場的價格水準 | SL 設為 1.09950，可將虧損限制在 50 pips |
| **Take Profit (TP)** | 自動停利出場的價格水準 | TP 設為 1.10050，可鎖定 50 pips 利潤 |
| **Pip** | 標準價格變動單位（大多數外匯商品為 0.0001） | EURUSD: 1.10000 → 1.10010 = 1 pip |
| **Point** | 最小價格變動（1 tick） | 5 位報價經紀商：1 pip = 10 points |
| **Leverage** | 向經紀商借入的資金（例如 1:100） | 以 1:100 時，可用 $1,000 保證金控制 $100,000 |
| **Margin** | 作為未平倉訂單擔保而被凍結的資金 | 1 lot EURUSD at 1:100 ≈ $1,000 margin |
| **Free Margin** | 可用於開立新訂單的資金 | Equity − Margin |
| **Balance** | 不考慮未平倉訂單時的帳戶資金 | 初始入金 + 已平倉交易的 P/L |
| **Equity** | 帳戶目前價值（Balance ± 浮動 P/L） | Balance $10,000 + Floating $500 = Equity $10,500 |
| **Floating P/L** | 未平倉訂單尚未實現的獲利／虧損 | 訂單目前 +$50（尚未平倉） |
| **Margin Level** | Equity 與 Margin 的比率（%） | Equity $10,500 / Margin $1,000 = 1050% |
| **Margin Call** | Margin Level 跌破門檻時發出的警告 | 經紀商在 Margin Level 為 100% 時發出警告 |
| **Stop Out** | Margin Level 低到危險水準時強制平倉 | 經紀商在 Margin Level 約 50% 時平掉訂單 |
| **Drawdown** | 從餘額／淨值高峰回落的幅度 | Peak $11,000 → $10,000 = $1,000 drawdown |
| **Slippage** | 預期價格與實際成交價格之間的差異 | Requested 1.10000, filled 1.10003 = 3 pts slippage |

**使用 API 時特別重要：**

```python
# 價格
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# 帳戶狀態
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# 未結訂單
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# 平倉
await sugar.close(buy_ticket)

# 修改 SL/TP（絕對價格）
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### Risk Amount
若 Stop Loss 被觸發，你願意承擔的帳戶金額。

**用於：**

```python
# 風險 2%、SL 為 50 pips 時的手數
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# 使用依風險計算出的手數開倉
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### 網格交易
在目前價格上下以相等間隔布置多筆掛單的策略。

**運作方式：**

1. 在目前價格下方掛出 Buy Limit 訂單（例如每隔 20 pips）
2. 在目前價格上方掛出 Sell Limit 訂單（例如每隔 20 pips）
3. 價格來回波動時，訂單會觸發並在 TP 平倉
4. 在區間盤整市場中效果較佳

**實作方式：**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # 在 Ask 下方掛 Buy Limit
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # 在 Bid 上方掛 Sell Limit
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> 專案隨附現成的 `grid_dca` orchestrator — 請參閱 Strategies 文件。

**警告：** 高波動可能觸發大量訂單，進而增加曝險。

---

### 剝頭皮交易
快速策略，目標是小額利潤（5–25 pips），並設定較近的停損（10–20 pips）。

**實作方式：**
```python
# 以 10-pip SL、15-pip TP 進行剝頭皮交易
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### 新聞交易（OCO Straddle）
在重大新聞事件公布前，於價格兩側分別掛出 stop 訂單。

**實作方式：**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pips

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... after one side triggers, remove the remaining pending order ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> 專案隨附現成的 `oco_straddle` orchestrator — 請參閱 Strategies 文件。

**警告：** 新聞期間的滑價可能使兩側訂單都被觸發。

---

### 交易量限制
經紀商對訂單大小的限制（最小值／最大值／步進值）。

**在 PyMT4 中：** `normalize_lot` 會將任意數值調整到經紀商允許的範圍與步進值內：

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (step 0.01)
```

若需要明確取得原始最小值／最大值／步進值，可在 MT4Account 層呼叫 `symbol_params_many`。

---

## 🔑 設定術語

### 設定檔
範例會從 `examples/0_common/settings.json` 讀取連線設定：

```json
{
  "user": 12345678,
  "password": "YOUR_MT4_PASSWORD",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

`examples/0_common/demo_helpers.py` 會載入此檔案，並且也會採用兩個環境變數；設定後會覆寫檔案內容：

```bash
MRPC_API_KEY=mrpc_live_...        # 覆寫 api_key
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # 覆寫 grpc_server
```

**在 Python 中載入：**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **切勿提交真實憑證。** 已提交的 `settings.json` 使用預留位置；`.terminal_id` 已加入 git 忽略清單。

---

## 跨元件術語

### 批次操作
一次對多筆訂單執行同一動作。

**方法（MT4Sugar）：**
```python
# 平掉所有未結訂單（可選擇篩選）
await sugar.close_all()                    # 全部
await sugar.close_all(symbol="EURUSD")     # 依商品
await sugar.close_all(only_profit=True)    # 僅獲利訂單

# 取消掛單
await sugar.cancel_pendings(symbol="EURUSD")
```

**使用情境：** 緊急出場、交易時段結束時清理、重設策略。

---

### 📝 歷史查詢
擷取過去訂單以供分析。

**低階（MT4Account）：**
```python
from datetime import datetime, timedelta, timezone
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

to_time = datetime.now(timezone.utc)
from_time = to_time - timedelta(days=30)

history = await account.orders_history(
    sort_mode=account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time=from_time,
    to_time=to_time,
    page_number=0,
    items_per_page=100,
)
```

**高階（MT4Sugar）：**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**使用情境：** 績效分析、交易紀錄、策略驗證。

---

### 教學用途專案

PyMT4 範例與輔助工具屬於教學材料與 API 示範，**並非**正式上線的交易系統。

**含義：**

- 研讀程式碼與模式 ✅
- 依需求修改 ✅
- 在模擬帳戶上測試 ✅
- 作為策略範本 ✅
- 不要原樣用於真實資金 ❌
- 不要期待具備正式環境等級的風險管理 ❌

**請記住：** 這些是教學範例，並非經過實戰驗證的正式系統。

---

## Python 專屬模式

### 例外處理
Python 用來處理 API 錯誤的機制。

**連線／API 例外：**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"連線失敗：{e}")
except ApiExceptionMT4 as e:
    print(f"API 錯誤：{e}")
```

**交易操作錯誤（Sugar 層）：**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"訂單已開立：ticket {ticket}")
except OrderRejected as e:
    print(f"訂單被拒絕：{e}")
except MT4Error as e:
    print(f"SDK 錯誤：{e}")
```

---

### 型別提示
Python 可選的靜態型別功能，可改善 IDE 支援。

**所有 PyMT4 程式碼都使用型別提示：**
```python
from typing import Optional

async def buy_market(
    self,
    symbol: str | None = None,
    *,
    lots: float | None = None,
    sl_pips: float | None = None,
    tp_pips: float | None = None,
) -> int:
    """Open a BUY market order. Returns the ticket number."""
    ...
```

**優點：**

- IDE 自動完成
- 靜態型別檢查（mypy）
- 在執行前找出錯誤

---

### 🧱 Enums
protobuf 值的具名常數。

**PyMT4 的 enum 定義在產生的 `mt4_term_api_*_pb2` 模組中：**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# 訂單操作（供 order_send 使用）
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# 歷史紀錄排序模式
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> 在 Sugar 層通常很少直接接觸 enum — 你傳入 `"buy"` / `"sell"`、pip 距離與價格，SDK 會將它們對應到正確的 enum 值。

**文件：** [Enum 使用參考](ENUMS_USAGE_REFERENCE.md)

---

## 另請參閱

- **[MT4Account API 參考](../MT4Account/MT4Account.Master.Overview.md)** - 低階 API 參考
- **[MT4Service 總覽](../MT4Service/MT4Service.Overview.md)** - 具型別包裝層 API
- **[MT4Sugar 參考](../MT4Sugar/MT4Sugar.Master.Overview.md)** - 高階 Sugar API
- **[gRPC 串流管理](GRPC_STREAM_MANAGEMENT.md)** - 串流訂閱指南
- **[傳回碼參考](RETURN_CODES_REFERENCE.md)** - 傳回碼參考
- **[使用者程式碼沙箱指南](USERCODE_SANDBOX_GUIDE.md)** - 如何撰寫自訂程式碼
- **[你的第一個專案](Your_First_Project.md)** - 設定與快速開始指南
- **[Enum 使用參考](ENUMS_USAGE_REFERENCE.md)** - 所有可用的 enum
- **[Protobuf Inspector 指南](PROTOBUF_INSPECTOR_GUIDE.md)** - 探索 protobuf 型別

---

「安全交易、程式碼整潔，願你的 async 函式總能優雅地 await。」
