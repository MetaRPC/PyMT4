# 接続状態の stream

> terminal の接続状態の変化をリアルタイムで受け取る非同期ストリームです。

**API 情報：**

* **low-level API：** `MT4Account.on_connect_state(...)` (defined in `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **Payload:** `ConnectStateData`

## 💬 要点

* **概要：** terminal の接続状態を返す非同期ジェネレーターです。接続状態と稼働状態を示すフラグ、server、口座情報、timestamp が含まれます。
* **利用する理由：** 切断や復旧を検知し、稼働状況の監視や自動復旧に役立てられます。
* **利用する場面：** 長時間稼働する bot の監視に使います。`cancellation_event`を使って停止できるようにしてください。

---

## 🎯 用途

* terminal session の接続状態と稼働状態を示す flag
* server と口座の情報
* event の timestamp とエラーメッセージ

---

## メソッドの形式

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // 現在のsessionを対象にする場合は省略
}
```

**Payload message：**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // 例: "Connected"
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

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `terminal_ids` | list[str], optional | 対象terminal IDを指定します。現在のsessionを対象にする場合は省略します。 |
| `cancellation_event` | asyncio.Event, optional | このeventをsetするとストリームを停止します。 |

---

## ⬆️ 出力 — `ConnectStateData`を返す非同期ジェネレーター

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `state` | `str` | 状態を示す文字列（例： `"Connected"`） |
| `is_connected` | `bool` | sessionがserverへ接続しているか |
| `is_alive` | `bool` | terminalが稼働中か |
| `api_is_alive` | `bool` | API層が稼働中か |
| `server` | `str` | server名 |
| `account` | `int` | 口座login ID |
| `error_message` | `str` | errorがある場合の内容 |
| `timestamp` | `datetime` | event発生時刻 |
| `id` | `str` | terminal／session ID |

---

## 🧩 補足とヒント

* **`state` は enum ではなく string です。** `"Connected"`などの文字列と比較するか、`is_connected`／`is_alive`のbooleanを使ってください。
* **稼働状態を示す flag は3つあります。** `is_connected`（brokerへの接続）、`is_alive`（terminal）、`api_is_alive`（gateway）がすべてTrueなら正常です。
* flag が False になったら`error_message`を確認してください。原因が記録されています。
* **市場の開閉時間に関係なく利用できます。** 価格ではなくsessionの状態を通知します。
* **必ず`cancellation_event` を渡し、停止時に`.set()` してください。** [gRPCストリーム管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)を参照してください。

---

## 🔗 使用例

### 1）接続状態を監視

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} 接続={ev.is_connected} 稼働={ev.is_alive} "
                  f"server={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2）接続されるまで待機

sessionが正常に接続されるまで、timeoutを指定して待機します。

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

### 3）切断時に通知

接続が切れた時点でcallbackを実行します。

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

## ⚠️ 注意点

* **`state`は形式が固定されていない文字列です。** できるだけ文字列比較ではなく boolean flag を使ってください。
* **停止処理をしないとストリームが動き続けます。** `cancellation_event`に`.set()`してストリームを停止してください。
* **eventが届く頻度は一定ではありません。** 状態変化またはheartbeatを送るときに通知されます。継続的に届くとは限らないため、待機時はtimeoutを設定してください。

---

## 🧪 確認項目

* **正常なsession：** 接続後に`state == "Connected"`となり、3つの稼働フラグがすべてTrueのeventを受け取ること。
* **`wait_connected`：** 稼働中のdemo sessionでtimeout内にTrueを返すこと。
* **正常停止：** `cancellation_event.set()`でloopが終了し、taskが残らないこと。

---

## 📚 関連項目

* [取引イベントストリーム](on_trade.md)
* [未決済注文損益ストリーム](on_opened_orders_profit.md)
* [gRPCストリーム管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **戻る：** [ストリーミングメソッド — 概要](Streaming_Methods.Overview.md) · [MT4Account — 全体概要](../MT4Account.Master.Overview.md)
