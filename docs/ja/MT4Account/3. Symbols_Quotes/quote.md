# quote を取得する

> 1つの symbol について、最新の quote（Bid、Ask、当日の高値 / 安値、timestamp）を取得します。

**API 情報：**

* **low-level API：** `MT4Account.quote(...)`（定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **Payload:** `QuoteData`

## 💬 要点

* **概要：** 1つの symbol の price を取得します。現在の `bid` / `ask`、session の `high` / `low`、quote 時刻が返ります。
* **利点：** 注文の開始 / 管理前に市場の状況を確認できます。
* **用途：** 単発の取得。継続的に data を受信する場合は [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) を使います。

---

## 🎯 目的

* symbol の現在の Bid / Ask
* session の高値 / 安値
* quote timestamp（server / UTC）
* spread の計算と取引可否の確認

---

## method の形式

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**Payload message：**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // session の高値
  double low = 6;       // session の安値
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `symbol` | `str` | symbol 名。例：`"EURUSD"`。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `QuoteData`

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `symbol` | `str` | symbol |
| `bid` | `float` | 現在の Bid（Bid で売ります） |
| `ask` | `float` | 現在の Ask（Ask で買います） |
| `high` / `low` | `float` | session の高値 / 安値 |
| `date_time` / `date_time_utc` | `datetime` | quote 時刻（server / UTC） |

---

## 🧩 補足とヒント

* **Spread = `ask − bid`。** price 単位の値です。pip で表すには symbol の pip size で割ります。
* **買いは Ask、売りは Bid。** 成行 buy は `ask` 付近、成行 sell は `bid` 付近で約定します。spread は entry 時点の cost です。
* **時刻 field は `date_time`**（`time` ではありません）。protobuf Timestamp なので `.ToDatetime()` で変換します。
* **1 call につき1 symbol。** 複数 symbol には [quote_many](quote_many.md)、live stream には [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) を使います。
* **Market Watch。** broker が price を返さない場合は、先に symbol を選択する必要があるかもしれません。[symbol_select](symbol_select.md) を参照してください。

---

## 🔗 使用例

### 1）Bid / Ask / spread

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: Bid={q.bid:.5f} Ask={q.ask:.5f} Spread={spread:.5f}")
    return q
```

### 2）spread が狭いときだけ取引

entry 前に呼び出す guard です。spread が通常より広い場合（news 発表時や流動性の低い時間帯）は entry を見送ります。

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: spread {spread:.5f} > {max_spread:.5f} — 注文を見送ります")
        return False
    return True

# 使用例：if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3）当日の値幅のどこに価格があるか

現在の mid price が session の高値 / 安値の範囲内のどこにあるかを算出します（0% = 安値、100% = 高値）。

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: mid={mid:.5f} [{q.low:.5f}〜{q.high:.5f}] の {pct:.0f}%")
    return pct
```

---

## ⚠️ 注意点

* **snapshot であり stream ではありません。** quote は call 時点の price です。短い間隔で polling せず、live update には [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) を使います。
* **spread は price 単位です。** symbol 間で比較する前に、symbol の pip size（[symbol_params_many](symbol_params_many.md) を参照）を使って pip に変換してください。
* **未選択の symbol。** Market Watch に追加するまで error または空の price を返す broker もあります。

---

## 🧪 確認項目

* **正常系。** `ask >= bid` でどちらも正の値であること。session 中は概ね `low <= bid <= high` となること。
* **未知の symbol。** 存在しない名前では0を返すだけでなく `ApiExceptionMT4` が送出されること。
* **spread 判定。** 小さい `max_spread` では `spread_ok()` が False、大きい値では True を返すこと。

---

## 📚 関連項目

* [複数 symbol の quote](quote_many.md)
* [quote 履歴（OHLC）](quote_history.md)
* [symbol tick の stream](../5. Streaming_Methods/on_symbol_tick.md)

* **戻る：** [symbol と quote — 概要](Symbols_Quotes.Overview.md) · [MT4Account — 全体 overview](../MT4Account.Master.Overview.md)
