# 複数 symbol の quote を取得する

> 複数 symbol の最新 quote を1回の通信で取得します。

**API 情報：**

* **low-level API：** `MT4Account.quote_many(...)`（定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **Payload:** `QuoteManyData`

## 💬 要点

* **概要：** 複数の symbol の price をまとめて取得します。1回の call で、各 symbol の `QuoteData` を返します。
* **利点：** symbol の組ごとに [quote](quote.md) を N 回呼ぶ代わりに、1回の通信で取得できます。
* **用途：** dashboard、複数 symbol を扱う strategy、相関や spread の確認に使います。

---

## 🎯 目的

* symbol list の quote をまとめて取得
* [quote](quote.md) を loop で呼ぶより通信回数を削減
* 単一 quote と同じ symbol ごとの field を返す

---

## method の形式

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**Payload message：**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // symbol ごとに1つの QuoteData
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `symbols` | `list[str]` | symbol 名。例：`["EURUSD", "GBPUSD"]`。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `QuoteManyData`

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | 指定した各 symbol の quote |

各 `QuoteData` には `symbol`、`bid`、`ask`、`high`、`low`、`date_time` / `date_time_utc` が含まれます。field の詳細は [quote](quote.md) を参照してください。

---

## 🧩 補足とヒント

* **loop よりこの method を使います。** 複数 symbol では N 回の `quote` call より `quote_many` 1回が効率的です。通信回数が減り、一貫した snapshot を得られます。
* **位置ではなく `symbol` で照合します。** response の順番が request と一致すると決めつけず、`q.symbol` を key にして結果を参照します。
* **単一 quote と同じ形式です。** spread は `ask − bid`、時刻は protobuf Timestamp です。
* **symbol 数が多い場合。** 多数の symbol を指定できますが、実際に使うものに絞ってください。

---

## 🔗 使用例

### 1）symbol 群の quote を dict にまとめる

順番に依存しない lookup ができるよう symbol を key にします。

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} Bid={bid} Ask={ask}")
    return by_symbol
```

### 2）spread で symbol を順位付け

現在、どの instrument が最も低コスト / 高コストで entry できるか確認します。

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} Spread={sp:.5f}")
    return rows
```

### 3）watchlist の snapshot を更新

dashboard の更新時に watchlist 全体を一度に取得します。

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}（Bid {q.bid:.5f} / Ask {q.ask:.5f}）")
```

---

## ⚠️ 注意点

* **順番を前提にしないでください。** `q.symbol` で結果を map します。response list の順序が request と異なる場合や、未知の symbol が省略される場合があります。
* **snapshot であり stream ではありません。** 継続的な更新には symbol list を渡して [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) を使います。
* **symbol によって spread が異なります。** pip size の異なる instrument 間で順位付けする場合は、[symbol_params_many](symbol_params_many.md) を使って pip に変換して比較してください。

---

## 🧪 確認項目

* **取得件数。** 有効な symbol を3つ指定したとき、最大3件の quote が返り、それぞれの `symbol` が指定した名前のいずれかであること。
* **順序に依存しないこと。** dict を作成し、response 順序に関係なく名前で lookup できること。
* **単一 quote との一致。** 同時刻に取得した [quote](quote.md) と `quote_many` の値が、tick による差の範囲内で一致すること。

---

## 📚 関連項目

* [単一 symbol の quote](quote.md)
* [quote 履歴（OHLC）](quote_history.md)
* [symbol tick の stream](../5. Streaming_Methods/on_symbol_tick.md)

* **戻る：** [symbol と quote — 概要](Symbols_Quotes.Overview.md) · [MT4Account — 全体 overview](../MT4Account.Master.Overview.md)
