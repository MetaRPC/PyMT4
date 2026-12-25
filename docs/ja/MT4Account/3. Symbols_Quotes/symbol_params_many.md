# シンボルパラメーター

> 小数桁数、ロット制限、ストップレベル、tick value、取引モードなど、1つまたはすべてのシンボルに適用される取引条件を取得します。

**API 情報：**

* **low-level API：** `MT4Account.symbol_params_many(...)` (`package/MetaRpcMT4/mt4_account.py` で定義)
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **Payload:** `SymbolParamsManyData`

## 💬 要点

* **概要：** シンボルごとの取引仕様です。注文のロット数や価格を計算・丸め・検証するために必要な値を取得できます。
* **利用する理由：** ロット数と価格を正規化し、broker が定める最小ストップ距離を守り、1 pipあたりの金額を計算できます。
* **利用するタイミング：** ロット数を決めたり注文を送信したりする前に取得します。結果をcacheし、必要に応じて更新してください。

---

## 🎯 取得できる情報

* lot size の最小値、最大値、刻み幅、上限
* Digits と Point（価格の精度）
* Stops level と freeze level（SL/TPの最小距離）
* tick value、tick size、contract size（P/L の計算に使用）
* 取引モード、約定方式、証拠金計算方式
* Swap、証拠金、base / profit / margin 通貨

---

## メソッドシグネチャ

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // 1つの symbol を指定します。省略または空文字の場合は全 symbol が対象です。
}
```

**Payload message：**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo` には67個の field があります。ここでは、取引でよく使う field を紹介します。

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `symbol_name` | str, optional | 1つのシンボルに絞る場合に指定します。省略すると全シンボルが対象です。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline です。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `SymbolParamsManyData`

`symbol_infos` は `SymbolParamsManyInfo` の list です。主な field を示します（field 名の大文字 / 小文字はそのまま使ってください）。

**識別情報と精度**

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `SymbolName` | `str` | シンボル名 |
| `Digits` | `int` | 価格の小数桁数 |
| `Point` | `float` | Point の値（例：0.00001） |
| `SymDescription` | `str` | シンボルの説明 |
| `Path` | `str` | Market Watch 上のカテゴリーパス |

**取引量（lots）**

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | 1注文あたりの最小 / 最大 lot size |
| `VolumeStep` | `float` | ロット数の刻み幅 |
| `VolumeLimit` | `float` | シンボルごとの合計取引量上限（0 は上限なし） |

**取引ルール**

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | 価格からSL / TP までに必要な最小距離（points） |
| `TradeFreezeLevel` | `int` | 現在価格付近で変更が制限される範囲（points） |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | 許可される取引（全取引／買いのみなど） |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 約定方式 |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | 証拠金の計算方式 |

**P/L とコストの計算**

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | 1 lot あたりの tick value |
| `TradeTickSize` | `float` | 1 tick あたりの価格変動幅 |
| `TradeContractSize` | `float` | 1 lot あたりの数量 |
| `SwapLong` / `SwapShort` | `float` | swap rate |
| `MarginInitial` | `float` | 1 lot あたりの必要証拠金 |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | シンボルの各通貨 |

利便性のため、価格（`Bid`、`BidHigh`、`BidLow`、`AskHigh`、`AskLow`、`SessionOpen`、`SessionClose`など）も含まれます。

---

## 🧱 関連enum（proto定義）

### `SP_ENUM_SYMBOL_TRADE_MODE` — field `TradeMode`

| Constant | Value | 意味 |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | 取引不可 |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | 買いのみ |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | 売りのみ |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | 決済のみ |
| `SYMBOL_TRADE_MODE_FULL` | 4 | 制限なし |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — field `TradeExeMode`

| Constant | Value | 意味 |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | request execution |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | instant execution |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | market execution |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | exchange execution |

### `SP_ENUM_TRADE_CALC_MODE` — field `TradeCalcMode`

| Constant | Value | 意味 |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | Forexの証拠金計算 |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | Futuresの証拠金計算 |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | CFDの証拠金計算 |

> `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL`などで参照します。

---

## 🧩 補足とヒント

* **field 名は PascalCase です。** 多くのfieldは`Digits`、`Point`、`VolumeMin`、`TradeMode`のように大文字で始まります。APIの他の箇所で使われるsnake_caseとは異なります。
* **Stops level の単位は pip ではなく point です。** `TradeStopsLevel`はSL / TP に必要な最小距離を point で表します。`Point`を使って価格差に換算してください（5桁表示のsymbolでは通常1 pip = 10 pointsです）。
* **価格と lot size の正規化に使います。** `VolumeMin`／`VolumeMax`／`VolumeStep`でロット数を、`Digits`／`Point`で価格を丸めます。MT4Sugar の `normalize_lot` と `normalize_price`もこれらの値を使います。
* **1つまたはすべての symbol を指定できます。** 1つだけ取得する場合は`symbol_name`を渡します。省略すると全シンボルが返ります（データ量が大きくなる場合があります）。
* **結果をcacheできます。** 日中に値が変わることはあまりありません。一度取得して再利用し、定期的に更新してください。

---

## 🔗 使用例

### 1）brokerのルールに合わせてロット数を丸める

希望する取引量を、正しい刻み幅で`[min, max]`の範囲に収めます。

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2）SLは価格から十分離れていますか？

注文を送る前に、SLまでの距離が`TradeStopsLevel`を満たすか確認します。

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SLが近すぎます: {sl_distance_price:.5f} < 最小距離 {min_distance:.5f}")
        return False
    return True
```

### 3）1 lotあたりの1 pipの金額

リスクに応じたロット数を決めるため、1 pip分のP/Lを計算します。

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # 3桁 / 5桁表示の symbol では 1 pip = 10 points。それ以外は 1 point
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: 1 pipあたり約{value:.2f} {info.CurrencyProfit}（{lots} lot）")
    return value
```

---

## ⚠️ 注意点

* **PascalCaseでありsnake_caseではありません。** `info.volume_min`ではなく`info.VolumeMin`を使います。誤ると`AttributeError`になります。
* **pointとpipを混同しないでください。** `TradeStopsLevel`、`TradeFreezeLevel`、`Point`はpoint単位です。pip単位のSL/TPと比較する前に換算してください。
* **`TradeStopsLevel`が0の場合もあります。** brokerによっては最小距離なしとして0を返します。その場合も、価格を`Digits`に合わせて正規化してください。
* **すべての symbol を取得する場合は data 量に注意してください。** `symbol_name`を省略すると全シンボルが返ります。必要なシンボルが決まっている場合は指定してください。

---

## 🧪 確認項目

* **単一 symbol：** `symbol_params_many("EURUSD").symbol_infos` に1件含まれ、`SymbolName == "EURUSD"` となること。
* **正規化：** `normalize_lot(..., 0.0234)` の戻り値が `VolumeStep` の倍数で、`[VolumeMin, VolumeMax]` の範囲内にあること。
* **全シンボル：** `symbol_name` を省略すると複数の要素が返り、それぞれの `Digits` と `VolumeStep` が正の値であること。

---

## 📚 関連項目

* [Tick Value & Size](tick_value_with_size.md)
* [Symbols](symbols.md)
* [Quote](quote.md)

* **戻る：** [Symbols & Quotes — Overview](Symbols_Quotes.Overview.md) · [MT4Account — Master Overview](../MT4Account.Master.Overview.md)
