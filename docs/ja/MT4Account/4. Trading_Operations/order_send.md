# 注文を送信する

> 成行注文または pending order を送信する low-level API です。

**API 情報：**

* **low-level API：** `MT4Account.order_send(...)` （定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service：** `mt4_term_api.TradingHelper`
* **RPC：** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **Payload：** `OrderSendData`

## 💬 要点

* **概要：** SL / TP、comment、magic number を指定して、成行注文または指値注文を発注します。
* **利用する理由：** low-level API で注文 field を細かく制御できます。
* **利用する場面：** 注文を直接細かく制御したい場合に使います。pip単位のSL/TP、正規化、リスクに基づくロット計算には、このAPIを利用するMT4Sugar（`buy_market`、`buy_limit`など）を使うと便利です。

---

## 🎯 用途

* 成行注文（BUY／SELL）を発注する
* 指値注文（LIMIT／STOP）を発注する
* SL／TP、comment、magic numberを設定する
* slippageと指値注文の有効期限を設定する

---

## method の形式

```python
async def order_send(
    self,
    symbol: str,
    operation_type: OrderSendOperationType,
    volume: float,
    price: Optional[float] = None,
    slippage: Optional[int] = None,
    stoploss: Optional[float] = None,
    takeprofit: Optional[float] = None,
    comment: Optional[str] = None,
    magic_number: Optional[int] = None,
    expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message OrderSendRequest {
  string symbol = 1;
  OrderSendOperationType operation_type = 2;
  double volume = 3;
  double price = 4;
  int32 slippage = 5;
  double stoploss = 6;
  double takeprofit = 7;
  string comment = 8;
  int32 magic_number = 9;
  Timestamp expiration = 10;      // (+ expiration_utc)
}
```

**Payload message：**

```protobuf
message OrderSendData {
  int32 ticket = 1;
  double volume = 2;
  double price = 3;
  Timestamp open_time = 4;
  Timestamp open_time_utc = 5;
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `symbol` | `str` | シンボル名。 |
| `operation_type` | `OrderSendOperationType` | BUY / SELL と成行 / pending order の別（enumを参照）。 |
| `volume` | `float` | ロット数。 |
| `price` | float, optional | 注文価格。**指値注文では必須**です。成行注文では省略できます。 |
| `slippage` | int, optional | 最大 slippage（points 単位、成行注文）。 |
| `stoploss` | float, optional | Stop-loss価格（設定しない場合は0または省略）。 |
| `takeprofit` | float, optional | Take-profit価格（設定しない場合は0または省略）。 |
| `comment` | str, optional | 注文 comment。 |
| `magic_number` | int, optional | 注文を識別するexpert／magic ID。 |
| `expiration` | datetime, optional | 指値注文の有効期限。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `OrderSendData`

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `ticket` | `int` | 新しい注文のticket |
| `volume` | `float` | 約定または発注された取引量 |
| `price` | `float` | 約定価格（成行）または指値価格 |
| `open_time` / `open_time_utc` | `datetime` | 注文の開始／発注時刻（server時刻／UTC） |

> 失敗すると`ApiExceptionMT4`が発生します。`e.error.mql_error_int_code`または`e.error.mql_error_description`を確認してください（[リターンコード一覧](../../All_Guides/RETURN_CODES_REFERENCE.md)を参照）。

---

## 🧱 関連enum（proto定義）

### `OrderSendOperationType` — input `operation_type`

| Constant | Value | 意味 |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | 成行BUY |
| `OC_OP_SELL` | 1 | 成行SELL |
| `OC_OP_BUYLIMIT` | 2 | Buy limit（現在価格より低い指値） |
| `OC_OP_SELLLIMIT` | 3 | Sell limit（現在価格より高い指値） |
| `OC_OP_BUYSTOP` | 4 | Buy stop（現在価格より高い逆指値） |
| `OC_OP_SELLSTOP` | 5 | Sell stop（現在価格より低い逆指値） |

> `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY`のように参照します。

---

## 🧩 補足とヒント

* **成行注文と指値注文：** `OC_OP_BUY`／`OC_OP_SELL`はすぐに発注されます（`price`は省略可能）。`*LIMIT`／`*STOP`は指値注文で、`price`が**必須**です。
* **SL/TPは絶対価格です。** `stoploss`／`takeprofit`にはpip幅ではなく価格を指定します。シンボルの`TradeStopsLevel`（[symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)）を守らないと、`ERR_INVALID_STOPS`（130）が返ります。
* **事前に正規化してください。** `volume` は `VolumeStep` に、価格は `Digits` に合わせて丸めます。MT4Sugarでは自動で処理されます。
* **`magic_number` で識別します。** 後から[opened_orders](../2. Orders_History/opened_orders.md)で自分の注文を見分けるのに使います。
* **成功時はticketを返します。** MT5 のような数値の `returned_code` はありません。失敗時は exception が発生します。

---

## 🔗 使用例

> ⚠️ 以下の例は接続中の（demo）口座に**実際の注文を発注します**。0.01 lotで試し、最後に注文を決済または削除してください。

### 1）成行BUYを発注

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"注文を発注しました #{res.ticket} {res.volume} lot @ {res.price:.5f}")
    return res.ticket
```

### 2）SL／TP、comment、magic numberを指定して成行SELLを発注

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # SELL 注文の price より20 pip 上
    tp = round(q.bid - 0.0030, 5)   # 価格より30 pips下
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="demo sell", magic_number=777,
    )
    print(f"注文を発注しました #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3）現在価格より低いBUY LIMITを発注

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # 現在の Ask より30 pip 下
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"BUY LIMIT を発注しました #{res.ticket} @ {price}")
    return res.ticket
```

### 4）error-handling を含めて安全に注文を送信

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err

async def safe_buy(account, symbol="EURUSD", lots=0.01):
    try:
        res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
        return res.ticket
    except ApiExceptionMT4 as e:
        code = e.error.mql_error_int_code
        if code == err.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:      # 134
            print("証拠金が不足しています")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TPが価格に近すぎます")
        else:
            print(f"注文が拒否されました: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ 注意点

* **指値注文には`price`が必要です。** `*LIMIT`／`*STOP`注文で省略すると失敗します。
* **SL／TPには価格を指定します。** `TradeStopsLevel` を守ってください。近すぎる場合は`ERR_INVALID_STOPS`（130）が発生します。
* **volume／priceの未正規化：** broker の刻み幅や小数桁に合わない値は拒否されます（`ERR_INVALID_TRADE_VOLUME` 131／`ERR_INVALID_PRICE` 129）。
* **注文が拒否された場合は return code ではなく exception が発生します。** 取引 call は必ず `try/except ApiExceptionMT4` で囲んでください。
* **demo注文を後片付けしてください。** 発注した注文は[order_close_delete](order_close_delete.md)で決済または削除します。

---

## 🧪 確認項目

* **正常系（demo）：** 0.01 lot の成行 BUYで正の`ticket`が返り、その ticket が[opened_orders](../2. Orders_History/opened_orders.md)に表示されること。
* **一連の処理：** 発注後に[order_close_delete](order_close_delete.md)でticketを決済すると、`opened_orders`から消えること。
* **異常系：** 上限を超えるvolumeを送信し、妥当な`mql_error_int_code`を持つ`ApiExceptionMT4`が発生すること。

---

## 📚 関連項目

* [注文の変更](order_modify.md)
* [注文の決済／削除](order_close_delete.md)
* [反対注文による決済](order_close_by.md)
* [未決済注文](../2. Orders_History/opened_orders.md)

* **戻る：** [取引操作 — 概要](Trading_Operations.Overview.md) · [MT4Account — 全体概要](../MT4Account.Master.Overview.md)
