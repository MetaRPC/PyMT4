# MT4 錯誤／傳回碼參考（Python）

## 🛡️ MT4 如何回報錯誤

與 MT5 不同（MT5 會在每次交易結果中傳回數字型 `returned_code` / `TRADE_RETCODE_*`），**MT4 會以 Python 例外回報失敗**。交易呼叫的結果只有兩種：

- **成功** — 並傳回資料（例如 `order_send` 傳回 ticket），或
- **失敗** — 並擲出帶有結構化錯誤資訊的例外。

> PyMT4 中**沒有** `returned_code` 欄位，也**沒有** `TRADE_RETCODE_*` 常數。
> 傳統 MQL4 錯誤碼定義在 `MqlErrorCode` enum 中（見下文）。

### 快速範例

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ 訂單已開立：#{ticket}")
except ApiExceptionMT4 as e:
    # e.error 是結構化的 protobuf Error
    print(f"✗ 交易失敗：{e.error.mql_error_description} "
          f"（代碼 {e.error.mql_error_int_code}）")
```

**要點：**沒有例外表示交易已成交；若有例外，則可從中得知失敗*原因*。

---

## 這些代碼從哪裡來？

這些錯誤碼是標準的 **MQL4 錯誤碼**，定義在 protobuf enum
`MqlErrorCode` 中，位於 `package/MetaRpcMT4/mrpc_mt4_error_pb2.py`。它們由
交易伺服器傳回，並對應 MQL4 EA 內 `GetLastError()` 所傳回的代碼。

---

## 錯誤如何在 API 中呈現

### 低階 — `MT4Account`

`MT4Account` 會擲出兩種例外類型（定義於 `MetaRpcMT4.mt4_account`）：

| 例外 | 觸發時機 |
|-----------|------|
| `ConnectExceptionMT4` | 在呼叫 `connect_by_server_name` / `connect_by_host_port` 之前就呼叫了方法 |
| `ApiExceptionMT4` | 伺服器針對該請求傳回錯誤 |

`ApiExceptionMT4.error` 是 protobuf `Error` 訊息，包含以下欄位：

| 欄位 | 型別 | 含義 |
|-------|------|---------|
| `type` | `ErrorType` | 高階類別：`MRPC`、`MRPC_VALIDATION`、`MRPC_TIMEOUT`、`TERMINAL_API_TIMEOUT`、… |
| `error_code` | `string` | 閘道錯誤碼（例如 `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`） |
| `error_message` | `string` | 便於閱讀的閘道訊息 |
| `mql_error_code` | `MqlErrorCode` | MQL4 錯誤符號名稱（例如 `ERR_NOT_ENOUGH_MONEY`） |
| `mql_error_int_code` | `int` | 數字型 MQL4 錯誤碼（例如 `134`） |
| `mql_error_description` | `string` | MQL4 錯誤說明 |
| `stack_trace` | `string` | 伺服器端堆疊追蹤（診斷用） |
| `command_type_name` | `string` | 產生該錯誤的 RPC |

### 高階 — `MT4Service` / `MT4Sugar`

Sugar 層會將後端錯誤轉換為
`app/Helper/errors.py` 中的領域例外：

| 例外 | 觸發情境 |
|-----------|-------------------------|
| `OrderRejected` | `order_send` / `place_order` 失敗 |
| `ModifyRejected` | `order_modify` / `order_close_delete` / `order_close_by` 失敗 |
| `ConnectivityError` | 重新連線／工作階段／交握問題 |
| `RateLimitExceeded` | 觸發用戶端速率限制保護 |
| `MT4Error` | 基底類別／其他錯誤 |

每個 `MT4Error` 都可選擇性包含 `.code` 與 `.details` 屬性，其訊息會包裝
原始低階錯誤。

---

## MQL4 錯誤碼（`MqlErrorCode`）

### 交易伺服器與常見錯誤碼

| 代碼 | 常數 | 含義 |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | 無錯誤（成功） |
| **1** | `ERR_NO_RESULT` | 無錯誤，但結果未知 |
| **2** | `ERR_COMMON_ERROR` | 常見錯誤 |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | 交易參數無效 |
| **4** | `ERR_SERVER_BUSY` | 交易伺服器忙碌中 |
| **5** | `ERR_OLD_VERSION` | 終端機版本過舊 |
| **6** | `ERR_NO_CONNECTION` | 未連線至交易伺服器 |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | 權限不足 |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | 請求過於頻繁 |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | 交易操作異常 |
| **64** | `ERR_ACCOUNT_DISABLED` | 帳戶已停用 |
| **65** | `ERR_INVALID_ACCOUNT` | 帳戶無效 |
| **128** | `ERR_TRADE_TIMEOUT` | 交易逾時 |
| **129** | `ERR_INVALID_PRICE` | 價格無效 |
| **130** | `ERR_INVALID_STOPS` | 停損或停利價位無效（距離目前價格過近） |
| **131** | `ERR_INVALID_TRADE_VOLUME` | 交易量無效 |
| **132** | `ERR_MARKET_CLOSED` | 市場已關閉 |
| **133** | `ERR_TRADE_DISABLED` | 交易已停用 |
| **134** | `ERR_NOT_ENOUGH_MONEY` | 資金不足 |
| **135** | `ERR_PRICE_CHANGED` | 價格已變動 |
| **136** | `ERR_OFF_QUOTES` | 無報價（沒有可用價格） |
| **137** | `ERR_BROKER_BUSY` | 經紀商忙碌中 |
| **138** | `ERR_REQUOTE` | 重新報價 |
| **139** | `ERR_ORDER_LOCKED` | 訂單已鎖定 |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | 僅允許多頭部位 |
| **141** | `ERR_TOO_MANY_REQUESTS` | 請求過多 |
| **145** | `ERR_TRADE_MODIFY_DENIED` | 修改遭拒（訂單價位距離市價過近） |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | 交易內容忙碌中 |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | 經紀商拒絕設定到期時間 |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | 未平倉訂單或掛單數量過多 |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | 禁止對沖 |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | 違反 FIFO 規則 |

> 代碼 **4000+**（`ERR_NO_MQLERROR`、`ERR_ZERO_DIVIDE`、…）屬於 MQL4 *執行階段*錯誤，
> 在 API 交易中很少出現。完整 enum 共有 112 個項目——請檢查
> `mrpc_mt4_error_pb2` 中的 `MqlErrorCode` 以取得完整清單。

---

## 檢查錯誤

### 低階（`MT4Account`）

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ 訂單 #{result.ticket}，成交價 {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("資金不足——請減少交易量或增加保證金")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("市場已關閉——請在交易時段內重試")
    else:
        print(f"交易失敗：{e.error.mql_error_description}（代碼 {code}）")
```

### 高階（`MT4Sugar`）

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ 訂單 #{ticket} 已開立")
except OrderRejected as e:
    print(f"訂單被拒絕：{e}")      # 訊息中包含伺服器傳回的 error
    print(f"詳細資訊：{e.details}")     # payload（商品、手數等）
except MT4Error as e:
    print(f"SDK 錯誤：{e}")
```

---

## 重試暫時性錯誤

部分代碼屬於**暫時性**錯誤，可安全重試（建議搭配短暫退避）：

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

**永久性**錯誤（請勿重試）：`ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133). 請修正請求或相關條件。

---

## 最佳實務

### ✅ 建議

1. **以 `try/except` 包裝交易呼叫** — MT4 以此方式回報失敗。
2. **檢查 `e.error.mql_error_int_code`**，依確切原因分支處理。
3. **使用 `MqlErrorCode` enum**，避免直接寫魔術數字（使用 `ERR_NOT_ENOUGH_MONEY`，而非 `134`）。
4. **僅重試暫時性代碼**，並搭配短暫退避。

### ❌ 避免

1. **請勿輪詢 `returned_code`** — MT4 沒有此欄位；傳回 ticket 即表示成功。
2. **請勿重試永久性錯誤**（資金不足、停損停利價位無效、市場關閉）。
3. **請勿在未留下紀錄的情況下吞掉例外** — 記錄 `e.error.mql_error_description`。

---

## 快速參考表

| 類別 | 代碼 | 處理方式 |
|----------|-------|--------|
| **成功** | 0（`ERR_NO_ERROR`）+ 傳回的 ticket | 繼續執行 |
| **暫時性** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | 延遲後重試 |
| **請求無效** | 3, 129, 130, 131 | 修正參數 |
| **限制** | 132, 133, 140, 149, 150 | 檢查交易條件 |
| **額度** | 134, 148 | 減少交易量／平倉訂單 |
| **帳戶／權限** | 7, 64, 65 | 檢查帳戶與權限 |

---

## 另請參閱

- [ENUM 使用參考](ENUMS_USAGE_REFERENCE.md) - 所有 protobuf enum
- [MT4Account API 參考](../MT4Account/MT4Account.Master.Overview.md) - 低階 API
- [使用者程式碼沙箱指南](USERCODE_SANDBOX_GUIDE.md) - 實務中的錯誤處理模式
