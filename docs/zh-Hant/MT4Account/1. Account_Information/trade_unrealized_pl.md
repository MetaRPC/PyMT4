# 未實現 P/L 極值

> 對每個未結訂單，記錄其達到過的**最佳與最差浮動 P/L**（含時間戳記）——典型的 MFE / MAE 偏移資料。

**API 資訊：**

* **低階 API：** `MT4Account.trade_unrealized_pl(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **Payload：** `TradeUnrealizedPLData`

## 💬 核心要點

* **功能。** 依未結訂單記錄自開立以來達到的最大有利浮動 P/L（`max_unrealized_pl`）與最大不利浮動 P/L（`min_unrealized_pl`），並各自附上時間戳記。
* **用途。** 進行 MFE/MAE 分析——了解平倉前交易曾朝有利方向走多遠，以及回升前曾下探多深。
* **使用時機。** 依實際走勢調整停損／停利位置與移動停損邏輯。

---

## 🎯 用途

* 查看每個未結訂單達到的最高利潤（MFE）
* 查看每個未結訂單經歷過的最深回撤（MAE）
* 兩個極值的時間戳記（伺服器與 UTC）
* 依資料決定 SL/TP 與移動停損

---

## 方法簽章

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // ISO-8601 起始時間；留空表示完整歷史
  string from_utc = 2;   // UTC 的 ISO-8601 起始時間
}
```

**Payload 訊息：**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // 達到利潤峰值的時間
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — 最佳浮動 P/L
  Timestamp min_unrealized_time = 6;      // 達到最深虧損的時間
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — 最差浮動 P/L
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `from_time` | datetime，選填 | 時間範圍起點；會序列化為 ISO-8601 字串。省略則取得完整歷史。 |
| `deadline` | datetime，選填 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，選填 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `TradeUnrealizedPLData`

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | 每個含偏移資料的訂單各一筆 |

每個 `TradeUnrealizedExtremaData`：

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `ticket` | `int` | 訂單單號 |
| `symbol` | `str` | 商品 |
| `max_unrealized_pl` | `float` | **MFE** — 達到過的最高浮動 P/L |
| `max_unrealized_time` / `_utc` | `datetime` | MFE 發生時間（伺服器／UTC） |
| `min_unrealized_pl` | `float` | **MAE** — 達到過的最低浮動 P/L |
| `min_unrealized_time` / `_utc` | `datetime` | MAE 發生時間（伺服器／UTC） |

---

## 🧩 注意事項與提示

* **MFE 與 MAE。** `max_unrealized_pl` 表示交易曾經多有利（Maximum Favorable Excursion）；`min_unrealized_pl` 表示曾經多不利（Maximum Adverse Excursion）。兩者都是訂單未結期間看到的*浮動*值，不是已實現結果。
* **用它來決定停損距離。** 若獲利單通常先回落到 −15 pips（MAE）再繼續前進，−10 pip 的停損就太緊。若 MFE 遠高於實際出場結果，代表 TP 把利潤留在桌上。
* **正負號很重要。** `max_unrealized_pl` 通常 ≥ 0，`min_unrealized_pl` 通常 ≤ 0，但從未獲利的交易也可能有負的 MFE——不要假設它一定為正。
* **時間戳記是 protobuf Timestamp**——請用 `.ToDatetime()` 轉換。
* **`from_time` 可限定資料範圍**；省略則取得所有可用資料。

---

## 🔗 使用範例

### 1) MFE / MAE 表格

逐筆顯示訂單曾朝有利方向走多遠，以及下探多深。

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'單號':>10} {'商品':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) 我的停損是否太緊？

找出先出現浮虧的獲利單——它們的 MAE 能說明實際需要的停損距離。

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # 最深者排在前面
    print(f"有 {len(deep)} 筆訂單先前曾跌破 {threshold:.2f}：")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}：MAE {e.min_unrealized_pl:.2f}，時間 {when:%Y-%m-%d %H:%M}")
```

### 3) 利潤回吐偵測

標出曾達到穩健峰值的訂單——這些訂單若使用移動停損或更早的 TP，可能鎖定更多利潤。

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}：峰值 {e.max_unrealized_pl:.2f} "
                  f"（最差 {e.min_unrealized_pl:.2f}）——請檢視出場／移動停損")
```

---

## ⚠️ 常見陷阱

* **僅適用未結訂單。** 這些極值描述目前仍未結訂單截至目前的走勢；已平倉結果請使用 [orders_history](../2. Orders_History/orders_history.md) 或 [trade_stats](trade_stats.md)。
* **這是浮動值，不是已實現結果。** MFE 很高不代表你實際拿到了——這正是檢查利潤回吐的意義。
* **沒有未結訂單時為空。** 沒有未結訂單時，`extrema` 為空——請處理零筆情況。

---

## 🧪 測試建議

* **有未結訂單時。** `extrema` 非空；每筆都應滿足 `max_unrealized_pl >= min_unrealized_pl`。
* **沒有未結訂單。** 會無錯誤地傳回空的 `extrema` 清單。
* **時間戳記合理性。** `min_unrealized_time` / `max_unrealized_time` 轉成 datetime 後，應晚於訂單開立時間。

---

## 📚 另請參閱

* [帳戶摘要](account_summary.md)
* [交易統計](trade_stats.md)
* [淨值曲線](equity_history.md)
* [統計 + 淨值 + 交易](trade_stats_equity_history.md)

* **返回：** [帳戶資訊 — 概覽](Account_Information.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
