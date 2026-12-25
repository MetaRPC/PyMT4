# 使用者程式碼沙盒指南

## 這是什麼？

這是你在 Python 中撰寫自訂 MT4 交易程式碼的**沙盒**。連線已經設定完成，你只需要加入交易邏輯！

## 🏁 快速開始

1. **已接入 main.py**
   - 開啟 `examples/main.py`
   - 第 **17** 項（「你的沙盒」）可以直接使用

2. **開啟 `examples/5_usercode/17_usercode.py`**
   - 在 `run_user_code(account, service, sugar)` 中撰寫程式碼，或取消範例的註解

3. **執行：**
   ```bash
   cd examples
   python main.py usercode
   ```

完成！執行程式碼時會使用已經建立的 MT4 即時連線。

## 使用方法

沙盒會在 `run_user_code(account, service, sugar)` 中提供三個已準備好的物件：

- `account` - 低階 gRPC 用戶端（`MT4Account`）
- `service` - 型別化包裝層（`MT4Service`）
- `sugar` - 高階輔助方法（`MT4Sugar`）

### 選項 1：取消範例的註解

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD：Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

只要刪除行首的 `#` 即可啟用。

### 選項 2：撰寫自己的程式碼

```python
# =================================================================
# 在此撰寫程式碼
# =================================================================

# 在此撰寫交易策略……

# =================================================================
```

## 可用命令

```bash
# 從 examples 目錄執行
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## 已設定內容

+ **連線** - 已透過 gRPC 連線 MT4 終端機
+ **設定** - 已從 `examples/0_common/settings.json` 載入
+ **account** - 低階 gRPC 用戶端（`MT4Account`）
+ **service** - 型別化包裝層（`MT4Service`）
+ **sugar** - 高階 Sugar API（`MT4Sugar`）
+ **async/await** - 所有方法皆為非同步

## 🧩 可以混用不同層級的 API 嗎？

**可以！** 這三個物件共用同一條連線：

```python
# 低階（直接使用 gRPC protobuf）
summary = await account.account_summary()
balance_pb = summary.account_balance

# 中階（MT4Service）- 透過包裝層使用相同的 protobuf 物件
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# 高階（MT4Sugar）- 便利輔助方法
q = await sugar.last_quote("EURUSD")
```

- `account` - 用於完整控制（gRPC protobuf）
- `service` - 封裝 MT4Account 的型別化包裝層
- `sugar` - 用於最簡潔的單行呼叫

## 快速參考

### 取得帳戶資訊

```python
# 帳戶狀態來自 account_summary()（protobuf 物件）
summary = await service.account_summary()
print(f"餘額：{summary.account_balance:.2f} {summary.account_currency}")
print(f"淨值：{summary.account_equity:.2f}")
print(f"可用保證金：{summary.account_margin_free:.2f}")
```

### 取得目前價格

```python
# Sugar API
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD：Bid={q['bid']:.5f}，Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# Service API
tick = await service.quote("EURUSD")
print(f"EURUSD Bid：{tick.bid:.5f}，Ask：{tick.ask:.5f}")
```

### 開立市價單

```python
# Sugar API（lots 只能作為關鍵字引數傳入）
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"訂單已開立：#{ticket}")
except Exception as e:
    print(f"訂單失敗：{e}")

# 以 pips 設定 SL/TP
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# 依風險計算手數（風險 2%，SL 為 50 pips）
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### 下掛單

```python
# 以指定價格下 Buy Limit，並依 pips 設定 SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# 以絕對價格下 Buy Stop
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# 以 SL/TP 絕對價格下 Sell Limit
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### 列出未平倉訂單

```python
# Sugar API - 傳回字典清單
orders = await sugar.find_orders(symbol="EURUSD")
print(f"未平倉訂單：{len(orders)}")
for o in orders:
    print(o)

# Service API - 低階 protobuf
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} 手，損益：{o.profit:.2f}")
```

### 平倉訂單

```python
# 平掉指定市價單，或刪除指定掛單
await sugar.close(ticket)

# 平掉某個商品的所有訂單
await sugar.close_all(symbol="EURUSD")

# 平掉所有訂單（所有商品）
await sugar.close_all()

# 僅取消掛單
await sugar.cancel_pendings(symbol="EURUSD")
```

### 修改訂單

```python
# 依絕對價格修改 SL/TP
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# 依相對於進場價的 pips 修改 SL/TP
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### 計算手數

```python
# 依風險計算手數
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"風險 2%、SL 為 20 pips 時的手數：{lots:.2f}")

# 接著使用計算出的手數
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ 錯誤處理

PyMT4 以 **Python 例外** 回報失敗（沒有 MT5 那種可供輪詢的 `returned_code`）。訂單輔助方法成功時會傳回 **ticket 編號**。

- 伺服器錯誤時，`MT4Account` 會擲出 `ApiExceptionMT4`；若在連線前呼叫方法，則會擲出 `ConnectExceptionMT4`。
- `MT4Sugar` 會擲出 `MT4Error` 的子類別（`OrderRejected`、`ModifyRejected`、`ConnectivityError`、`RateLimitExceeded`）。

### 建議寫法

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] 訂單已開立：#{ticket}")
except OrderRejected as e:
    print(f"[X] 訂單被拒絕：{e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] 錯誤：{e}")
```

## 📝 文件

- [MT4Account API 參考](../MT4Account/MT4Account.Master.Overview.md) - 低階 API（18 個核心方法）
- [MT4Service 總覽](../MT4Service/MT4Service.Overview.md) - 型別化包裝層與交易輔助方法
- [MT4Sugar 參考](../MT4Sugar/MT4Sugar.Master.Overview.md) - 高階 Sugar API（約 60 個方法）
- [ENUM 使用參考](ENUMS_USAGE_REFERENCE.md) - 集中查看所有 ENUM
- [傳回碼參考](RETURN_CODES_REFERENCE.md) - 錯誤碼與傳回碼

## 🔑 設定

### settings.json

編輯 `examples/0_common/settings.json`：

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

### 環境變數覆寫

設定下列兩個環境變數後，`examples/0_common/demo_helpers.py` 會用它們覆寫檔案中的值（適合 CI，或在不編輯 JSON 的情況下切換伺服器）：

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## 提示

1. **從簡單開始** - 每次只取消一個範例的註解
2. **使用 Sugar API** - `buy_market(..., sl_pips=, tp_pips=)` 與 `calc_lot_by_risk()` 比低階呼叫更容易
3. **處理例外** - 用 `try/except` 包住交易呼叫
4. **先在模擬帳戶測試** - 確認目前使用的是模擬帳戶
5. **閱讀文件** - [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) 說明錯誤碼
6. **使用 async/await** - 所有方法皆為非同步
7. **使用型別提示** - 借助 IDE 自動完成
8. **查看範例** - `examples/` 資料夾包含一整套可執行範例

## 常見錯誤

[X] **忘記使用 await**
```python
q = sugar.last_quote("EURUSD")  # 不要忘記 await！
```

[+] **一律使用 await**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **將 lots 作為位置引數傳入**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots 只能作為關鍵字引數！
```

[+] **將 lots 作為關鍵字引數傳入**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **沒有處理例外**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # 沒有 try/except！
```

[+] **一律處理例外**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"訂單已開立：#{ticket}")
except Exception as e:
    print(f"錯誤：{e}")
```

## 取得協助

- **Protobuf 型別**：所有 protobuf 定義都在 `package/MetaRpcMT4/` 資料夾中
- **錯誤碼**：請參閱 [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md)
- **範例**：可在 `examples/` 資料夾中查看可執行程式碼
- **API 文件**：請查看 API 參考章節

## 範例：完整的沙盒函式

此範例對應 `examples/5_usercode/17_usercode.py` 中實際的 `run_user_code(account, service, sugar)`。連線已經完成，你只需加入邏輯：

```python
async def run_user_code(account, service, sugar):
    """你的沙盒。`account`、`service`、`sugar` 均已連線並準備就緒。"""

    # 帳戶狀態
    try:
        summary = await service.account_summary()
        print(f"餘額：{summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"餘額錯誤：{e}")
        return

    # 依風險計算手數（風險 1%，SL 為 50 pips）
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"手數計算錯誤：{e}")
        return

    # 開立市價單，並依 pips 設定 SL/TP
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] 訂單已開立：#{ticket}，手數為 {lots:.2f}")
    except Exception as e:
        print(f"訂單錯誤：{e}")
        return

    print("策略執行完畢！")
```

**祝交易順利！**
