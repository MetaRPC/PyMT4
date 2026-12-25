# 商品清單

> 帳戶可用的完整商品清單——名稱與其索引。

**API 資訊：**

* **低階 API：** `MT4Account.symbols(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **Payload：** `SymbolsData`

## 💬 核心要點

* **功能。** 經紀商在此帳戶開放的每一項商品，以 `(name, index)` 配對傳回。
* **用途。** 在執行階段找出可交易商品，並驗證使用者輸入。
* **使用時機。** 程式啟動時、建立商品選單時，或對未知名稱報價／交易之前。

---

## 🎯 用途

* 從經紀商取得完整商品清單
* 使用前驗證商品名稱
* 建立供其他呼叫使用的查詢表（名稱 → 索引）

---

## 方法簽章

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message SymbolsRequest {
}
```

**Payload 訊息：**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `deadline` | datetime，選用 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，選用 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `SymbolsData`

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | 所有可用商品 |

每個 `SymbolNameInfo`：

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `symbol_name` | `str` | 商品名稱（例如 `"EURUSD"`） |
| `symbol_index` | `int` | 經紀商指定的索引 |

---

## 🧩 注意事項與提示

* **注意欄位名稱。** 重複欄位是 `SymbolNameInfos`（PascalCase）——應使用 `data.SymbolNameInfos`，而不是 `symbol_name_infos`。
* **名稱由經紀商決定。** 商品名稱可能帶後綴（`EURUSD.m`、`EURUSD-ECN`）——不要假設一定存在不帶後綴的 `"EURUSD"`；請先檢查清單。
* **這裡是目錄，不是交易規則。** 手數限制、小數位數與交易模式請用 [symbol_params_many](symbol_params_many.md)；價格請用 [quote](quote.md)。
* **Market Watch。** 部分經紀商要求先選取商品才能報價——見 [symbol_select](symbol_select.md)。

---

## 🔗 使用範例

### 1) 列出並計數

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"共 {len(names)} 個商品，例如：{names[:8]}")
    return names
```

### 2) 商品是否存在（允許後綴）？

驗證目標商品，並容忍經紀商後綴。

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # 改用第一個以基礎商品名稱開頭的名稱
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"找不到 '{wanted}'；改用 '{matches[0]}'")
        return matches[0]
    raise ValueError(f"找不到符合 {wanted!r} 的商品")
```

### 3) 名稱 → 索引對照表

建立可在其他地方重複使用的查詢表。

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ 常見問題

* **欄位名稱寫錯。** 正確名稱是 `SymbolNameInfos`（S 大寫且為複數）——這是常見的 `AttributeError` 來源。
* **後綴。** 不要把 `"EURUSD"` 寫死；應對照實際清單解析名稱，才能相容使用後綴的經紀商。
* **僅為目錄。** 這裡沒有價格或交易規則——請搭配 [quote](quote.md) / [symbol_params_many](symbol_params_many.md)。

---

## 🧪 測試建議

* **清單非空。** 連線模擬帳戶後，`SymbolNameInfos` 應有多筆項目，且名稱不重複。
* **名稱解析。** `resolve_symbol("EURUSD")` 應傳回清單中實際存在的名稱。
* **對照表完整性。** 名稱→索引對照表的長度應與商品清單相同（名稱沒有重複）。

---

## 📚 另請參閱

* [最新報價](quote.md)
* [商品參數](symbol_params_many.md)
* [選取商品（Market Watch）](symbol_select.md)

* **返回：** [商品與報價 — 總覽](Symbols_Quotes.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
