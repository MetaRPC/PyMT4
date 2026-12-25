# User Code Sandbox ガイド

## この sandbox について

Python で独自の MT4 取引 code を書くための**sandbox**です。接続設定は済んでいるため、取引 logic を追加すれば実行できます。

## 🏁 クイックスタート

1. **`main.py` からすぐに実行できます**
   - `examples/main.py` を開きます。
   - **17**（「Your sandbox」）を選びます。

2. **`examples/5_usercode/17_usercode.py` を開きます**
   - `run_user_code(account, service, sugar)` の中に code を書くか、example の comment を外します。

3. **実行します：**
   ```bash
   cd examples
   python main.py usercode
   ```

これで、すでに確立された MT4 接続を使って code が実行されます。

## 使い方

`run_user_code(account, service, sugar)` の中では、準備済みの3つの object を使えます。

- `account` — low-level gRPC client（`MT4Account`）
- `service` — 型付き facade（`MT4Service`）
- `sugar` — high-level helper（`MT4Sugar`）

### 方法1：example の comment を外す

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

行頭の `#` を削除すると実行されます。

### 方法2：独自の code を書く

```python
# =================================================================
# ここに code を書く
# =================================================================

# ここに取引 strategy を記述...

# =================================================================
```

## 実行方法

```bash
# examples directory で実行
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## すでに設定されているもの

+ **接続** — MT4 terminal に gRPC 接続済み
+ **設定** — `examples/0_common/settings.json` から読み込み済み
+ **account** — low-level gRPC client（`MT4Account`）
+ **service** — 型付き facade（`MT4Service`）
+ **sugar** — high-level Sugar API（`MT4Sugar`）
+ **async/await** — method はすべて非同期

## 🧩 API level を組み合わせて使う

**はい。** 3つの object はすべて同じ接続を共有します。

```python
# low-level（gRPC protobuf を直接操作）
summary = await account.account_summary()
balance_pb = summary.account_balance

# mid-level（MT4Service）— facade 経由で同じ protobuf object を取得
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# high-level（MT4Sugar）— 便利な helper を利用
q = await sugar.last_quote("EURUSD")
```

- `account` — gRPC protobuf を直接扱い、細かく制御します。
- `service` — MT4Account を使いやすくした型付き facade です。
- `sugar` — よく使う処理を簡潔に実行できます。

## クイックリファレンス

### 口座情報を取得する

```python
# 口座 state は account_summary()（protobuf object）から取得
summary = await service.account_summary()
print(f"残高: {summary.account_balance:.2f} {summary.account_currency}")
print(f"有効証拠金: {summary.account_equity:.2f}")
print(f"余剰証拠金: {summary.account_margin_free:.2f}")
```

### 現在価格を取得する

```python
# Sugar API
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# Service API
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### 成行注文を開始する

```python
# Sugar API（lots は keyword-only）
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"注文を開始しました: #{ticket}")
except Exception as e:
    print(f"注文に失敗しました: {e}")

# pip 単位で SL/TP を指定
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# risk に基づく lot size（SL 50 pip で risk 2%）
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### Pending order を配置する

```python
# price と pip 単位の SL/TP を指定して Buy Limit を発注
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# price を指定して Buy Stop を発注
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# SL/TP の price を指定して Sell Limit を発注
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### 未決済注文を一覧表示する

```python
# Sugar API — dict の list を返します
orders = await sugar.find_orders(symbol="EURUSD")
print(f"未決済注文: {len(orders)}")
for o in orders:
    print(o)

# Service API — protobuf data を返します
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} lot, 損益: {o.profit:.2f}")
```

### 注文を決済する

```python
# 指定した成行注文を決済するか、pending order を削除
await sugar.close(ticket)

# 指定 symbol の注文をすべて決済
await sugar.close_all(symbol="EURUSD")

# すべての symbol の注文を決済
await sugar.close_all()

# pending order のみキャンセル
await sugar.cancel_pendings(symbol="EURUSD")
```

### 注文を変更する

```python
# SL/TP を絶対 price で変更
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# entry price を基準に、pip 単位で SL/TP を変更
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### Lot size を計算する

```python
# risk に基づく lot size
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"リスク2%、SL 20 pip の場合の lot size: {lots:.2f}")

# 計算した値を注文に使う
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ error の処理

PyMT4 は **Python exception** で失敗を通知します（MT5 のように `returned_code` を確認する必要はありません）。注文 helper は成功すると **ticket 番号**を返します。

- `MT4Account` は server error の場合に `ApiExceptionMT4` を送出します。また、
  接続前に method を呼び出すと `ConnectExceptionMT4` を送出します。
- `MT4Sugar` は `MT4Error` の subclass（`OrderRejected`、`ModifyRejected`、
  `ConnectivityError`、`RateLimitExceeded`）を送出します。

### 推奨 pattern

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] 注文を開始しました: #{ticket}")
except OrderRejected as e:
    print(f"[X] 注文が拒否されました: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] エラー: {e}")
```

## 📝 ドキュメント

- [MT4Account APIリファレンス](../MT4Account/MT4Account.Master.Overview.md) - low-level API (18 core methods)
- [MT4Serviceの概要](../MT4Service/MT4Service.Overview.md) - typed facade + trade helpers
- [MT4Sugarリファレンス](../MT4Sugar/MT4Sugar.Master.Overview.md) - high-level Sugar API (~60 methods)
- [ENUMS Usage Reference](ENUMS_USAGE_REFERENCE.md) - all ENUMs in one place
- [リターンコード一覧](RETURN_CODES_REFERENCE.md) - error / return codes

## 🔑 設定方法

### settings.json

`examples/0_common/settings.json` を編集します。

```json
{
  "user": 591129415,
  "password": "YourPassword",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

### 環境変数で上書きする

`examples/0_common/demo_helpers.py`では、次の環境変数を設定するとfile内の値を上書きできます。JSON を編集せずに CI 環境や接続先 server を切り替えたいときに便利です。

```bash
# Linux / macOS
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell で実行
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## ヒント

1. **簡単な例から始める** — example の comment は一度に1つずつ外します。
2. **Sugar API を使う** — low-level call より `buy_market(..., sl_pips=, tp_pips=)` と `calc_lot_by_risk()` が手軽です。
3. **exception を処理する** — 取引 call を `try/except` で囲みます。
4. **demo でテストする** — まず demo 口座に接続していることを確認します。
5. **ドキュメントを読む** — [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) で error code を確認します。
6. **async/await を使う** — method はすべて非同期です。
7. **type hint を活用する** — IDE の補完を利用します。
8. **example を確認する** — `examples/` folder に動作する例が一通りあります。

## よくある間違い

[X] **await を忘れる**
```python
q = sugar.last_quote("EURUSD")  # await を忘れないでください！
```

[+] **必ず await を使う**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **lots を位置引数で渡す**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots は keyword-only です！
```

[+] **lots を keyword argument として渡す**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **exception を処理しない**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # try/except がありません！
```

[+] **exception を必ず処理する**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"注文を開始しました: #{ticket}")
except Exception as e:
    print(f"エラー: {e}")
```

## 困ったときは

- **protobuf type**：`package/MetaRpcMT4/` folder で protobuf 定義を確認
- **error code**：[RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) を参照
- **example**：動作例は `examples/` folder を確認
- **API documentation**：API Reference section を参照

## 例：sandbox function 全体

これは `examples/5_usercode/17_usercode.py` にある `run_user_code(account, service, sugar)` の実装例です。接続はすでに済んでいるため、logic を追加するだけです。

```python
async def run_user_code(account, service, sugar):
    """sandbox の実行関数。`account`、`service`、`sugar` は接続済みです。"""

    # 口座 state
    try:
        summary = await service.account_summary()
        print(f"残高: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"残高の取得に失敗しました: {e}")
        return

    # risk に基づく lot size（SL 50 pip で risk 1%）
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"ロット数の計算に失敗しました: {e}")
        return

    # pip 単位の SL/TP を指定して成行注文を開始
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] {lots:.2f} lot の注文を開始しました: #{ticket}")
    except Exception as e:
        print(f"注文エラー: {e}")
        return

    print("strategyの実行が完了しました！")
```

**それでは、取引 code を試してみましょう。**
