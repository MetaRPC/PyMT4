# 伺服器時區

> 交易伺服器的時區／UTC 偏移量——將時間戳記與交易時段對齊經紀商時間。

**API 資訊：**

* **低階 API：** `MT4Account.server_timezone(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **Payload：** `ServerTimezoneData`

## 💬 核心要點

* **功能。** 經紀商伺服器相對 UTC 的偏移量（以及對應的標籤／來源）。
* **用途。** 伺服器時間戳記使用經紀商時間；此偏移量可與 UTC 互相換算，並判斷交易時段。
* **使用時機。** 顯示時間、依交易時段排程，或比較伺服器時間與 UTC 時。

---

## 🎯 用途

* 伺服器 UTC 偏移量（秒）
* 伺服器／時區標籤
* 偏移量的來源與驗證資訊

---

## 方法簽章

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message ServerTimezoneRequest {
}
```

**Payload 訊息：**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // 伺服器／時區標籤
  int32 utc_offset_seconds = 2;       // 相對 UTC 的偏移量，單位為秒
  SERVER_TIMEZONE_SOURCE source = 3;  // enum：偏移量的判定來源
  Timestamp validated_utc = 4;        // 上次驗證偏移量的時間（UTC）
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `deadline` | datetime，選用 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，選用 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `ServerTimezoneData`

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `server` | `str` | 伺服器／時區標籤 |
| `utc_offset_seconds` | `int` | 相對 UTC 的偏移量，單位為秒（例如 3600 = UTC+1） |
| `source` | `SERVER_TIMEZONE_SOURCE`（`int`） | 偏移量的判定來源（enum，見下文） |
| `validated_utc` | `datetime` | 上次驗證偏移量的時間（protobuf Timestamp——請用 `.ToDatetime()`） |

---

## 🧱 相關 enum（來自 proto）

### `SERVER_TIMEZONE_SOURCE` — 欄位 `source`

| 常數 | 值 | 含義 |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | 來源未知 |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | 從伺服器即時讀取偏移量 |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | 上次驗證的偏移量（快取值） |

> 透過 `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE` 存取。

---

## 🧩 注意事項與提示

* **偏移量單位是秒。** 除以 3600 可換算成小時（例如 `3600 → UTC+1`，`10800 → UTC+3`）。
* **伺服器時間與 UTC。** `account_summary` 同時傳回 `server_time` 與 `server_time_utc`；此呼叫提供偏移量，方便自行換算任意伺服器時間戳記。
* **日光節約時間。** 許多外匯伺服器會隨日光節約時間調整——請在工作階段開始時讀取，不要把偏移量寫死。
* **同一工作階段內很少變動**——讀取一次並快取；每天或重新連線時再更新。

---

## 🔗 使用範例

### 1) 印出伺服器偏移量

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f}（{tz.utc_offset_seconds} 秒）  來源={tz.source}")
    return tz
```

### 2) 伺服器時間 ↔ UTC 互相換算

用偏移量把伺服器時間戳記轉成 UTC（也可反向換算）。

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) 現在是週末嗎（依伺服器時間）？

依經紀商當地時間，在週末暫停交易。

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # 伺服器時間的週六／週日
```

---

## ⚠️ 常見問題

* **單位是秒，不是小時。** `utc_offset_seconds` 的單位是秒——格式化前請先換算。
* **日光節約時間造成偏移變動。** 不要跨日快取同一偏移量；經紀商可能隨日光節約時間調整。
* **交易時段計算。** 交易時段與換日時間都以伺服器時間定義——與 UTC 時程比較前請先換算。

---

## 🧪 測試建議

* **正常情況。** `utc_offset_seconds` 應為合理值（通常是 1800 的倍數），且 `server` 不為空。
* **一致性。** `account_summary().server_time` 減去 `server_time_utc` 應大致等於 `utc_offset_seconds`。
* **來回換算。** `utc_to_server(server_to_utc(dt))` 應傳回原本的 datetime。

---

## 📚 另請參閱

* [帳戶摘要](../1. Account_Information/account_summary.md)
* [報價歷史（OHLC）](quote_history.md)
* [商品清單](symbols.md)

* **返回：** [商品與報價 — 總覽](Symbols_Quotes.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
