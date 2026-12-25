# 送出訂單

> 送出市價單或掛單——這是開倉交易的底層進入點。

**API 資訊：**

* **低階 API：** `MT4Account.order_send(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **Payload：** `OrderSendData`

## 💬 核心要點

* **功能。**開立市價單或掛出掛單，並可選擇設定 SL／TP、comment 與 magic。
* **用途。**在最底層完整控制訂單的每個欄位。
* **適用時機。**需要直接控制時使用。若要依 pip 設定 SL／TP、正規化並依風險計算部位大小，請優先使用封裝此方法的 MT4Sugar（`buy_market`、`buy_limit` 等）。

---

## 🎯 用途

* 開立市價單（BUY／SELL）
* 掛出掛單（LIMIT／STOP）
* 附加 SL／TP、comment 與 magic number
* 設定滑價與掛單到期時間

---

## 方法簽章

```python
async def order_send(
    self,
    symbol: str,
    operation_type: OrderSendOperationType,
    volume: float,
    price: Optional[float] = None,
    slippage: Optional[int] = None,
    stoploss: Optional[float] = None,
    takeprofit: Optional[float] = None,
    comment: Optional[str] = None,
    magic_number: Optional[int] = None,
    expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message OrderSendRequest {
  string symbol = 1;
  OrderSendOperationType operation_type = 2;
  double volume = 3;
  double price = 4;
  int32 slippage = 5;
  double stoploss = 6;
  double takeprofit = 7;
  string comment = 8;
  int32 magic_number = 9;
  Timestamp expiration = 10;      // （另有 expiration_utc）
}
```

**Payload 訊息：**

```protobuf
message OrderSendData {
  int32 ticket = 1;
  double volume = 2;
  double price = 3;
  Timestamp open_time = 4;
  Timestamp open_time_utc = 5;
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `symbol` | `str` | 商品名稱。 |
| `operation_type` | `OrderSendOperationType` | 買入／賣出、市價或掛單（參見 enum）。 |
| `volume` | `float` | 手數。 |
| `price` | float，可選 | 進場價格——**掛單必須提供**；市價單可省略。 |
| `slippage` | int，可選 | 最大滑價，單位為 points（用於市價單）。 |
| `stoploss` | float，可選 | 停損價格（不設時傳 0 或省略）。 |
| `takeprofit` | float，可選 | 停利價格（不設時傳 0 或省略）。 |
| `comment` | str，可選 | 訂單 comment。 |
| `magic_number` | int，可選 | 用來標記訂單的 Expert／magic id。 |
| `expiration` | datetime，可選 | 掛單到期時間。 |
| `deadline` | datetime，可選 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，可選 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `OrderSendData`

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `ticket` | `int` | 新訂單的 ticket |
| `volume` | `float` | 成交／掛單手數 |
| `price` | `float` | 成交價格（市價單）或掛單價格 |
| `open_time` / `open_time_utc` | `datetime` | 開倉／掛單時間（伺服器／UTC） |

> 呼叫失敗時會拋出 `ApiExceptionMT4`——請查看 `e.error.mql_error_int_code`／`e.error.mql_error_description`（參見[傳回碼參考](../../All_Guides/RETURN_CODES_REFERENCE.md)）。

---

## 🧱 相關 enum（來自 proto）

### `OrderSendOperationType` — 輸入 `operation_type`

| 常數 | 值 | 含義 |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | 市價買入 |
| `OC_OP_SELL` | 1 | 市價賣出 |
| `OC_OP_BUYLIMIT` | 2 | Buy limit（掛單，低於現價） |
| `OC_OP_SELLLIMIT` | 3 | Sell limit（掛單，高於現價） |
| `OC_OP_BUYSTOP` | 4 | Buy stop（掛單，高於現價） |
| `OC_OP_SELLSTOP` | 5 | Sell stop（掛單，低於現價） |

> 透過 `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY` 存取。

---

## 🧩 注意事項與提示

* **區分市價單與掛單。**`OC_OP_BUY`／`OC_OP_SELL` 會立即成交（`price` 可省略）；`*LIMIT`／`*STOP` 類型屬於掛單，**必須**提供 `price`。
* **SL／TP 使用絕對價格。**`stoploss`／`takeprofit` 是價格，不是 pip 距離。應遵守該商品的 `TradeStopsLevel`（[symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)），否則會得到 `ERR_INVALID_STOPS`（130）。
* **先正規化。**將 `volume` 依 `VolumeStep` 取整，將價格依 `Digits` 取整；MT4Sugar 會自動處理。
* **用 `magic_number` 標記。**之後可藉此在 [opened_orders](../2. Orders_History/opened_orders.md) 中識別「我的」訂單。
* **成功時傳回 ticket**——沒有數值型 `returned_code`（那是 MT5 的行為）；錯誤以例外呈現。

---

## 🔗 使用範例

> ⚠️ 以下範例會在目前已連線的（模擬）帳戶上送出**真實訂單**。請使用 0.01 手，並在測試後清理。

### 1) 開立市價 BUY

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"已開倉 #{res.ticket} {res.volume} 手 @ {res.price:.5f}")
    return res.ticket
```

### 2) 帶 SL／TP、comment 與 magic 的市價 SELL

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # 空單上方 20 pips
    tp = round(q.bid - 0.0030, 5)   # 下方 30 pips
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="模擬賣出", magic_number=777,
    )
    print(f"已開倉 #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) 在市價下方掛出 BUY LIMIT

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # 低於目前 Ask 30 pips
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"已掛出 BUY LIMIT #{res.ticket} @ {price}")
    return res.ticket
```

### 4) 帶錯誤處理的穩健送單

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err

async def safe_buy(account, symbol="EURUSD", lots=0.01):
    try:
        res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
        return res.ticket
    except ApiExceptionMT4 as e:
        code = e.error.mql_error_int_code
        if code == err.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:      # 134
            print("資金不足")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP 距離價格過近")
        else:
            print(f"下單被拒：{e.error.mql_error_description}（{code}）")
        return None
```

---

## ⚠️ 常見問題

* **掛單需要 `price`。**對 `*LIMIT`／`*STOP` 訂單省略該參數會失敗。
* **SL／TP 是價格。**且必須符合 `TradeStopsLevel`——距離過近會拋出 `ERR_INVALID_STOPS`（130）。
* **手數／價格未正規化。**不符合經紀商步長或小數位的數值會被拒絕（`ERR_INVALID_TRADE_VOLUME` 131／`ERR_INVALID_PRICE` 129）。
* **拒單以例外呈現**，而不是傳回碼——交易呼叫一律以 `try/except ApiExceptionMT4` 包住。
* **清理模擬帳戶。**用 [order_close_delete](order_close_delete.md) 平掉你開立的訂單。

---

## 🧪 測試建議

* **正常流程（模擬帳戶）。**送出 0.01 手市價 BUY 應傳回正數 `ticket`；該 ticket 應出現在 [opened_orders](../2. Orders_History/opened_orders.md) 中。
* **完整開平倉流程。**開倉後再以 [order_close_delete](order_close_delete.md) 平掉該 ticket；它應從 `opened_orders` 消失。
* **失敗流程。**送出超出允許範圍的手數，並確認會拋出 `ApiExceptionMT4`，且 `mql_error_int_code` 合理。

---

## 📚 另請參閱

* [修改訂單](order_modify.md)
* [平倉／刪除訂單](order_close_delete.md)
* [對沖平倉](order_close_by.md)
* [未結訂單](../2. Orders_History/opened_orders.md)

* **回到：** [交易操作 — 總覽](Trading_Operations.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
