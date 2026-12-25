# 同期処理と非同期処理の使い分け（Python）

> PyMT4 の実行モデルを説明します。PyMT4 は **async を基本**としており、script、notebook、bot から利用できます。

---

## 🎯 要点

**PyMT4 は最初から最後まで非同期です。** `MT4Account`、`MT4Service`、`MT4Sugar` の network method はすべて `async def` で定義されており、asyncio event loop 内で `await` する必要があります。**同期的に network 通信を行う wrapper はありません**。非 async のものは `set_defaults` のような設定 helper や、`breakeven_price` のような純粋な計算など、ローカルで完結する小さな helper だけです。

PyMT4 を使うときに押さえておきたいのは、次の2点です。

1. **event loop をどう起動するか** — script では `asyncio.run(...)`、notebook ではそのまま `await`（Jupyter / IPython では loop がすでに動いています）。
2. **順番に実行するか、同時に実行するか** — 通常の `await` は呼び出しを順番に実行します。`asyncio.gather` と `async for` stream を使うと、処理を並行して進められます。

---

## 🧭 処理の実行方法を選ぶ

| 観点 | 順次実行 `await` | 並行実行（`gather` / streaming） |
|------|-----------------|--------------------------------|
| **thread のブロック** | ブロックしない（await 中は loop に制御を返す） | ブロックしない |
| **処理量** | 一度に1つの操作 | 複数の操作 / event を同時に処理 |
| **リアルタイム data** | ⚠️ 継続的な stream には不向き | ✅ tick と取引 stream に最適 |
| **分かりやすさ** | 最も単純で、上から順に読める | 実行順と cancellation に注意が必要 |
| **用途** | script、notebook、単発処理 | bot、複数シンボル取引、service |

---

## ▶️ script から実行する

`asyncio.run()` で loop を起動し、その中で `await` を使います。

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"残高: {summary.account_balance}, 有効証拠金: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 notebook（Jupyter / IPython）で実行する

notebook では event loop がすでに動いているため、そのまま `await` します。`asyncio.run()` は呼び出さないでください（「event loop is already running」という error になります）。

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 並行処理の例

### 1. Market data の streaming

tick は継続的に届きます。`async for` で受信すると、loop を止めずに処理できます。

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

停止と後処理については [gRPCストリーム管理](GRPC_STREAM_MANAGEMENT.md) を参照してください。

### 2. 複数シンボルへの request を並行して実行する

互いに独立した call を1つずつ `await` する代わりに、`asyncio.gather` を使って並行実行できます。

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 まとめ

- network にアクセスする処理はすべて `async` です。必ず `await` してください。
- **script** では、処理を `async def` にまとめて `asyncio.run()` で起動します。
- **notebook** では loop がすでにあるため、そのまま `await` します。
- 並行処理や live stream が必要なときは `asyncio.gather` と `async for` を使います。
