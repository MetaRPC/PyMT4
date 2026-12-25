# Equity curve（資産推移）

> balance / equity の時系列と、その時点までの drawdown を取得します。chart 表示や export に使える equity curve です。

**API 情報：**

* **low-level API：** `MT4Account.equity_history(...)`（定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **Payload:** `EquityHistoryData`

## 💬 要点

* **概要：** 時系列の各点に balance、equity、その時点までの drawdown、cash flow が含まれます。
* **利点：** equity curve の作成、最大 drawdown の計測、実績を spreadsheet に出力する際にも使えます。
* **用途：** report、chart 表示、drawdown 分析。

---

## 🎯 目的

* 時系列の balance / equity（curve）
* balance / equity の drawdown（金額と%）
* 各点の実現 / 未実現 P/L と cash flow
* chart、CSV export、risk report で利用

---

## method の形式

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // ISO-8601 の開始日時。空の場合は全履歴
  string from_utc = 2;          // UTC の ISO-8601 開始日時
  bool exclude_same_bars = 3;   // 連続する同一値の点をまとめる
}
```

**Payload message:**

```protobuf
message EquityHistoryData {
  repeated EquityPointData points = 1;
}

message EquityPointData {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double balance = 3;
  double equity = 4;
  double balance_drawdown_raw = 5;
  double balance_drawdown_relative = 6;   // パーセント
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // パーセント
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // この時点の入出金
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `from_time` | datetime, optional | 取得期間の開始日時。ISO-8601 string に変換されます。省略すると全履歴を取得します。 |
| `exclude_same_bars` | bool, optional | payload を小さくするため、連続する同一値の点をまとめます。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `EquityHistoryData`

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | 時刻順に並んだ equity curve の各点 |

各 `EquityPointData`：

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | 点の timestamp（server / UTC） |
| `balance` | `float` | この時点の balance |
| `equity` | `float` | この時点の equity |
| `balance_drawdown_raw` / `_relative` | `float` | balance の drawdown（金額 / %） |
| `equity_drawdown_raw` / `_relative` | `float` | equity の drawdown（金額 / %） |
| `realized_pl` | `float` | この時点までの実現 P/L |
| `unrealized_pl` | `float` | この時点の floating P/L |
| `cash_flow` | `float` | この時点で反映された入出金 |

---

## 🧩 補足とヒント

* **drawdown は事前計算済みです。** running peak を自分で計算する必要はありません。各点の高値からの下落率は `equity_drawdown_relative` に格納されています。
* **`cash_flow` で入出金を取引損益から分けられます。** `balance` の増加と `cash_flow` が一致する場合は取引ではなく入出金です。取引実績の測定から除外してください。
* **payload が大きくなる場合があります。** 長期間使われている口座には多数の点が含まれます。`from_time` で期間を絞り、必要に応じて `exclude_same_bars=True` で変化のない区間をまとめます。
* **timestamp は protobuf Timestamp です。** `.ToDatetime()` で変換します。
* **[trade_stats](trade_stats.md) と併用できます。** 主な比率には `trade_stats`、curve には `equity_history` を使います。両方を一度に取得するには [trade_stats_equity_history](trade_stats_equity_history.md) を使います。

---

## 🔗 使用例

### 1）curve を CSV に export

spreadsheet や notebook で chart を作成できるよう、equity curve を出力します。

```python
import csv

async def export_equity_csv(account, path: str = "equity.csv"):
    data = await account.equity_history(exclude_same_bars=True)
    with open(path, "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["time_utc", "balance", "equity", "equity_dd_%"])
        for p in data.points:
            w.writerow([p.time_utc.ToDatetime().isoformat(),
                        f"{p.balance:.2f}", f"{p.equity:.2f}",
                        f"{p.equity_drawdown_relative:.2f}"])
    print(f"{len(data.points)}個の点を {path} に書き込みました")
```

### 2）curve から最大 drawdown を求める

equity の最大 drawdown と発生時刻を確認します。

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("equity の履歴がありません")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"最大 equity ドローダウン: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}) 発生時刻: {when:%Y-%m-%d %H:%M} UTC")
```

### 3）入出金を除いた取引実績

`cash_flow` を使い、入出金と取引実績を分けます。

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"残高 {start:,.2f} → {end:,.2f} | 入出金 {net_cash:+,.2f} "
          f"| 取引 P/L {trading:+,.2f}")
    return trading
```

---

## ⚠️ 注意点

* **payload のサイズ。** 全履歴は大きくなる場合があります。`from_time` や `exclude_same_bars=True` で絞り込み、各点をすべて表示する代わりに件数を出してください。
* **入金は balance の差分に影響します。** `cash_flow` を使って、口座への入出金と取引 P/L を分けます。
* **履歴が空の場合。** 新しい口座では `points` が空の list になるため、`points[0]` / `points[-1]` にアクセスする前に確認してください。

---

## 🧪 テストの提案

* **正常系（履歴のある demo 口座）。** `points` が空でなく時刻順であること。すべての点で `equity_drawdown_relative >= 0` になること。
* **`exclude_same_bars`。** 同一値をまとめた call の点数が、全履歴の call より多くならないこと。
* **期間指定。** 最近の `from_time` を指定した場合、全履歴より点数が少なくなること。

---

## 📚 関連項目

* [Account Summary](account_summary.md)
* [Trade Statistics](trade_stats.md)
* [Unrealized P/L Extrema](trade_unrealized_pl.md)
* [Stats + Equity + Trades](trade_stats_equity_history.md)

* **Back to:** [Account Information — Overview](Account_Information.Overview.md) · [MT4Account — Master Overview](../MT4Account.Master.Overview.md)
