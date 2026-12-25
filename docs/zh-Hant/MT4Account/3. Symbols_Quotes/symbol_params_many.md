# 商品參數

> 各商品的交易規則：小數位數、手數限制、停損級距、Tick 價值、交易模式等——可查單一商品或全部商品。

**API 資訊：**

* **低階 API：** `MT4Account.symbol_params_many(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **Payload：** `SymbolParamsManyData`

## 💬 核心要點

* **功能。** 商品的交易規格——計算部位、取整與驗證訂單所需的數值。
* **用途。** 正規化交易量／價格、遵守經紀商的最小停損距離，並計算每 pip 的金額。
* **使用時機。** 計算部位或送出訂單之前；快取結果並偶爾重新整理。

---

## 🎯 用途

* 交易量最小 / 最大 / 步長 / 上限
* 小數位數與 point 大小（精度）
* Stops 與 freeze 級距（SL/TP 最小距離）
* Tick 價值 / Tick 大小 / 合約大小（P/L 計算）
* 交易模式、執行模式、保證金計算模式
* Swap、保證金、基礎／盈利／保證金貨幣

---

## 方法簽章

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // 查一個商品；省略或留空則查全部
}
```

**Payload 訊息：**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo` 有 67 個欄位；與交易相關的欄位如下。

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `symbol_name` | str，選用 | 只查一個商品；省略則查全部商品。 |
| `deadline` | datetime，選用 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，選用 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `SymbolParamsManyData`

`symbol_infos` — `SymbolParamsManyInfo` 清單。主要欄位如下（注意 PascalCase 名稱）：

**識別與精度**

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `SymbolName` | `str` | 商品名稱 |
| `Digits` | `int` | 價格小數位數 |
| `Point` | `float` | Point 大小（例如 0.00001） |
| `SymDescription` | `str` | 商品說明 |
| `Path` | `str` | Market Watch 路徑／類別 |

**交易量（手數）**

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | 單筆訂單的最小 / 最大手數 |
| `VolumeStep` | `float` | 手數遞增步長 |
| `VolumeLimit` | `float` | 單一商品的總交易量上限（0 = 無限制） |

**交易規則**

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | SL/TP 與價格之間的最小距離（points） |
| `TradeFreezeLevel` | `int` | 價格附近的凍結距離（points） |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | 允許的交易方式（全部 / 僅做多 / …） |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 執行模式 |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | 保證金計算模式 |

**P/L 與成本計算**

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | 1 手每個 Tick 的金額 |
| `TradeTickSize` | `float` | 一個 Tick 的價格變動 |
| `TradeContractSize` | `float` | 每手對應的單位數 |
| `SwapLong` / `SwapShort` | `float` | Swap 費率 |
| `MarginInitial` | `float` | 每手初始保證金 |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | 商品相關貨幣 |

**價格**（`Bid`、`BidHigh`、`BidLow`、`AskHigh`、`AskLow`、`SessionOpen`、`SessionClose`、…）也一併提供，方便使用。

---

## 🧱 相關 enum（來自 proto）

### `SP_ENUM_SYMBOL_TRADE_MODE` — 欄位 `TradeMode`

| 常數 | 值 | 含義 |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | 禁止交易 |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | 只允許做多 |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | 只允許做空 |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | 只允許平倉 |
| `SYMBOL_TRADE_MODE_FULL` | 4 | 完全開放 |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — 欄位 `TradeExeMode`

| 常數 | 值 | 含義 |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | Request 執行 |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | 即時執行 |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | 市價執行 |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | 交易所執行 |

### `SP_ENUM_TRADE_CALC_MODE` — 欄位 `TradeCalcMode`

| 常數 | 值 | 含義 |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | Forex 保證金計算 |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | Futures 保證金計算 |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | CFD 保證金計算 |

> 透過 `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL` 等方式存取。

---

## 🧩 注意事項與提示

* **欄位名稱為 PascalCase。** 多數欄位是 `Digits`、`Point`、`VolumeMin`、`TradeMode`——首字母大寫，與 API 其他位置的 snake_case 不同。
* **Stops 級距的單位是 points，不是 pips。** `TradeStopsLevel` 是 SL/TP 與價格之間的最小 points 距離——請用 `Point` 換算（並記得 5 位小數商品上 1 pip = 10 points）。
* **這是正規化參數的來源。** `VolumeMin/Max/Step` 用於取整手數；`Digits`/`Point` 用於取整價格。MT4Sugar 的 `normalize_lot` / `normalize_price` 建立在這些參數上。
* **可查一個或全部。** 傳入 `symbol_name` 查單一商品；省略則取得整張表（資料可能很大）。
* **請快取。** 這些參數在日內很少變動——讀取一次後重複使用，並偶爾重新整理。

---

## 🔗 使用範例

### 1) 依經紀商規則正規化手數

將目標交易量調整到允許的 `[min, max]` 範圍，並符合正確步長。

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) SL 與價格的距離夠不夠？

送出訂單前，依 `TradeStopsLevel` 驗證停損距離。

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL 太近：{sl_distance_price:.5f} < 最小距離 {min_distance:.5f}")
        return False
    return True
```

### 3) 每手每 pip 的金額

計算一個 pip 對 P/L 的影響，用於依風險計算部位。

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # 3 位／5 位小數商品上，1 pip = 10 points；其他情況為 1 point
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: {lots} 手每 pip 約 {value:.2f} {info.CurrencyProfit}")
    return value
```

---

## ⚠️ 常見問題

* **使用 PascalCase，不要用 snake_case。** 應寫 `info.VolumeMin`，不要寫 `info.volume_min`——很容易觸發 `AttributeError`。
* **Points 與 pips。** `TradeStopsLevel`、`TradeFreezeLevel` 與 `Point` 的單位都是 points；與依 pip 計算的 SL/TP 比較前請先換算。
* **`TradeStopsLevel` 可能為 0。** 部分經紀商會傳回 0（表示沒有最小距離）——此時 SL/TP 可設在任意距離，但仍應依 `Digits` 正規化價格。
* **查「全部」會傳回較大的資料。** 省略 `symbol_name` 會傳回所有商品——只需一個商品時請明確傳入名稱。

---

## 🧪 測試建議

* **單一商品。** `symbol_params_many("EURUSD").symbol_infos` 應有一筆，且 `SymbolName == "EURUSD"`。
* **正規化。** `normalize_lot(..., 0.0234)` 應傳回 `[VolumeMin, VolumeMax]` 範圍內、符合 `VolumeStep` 倍數的值。
* **所有商品。** 省略 `symbol_name` 應傳回多筆；每筆的 `Digits` 與 `VolumeStep` 都應為正數。

---

## 📚 另請參閱

* [Tick 價值與大小](tick_value_with_size.md)
* [商品清單](symbols.md)
* [最新報價](quote.md)

* **返回：** [商品與報價 — 總覽](Symbols_Quotes.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
