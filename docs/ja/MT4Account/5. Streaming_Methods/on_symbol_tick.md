# シンボルtickストリーム

> 1つまたは複数のシンボルについて、tick（Bid／Ask）の更新をリアルタイムに受け取る非同期ストリームです。

**API 情報：**

* **low-level API：** `MT4Account.on_symbol_tick(...)` (defined in `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **Payload:** `OnSymbolTickData`

## 💬 要点

* **概要：** 購読中のシンボルの価格が変わるたびにtickを返す非同期ジェネレーターです。
* **利用する理由：** [quote](../3. Symbols_Quotes/quote.md)を繰り返しcallせず、価格の変化にリアルタイムで対応できます。
* **利用する場面：** リアルタイム戦略、dashboard、Spread／価格の監視に使います。必ず`cancellation_event`を使って停止できるようにしてください。

---

## 🎯 用途

* シンボルごとのBid／Askをリアルタイム取得
* 1つのstreamで複数シンボルを購読
* cancellation eventによる確実な停止

---

## メソッドの形式

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**Payload message：**

```protobuf
message OnSymbolTickData {
  OnSymbolMqlTickInfo symbol_tick = 1;
  string terminal_instance_guid_id = 2;
}

message OnSymbolMqlTickInfo {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double bid = 3;
  double ask = 4;
  double last = 5;
  uint64 volume = 6;
  int64 time_msc = 7;
  int64 time_msc_utc = 8;
  string symbol = 9;
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `symbols` | `list[str]` | 購読するシンボル。 |
| `cancellation_event` | asyncio.Event, optional | このeventをsetするとストリームを停止します。 |

---

## ⬆️ 出力 — `OnSymbolTickData`を返す非同期ジェネレーター

各itemに`symbol_tick`（`OnSymbolMqlTickInfo`）が含まれます。

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `symbol` | `str` | シンボル名 |
| `bid` / `ask` | `float` | 現在のBid／Ask |
| `last` | `float` | Last price（提供される場合） |
| `volume` | `int` | tick volume |
| `time` / `time_utc` | `datetime` | tick時刻（server時刻／UTC） |

---

## 🧩 補足とヒント

* **`async for` で受け取ります。** 1回のiterationで購読シンボルのいずれかのtickが届きます。`tick.symbol`で対象を判別してください。
* **必ず`cancellation_event`を渡し、停止するときは`.set()`してください。** そうしないとstreamとreconnect loopが動き続けます。[gRPCストリーム管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)を参照してください。
* **自動reconnect：** 一時的なgRPC切断は内部で再試行されます。reconnect後も`async for` で受信を続けます。
* **市場が休場中はtickが届きません。** 週末や祝日はstreamが接続状態でもitemを返しません。待ち続けないようtimeoutを設定してください。
* **1回だけ価格を取得する場合**は[quote](../3. Symbols_Quotes/quote.md)、複数シンボルをまとめて取得する場合は[quote_many](../3. Symbols_Quotes/quote_many.md)を使ってください。

---

## 🔗 使用例

### 1）N件のtickを受け取って停止

```python
import asyncio

async def first_ticks(account, symbol="EURUSD", n=5):
    cancel = asyncio.Event()
    count = 0
    async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
        t = td.symbol_tick
        print(f"{t.symbol}: Bid={t.bid:.5f} Ask={t.ask:.5f}")
        count += 1
        if count >= n:
            cancel.set()
            break
```

### 2）シンボルごとの最新価格を保持

ほかの箇所から参照できる最新価格のsnapshotを格納するdictを更新します。

```python
import asyncio

async def live_prices(account, symbols, stop: asyncio.Event):
    latest = {}
    cancel = asyncio.Event()
    async def pump():
        async for td in account.on_symbol_tick(symbols, cancellation_event=cancel):
            t = td.symbol_tick
            latest[t.symbol] = (t.bid, t.ask)
    task = asyncio.create_task(pump())
    await stop.wait()          # 呼び出し側から停止指示があるまで実行
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3）指定価格に達したら通知

目標価格に達したらstreamを停止します。

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} が目標 {target} に到達（Bid={bid:.5f}）")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ 注意点

* **停止処理をしないとストリームが動き続けます。** `cancellation_event`に`.set()`しないと、ストリームとreconnect loopが動き続けます。
* **取引のない市場で待ち続けないでください。** sessionが閉じているとtickは届きません。`asyncio.wait_for`／`asyncio.timeout`で受信処理を囲んでください。
* **tickごとの処理は短くしてください。** loop 内で重い処理をするとstreamが滞るため、queueや別taskに移してください。
* **シンボルを判別してください。** 複数シンボルを購読する場合は、必ず `tick.symbol` を確認します。

---

## 🧪 確認項目

* **市場が開いているとき：** 流動性の高いシンボルを購読すると1秒以内にtickが届き、`ask >= bid`となること。
* **正常停止：** `cancellation_event.set()`後、taskを残さず`async for`が速やかに終了すること。
* **timeout 時：** 市場休場中に`wait_for(..., timeout=5)`を使うと、永久に停止せず戻るかexceptionが発生すること。

---

## 📚 関連項目

* [quote](../3. Symbols_Quotes/quote.md)
* [取引イベントストリーム](on_trade.md)
* [gRPCストリーム管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **戻る：** [ストリーミングメソッド — 概要](Streaming_Methods.Overview.md) · [MT4Account — 全体概要](../MT4Account.Master.Overview.md)
