# tick value と tick size

> symbol ごとの tick value、tick size、contract size を取得します。P/L の計算や risk に応じた lot size の決定に使います。

**API 情報：**

* **low-level API：** `MT4Account.tick_value_with_size(...)`（定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **Payload:** `TickValueWithSizeData`

## 💬 要点

* **概要：** 指定した各 symbol について、1 tick あたりの金額、価格変動幅、contract size（1 lot あたりの数量）を取得します。
* **利用する理由：** pip を金額に換算し、1 pip あたりの金額や P/L を見積もったり、risk に応じた lot size を計算したりできます。
* **利用するタイミング：** 金額または割合で risk を指定して lot size を計算するときや、価格変動による損益を評価するときに使います。

---

## 🎯 取得できる情報

* tick value（1 lot あたり、1 tick 分の金額）
* tick size（1 tick あたりの価格変動幅）
* contract size（1 lot あたりの数量）
* lot size の計算に必要な値だけを返す軽量な response

---

## method の形式

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**request message：**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**payload message：**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // 1 lot あたりの 1 tick の金額
  double TradeTickSize = 4;       // 1 tick あたりの価格変動幅
  double TradeContractSize = 5;   // 1 lot あたりの数量
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | 取得対象のシンボル（例：`["EURUSD", "XAUUSD"]`）。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline です。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `TickValueWithSizeData`

`infos` は `SymbolTickValueWithSizeInfo` の list です。

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `symbolName` | `str` | シンボル名（camelCase） |
| `TradeTickValue` | `float` | 1 lot あたりの 1 tick の金額（口座の deposit currency） |
| `TradeTickSize` | `float` | 1 tick あたりの価格変動幅 |
| `TradeContractSize` | `float` | 1 lot あたりの数量 |
| `index` | `int` | request 内での位置 |

---

## 🧩 補足とヒント

* **ロット計算に必要な情報だけを取得できます。** [`symbol_params_many`](symbol_params_many.md) の一部に相当します。複数 symbol について tick と contract の値だけ必要な場合に使ってください。
* **1 pip あたりの金額** = `TradeTickValue × (pip_size / TradeTickSize)`です。FX で3桁 / 5桁表示の場合、`pip_size` は 10 × point です（`Point` と `Digits` は [`symbol_params_many`](symbol_params_many.md) から取得します）。
* **field 名の大文字 / 小文字に注意してください。** `symbolName` は camelCase、`TradeTickValue`／`TradeTickSize`／`TradeContractSize` は PascalCase です。
* **値は口座の deposit currency で、1 lot あたりです。** 実際の lot 数を掛けてください。
* **MT4Sugarでも利用されます。** `calc_lot_by_risk` と `calc_cash_risk` はこの情報を使います。

---

## 🔗 使用例

### 1）複数 symbol の tick value を取得

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} tick value={i.TradeTickValue:.5f} "
              f"tick size={i.TradeTickSize:.5f} contract size={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2）1 pip あたりの金額を計算

symbol の pip size を使い、tick value を1 pip あたりの金額に換算します。

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: 1 pip あたり {value:.2f}（{lots} lot）")
    return value
```

### 3）risk に応じた lot size を計算

SL に達した場合の損失が指定した金額になるよう、lot size を決めます。

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # 1 lot あたりの 1 pip 分
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # broker の volume step に合わせて丸める
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"リスク{risk_amount:.2f}、SL {sl_pips} pip → {lots:.2f} lot")
    return round(lots, 2)
```

---

## ⚠️ 注意点

* **field 名の大文字 / 小文字を正確に指定してください。** `symbolName` は camelCase、`TradeTickValue` は PascalCase です。
* **値は1 lot あたりです。** 実際のロット数に合わせて換算してください。
* **pip と tick は別の単位です。** シンボルのpip size（[`symbol_params_many`](symbol_params_many.md) の `Point` / `Digits`）を使って換算してください。
* **deposit currency で返されます。** `TradeTickValue` はすでに口座通貨に換算されています。追加のFX換算は不要です。

---

## 🧪 確認項目

* **既知のシンボル：** USD 口座の EURUSD で tick size が 0.00001 の場合、1 lot あたりの `TradeTickValue` は約1.0です。
* **複数 symbol：** 3つの symbol を request すると、最大3件の `infos` が返ります。`symbolName` で各結果を照合してください。
* **lot size 計算の目安：** EURUSD で `lot_for_risk(risk_amount=50, sl_pips=50)` を実行すると、約0.10 lot（1 pip あたり約$1）が目安です。実際の tick value に応じて調整してください。

---

## 📚 関連項目

* [symbol parameter](symbol_params_many.md)
* [symbol 一覧](symbols.md)
* [口座サマリー](../1. Account_Information/account_summary.md)

* **戻る：** [symbol と quote — 概要](Symbols_Quotes.Overview.md) · [MT4Account — Master Overview](../MT4Account.Master.Overview.md)
