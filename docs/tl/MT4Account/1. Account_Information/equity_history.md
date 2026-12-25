# Kurba ng Equity

> Time series ng mga punto ng balance/equity na may tumatakbong drawdown — ang equity curve mo, handa nang i-chart o i-export.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.equity_history(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **Payload:** `EquityHistoryData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Kronolohikal na listahan ng mga punto, bawat isa ay may balance, equity, tumatakbong drawdown, at cash flow sa sandaling iyon.
* **Bakit mo ito kailangan.** Para i-plot ang equity curve, sukatin ang maximum drawdown, o i-export ang performance sa spreadsheet.
* **Kailan gagamitin.** Reporting, charting, pagsusuri ng drawdown.

---

## 🎯 Layunin

* Balance at equity sa paglipas ng oras (ang curve)
* Tumatakbong drawdown ng balance/equity (pera at %)
* Realized / unrealized P/L at cash flow bawat punto
* Pakainin ang mga chart, CSV export, at risk report

---

## Lagda ng method

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // ISO-8601 simula; empty = buong history
  string from_utc = 2;          // ISO-8601 simula sa UTC
  bool exclude_same_bars = 3;   // pagsamahin ang magkakasunod na magkaparehong punto
}
```

**Payload message:**

```protobuf
message EquityHistoryData {
  repeated EquityPointData points = 1;
}

message EquityPointData {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double balance = 3;
  double equity = 4;
  double balance_drawdown_raw = 5;
  double balance_drawdown_relative = 6;   // porsyento
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // porsyento
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // deposit/withdrawal sa puntong ito
}
```

---

## 🔽 Input

| Parameter | Type | Deskripsyon |
|-----------|------|-------------|
| `from_time` | datetime, opsyonal | Simula ng window; ise-serialize sa ISO-8601 string. Alisin para sa buong history. |
| `exclude_same_bars` | bool, opsyonal | Pagsamahin ang magkakasunod na magkaparehong punto para paliitin ang payload. |
| `deadline` | datetime, opsyonal | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, opsyonal | Itakda para i-abort ang request. |

---

## ⬆️ Output — `EquityHistoryData`

| Field | Python Type | Deskripsyon |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | Mga punto ng equity curve, ayon sa pagkakasunod ng oras |

Bawat `EquityPointData`:

| Field | Python Type | Deskripsyon |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | Timestamp ng punto (server / UTC) |
| `balance` | `float` | Balance sa puntong ito |
| `equity` | `float` | Equity sa puntong ito |
| `balance_drawdown_raw` / `_relative` | `float` | Drawdown ng balance (pera / %) |
| `equity_drawdown_raw` / `_relative` | `float` | Drawdown ng equity (pera / %) |
| `realized_pl` | `float` | Realized P/L hanggang sa puntong ito |
| `unrealized_pl` | `float` | Floating P/L sa puntong ito |
| `cash_flow` | `float` | Deposit/withdrawal na inilapat sa puntong ito |

---

## 🧩 Mga Tala at Tip

* **Paunang nakalkula ang mga drawdown.** Hindi mo kailangang kunin mismo ang tumatakbong peak — ang `equity_drawdown_relative` ay ang % na mas mababa sa high-water mark sa bawat punto.
* **Hinihiwalay ng `cash_flow` ang deposit sa trading.** Ang pagtalon ng `balance` na may katugmang `cash_flow` ay deposit/withdrawal, hindi trade — ibukod ito kapag sinusukat ang performance ng trading.
* **Maaaring malaki ang payload na ito.** Maraming punto ang matagal nang account; ipasa ang `from_time` para saklawin ang window at/o `exclude_same_bars=True` para alisin ang mga flat na bahagi.
* **Protobuf Timestamp ang mga timestamp** — i-convert gamit ang `.ToDatetime()`.
* **Kasama ng [trade_stats](trade_stats.md).** Gamitin ang `trade_stats` para sa mga headline ratio at ang `equity_history` para sa curve, o ang [trade_stats_equity_history](trade_stats_equity_history.md) para kunin ang dalawa nang sabay.

---

## 🔗 Mga Halimbawa ng Paggamit

### 1) I-export ang curve sa CSV

Ilabas ang equity curve para ma-chart mo ito sa spreadsheet o notebook.

```python
import csv

async def export_equity_csv(account, path: str = "equity.csv"):
    data = await account.equity_history(exclude_same_bars=True)
    with open(path, "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["time_utc", "balance", "equity", "equity_dd_%"])
        for p in data.points:
            w.writerow([p.time_utc.ToDatetime().isoformat(),
                        f"{p.balance:.2f}", f"{p.equity:.2f}",
                        f"{p.equity_drawdown_relative:.2f}"])
    print(f"naisulat ang {len(data.points)} punto -> {path}")
```

### 2) Maximum drawdown mula sa curve

Hanapin ang pinakamalalim na equity drawdown at kung kailan ito nangyari.

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("walang equity history")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"Max equity drawdown: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}) noong {when:%Y-%m-%d %H:%M} UTC")
```

### 3) Resulta ng trading lang (alisin ang deposit)

Ihiwalay ang performance ng trading mula sa deposit/withdrawal gamit ang `cash_flow`.

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"balance {start:,.2f} -> {end:,.2f} | deposit/withdrawal {net_cash:+,.2f} "
          f"| trading P/L {trading:+,.2f}")
    return trading
```

---

## ⚠️ Mga Dapat Bantayan

* **Malalaking payload.** Maaaring malaki ang buong history — saklawin gamit ang `from_time` at/o `exclude_same_bars=True`; mag-print ng bilang sa halip na bawat punto.
* **Binabaluktot ng deposit ang raw na delta ng balance.** Gamitin ang `cash_flow` para ihiwalay ang trading P/L mula sa funding ng account.
* **Walang laman ang history.** Ang bagong account ay nagbabalik ng empty na listahan ng `points` — maglagay ng guard bago i-index ang `points[0]` / `points[-1]`.

---

## 🧪 Mga Mungkahi sa Pagsubok

* **Matagumpay na landas (demo na may history).** Hindi empty ang `points` at nakaayos ayon sa oras; `equity_drawdown_relative >= 0` sa bawat punto.
* **`exclude_same_bars`.** Ang collapsed na tawag ay hindi nagbabalik ng mas maraming punto kaysa sa buong tawag.
* **Windowing.** Ang kamakailang `from_time` ay nagbabalik ng mas kaunting punto kaysa sa buong history.

---

## 📚 Tingnan din

* [Buod ng Account](account_summary.md)
* [Istatistika ng Trade](trade_stats.md)
* [Extrema ng Unrealized P/L](trade_unrealized_pl.md)
* [Stats + Equity + Mga Trade](trade_stats_equity_history.md)

* **Bumalik sa:** [Impormasyon ng Account — Pangkalahatang-ideya](Account_Information.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
