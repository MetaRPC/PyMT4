# Tick 價值與大小

> 各商品的 Tick 價值、Tick 大小與合約大小——用於 P/L 與依風險計算部位的輸入值。

**API 資訊：**

* **低階 API：** `MT4Account.tick_value_with_size(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **Payload：** `TickValueWithSizeData`

## 💬 核心要點

* **功能。** 針對每個請求的商品：一個 Tick 的金額價值、一個 Tick 的價格大小，以及合約大小（每手單位數）。
* **用途。** 把 pip 換算成金額——每 pip 金額、P/L 估算，以及依風險計算手數。
* **使用時機。** 依固定金額／百分比風險計算部位，或估算價格變動價值時。

---

## 🎯 用途

* Tick 價值（1 手每個 Tick 的金額）
* Tick 大小（一個 Tick 的價格變動）
* 合約大小（每手單位數）
* 精簡——只傳回計算部位所需的數值

---

## 方法簽章

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**Payload 訊息：**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // 1 手每個 Tick 的金額
  double TradeTickSize = 4;       // 每個 Tick 的價格變動
  double TradeContractSize = 5;   // 每手單位數
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | 要查詢的商品，例如 `["EURUSD", "XAUUSD"]`。 |
| `deadline` | datetime，選用 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，選用 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `TickValueWithSizeData`

`infos` — `SymbolTickValueWithSizeInfo` 清單：

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `symbolName` | `str` | 商品（注意 camelCase） |
| `TradeTickValue` | `float` | 1 手一個 Tick 的金額價值（帳戶存款貨幣） |
| `TradeTickSize` | `float` | 一個 Tick 的價格變動 |
| `TradeContractSize` | `float` | 每手單位數 |
| `index` | `int` | 在請求中的位置 |

---

## 🧩 注意事項與提示

* **這是 [symbol_params_many](symbol_params_many.md) 的子集，** 用於計算部位——一次只需多個商品的 Tick／合約數值時請用此方法。
* **每 pip 金額** = `TradeTickValue × (pip_size / TradeTickSize)`；3／5 位小數外匯商品的 `pip_size` 為 10 × point（`Point`/`Digits` 可從 [symbol_params_many](symbol_params_many.md) 取得）。
* **欄位名稱大小寫混用。** `symbolName` 是 camelCase；`TradeTickValue` / `TradeTickSize` / `TradeContractSize` 是 PascalCase。
* **數值以 1 手計算，** 貨幣單位為帳戶存款貨幣——請再乘上實際手數。
* **MT4Sugar 以此為基礎** 實作 `calc_lot_by_risk` / `calc_cash_risk`。

---

## 🔗 使用範例

### 1) 查一組商品的 Tick 價值

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} Tick價值={i.TradeTickValue:.5f} "
              f"Tick大小={i.TradeTickSize:.5f} 合約大小={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) 每 pip 金額

將 Tick 價值換算成每 pip 價值（需要該商品的 pip 大小）。

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {lots} 手每 pip 價值 {value:.2f}")
    return value
```

### 3) 依風險計算手數

計算部位，使觸及停損時的虧損為固定金額。

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # 1 手每 pip 的價值
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # 依經紀商的交易量步長取整
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"風險 {risk_amount:.2f}，SL {sl_pips} pip -> {lots:.2f} 手")
    return round(lots, 2)
```

---

## ⚠️ 常見問題

* **欄位大小寫混用。** `symbolName`（camelCase），但 `TradeTickValue` 是 PascalCase——必須完全相符。
* **以 1 手計算。** 原始值以一手為基準，記得依實際手數換算。
* **Pip 與 Tick。** Tick ≠ pip。請用商品的 pip 大小換算（`Point`/`Digits` 來自 [symbol_params_many](symbol_params_many.md)）。
* **存款貨幣。** `TradeTickValue` 已是帳戶貨幣——不必再做外匯換算。

---

## 🧪 測試建議

* **已知商品。** USD 帳戶的 EURUSD，若 Tick 大小為 0.00001，則 1 手的 `TradeTickValue` 約為 1.0。
* **批次。** 請求 3 個商品時最多傳回 3 筆 `infos`；請依 `symbolName` 對應。
* **手數合理性。** EURUSD 上呼叫 `lot_for_risk(risk=50, sl_pips=50)` 應傳回約 0.10 手（約 $1/pip）——請依實際 Tick 價值調整。

---

## 📚 另請參閱

* [商品參數](symbol_params_many.md)
* [商品清單](symbols.md)
* [帳戶摘要](../1. Account_Information/account_summary.md)

* **返回：** [商品與報價 — 總覽](Symbols_Quotes.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
