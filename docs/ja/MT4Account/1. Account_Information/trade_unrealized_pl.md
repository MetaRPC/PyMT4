# 未実現 P/L の最大値と最小値

> 未決済注文ごとに、これまでの**含み損益の最大値と最小値**を時刻とともに取得します。MFE / MAE の分析に使う data です。

**API 情報：**

* **low-level API：** `MT4Account.trade_unrealized_pl(...)`（定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **Payload:** `TradeUnrealizedPLData`

## 💬 要点

* **概要：** 未決済注文ごとに、開始後の含み損益の最大値（`max_unrealized_pl`）と最小値（`min_unrealized_pl`）を、それぞれの発生時刻とともに返します。
* **利点：** MFE / MAE を分析し、決済前にどれだけ有利に動いたか、回復するまでにどれだけ不利な方向へ動いたかを確認できます。
* **用途：** 実際の値動きを参考に、stop-loss / take-profit の位置や trailing logic を調整します。

---

## 🎯 目的

* 未決済注文ごとの最高 profit（MFE）を確認
* 各注文が耐えた最大 drawdown（MAE）を確認
* 最高 / 最低値の timestamp（server と UTC）を取得
* data に基づいて SL/TP と trailing を判断

---

## method の形式

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**request message：**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // ISO-8601 の開始日時。空の場合は全履歴
  string from_utc = 2;   // UTC の ISO-8601 開始日時
}
```

**payload message：**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // 最高 profit に達した時刻
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — 最大 floating P/L
  Timestamp min_unrealized_time = 6;      // 最大損失に達した時刻
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — 最小 floating P/L
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `from_time` | datetime, optional | 取得期間の開始日時。ISO-8601 string に変換されます。省略すると全履歴を取得します。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request を中止します。 |

---

## ⬆️ 出力 — `TradeUnrealizedPLData`

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | 注文ごとの値動きの記録 |

各 `TradeUnrealizedExtremaData`：

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `ticket` | `int` | 注文 ticket |
| `symbol` | `str` | symbol 名 |
| `max_unrealized_pl` | `float` | **MFE** — 到達した最大 floating P/L |
| `max_unrealized_time` / `_utc` | `datetime` | MFE の発生時刻（server / UTC） |
| `min_unrealized_pl` | `float` | **MAE** — 到達した最小 floating P/L |
| `min_unrealized_time` / `_utc` | `datetime` | MAE の発生時刻（server / UTC） |

---

## 🧩 補足とヒント

* **MFE と MAE。** `max_unrealized_pl` は取引がどれだけ有利になったか（Maximum Favorable Excursion）、`min_unrealized_pl` はどれだけ不利になったか（Maximum Adverse Excursion）を表します。どちらも注文が未決済だった間の *floating* 値で、実現損益ではありません。
* **stop の幅を調整する際に役立ちます。** 利益が出た取引でも、MFE に達する前に MAE が −15 pip まで下がることが多いなら、−10 pip の stop は狭すぎた可能性があります。MFE が実際の決済時の利益を大きく上回る場合は、TP の設定によって利益を取り逃しているかもしれません。
* **正負の値に注意してください。** `max_unrealized_pl` は通常 ≥ 0、`min_unrealized_pl` は通常 ≤ 0 ですが、一度も含み益にならなかった取引では MFE も負になることがあります。常に正の値とは限りません。
* **timestamp の型は protobuf Timestamp です。** `.ToDatetime()` で datetime に変換します。
* **`from_time` で対象期間を指定します。** 省略すると、取得できる全期間が対象になります。

---

## 🔗 使用例

### 1）MFE / MAE の一覧を表示

各注文について、有利方向と不利方向への最大変動幅を表示します。

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'ticket':>10} {'symbol':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2）stop の幅が狭すぎなかったか確認

一時的に含み損になった後で利益が出た取引を探します。MAE を見れば、必要だった stop の幅を判断する手がかりになります。

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # 損失が大きい順
    print(f"{len(deep)}件の注文で、含み損が {threshold:.2f} を下回りました:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f}（発生時刻: {when:%Y-%m-%d %H:%M}）")
```

### 3）利益を取り逃していないか確認

大きな含み益に達した注文を抽出します。trailing stop や早めの TP によって、より多くの利益を確保できた可能性がある取引を探します。

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: peaked at {e.max_unrealized_pl:.2f} "
                  f"（最小値 {e.min_unrealized_pl:.2f}）— exit / trailing の設定を見直してください")
```

---

## ⚠️ 注意点

* **対象は未決済注文のみです。** これらの値は、現在未決済の注文がここまでに経験した値動きを表します。決済済み取引については [orders_history](../2. Orders_History/orders_history.md) または [trade_stats](trade_stats.md) を参照してください。
* **実現損益ではなく含み損益です。** MFE が高くても、その利益を確定できたとは限りません。利益を取り逃していないか確認するのはこのためです。
* **未決済注文がなければ空です。** `extrema` は空の list になるため、0件の場合も処理してください。

---

## 🧪 確認項目

* **未決済注文がある場合。** `extrema` が空でなく、各 item で `max_unrealized_pl >= min_unrealized_pl` となること。
* **未決済注文がない口座。** error にならず、空の `extrema` list が返ること。
* **timestamp の妥当性。** `min_unrealized_time` / `max_unrealized_time` を datetime に変換した値が、注文の開始時刻より後であること。

---

## 📚 関連項目

* [口座サマリー](account_summary.md)
* [取引統計](trade_stats.md)
* [Equity curve](equity_history.md)
* [統計・equity・取引の一括取得](trade_stats_equity_history.md)

* **戻る：** [口座情報 — 概要](Account_Information.Overview.md) · [MT4Account — 全体 overview](../MT4Account.Master.Overview.md)
