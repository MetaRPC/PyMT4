# 注文を変更する

> 既存注文のSL、TP、指値価格、有効期限を変更します。

**API 情報：**

* **low-level API：** `MT4Account.order_modify(...)` （定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service：** `mt4_term_api.TradingHelper`
* **RPC：** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **Payload：** `OrderModifyData`

## 💬 要点

* **概要：** 既存注文のSL／TPを更新します。指値注文では注文価格や有効期限も変更できます。
* **利用する理由：** 注文を決済せずに管理できます。trailing stopや建値へのSL移動、指値価格の変更に使います。
* **利用する場面：** SL／TPや指値価格を調整するときに使います。MT4Sugar の `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` もこの API を利用します。

---

## 🎯 用途

* 有効な注文のSL／TPを変更する
* 指値注文の価格を変更する
* 指値注文の有効期限を更新する

---

## method の形式

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // 指値注文の価格
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (+ new_expiration_utc)
}
```

**Payload message：**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `order_ticket` | `int` | 変更する注文のticket。 |
| `new_price` | float, optional | 指値注文の新しい価格（約定済みの成行注文では無視されます）。 |
| `new_stop_loss` | float, optional | 新しいSL価格。 |
| `new_take_profit` | float, optional | 新しいTP価格。 |
| `new_expiration` | datetime, optional | 新しい有効期限（指値注文）。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `OrderModifyData`

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | 変更が適用された場合はTrue |

> 失敗すると`ApiExceptionMT4`が発生します。SL／TPが近すぎる場合は`ERR_INVALID_STOPS`（130）、変更がない場合や注文が現在価格に近すぎる場合は`ERR_NO_RESULT`／`ERR_TRADE_MODIFY_DENIED`（145）などが考えられます。

---

## 🧩 補足とヒント

* **pip幅ではなく価格を指定します。** `new_stop_loss` / `new_take_profit` には絶対価格を渡します。pip から自分で換算するか、MT4Sugar の`modify_sl_tp_by_pips`を使ってください。
* **変更するfieldだけ渡します。** 更新する項目だけを指定し、それ以外は `None` のままにします。
* **Stops level を守ってください。** 新しいSL／TPは価格から少なくとも`TradeStopsLevel` points 離す必要があります（[symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)）。
* **指値注文と成行注文：** `new_price` / `new_expiration` は指値注文でのみ使います。約定済みの成行注文ではSL／TPを変更してください。
* **変更がないrequest を error にする broker もあります。** 値を変えずに送ると成功扱いにならずexception が発生する場合があります。実際に変更があるときだけ call してください。

---

## 🔗 使用例

### 1）注文にSLとTPを設定

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("変更しました" if res.order_was_modified else "変更なし")
    return res.order_was_modified
```

### 2）trailing stop（SLだけを移動）

価格が上昇したときに、BUY注文のSLを1段階引き上げます。

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # BUY注文の場合
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SLを変更しました: {new_sl}")
```

### 3）指値注文の価格を変更

待機中のBUY LIMITを新しい価格に移動します。

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ 注意点

* **絶対価格を指定します。** SL／TP／priceには距離ではなく価格を渡します。call前に値を計算してください。
* **ストップが近すぎる場合：** `TradeStopsLevel` に違反すると`ERR_INVALID_STOPS`（130）が発生します。
* **変更のないcall：** 同じ値を再送するとexception（`ERR_TRADE_MODIFY_DENIED` 145／no result）が発生する場合があります。事前に変更の有無を確認してください。
* **戻り値のcodeではなくexceptionです。** 失敗時は`ApiExceptionMT4`が発生するため、`try/except`で処理してください。

---

## 🧪 確認項目

* **正常系（市場が開いている場合）：** 有効な注文のSL／TPを変更すると`order_was_modified == True` となり、新しい値が[opened_orders](../2. Orders_History/opened_orders.md)に表示されること。
* **近すぎるSL：** `TradeStopsLevel`より内側にSLを設定すると`ERR_INVALID_STOPS`（130）が発生すること。
* **変更なし：** 同じSL／TPを再設定した場合にFalseが返る場合とexceptionが発生する場合の両方を処理できること。

---

## 📚 関連項目

* [注文の送信](order_send.md)
* [注文の決済／削除](order_close_delete.md)
* [未決済注文](../2. Orders_History/opened_orders.md)

* **戻る：** [取引操作 — 概要](Trading_Operations.Overview.md) · [MT4Account — 全体概要](../MT4Account.Master.Overview.md)
