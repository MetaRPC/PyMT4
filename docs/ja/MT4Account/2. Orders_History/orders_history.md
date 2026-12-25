# 注文履歴

> 期間と sort mode を指定して、決済済み注文の履歴を取得します。取引 log や実績分析に利用できます。

**API 情報：**

* **low-level API：** `MT4Account.orders_history(...)`（定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload:** `OrdersHistoryData`

## 💬 要点

* **概要：** 指定期間内の決済済み注文一覧です。各注文に開始 / 決済 price と時刻、実現 profit が含まれます。
* **利点：** report の作成、P/L 分析、勝率の集計、strategy の検証に使えます。
* **用途：** session 終了後に実際の取引内容を確認するときなどに使います。

---

## 🎯 目的

* 指定期間内の決済済み注文
* 注文ごとの開始 / 決済 price、開始 / 決済時刻、実現 profit
* 大量の履歴を pagination で取得（`total_count`、`next_page_token`）
* sort 順を選択

---

## method の形式

```python
async def orders_history(
    self,
    sort_mode: EnumOrderHistorySortType = EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time: Optional[datetime] = None,
    to_time: Optional[datetime] = None,
    page_number: Optional[int] = None,
    items_per_page: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message（主な field）：**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // 取得期間の開始
  Timestamp input_to = 3;          // 取得期間の終了
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**Payload message：**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // proto の綴り（s は1つ）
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
  Timestamp close_time = 17;
  double close_price = 18;
  int64 account_login = 19;
  Timestamp expiration_time_utc = 20;
  Timestamp open_time_utc = 21;
  Timestamp close_time_utc = 22;
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | sort 順。default は `HISTORY_SORT_BY_CLOSE_TIME_DESC`。 |
| `from_time` | datetime, optional | 取得期間の開始時刻（UTC）。 |
| `to_time` | datetime, optional | 取得期間の終了時刻（UTC）。 |
| `page_number` | int, optional | 0から始まる page index。 |
| `items_per_page` | int, optional | 1 page あたりの件数。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `OrdersHistoryData`

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | この page の決済済み注文 |
| `total_count` | `int` | query に一致する注文の合計（全 page） |
| `next_page_token` | `str` | 次 page 用 token / cursor（token paging を使う場合） |

各 `HistoryOrderInfo`（未決済注文の field に決済情報を追加）：

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `ticket` | `int` | order ticket |
| `symbol` | `str` | symbol |
| `order_type` | `OpenedOrderType` (`int`) | 操作（`OO_OP_*`） |
| `lots` | `float` | volume |
| `open_price` / `close_price` | `float` | entry / exit price |
| `stop_loss` / `take_profit` | `float` | SL / TP price（未設定の場合は0） |
| `profit` | `float` | 実現 profit（swap / commission を除く） |
| `swap` / `commision` | `float` | cost（proto field 名は `commision`） |
| `open_time` / `close_time`（+ `_utc`） | `datetime` | entry / exit 時刻 |
| `magic_number` | `int` | Expert / magic ID |
| `comment` | `str` | 注文 comment |

---

## 🧱 関連 enum（proto 定義）

### `EnumOrderHistorySortType` — 入力 `sort_mode`

| Constant | Value | 意味 |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | 開始時刻の昇順 |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | 開始時刻の降順 |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | 決済時刻の昇順 |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | 決済時刻の降順（default） |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | ticket ID の昇順 |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | ticket ID の降順 |

> `order_type` には [opened_orders](opened_orders.md) と同じ `OpenedOrderType`（`OO_OP_*`）enum を使います。

---

## 🧩 補足とヒント

* **取得期間を指定してください。** `from_time` と `to_time` を両方渡します。省略すると全履歴の default page が返ります。
* **`total_count` を使って paging します。** query に一致する全件数です。`page_number * items_per_page < total_count` の間、page を取得します。
* **取引ごとの net result** は `profit + swap + commision` です（cost は通常マイナス）。
* **balance / credit の行。** 未決済注文と同じく、`OO_OP_BALANCE` / `OO_OP_CREDIT` が含まれる場合があります。取引統計からは除外してください。
* **比率には [trade_stats](../1. Account_Information/trade_stats.md) を使います。** profit factor、勝率、drawdown を計算します。raw record が必要な場合は `orders_history` を使ってください。

---

## 🔗 使用例

### 1）直近30日 — 決済済み取引の一覧

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"直近{days}日間の決済済み注文数: {hist.total_count}件")
    for o in hist.orders_info[:20]:
        side = "BUY" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "SELL"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f} → {o.close_price:.5f}  損益={net:+.2f}")
```

### 2）期間内の実現 P/L と勝率

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"取引数 {len(trades)} | 実現 P/L {realized:+.2f} | 勝率 {wr:.1f}%")
    return realized
```

### 3）長い履歴を page ごとに取得

`total_count` と `items_per_page` を使ってすべての page を取得します。

```python
from datetime import datetime, timedelta, timezone

async def all_history(account, days: int = 365, page_size: int = 100):
    end = datetime.now(timezone.utc)
    start = end - timedelta(days=days)
    out, page = [], 0
    while True:
        res = await account.orders_history(
            from_time=start, to_time=end,
            page_number=page, items_per_page=page_size,
        )
        out.extend(res.orders_info)
        if (page + 1) * page_size >= res.total_count or not res.orders_info:
            break
        page += 1
    print(f"注文を {len(out)} / {res.total_count} 件取得しました")
    return out
```

---

## ⚠️ 注意点

* **cost は別 field です。** `profit` に `swap` / `commision` は含まれません。実際の net を求めるには加算してください。
* **意味のある結果には期間指定が必要です。** `from_time` / `to_time` を省略すると、全履歴ではなく default page が返ります。
* **page の終端を確認します。** 無限 loop を防ぐため、`total_count` 件を取得した時点（または空の page が返った時点）で停止します。
* **proto の綴り：** `commision`（s は1つ）。

---

## 🧪 確認項目

* **期間を指定。** 履歴のある demo 口座で `len(orders_info) <= total_count` となり、timestamp が `[from_time, to_time]` の範囲内にあること。
* **一連の注文。** 注文を開始して決済し、現在を含む期間を query します。該当 ticket に `close_time` と実現 `profit` があること。
* **paging。** `items_per_page` が `total_count` より小さい場合、page を連結すると重複なしで全件になること。

---

## 📚 関連項目

* [未決済注文](opened_orders.md)
* [未決済注文の ticket](opened_orders_tickets.md)
* [取引統計](../1. Account_Information/trade_stats.md)

* **戻る：** [注文と履歴 — 概要](Orders_History.Overview.md) · [MT4Account — 全体 overview](../MT4Account.Master.Overview.md)
