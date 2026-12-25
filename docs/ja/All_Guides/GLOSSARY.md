# PyMT4 用語集

> PyMT4 固有の用語や概念をまとめた用語集です。PyMT4 の architecture、component、取引自動化に関する用語を説明します。

---

## 🏗️ Architecture に関する用語

### 3層 architecture

PyMT4 の基本設計で、3つの abstraction level から成ります。

- **Tier 1（MT4Account）：** MT4 terminal と low-level gRPC 通信を行います。
- **Tier 2（MT4Service）：** MT4Account を基盤にした型付き facade と、使いやすい取引 helper を提供します。
- **Tier 3（MT4Sugar）：** すぐに使える pattern を備えた high-level の簡潔な API です。

---

### MT4Account

**🔹 Tier 1 — low-level API**

gRPC protocol を通じて MT4 terminal に直接アクセスする基盤 layer です。

**主な特徴：**

- MT4 terminal への raw gRPC call
- `execute_with_reconnect` による自動再接続など、組み込みの接続回復機能
- protobuf の Request / Response object を使用
- 高い制御性を持つ一方、扱いは最も複雑
- **18個の主要 API method**（口座、注文、履歴、シンボル / quote、取引、streaming）に加え、接続と stream 用 helper を提供
- protobuf Data object を返す
- terminal session GUID（`terminalInstanceGuid`）による session 管理

**使う場面：** 細かな制御が必要な上級者、独自 integration や wrapper の開発。

**場所：** `package/MetaRpcMT4/mt4_account.py`（約1200行）

**ドキュメント：** [MT4Account APIリファレンス](../MT4Account/MT4Account.Master.Overview.md)

---

### MT4Service

**🔸 Tier 2 — 型付き facade**

proto の定型処理を減らし、method signature を分かりやすくする中間 layer です。

**主な特徴：**

- **MT4Account の18個の操作すべて**を1対1で wrapper（method 名も同じ：`account_summary`、`opened_orders`、`orders_history`、`order_send`、`quote` など）
- 便利な **取引 helper** を追加：`buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`、`close`、`close_by`、`close_partial`、`modify_sl_tp`
- 共通の注文 default を設定する `order_send_with_defaults` / `set_trade_defaults`
- `service.sugar` property から high-level layer にアクセス
- MT4Sugar の基盤となる middleware layer として機能

**使う場面：** Sugar より細かく制御したいが、MT4Account の定型処理は減らしたい独自 strategy の開発。

**場所：** `app/MT4Service.py`（約985行）

**ドキュメント：** [MT4Serviceの概要](../MT4Service/MT4Service.Overview.md)

---

### MT4Sugar

**🔺 Tier 3 — 便利な API**

よく使う取引操作向けの high-level API です。

**主な特徴：**

- async context manager に対応（`async with MT4Sugar(service) as sugar`）
- pip を基準にした helper（`sl_pips` / `tp_pips`、`pips_to_price`、`price_to_pips`）
- 使いやすい default（`set_defaults` / `with_defaults`）を備えた統一注文 API（`place_order`）
- 1行で実行できる操作と、background watcher
- 全体で type hint を使用
- **約60個の high-level method**
- 多くの用途で**最初に試すのに最適**な layer

**主な機能：**

- `buy_market(symbol, lots=...)` — 1行で成行注文を開始
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` — risk に基づいて lot size を自動計算
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` — pip 単位の SL/TP を指定して注文
- `set_trailing_stop(ticket, distance_pips=...)` — server 側のように trailing を実行
- `close_all(symbol=...)` — 複数注文を一括決済 / 緊急 exit

**使う場面：** 素早い開発、試作、シンプルな strategy、短い script。

**場所：** `app/MT4Sugar.py`（約2230行）

**ドキュメント：** [MT4Sugarリファレンス](../MT4Sugar/MT4Sugar.Master.Overview.md)

---

## 🧩 Python 固有の概念

### Async / await pattern
Python に組み込まれている非同期処理の仕組みです。

**PyMT4 の method はすべて async です。**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # account を作成して接続
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # すべての async 操作で 'await' を使用
    summary = await account.account_summary()
    print(f"残高: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# async function を実行
asyncio.run(main())
```

**async を使う理由：**

- gRPC call 中に I/O で処理を止めない
- 複数の操作を効率よく実行できる
- streaming data を効率よく処理できる
- network 操作で標準的な Python pattern

**ドキュメント：** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclass
構造化データを扱うための Python の仕組みです。

**Strategy layer では、型付き設定を簡潔に表すため `@dataclass` preset を使います。**
```python
from dataclasses import dataclass

@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True
    entry_price: float | None = None
    lots: float | None = None
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None

@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None
    be_plus_pips: float | None = None
```

> 口座 data（`account_summary`）は dataclass ではなく **protobuf object** として返ります。
> 型付き field に直接アクセスできます。

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**dataclass の利点：**

- IDE の補完に使える type hint
- dict key を使わず、attribute で値にアクセス
- `__repr__` と `__eq__` を自動生成

---

### Async generator
非同期に data を stream する Python の仕組みです。

**low-level streaming methodはasync generatorを返します。**
```python
# stream の戻り値は async generator
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # 必要な時点で loop を抜けられる
    if some_condition:
        break

# loop を抜けると自動で後処理
```

**重要なルール：**

- data の受信には `async for` を使います。
- `break` すると generator は自動で停止します。
- 手動で後処理する必要はありません。

**timeout を指定する例：**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("処理が timeout しました")
```

---

### 口座 state の取得
MT4Sugar は残高 / equity を property として**公開していません**。口座 state は `account_summary()`（Service または Account 経由）から取得します。この method は protobuf object を返します。

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

live price を取得するには、Sugar の quote helper を使います。

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # pip 単位の spread
```

---

### Context manager
resource の後処理を自動化する Python pattern です。

**MT4Sugar は `async with` に対応しています。**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)

service = MT4Service(account)

# context manager で sugar を使う
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# channel は手動でも閉じることを推奨
await account.channel.close()
```

**context manager を使う理由：**

- code の構成がすっきりする
- Python 標準の pattern
- resource の使用範囲が明確になる

**重要：channel の後処理は手動で行う**

`account.channel` は MT4 terminal への gRPC 接続です。`await account.channel.close()` を呼び出すと、次の処理を行えます。

- 継続中の gRPC 接続を閉じる
- network resource を解放する
- 接続の leak を防ぐ

**後処理を確実に行う推奨 pattern：**

```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )

    service = MT4Service(account)
    sugar = service.sugar

    # ここで処理を行う
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # 必ず後処理する
```

---

## 📦 技術用語

### Normalization
取引 parameter を broker の要件に合わせて調整することです。

**normalization の対象：**

- **volume（lot）：** broker の volume step（例：0.01）に合わせて丸めます。
- **price：** symbol の桁数 / tick size に合わせて丸めます（例：EURUSD は小数点以下5桁）。

**PyMT4 では、値を推測せずに済む明示的な helper を MT4Sugar が提供します。**

```python
# lot size を broker の volume step に合わせて丸める
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# price を symbol の桁数に合わせて丸める
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# symbol の point / pip size
point = await sugar.point("EURUSD")       # 例：0.00001（5桁 broker）
pip   = await sugar.pip_size("EURUSD")    # 例：0.0001
```

> `buy_market` / `buy_limit` などは lot と price を内部で normalization します。そのため、独自の計算を行う場合を除き、手動での normalization は不要です。

---

### Risk に基づく lot 計算
固定 lot size ではなく、口座で許容する risk に基づいて position size を計算します。

**method（MT4Sugar）：**

```python
# risk 率と pip 単位の SL 距離から lot size を計算
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# risk に基づいて計算した lot で注文
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# lot 数と SL 距離から金額ベースの risk を計算
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**用途：** すべての取引で一貫した risk 管理を行います。

---

### Point と pip の違い
**Point：** symbol の最小 price 変動幅（1 tick）です。

**Pip：** forex で使われる従来の単位（多くの pair で 0.0001）です。

**関係：**

- **5桁 broker：** 1 pip = 10 point（EURUSD：1.10000 → 1.10010 が 1 pip）
- **3桁 broker：** 1 pip = 10 point（USDJPY：110.000 → 110.010 が 1 pip）

**PyMT4 は pip を基準にします。** 手計算の代わりに helper で変換できます。

```python
# pip size / point size
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# pip と絶対 price 差を相互変換
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pip -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pip
```

---

### Pip 単位の注文
SL/TP を pip で指定して注文します（forex trader にとって馴染みのある方法です）。

**method（MT4Sugar）：**

```python
# pip 単位で SL/TP を指定した成行注文
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# pending order：絶対 price と pip 単位の SL/TP
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> pip 単位の parameter の代わりに、絶対値の `sl_price=` / `tp_price=` も指定できます。

---

### Trailing stop
価格が利益方向へ動くときに追従する動的な Stop Loss です。

**PyMT4 では、MT4Sugar が background trailing worker を実行します。**

```python
# trailing を開始：price から約20 pip 離れた位置に SL を保ち、5 pip 刻みで更新
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# 対象 ticket の trailing を停止
await sugar.unset_trailing_stop(ticket)
```

**用途：** trend のある市場で利益を確保します。

---

### Breakeven
risk をなくすため、Stop Loss を entry price またはそれを超える位置へ移動します。

**method（MT4Sugar）：**
```python
# entry price から breakeven price を計算（同期 helper — await は不要）
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# order の利益が十分に増えたら SL を自動で breakeven に移動
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# または SL を絶対 price に手動で変更
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### Hedging
反対方向の注文を開始し、現在の利益 / 損失水準を固定することです。

**実装例：**
```python
# メイン注文
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... 価格が不利な方向へ動いた後 ...

# hedge
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**警告：** すべての broker や規制で hedging が許可されているわけではありません。米国の broker では通常利用できません。

---

### Pending order
価格が指定した水準に達したとき、自動で実行される注文です。

**種類：**

- **BUY LIMIT：** 現在価格より低い価格で買う（押し目の後に上昇すると予想）
- **SELL LIMIT：** 現在価格より高い価格で売る（上昇の後に下落すると予想）
- **BUY STOP：** 現在価格より高い価格で買う（上方向への breakout を想定）
- **SELL STOP：** 現在価格より低い価格で売る（下方向への breakout を想定）

**method（MT4Sugar）：**
```python
# SL/TP を指定せずに Buy Limit
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# pip 単位で SL/TP を指定した Buy Limit
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# 絶対値の SL/TP を指定した Sell Stop
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# pending order をキャンセル（symbol / magic で絞り込み可能）
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 gRPC と protocol に関する用語

### gRPC
HTTP/2 を使う高性能な RPC（Remote Procedure Call）framework です。

**PyMT4 では：**

- MT4Account tier が MetaRPC gateway に gRPC request を送信
- すべての操作で Request / Response pattern を使用
- call を block しないために async / await を使用

**接続設定：**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)
```

**ドキュメント：** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers は、Google が開発した言語に依存しない data serialization format です。

**PyMT4 では：**

- MT4Account の全 method で protobuf Request / Response message を使用
- `MetaRpcMT4.mt4_term_api_*_pb2` module に生成
- 効率的な binary serialization と型安全な message structure

**例：**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ENUM 値は生成された pb2 module に定義されています
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account は protobuf Data object を返します。MT4Service と MT4Sugar は、通常必要な値を通常の Python 型（float、int、dict、int ticket）に取り出します。

---

### Return code と error
PyMT4 で取引失敗がどのように通知されるかを示します。

- server が error を返すと **MT4Account** は `ApiExceptionMT4` を送出します。接続前に method を呼ぶと `ConnectExceptionMT4` を送出します。
- **MT4Sugar** は構造化された詳細情報を持つ `MT4Error` の subclass（`OrderRejected`、`ModifyRejected`、`ConnectivityError`、`RateLimitExceeded`）を送出します。
- 注文 helper は成功時に **ticket 番号**（`int`）を返します。

**例：**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"取引に成功しました。Ticket: {ticket}")
except OrderRejected as e:
    print(f"注文が拒否されました: {e}")
except ApiExceptionMT4 as e:
    print(f"server error: {e}")
```

**ドキュメント：** [リターンコード一覧](RETURN_CODES_REFERENCE.md)

---

### 📡 Streaming pattern
リアルタイム data の stream です。

**low-level（MT4Account の async generator）：**
```python
# tick data を stream で受信
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # 後処理は自動

# 取引 event を stream で受信
async for ev in account.on_trade():
    print(f"Type: {ev.type}")

# 未決済注文の P&L 更新を stream で受信
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**high-level（MT4Sugar の callback watcher）：**
```python
# callback を登録すると watch id が返る
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... 後で ...
await sugar.unwatch(watch_id)
```

**timeout を指定（Python 3.11 以降）：**
```python
import asyncio

async with asyncio.timeout(60):  # 最大60秒
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**ドキュメント：** [gRPCストリーム管理](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ 取引に関する用語

### 基本用語

MT4 を使う前に理解しておきたい基本的な取引概念です。

| 用語 | 説明 | 例 / 詳細 |
|------|------|-----------|
| **Bid** | broker があなたから**買う**価格（あなたは Bid で**売る**） | EURUSD Bid：1.10000 |
| **Ask** | broker があなたに**売る**価格（あなたは Ask で**買う**） | EURUSD Ask：1.10002 |
| **Spread** | Ask と Bid の差（broker の手数料） | Ask 1.10002 − Bid 1.10000 = 2 pip の spread |
| **Long / Buy** | BUY order を開始（価格上昇時に利益） | EURUSD を1.10000で買い、1.10050で決済 = +50 pip |
| **Short / Sell** | SELL order を開始（価格下落時に利益） | EURUSD を1.10000で売り、1.09950で決済 = +50 pip |
| **Order** | 口座上の取引注文 — 成行または pending（MT4 の注文一覧は1つ） | EURUSD を1.10000で0.1 lot の BUY |
| **Market order** | 現在価格ですぐに実行される注文 | 現在の Ask で EURUSD を BUY |
| **Pending order** | 価格が指定水準に達すると自動で発動する注文 | 1.09950 の BUY LIMIT |
| **Lot / Volume** | position size（1 lot = 基準通貨100,000単位） | 0.01 lot = 1,000単位（micro lot） |
| **Stop Loss（SL）** | 損失を自動的に抑える決済価格 | 1.09950 の SL で損失を50 pip に制限 |
| **Take Profit（TP）** | 利益を自動的に確定する決済価格 | 1.10050 の TP で50 pip の利益を確定 |
| **Pip** | 標準的な価格変動単位（多くの forex pair で0.0001） | EURUSD：1.10000 → 1.10010 = 1 pip |
| **Point** | 最小の価格変動（1 tick） | 5桁 broker の場合：1 pip = 10 point |
| **Leverage** | broker から借りる資金（例：1:100） | 1:100 なら $1,000 の証拠金で $100,000 相当を取引 |
| **Margin** | 未決済注文の担保として確保される資金 | 1:100 で EURUSD を1 lot取引すると約 $1,000 の margin |
| **Free Margin** | 新規注文に利用できる資金 | Equity − Margin |
| **Balance** | 未決済注文を考慮しない口座資金 | 初回入金額 + 決済済み取引の P/L |
| **Equity** | 現在の口座価値（Balance ± floating P/L） | Balance $10,000 + floating $500 = Equity $10,500 |
| **Floating P/L** | 未決済注文の未確定損益 | 注文が現在 +$50（未決済） |
| **Margin Level** | Equity と Margin の比率（%） | Equity $10,500 / Margin $1,000 = 1050% |
| **Margin Call** | Margin Level が基準値を下回ったときの警告 | broker が Margin Level 100% で警告 |
| **Stop Out** | Margin Level が危険な水準まで下がったときの強制決済 | broker が Margin Level 約50%で注文を決済 |
| **Drawdown** | 残高 / equity の最高値からの下落幅 | 最高値 $11,000 → $10,000 = $1,000 の drawdown |
| **Slippage** | 想定価格と約定価格の差 | 1.10000 を要求し、1.10003 で約定 = 3 point の slippage |

**API 利用時に押さえておくこと：**

```python
# price
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# 口座 state
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# 未決済注文
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# 注文を決済
await sugar.close(buy_ticket)

# SL/TP を絶対 price で変更
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### Risk 額
Stop Loss に達した場合に失ってもよいと考える口座資金の額です。

**使用例：**

```python
# risk 2%、SL 50 pip の lot size を計算
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# risk に基づく lot で注文
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### Grid trading
現在価格の上下に、一定間隔で複数の pending order を配置する strategy です。

**仕組み：**

1. 現在価格より下に Buy Limit を配置（例：20 pip ごと）。
2. 現在価格より上に Sell Limit を配置（例：20 pip ごと）。
3. 価格が上下する間に注文が発動し、TP で決済されます。
4. 一定範囲内で価格が動く市場に向いています。

**実装例：**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Ask より下に Buy Limit
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Bid より上に Sell Limit
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> project にはすぐ使える `grid_dca` orchestrator が用意されています。Strategies のドキュメントを参照してください。

**警告：** volatility が高いと多数の注文が発動し、risk exposure が増えるおそれがあります。

---

### Scalping
小さな利益（5〜25 pip）を狙い、狭い stop（10〜20 pip）を設定する短期 strategy です。

**実装例：**
```python
# SL 10 pip、TP 15 pip で scalp
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### News trading（OCO straddle）
重要な news event の前に、price の両側へ stop order を置く方法です。

**実装例：**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pip

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... 片側の注文が発動したら、残った pending order を削除 ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> project にはすぐ使える `oco_straddle` orchestrator が用意されています。Strategies のドキュメントを参照してください。

**警告：** news 発表時の slippage によって、両方の注文が発動する可能性があります。

---

### Volume 制限
注文 size に対する broker の制限（最小 / 最大 / step）です。

**PyMT4 では、** `normalize_lot` が任意の値を broker の許容範囲と step に合わせます。

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02（step 0.01）
```

最小値 / 最大値 / step の raw data が必要な場合は、MT4Account の `symbol_params_many` から取得します。

---

## 🔑 設定に関する用語

### Settings file
example は `examples/0_common/settings.json` から接続設定を読み込みます。

```json
{
  "user": 12345678,
  "password": "YOUR_MT4_PASSWORD",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

`examples/0_common/demo_helpers.py` がこの file を読み込みます。また、設定されている場合は file の値を上書きする次の2つの環境変数にも対応します。

```bash
MRPC_API_KEY=mrpc_live_...        # api_key を上書き
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # grpc_server を上書き
```

**Python で読み込む：**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **実際の認証情報を commit しないでください。** repository に含まれる `settings.json` には placeholder が設定されています。`.terminal_id` は gitignore 対象です。

---

## Component 間で使う用語

### Batch operation
複数の注文に対してまとめて操作を実行します。

**method（MT4Sugar）：**
```python
# 未決済注文をすべて決済（条件で絞り込み可能）
await sugar.close_all()                    # すべて
await sugar.close_all(symbol="EURUSD")     # symbol で指定
await sugar.close_all(only_profit=True)    # 利益が出ている注文のみ

# pending order をキャンセル
await sugar.cancel_pendings(symbol="EURUSD")
```

**用途：** 緊急 exit、session 終了時の後処理、strategy の reset。

---

### 📝 履歴の検索
分析用に過去の注文を取得します。

**low-level（MT4Account）：**
```python
from datetime import datetime, timedelta, timezone
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

to_time = datetime.now(timezone.utc)
from_time = to_time - timedelta(days=30)

history = await account.orders_history(
    sort_mode=account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time=from_time,
    to_time=to_time,
    page_number=0,
    items_per_page=100,
)
```

**high-level（MT4Sugar）：**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**用途：** 成績の分析、取引 log の作成、strategy の検証。

---

### 学習用 project

PyMT4 の example と helper は、学習教材および API の使用例です。**本番向け取引 system ではありません。**

**利用時の考え方：**

- code と pattern を学ぶ ✅
- 自分の用途に合わせて変更する ✅
- demo 口座でテストする ✅
- 自分の strategy の template として使う ✅
- 変更せず実資金で使う ❌
- 本番相当の risk 管理を期待する ❌

**注意：** これらは学習用の example であり、本番環境で十分に検証された system ではありません。

---

## Python 固有の pattern

### Exception handling
API error を処理する Python の仕組みです。

**接続 / API exception：**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"接続に失敗しました: {e}")
except ApiExceptionMT4 as e:
    print(f"API error: {e}")
```

**取引操作の error（Sugar layer）：**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"注文を開始しました: ticket {ticket}")
except OrderRejected as e:
    print(f"注文が拒否されました: {e}")
except MT4Error as e:
    print(f"SDK error: {e}")
```

---

### Type hint
IDE の支援を向上させる Python の任意の static typing です。

**PyMT4 の code では type hint を使用しています。**
```python
from typing import Optional

async def buy_market(
    self,
    symbol: str | None = None,
    *,
    lots: float | None = None,
    sl_pips: float | None = None,
    tp_pips: float | None = None,
) -> int:
    """BUY 成行注文を開始します。ticket 番号を返します。"""
    ...
```

**利点：**

- IDE の補完
- static type check（mypy）
- 実行前に error を検出

---

### 🧱 Enum
protobuf の値に名前を付けた constant です。

**PyMT4 の enum は、生成された `mt4_term_api_*_pb2` module に定義されています。**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# order_send で使う注文操作
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# history の sort mode
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> Sugar layer では、enum を直接扱う場面はほとんどありません。`"buy"` / `"sell"`、pip 距離、price を渡すと、SDK が対応する enum 値に変換します。

**ドキュメント：** [enumの使い方](ENUMS_USAGE_REFERENCE.md)

---

## 関連項目

- **[MT4Account APIリファレンス](../MT4Account/MT4Account.Master.Overview.md)** — low-level API reference
- **[MT4Serviceの概要](../MT4Service/MT4Service.Overview.md)** — 型付き facade API
- **[MT4Sugarリファレンス](../MT4Sugar/MT4Sugar.Master.Overview.md)** — high-level Sugar API
- **[gRPCストリーム管理](GRPC_STREAM_MANAGEMENT.md)** — streaming subscription guide
- **[リターンコード一覧](RETURN_CODES_REFERENCE.md)** — return code reference
- **[User Code sandboxガイド](USERCODE_SANDBOX_GUIDE.md)** — 独自 code の書き方
- **[最初のプロジェクト](Your_First_Project.md)** — setup と quick start guide
- **[enumの使い方](ENUMS_USAGE_REFERENCE.md)** — 利用可能な enum 一覧
- **[Protobuf Inspectorガイド](PROTOBUF_INSPECTOR_GUIDE.md)** — protobuf type の確認

---

「安全に取引し、読みやすい code を書き、async function ではいつも適切に await できますように。」
