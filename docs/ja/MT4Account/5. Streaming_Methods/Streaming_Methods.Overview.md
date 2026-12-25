# MT4Account — ストリーミングメソッド — 概要

> tick、取引イベント、ticket一覧、未決済注文の損益をリアルタイムに受け取る非同期ジェネレーターを紹介します。

## 📁 このグループの内容

* **[シンボルtickストリーム](on_symbol_tick.md)** — 1つまたは複数のシンボルについて、tick（Bid／Ask）の更新をリアルタイムで受け取ります。
* **[取引イベントストリーム](on_trade.md)** — 注文の新規作成、変更、削除などの取引イベントを購読します。
* **[未決済注文ticketストリーム](on_opened_orders_tickets.md)** — 未決済ポジションと指値注文のticket一覧を定期的に受け取ります。
* **[未決済注文損益ストリーム](on_opened_orders_profit.md)** — 未決済注文の損益更新と口座情報を受け取ります。
* **[接続状態ストリーム](on_connect_state.md)** — terminalの接続状態の変化を受け取ります。

---

## 使うメソッドを選ぶ

| メソッド | 内容 |
|--------|--------------|
| `on_symbol_tick` | 1つまたは複数のシンボルについて、tick（Bid／Ask）の更新をリアルタイムで受け取ります。 |
| `on_trade` | 注文の新規作成、変更、削除などの取引イベントを購読します。 |
| `on_opened_orders_tickets` | 未決済ポジションと指値注文のticket一覧を定期的に受け取ります。 |
| `on_opened_orders_profit` | 未決済注文の損益更新と口座情報を受け取ります。 |
| `on_connect_state` | terminalの接続状態の変化を受け取ります。 |

---

* **戻る：** [MT4Account — 全体概要](../MT4Account.Master.Overview.md)
