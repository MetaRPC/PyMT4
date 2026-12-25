# 統計・equity・取引の一括取得

> 統計、equity curve、取引一覧を1回の通信でまとめて取得します。実績 report に必要な情報を一度に確認できます。

**API 情報：**

* **low-level API：** `MT4Account.trade_stats_equity_history(...)`（定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **Payload:** `StatsWithChartsData`

## 💬 要点

* **概要：** [trade_stats](trade_stats.md) と同じ `StatsData`、[equity_history](equity_history.md) と同じ equity の `charts`、決済済み / 未決済の取引一覧をまとめて返します。
* **利点：** 3回に分けて call することなく、数値、curve、取引を含む report を作成できます。
* **用途：** すべての data を一貫した状態でまとめて表示する report や export 画面。

---

## 🎯 目的

* 主な統計（`stats`）
* equity curve の各点（`charts`）
* 決済済み取引（`trades`）と現在の未決済取引（`open_trades`）
* report 全体を1回の通信で取得

---

## method の形式

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // ISO-8601 の開始日時。空の場合は全履歴
  string from_utc = 2;          // UTC の ISO-8601 開始日時
  bool exclude_same_bars = 3;   // 連続する同一値の equity point をまとめる
}
```

**Payload message：**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // trade_stats を参照
  repeated EquityPointData charts = 2;         // equity_history を参照
  repeated TradeHistoryItemData trades = 3;    // 決済済み取引
  repeated TradeHistoryItemData open_trades = 4;
}

message TradeHistoryItemData {
  int64 ticket = 1;
  string symbol = 2;
  bool is_buy = 3;
  double lots = 4;
  double open_price = 5;
  double close_price = 6;
  Timestamp open_time = 7;
  Timestamp open_time_utc = 8;
  Timestamp close_time = 9;
  Timestamp close_time_utc = 10;
  double profit = 11;
  double commission = 12;
  double swap = 13;
  string comment = 14;
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `from_time` | datetime, optional | 取得期間の開始日時。ISO-8601 string に変換されます。省略すると全履歴を取得します。 |
| `exclude_same_bars` | bool, optional | `charts` を小さくするため、連続する同一値の equity point をまとめます。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `StatsWithChartsData`

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `stats` | `StatsData` | 主な統計。[trade_stats](trade_stats.md) を参照 |
| `charts` | `list[EquityPointData]` | equity curve の各点。[equity_history](equity_history.md) を参照 |
| `trades` | `list[TradeHistoryItemData]` | 決済済み取引 |
| `open_trades` | `list[TradeHistoryItemData]` | 現在の未決済取引 |

各 `TradeHistoryItemData`：

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `ticket` | `int` | 取引 ticket |
| `symbol` | `str` | symbol |
| `is_buy` | `bool` | true = buy、false = sell |
| `lots` | `float` | volume |
| `open_price` / `close_price` | `float` | entry / exit price |
| `open_time` / `close_time`（+ `_utc`） | `datetime` | entry / exit 時刻 |
| `profit` | `float` | 取引 profit（commission / swap を除く） |
| `commission` / `swap` | `float` | cost |
| `comment` | `str` | 注文 comment |

---

## 🧩 補足とヒント

* **1回の call で3種類の data を取得。** `stats` は集計、`charts` は curve、`trades` / `open_trades` は個別の取引 record です。単一 snapshot なので data の整合性を保てます。
* **取引ごとの net result** は `profit + commission + swap` です（commission と swap は通常マイナス）。合計時に cost を忘れないでください。
* **`is_buy` が売買方向を表します。** 別の order-type enum はなく、`True` = long、`False` = short です。
* **payload が大きくなる場合があります。** 口座の利用期間が長いほど `charts` と `trades` が増えます。`from_time` で期間を絞り、curve には `exclude_same_bars=True` を指定してください。
* 3種類すべてが必要なら、個別の method を3回呼ぶよりこの method を使います。1種類だけ必要な場合は個別 method を使ってください。

---

## 🔗 使用例

### 1）1回の通信で report 全体を取得

必要な情報をまとめて取得し、report の概要を表示します。

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── 実績 report ───────────────────────────────")
    print(f" profit factor : {s.profit_factor:.2f}")
    print(f" 取引数        : {s.trades}（未決済：{len(r.open_trades)}）")
    print(f" 成長率        : {s.growth_percent:+.2f}%")
    print(f" equity の点数 : {len(r.charts)}")
    print(f" 決済済み取引  : {len(r.trades)}")
```

### 2）最近の決済済み取引を表にする

最近決済した取引について、売買方向、lot size、純損益を表示します。

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'ticket':>10} {'symbol':<8} {'売買':<5} {'lots':>6} {'純損益':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3）現在の未決済ポジション

`open_trades` から未決済取引の件数、lots、含み損益を集計します。

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"未決済取引: {len(r.open_trades)} | lots: {lots:.2f} | 含み損益: {floating:+.2f}")
```

---

## ⚠️ 注意点

* **このグループで最も payload が大きい call です。** stats、curve、すべての取引を返します。`from_time` / `exclude_same_bars` で絞り、全 record の出力ではなく集計してください。
* **cost は別 field です。** `profit` に `commission` と `swap` は含まれません。実際の net を求めるには加算してください。
* **口座が空の場合。** `trades`、`open_trades`、`charts` がすべて空になることがあります。index 参照前に確認してください。

---

## 🧪 テストの提案

* **正常系（履歴のある demo 口座）。** 同じ期間では `stats.trades` と `len(r.trades)` が一致し、`charts` が空でないこと。
* **未決済と決済済みの照合。** `len(open_trades)` が [opened_orders](../2. Orders_History/opened_orders.md) の結果と一致すること。
* **整合性。** ここで返る `stats` が、同じ `from_time` を指定した [trade_stats](trade_stats.md) の結果と一致すること。

---

## 📚 関連項目

* [Account Summary](account_summary.md)
* [Trade Statistics](trade_stats.md)
* [Unrealized P/L Extrema](trade_unrealized_pl.md)
* [Equity Curve](equity_history.md)

* **Back to:** [Account Information — Overview](Account_Information.Overview.md) · [MT4Account — Master Overview](../MT4Account.Master.Overview.md)
