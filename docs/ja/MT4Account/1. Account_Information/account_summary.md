# 口座サマリー（推奨）

> 残高、equity、margin、leverage、通貨、server 時刻などの口座情報を、1回の呼び出しでまとめて取得します。

**API 情報：**

* **low-level API：** `MT4Account.account_summary(...)`（定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **Payload:** `AccountSummaryData`

## 💬 要点

* **概要：** 必要な口座 property をまとめて返す method です。
* **利点：** balance / equity / margin を一度に取得でき、field ごとの call を繰り返すより通信を減らせます。
* **用途：** session 開始時の表示 / 状態確認や、risk 判断または注文の直前に使います。

---

## 🎯 目的

* 口座 state を取得する**推奨 method**
* balance、equity、credit を1回の通信で取得
* login、name、server、company を取得
* leverage と取引 mode（DEMO / REAL）を取得
* 通貨と server 時刻を取得

---

## method の形式

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message AccountSummaryRequest {
}
```

**Payload message：**

```protobuf
message AccountSummaryData {
  int64 account_login = 1;
  double account_balance = 2;
  double account_equity = 3;
  string account_user_name = 4;
  int64 account_leverage = 5;
  EnumAccountTradeMode account_trade_mode = 6;
  string account_company_name = 7;
  string account_currency = 8;
  Timestamp server_time = 9;
  Timestamp server_time_utc = 15;
  double account_credit = 10;
  bool is_investor = 11;
  int32 utc_server_time_shift_minutes = 12;
  int32 server_utc_offset_seconds = 14;
  double account_margin = 13;
  double account_margin_free = 16;
  double account_margin_level = 17;
  EnumAccountMarginMode account_margin_mode = 18;
  bool account_trade_allowed = 19;
  bool account_trade_expert = 20;
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `AccountSummaryData`

| 項目 | protobuf 型 | Python 型 | 説明 |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | 口座番号 |
| `account_balance` | double | `float` | deposit 通貨での balance（floating P/L を含まない） |
| `account_equity` | double | `float` | equity = balance + 未決済注文の floating P/L |
| `account_user_name` | string | `str` | 口座名義人 |
| `account_leverage` | int64 | `int` | leverage（例：100 = 1:100） |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | broker 名 |
| `account_currency` | string | `str` | deposit 通貨（例：USD） |
| `server_time` | Timestamp | `datetime` | 現在の server 時刻 |
| `server_time_utc` | Timestamp | `datetime` | UTC での現在の server 時刻 |
| `account_credit` | double | `float` | deposit 通貨での credit |
| `is_investor` | bool | `bool` | investor（read-only）password で接続した場合は true |
| `utc_server_time_shift_minutes` | int32 | `int` | UTC からの server 時刻差（分） |
| `server_utc_offset_seconds` | int32 | `int` | server の UTC offset（秒） |
| `account_margin` | double | `float` | 未決済注文で現在使用中の margin |
| `account_margin_free` | double | `float` | 新規注文に利用できる free margin |
| `account_margin_level` | double | `float` | margin level % = equity / margin × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | margin の計算 mode |
| `account_trade_allowed` | bool | `bool` | 口座で取引が許可されているか |
| `account_trade_expert` | bool | `bool` | Expert / 自動取引が許可されているか |

---

## 🧱 関連 enum（proto 定義）

### `EnumAccountTradeMode`

| Constant | Value | 意味 |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | demo / 練習口座 |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | contest 口座 |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | real（live）口座 |

### `EnumAccountMarginMode`

| Constant | Value | 意味 |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | retail、netting |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | exchange margin model |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | retail、hedging（MT4 で一般的） |

> Python では pb2 module 経由で値にアクセスします。例：`account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`。

---

## 🧩 補足とヒント

* **複数 call より1回の call。** `account_summary()` は balance、equity、margin、free margin、margin level をまとめて返します。field ごとの call に分けないでください。
* **`balance` と `equity` の違い。** balance は未決済注文を含まず、equity は floating P/L を含みます。注文がなければ同額です。未決済注文がある場合、`equity − balance` が現在の floating P/L です。
* **金額は deposit 通貨。** 金額 field はすべて `account_currency` の通貨です。換算せずに instrument の quote 通貨と混同しないでください。
* **未決済注文がない場合、`margin_level` は0です。** margin が0のときは0として返されるため、stop-out の基準と比較する前に確認してください。
* **server 時刻。** `server_time` / `server_time_utc` は protobuf Timestamp です。`.ToDatetime()` で変換します。broker の offset は `server_utc_offset_seconds` で確認できます。
* **read-only session。** `is_investor` が true（investor password）または `account_trade_allowed` が false の場合、取引 call は拒否されます。注文前に確認してください。

---

## 🔗 使用例

### 1）session 開始時の口座情報表示

bot の接続時に口座情報を見やすく表示します。log と接続状態の確認に便利です。

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

MODE = {
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_DEMO: "デモ",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_CONTEST: "コンテスト",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL: "リアル",
}

async def print_banner(account):
    s = await account.account_summary()
    floating = s.account_equity - s.account_balance
    print("=" * 52)
    print(f" 口座番号 #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f"会社名   : {s.account_company_name}")
    print(f" 残高   : {s.account_balance:,.2f} {s.account_currency}")
    print(f"有効証拠金: {s.account_equity:,.2f}  (含み損益 {floating:+,.2f})")
    print(f"証拠金   : 使用中 {s.account_margin:,.2f} / 余剰 {s.account_margin_free:,.2f}")
    print(f"レバレッジ: 1:{s.account_leverage}")
    print("=" * 52)
```

### 2）取引前の risk check

口座が新しい注文を受け付けられる状態か確認し、条件を満たさない場合は注文を拒否します。entry の前に呼び出す guard です。

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("この口座では取引できません（閲覧専用、または取引が無効です）。")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"余剰証拠金が不足しています: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # 未決済注文がない場合、margin_level は0です。margin 使用中の場合にのみ基準を適用
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"証拠金維持率が低すぎます: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# 使用例：
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3）equity / drawdown の監視

一定間隔で equity を取得し、session 内の最高値からの drawdown が上限を超えたら alert を表示します。

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"有効証拠金={eq:,.2f} 最高値={peak:,.2f} ドローダウン={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[ALERT] ドローダウン {dd:.2f}% ≥ {max_dd_percent}% — risk の引き下げを検討してください")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ 注意点

* **snapshot であり stream ではありません。** equity / margin は取得時点の値です。risk check や注文の直前に再取得し、長時間 cache しないでください。
* **未決済注文がない場合の `margin_level` は0です。** stop-out / entry 基準と比較する前に `account_margin > 0` を確認してください。
* **通貨の不一致に注意。** 金額 field はすべて `account_currency` です。instrument の P/L を口座通貨に換算する処理は利用側で行います。
* **read-only / 無効な口座。** `is_investor` が true または `account_trade_allowed == False` の場合、この call が成功しても注文は拒否されます。

---

## 🧪 テストの提案

* **正常系（demo）。** field が設定され、`account_currency` が空でないこと。未決済注文がなければ `equity == balance`、`account_margin == 0` になること。
* **未決済注文がある場合。** `equity != balance`、`account_margin > 0` となり、`account_margin_level` が妥当な割合であること。
* **risk check。** free margin 不足、investor session、取引無効などの疑似 summary を使って `can_open()` を unit test し、注文が拒否されることを確認します。

---

## 📚 関連項目

* [Trade Statistics](trade_stats.md)
* [Unrealized P/L Extrema](trade_unrealized_pl.md)
* [Equity Curve](equity_history.md)
* [Stats + Equity + Trades](trade_stats_equity_history.md)

* **Back to:** [Account Information — Overview](Account_Information.Overview.md) · [MT4Account — Master Overview](../MT4Account.Master.Overview.md)
