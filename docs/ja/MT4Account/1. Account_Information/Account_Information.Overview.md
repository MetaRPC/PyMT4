# MT4Account — 口座情報 — 概要

> 口座 snapshot と運用実績を取得します。残高 / equity / margin、取引統計、equity curve、未実現 P/L の最高 / 最低値を確認できます。

## 📁 このグループの内容

* **[口座サマリー](account_summary.md)** — 残高、equity、margin、leverage、通貨、server 時刻を1回の呼び出しで取得します。**（推奨）**
* **[取引統計](trade_stats.md)** — profit factor、drawdown、市場ごとの内訳、勝敗の指標などを集計します。
* **[未実現 P/L の最高 / 最低値](trade_unrealized_pl.md)** — 未決済注文ごとの未実現 P/L の最高値 / 最低値と、その時刻を取得します。
* **[Equity curve](equity_history.md)** — equity / balance の時系列と、その時点までの drawdown を取得します。
* **[統計 + equity + 取引](trade_stats_equity_history.md)** — 統計、equity chart の各点、取引一覧を1回の呼び出しで取得します。

---

## method の選び方

| method | 機能 |
|--------|------|
| `account_summary` | 残高、equity、margin、leverage、通貨、server 時刻など、口座情報を1回の呼び出しで取得します。 |
| `trade_stats` | profit factor、drawdown、市場ごとの内訳、勝敗の指標などを集計します。 |
| `trade_unrealized_pl` | 未決済注文ごとの未実現 P/L の最高値 / 最低値と、その時刻を取得します。 |
| `equity_history` | equity / balance の時系列と、その時点までの drawdown を取得します。 |
| `trade_stats_equity_history` | 統計、equity chart の各点、取引一覧を1回の呼び出しで取得します。 |

---

* **戻る：** [MT4Account — 全体 overview](../MT4Account.Master.Overview.md)
