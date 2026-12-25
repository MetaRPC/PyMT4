# 連線狀態串流

> 即時非同步串流，用於接收終端機連線狀態變化。

**API 資訊：**

* **低階 API：** `MT4Account.on_connect_state(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.Connection`
* **RPC：** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **Payload：** `ConnectStateData`

## 💬 核心要點

* **這是什麼。** 非同步產生器，產出終端機的連線狀態 — 已連線／存活旗標、伺服器與帳戶，並附時間戳。
* **為何需要。** 回應連線變化（中斷、恢復），以便做連線監控與自動恢復。
* **何時使用。** 監看長時間執行的機器人。請以 `cancellation_event` 控制。

---

## 🎯 用途

* 終端機工作階段的已連線／存活旗標
* 伺服器與帳戶資訊
* 事件時間戳與任何錯誤訊息

---

## 方法簽章

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // 查詢目前工作階段時省略
}
```

**Payload 訊息：**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // 例如 "Connected"
  bool is_connected = 3;
  bool is_alive = 4;
  bool api_is_alive = 5;
  string server = 6;
  uint64 account = 7;
  string error_message = 8;
  Timestamp timestamp = 9;
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `terminal_ids` | list[str]，選用 | 僅限指定的終端機 id；查詢目前工作階段時省略。 |
| `cancellation_event` | asyncio.Event，選用 | 設定後停止串流。 |

---

## ⬆️ 輸出 — `ConnectStateData` 的非同步產生器

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `state` | `str` | 狀態標籤（例如 `"Connected"`） |
| `is_connected` | `bool` | 工作階段已連線到伺服器 |
| `is_alive` | `bool` | 終端機存活 |
| `api_is_alive` | `bool` | API 層存活 |
| `server` | `str` | 伺服器名稱 |
| `account` | `int` | 帳戶登入號 |
| `error_message` | `str` | 錯誤文字（若有） |
| `timestamp` | `datetime` | 事件時間 |
| `id` | `str` | 終端機／工作階段 id |

---

## 🧩 注意事項與提示

* **`state` 是字串**，不是 enum — 可與 `"Connected"` 這類標籤比較，或改看 `is_connected` / `is_alive` 布林值。
* **三個存活旗標。** `is_connected`（連到經紀商）、`is_alive`（終端機）、`api_is_alive`（閘道）— 正常的工作階段三者皆為 true。
* **旗標轉為 false 時檢查 `error_message`** — 其中會帶出原因。
* **不受交易時段影響** — 它回報的是工作階段狀態，不是價格。
* **一律傳入 `cancellation_event`**，並呼叫 `.set()` 以停止 — 請參閱 [gRPC 串流管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)。

---

## 🔗 使用範例

### 1) 監看連線狀態

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} 已連線={ev.is_connected} 存活={ev.is_alive} "
                  f"伺服器={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) 等到已連線

阻塞直到工作階段回報已連線（並設定逾時）。

```python
import asyncio

async def wait_connected(account, timeout=30) -> bool:
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if ev.is_connected and ev.is_alive:
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

### 3) 斷線時發出提醒

連線中斷的當下立即呼叫 callback。

```python
import asyncio

async def on_disconnect(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if not ev.is_connected or not ev.is_alive:
                callback(ev.state, ev.error_message)
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ 常見問題

* **`state` 是自由格式文字。** 可行時優先使用布林旗標，不要依賴字串比對。
* **未取消會造成洩漏。** 以你呼叫 `.set()` 的 `cancellation_event` 停止。
* **事件較稀疏。** 狀態會在變化／心跳時回報 — 不要期待穩定的連續串流；等待時請設定逾時。

---

## 🧪 測試建議

* **正常的工作階段。** 連線後不久，應收到 `state == "Connected"` 的事件，且三個存活旗標皆為 true。
* **`wait_connected`。** 在正常連線的模擬工作階段上，應於逾時內傳回 True。
* **正常停止。** `cancellation_event.set()` 會結束迴圈，且不遺留 task。

---

## 📚 另請參閱

* [交易事件串流](on_trade.md)
* [未平倉訂單盈虧串流](on_opened_orders_profit.md)
* [gRPC 串流管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **回到：** [串流方法 — 總覽](Streaming_Methods.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
