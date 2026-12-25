# MT4Account — 注文と履歴 — 概要

> 現在の未決済注文（成行注文と pending order）、ticket 一覧、決済済み注文の履歴を扱います。

## 📁 このグループの内容

* **[未決済注文](opened_orders.md)** — 現在の未決済注文（成行注文と pending order）を指定した順に一覧表示します。
* **[未決済注文 ticket](opened_orders_tickets.md)** — 現在の未決済注文の ticket 番号のみを軽量に取得します。
* **[注文履歴](orders_history.md)** — 期間と sort mode を指定し、paging で決済済み注文の履歴を取得します。

---

## method の選び方

| method | 機能 |
|--------|--------------|
| `opened_orders` | 現在の未決済注文（成行注文と pending order）を指定した順に一覧表示します。 |
| `opened_orders_tickets` | 現在の未決済注文の ticket 番号のみを軽量に取得します。 |
| `orders_history` | 期間と sort mode を指定し、paging で決済済み注文の履歴を取得します。 |

---

* **戻る：** [MT4Account — 全体 overview](../MT4Account.Master.Overview.md)
