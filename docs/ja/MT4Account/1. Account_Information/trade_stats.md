# 取引統計

> profit factor、勝敗、drawdown、expectancy、市場ごとの内訳など、取引統計を1回の call でまとめて取得します。

**API 情報：**

* **low-level API：** `MT4Account.trade_stats(...)`（定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **Payload:** `StatsData`

## 💬 要点

* **概要：** 主な比率、drawdown、市場ごとの内訳を含む取引実績の集計です。
* **利点：** raw history から自分で集計しなくても、dashboard や週次 review に必要な数値を確認できます。
* **用途：** report、定期的な実績確認、「今の成績はどうか」を表示する画面。

---

## 🎯 目的

* profit factor、expectancy、Sharpe ratio、GHPR、Z-score
* 勝ち / 負けの件数と割合
* balance / equity の drawdown（金額と割合）
* 市場ごとの内訳（取引数、lots、profit、勝率）
* 口座合計：入金、出金、成長率

---

## method の形式

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message TradeStatsRequest {
  string from = 1;       // ISO-8601 の開始日時。空の場合は全履歴
  string from_utc = 2;   // UTC の ISO-8601 開始日時
}
```

**Payload message（top level）：**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // 未決済 / 日 / 週 / 月 / 累計の profit
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // パーセント
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // パーセント
  repeated MarketTradeCountData markets = 6; // symbol ごとの内訳
  ProfitabilityData profitability = 7;       // 勝ち / 負けの件数と割合
  double pips = 8;
  double lots = 9;
  double comissions = 10;
  AveragePipsUsdData average_win = 11;
  AveragePipsUsdData average_lost = 12;
  WonData longs_won = 13;
  WonData shorts_won = 14;
  ProfitData best_trade = 15;
  ProfitData worst_trade = 16;
  ProfitData best_trade_pips = 17;
  ProfitData worst_trade_pips = 18;
  string average_trade_length = 19;
  double profit_factor = 20;
  double standard_deviation = 21;
  double sharpe_ratio = 22;
  ZScoreData z_score = 23;
  ExpectancyData expectancy = 24;            // pips & dollar
  double ghpr = 25;                          // geometric holding period return
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `from_time` | datetime, optional | 取得期間の開始日時。ISO-8601 string に変換されます。省略すると全履歴を取得します。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `StatsData`

主な **scalar**：

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `profit_factor` | `float` | 総利益 ÷ 総損失（1より大きければ利益） |
| `expectancy` | `ExpectancyData` | 1取引あたりの期待値（`.pips`、`.dollar`） |
| `sharpe_ratio` | `float` | risk 調整後の return |
| `ghpr` | `float` | geometric holding-period return |
| `standard_deviation` | `float` | 取引結果の標準偏差 |
| `pips` / `lots` / `comissions` | `float` | 合計 pip、取引 lots、commission |
| `trades` | `int` | 取引総数 |
| `growth_percent` | `float` | 口座成長率（%） |
| `deposits` / `withdrawals` | `float` | deposit 通貨での合計額 |
| `max_balance_drawdown_raw` | `float` | balance の最大 drawdown（金額） |
| `max_balance_drawdown_relative` | `float` | balance の最大 drawdown（%） |
| `max_equity_drawdown_raw` | `float` | equity の最大 drawdown（金額） |
| `max_equity_drawdown_relative` | `float` | equity の最大 drawdown（%） |
| `average_trade_length` | `str` | 平均保有時間 |

ネストされた **submessage**：

| 項目 | message 型 | 主な field |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 補足とヒント

* **`summary` は「今日 / 今週 / 今月」の集計です。** 長期の比率とは別に、簡潔な P/L widget に表示できます。
* **drawdown は balance と equity の2種類です。** 金額と相対%で返ります。risk 管理では通常、equity drawdown が重要です。
* **`markets` で symbol ごとの実績を確認できます。** item を順に見て、どの instrument で利益 / 損失が出ているか調べます。
* **proto の field spelling に注意。** `comissions`、`tiket`、`won_persent` は server 側の field 名です。そのまま使ってください。
* **`from_time` で期間を絞ります。** 口座の全履歴を取得する場合は省略します。特定期間（例：今月）の統計には値を指定します。ISO-8601 string として送られます。
* **[equity_history](equity_history.md) と併用できます。** 主な比率には `trade_stats`、curve には `equity_history` を使います。両方を一度に取得するには [trade_stats_equity_history](trade_stats_equity_history.md) を使います。

---

## 🔗 使用例

### 1）週次の実績 report

統計を読みやすい report にまとめます。log や channel への投稿に使えます。

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── 取引実績 ──────────────────────────────────")
    print(f" 取引数        : {s.trades}（勝率 {win_rate:.1f}%）")
    print(f" profit factor : {s.profit_factor:.2f}")
    print(f" 期待値        : 1取引あたり {s.expectancy.dollar:+.2f}")
    print(f" 成長率        : {s.growth_percent:+.2f}%")
    print(f" 最大 DD（eq） : {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" 今週の損益    : {s.summary.week_profit:+,.2f}")
```

### 2）利益が出ている市場を調べる

市場ごとの実績を利益順に並べ、損失が出ている市場の縮小や、利益が出ている市場の拡大を検討します。

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'symbol':<10}{'取引数':>7}{'勝率%':>7}{'損益':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"最低実績: {worst.market_name}（{worst.profit:,.2f}）— 見直しまたは停止を検討")
```

### 3）月初から現在までの成績を確認

今月の統計を取得し、profit factor が基準を下回った場合に知らせます。

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"今月: 取引数={s.trades} PF={s.profit_factor:.2f} "
          f"今月の損益={s.summary.month_profit:+,.2f} -> {'OK' if ok else 'WEAK'}")
    return ok
```

---

## ⚠️ 注意点

* **履歴が空の場合。** 決済済み取引のない新しい口座では、統計値は0になります。除算時に確認してください（例：`trades == 0` の場合、`profit_factor` をそのまま評価しない）。
* **結果が大きくなる場合があります。** 取引した symbol の数に応じて `markets` list が増えます。すべて表示せず、要約してもかまいません。
* **field 名の綴りに注意。** `comissions`、`tiket`、`won_persent` が実際の field 名です。誤記のように見えても、その attribute 名を使います。
* **対象期間を確認。** 値は `from_time` の期間（省略時は全履歴）を反映します。月間の call と全期間の call を直接比較しないでください。

---

## 🧪 テストの提案

* **正常系（履歴のある demo 口座）。** `trades > 0`、`profit_factor` が有限値、`len(markets) >= 1` であること。
* **新しい口座。** 決済済み取引がなくても call が成功し、report が0を除算せず処理すること。
* **期間指定。** 今日と1年前を `from_time` に指定すると `trades` の件数が異なること。期間を絞った件数が全履歴の件数以下であること。

---

## 📚 関連項目

* [Account Summary](account_summary.md)
* [Unrealized P/L Extrema](trade_unrealized_pl.md)
* [Equity Curve](equity_history.md)
* [Stats + Equity + Trades](trade_stats_equity_history.md)

* **Back to:** [Account Information — Overview](Account_Information.Overview.md) · [MT4Account — Master Overview](../MT4Account.Master.Overview.md)
