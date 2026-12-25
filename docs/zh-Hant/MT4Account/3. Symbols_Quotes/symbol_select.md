# 選取商品（Market Watch）

> 將商品加入 Market Watch，或從中移除。

**API 資訊：**

* **低階 API：** `MT4Account.symbol_select(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **Payload：** `SymbolSelectData`

## 💬 核心要點

* **功能。** 在終端機的 Market Watch 中切換商品（select = 加入，deselect = 移除）。
* **用途。** 部分經紀商在商品被選取之前，不會提供報價或允許交易。
* **使用時機。** 對可能尚未出現在 Market Watch 的商品報價／交易之前。

---

## 🎯 用途

* 將商品加入 Market Watch
* 從 Market Watch 移除商品
* 透過 `success` 確認操作結果

---

## 方法簽章

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = 加入 Market Watch，False = 移除
}
```

**Payload 訊息：**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `symbol` | `str` | 商品名稱。 |
| `select` | `bool` | `True` 表示加入 Market Watch，`False` 表示移除。預設為 `True`。 |
| `deadline` | datetime，選用 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，選用 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `SymbolSelectData`

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `success` | `bool` | 成功加入或移除時為 True |

---

## 🧩 注意事項與提示

* **報價／交易前先選取** 尚未出現在 Market Watch 的商品——部分經紀商會拒絕未選取商品的資料／訂單。
* **可用 `select=False` 整理清單，** 但不要移除仍有未平倉訂單或進行中訂閱的商品。
* **大致具備冪等性。** 再次選取已選取的商品仍會傳回 `success=True`。
* **先驗證名稱，** 可用 [symbols](symbols.md)——選取不存在的商品會失敗。

---

## 🔗 使用範例

### 1) 確保商品可用

在對不熟悉的商品報價／交易前呼叫此輔助函式。

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"無法選取 {symbol}")
    return res.success

# 用法：
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2) 加入後再移除

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: bid={q.bid} ask={q.ask}")
    await account.symbol_select(symbol, False)   # 整理清單
```

### 3) 準備觀察清單

事先選取策略所需的所有商品。

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("選取失敗：", missing)
    return ok
```

---

## ⚠️ 常見問題

* **商品名稱無效。** 選取帳戶中不存在的名稱會失敗（或拋出例外）——請先對照 [symbols](symbols.md) 解析實際名稱。
* **不要取消選取仍在使用的商品。** 移除仍有未平倉訂單或即時串流的商品，可能中斷這些訂單或訂閱。
* **選取成功不代表資料立刻可用。** `success=True` 表示商品已在 Market Watch；第一筆報價仍可能稍有延遲，等待資料載入。

---

## 🧪 測試建議

* **選取有效商品。** 應傳回 `success=True`；接著呼叫 [quote](quote.md) 應能正常取得報價。
* **取消選取。** 對已選取的商品傳入 `select=False`，應傳回 `success=True`。
* **無效名稱。** 不存在的商品應傳回 `success=False` 或拋出 `ApiExceptionMT4`。

---

## 📚 另請參閱

* [商品清單](symbols.md)
* [最新報價](quote.md)
* [商品參數](symbol_params_many.md)

* **返回：** [商品與報價 — 總覽](Symbols_Quotes.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
