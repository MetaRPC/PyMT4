# MT4Account — symbol と quote — 概要

> symbol 一覧、live quote、OHLC bar 履歴、symbol ごとの parameter、tick value、Market Watch の選択、server timezone を扱います。

## 📁 このグループの内容

* **[symbol 一覧](symbols.md)** — 口座で利用できるすべての symbol を一覧表示します。
* **[quote](quote.md)** — 1つの symbol の最新 quote（Bid/Ask）を取得します。
* **[複数 symbol の quote](quote_many.md)** — 複数 symbol の最新 quote を1回の call でまとめて取得します。
* **[quote 履歴（OHLC）](quote_history.md)** — 指定期間と timeframe に対応する symbol の OHLC bar 履歴を取得します。
* **[symbol parameter](symbol_params_many.md)** — 1つまたは複数の symbol の詳細な取引 parameter を取得します。
* **[tick value と size](tick_value_with_size.md)** — P/L と risk の計算に使う tick value、tick size、contract size を取得します。
* **[symbol の選択（Market Watch）](symbol_select.md)** — Market Watch に symbol を追加、または削除します。
* **[server timezone](server_timezone.md)** — 取引 server の timezone と UTC offset を取得します。

---

## method の選び方

| method | 機能 |
|--------|--------------|
| `symbols` | 口座で利用できるすべての symbol を一覧表示します。 |
| `quote` | 1つの symbol の最新 quote（Bid/Ask）を取得します。 |
| `quote_many` | 複数 symbol の最新 quote を1回の call でまとめて取得します。 |
| `quote_history` | 指定期間と timeframe に対応する symbol の OHLC bar 履歴を取得します。 |
| `symbol_params_many` | 1つまたは複数の symbol の詳細な取引 parameter を取得します。 |
| `tick_value_with_size` | P/L と risk の計算に使う tick value、tick size、contract size を取得します。 |
| `symbol_select` | Market Watch に symbol を追加、または削除します。 |
| `server_timezone` | 取引 server の timezone と UTC offset を取得します。 |

---

* **戻る：** [MT4Account — 全体 overview](../MT4Account.Master.Overview.md)
