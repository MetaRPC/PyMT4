# 未決済注文

> 現在の未決済注文（成行注文と pending order）の詳細を、指定した順に取得します。

**API 情報：**

* **low-level API：** `MT4Account.opened_orders(...)`（定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload:** `OpenedOrdersData`

## 💬 要点

* **概要：** 口座の未決済注文（成行注文と pending order）をすべて取得します。各注文には price、SL/TP、profit、magic number、時刻が含まれます。
* **利点：** 現在の exposure の確認、管理、決済に使えます。
* **用途：** 注文の詳細を確認するときに使います。ticket 番号だけでよければ、軽量な [opened_orders_tickets](opened_orders_tickets.md) を使ってください。

---

## 🎯 目的

* 未決済の成行注文と pending order を1回の call で取得
* 注文ごとの詳細（price、SL/TP、profit、swap、magic）を取得
* sort 順を選択
* code 内で symbol / magic / 売買方向を条件に filter

---

## method の形式

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**Payload message：**

```protobuf
message OpenedOrdersData {
  repeated OpenedOrderInfo order_infos = 1;
}

message OpenedOrderInfo {
  string comment = 1;
  double commision = 2;
  Timestamp expiration_time = 3;
  double lots = 4;
  int32 magic_number = 5;
  double open_price = 6;
  double profit = 7;
  double stop_loss = 8;
  double swap = 9;
  string symbol = 10;
  double take_profit = 11;
  int32 ticket = 12;
  int32 position_index = 13;
  OpenedOrderType order_type = 14;
  int32 sort_index = 15;
  Timestamp open_time = 16;
  int64 account_login = 17;
  Timestamp expiration_time_utc = 18;
  Timestamp open_time_utc = 19;
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | sort 順。default は `SORT_BY_OPEN_TIME_ASC`。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `OpenedOrdersData`

`order_infos` — `OpenedOrderInfo` の list：

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `ticket` | `int` | order ticket |
| `symbol` | `str` | symbol |
| `order_type` | `OpenedOrderType` (`int`) | 操作（`OO_OP_*`） |
| `lots` | `float` | volume |
| `open_price` | `float` | 開始価格 / pending order の価格 |
| `stop_loss` / `take_profit` | `float` | SL / TP price（未設定の場合は0） |
| `profit` | `float` | 現在の floating profit |
| `swap` / `commision` | `float` | swap / commission（proto field 名は `commision`） |
| `magic_number` | `int` | Expert / magic ID |
| `comment` | `str` | 注文 comment |
| `open_time` / `_utc` | `datetime` | 開始時刻（server / UTC） |
| `expiration_time` / `_utc` | `datetime` | pending order の expiration |

---

## 🧱 関連 enum（proto 定義）

### `EnumOpenedOrderSortType` — 入力 `sort_mode`

| Constant | Value | 意味 |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | 開始時刻の昇順 |
| `SORT_BY_OPEN_TIME_DESC` | 1 | 開始時刻の降順 |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | ticket ID の昇順 |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | ticket ID の降順 |

### `OpenedOrderType` — field `order_type`

| Constant | Value | 意味 |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | 成行 buy |
| `OO_OP_SELL` | 1 | 成行 sell |
| `OO_OP_BUYLIMIT` | 2 | Buy limit（pending） |
| `OO_OP_SELLLIMIT` | 3 | Sell limit（pending） |
| `OO_OP_BUYSTOP` | 4 | Buy stop（pending） |
| `OO_OP_SELLSTOP` | 5 | Sell stop（pending） |
| `OO_OP_BALANCE` | 6 | balance record（取引不可） |
| `OO_OP_CREDIT` | 7 | credit record（取引不可） |

> Python では `account_helper_pb2.OpenedOrderType.OO_OP_BUY` のように値へアクセスします。

---

## 🧩 補足とヒント

* **成行と pending が同じ list に含まれます。** `order_type` で判別します。`OO_OP_BUY` / `OO_OP_SELL` は約定済みの成行注文、`*LIMIT` / `*STOP` は待機中の pending order です。
* **売買方向。** buy 側は `OO_OP_BUY`、`OO_OP_BUYLIMIT`、`OO_OP_BUYSTOP` です。奇数値（1、3、5）は sell 側です。
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** は残高管理用の record で、取引注文ではありません。exposure の合計から除外してください。
* **`profit` は floating 値**で、`swap` / `commision` を含みません。実際の保有 cost を求めるには加算します。
* **proto の綴り：** commission field は `commision`（s が1つ）です。そのまま使ってください。
* **軽量な代替 method：** [opened_orders_tickets](opened_orders_tickets.md) は高速 polling 向けに ticket 番号のみを返します。

---

## 🔗 使用例

### 1）未決済注文の一覧

現在の未決済注文を読みやすい一覧で表示します。

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "BUY",   ah.OpenedOrderType.OO_OP_SELL: "SELL",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "BUY LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "SELL LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "BUY STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "SELL STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'ticket':>10} {'symbol':<8} {'注文種別':<10} {'lots':>6} {'価格':>10} {'損益':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"含み損益合計: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2）自分の bot の注文だけを取得

`magic_number` で filter し、指定した strategy が開始した注文を抽出します。

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic number {magic}: {len(mine)}件、損益合計 {floating:+.2f}")
    return mine
```

### 3）symbol ごとの net exposure

symbol ごとに符号付き lots を集計し、実際の方向別 exposure を確認します（成行注文のみ）。

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah
from collections import defaultdict

BUY  = {ah.OpenedOrderType.OO_OP_BUY}
SELL = {ah.OpenedOrderType.OO_OP_SELL}

async def net_exposure(account):
    data = await account.opened_orders()
    net = defaultdict(float)
    for o in data.order_infos:
        if o.order_type in BUY:
            net[o.symbol] += o.lots
        elif o.order_type in SELL:
            net[o.symbol] -= o.lots
    for sym, lots in sorted(net.items()):
        side = "買い" if lots > 0 else "売り" if lots < 0 else "差し引きなし"
        print(f"{sym:<8} {lots:+.2f} lots（{side}）")
    return dict(net)
```

---

## ⚠️ 注意点

* **pending order にはまだ profit がありません。** `*LIMIT` / `*STOP` は未約定のため `profit` は0です。exposure に含めないでください。
* **balance / credit の行は除外します。** `OO_OP_BALANCE` / `OO_OP_CREDIT` は取引ではありません。lot / exposure の計算から外してください。
* **SL/TP が0の場合は「未設定」**であり、price が0という意味ではありません。
* **これは snapshot です。** list は call 時点の状態です。リアルタイムの変更を受け取るには [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) を使います。

---

## 🧪 確認項目

* **未決済注文がない口座。** `order_infos` が空で、一覧が error なく合計0を表示すること。
* **成行注文がある場合。** 新しい ticket が現れ、`order_type == OO_OP_BUY` / `OO_OP_SELL` と妥当な `open_price` を持つこと。
* **magic filter。** 異なる magic を指定した2つの注文を開始し、`my_orders()` が一致する注文だけを返すこと。

---

## 📚 関連項目

* [未決済注文の ticket](opened_orders_tickets.md)
* [注文履歴](orders_history.md)
* [注文の送信](../4. Trading_Operations/order_send.md)

* **戻る：** [注文と履歴 — 概要](Orders_History.Overview.md) · [MT4Account — 全体 overview](../MT4Account.Master.Overview.md)
