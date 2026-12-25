# Stats + Equity + Mga Trade

> Istatistika, ang equity curve, **at** ang listahan ng trade — lahat ng kailangan ng performance report, sa iisang round-trip.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.trade_stats_equity_history(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **Payload:** `StatsWithChartsData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Pinagsamang payload: ang parehong `StatsData` gaya ng [trade_stats](trade_stats.md), ang equity `charts` (parehong mga punto gaya ng [equity_history](equity_history.md)), kasama ang listahan ng closed at open trade.
* **Bakit mo ito kailangan.** Bumuo ng buong ulat (mga numero + curve + trades) nang walang tatlong magkakahiwalay na tawag.
* **Kailan gagamitin.** Mga screen ng report/export kung saan gusto mong consistent ang lahat at sa iisang kuha.

---

## 🎯 Layunin

* Mga headline na istatistika (`stats`)
* Mga punto ng equity curve (`charts`)
* Closed trades (`trades`) at kasalukuyang open trades (`open_trades`)
* Isang round-trip para sa kumpletong ulat

---

## Lagda ng method

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // ISO-8601 simula; empty = buong history
  string from_utc = 2;          // ISO-8601 simula sa UTC
  bool exclude_same_bars = 3;   // pagsamahin ang magkakasunod na magkaparehong equity point
}
```

**Payload message:**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // tingnan ang trade_stats
  repeated EquityPointData charts = 2;         // tingnan ang equity_history
  repeated TradeHistoryItemData trades = 3;    // closed trades
  repeated TradeHistoryItemData open_trades = 4;
}

message TradeHistoryItemData {
  int64 ticket = 1;
  string symbol = 2;
  bool is_buy = 3;
  double lots = 4;
  double open_price = 5;
  double close_price = 6;
  Timestamp open_time = 7;
  Timestamp open_time_utc = 8;
  Timestamp close_time = 9;
  Timestamp close_time_utc = 10;
  double profit = 11;
  double commission = 12;
  double swap = 13;
  string comment = 14;
}
```

---

## 🔽 Input

| Parameter | Type | Deskripsyon |
|-----------|------|-------------|
| `from_time` | datetime, opsyonal | Simula ng window; ise-serialize sa ISO-8601 string. Alisin para sa buong history. |
| `exclude_same_bars` | bool, opsyonal | Pagsamahin ang magkakasunod na magkaparehong equity point para paliitin ang `charts`. |
| `deadline` | datetime, opsyonal | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, opsyonal | Itakda para i-abort ang request. |

---

## ⬆️ Output — `StatsWithChartsData`

| Field | Python Type | Deskripsyon |
|-------|-------------|-------------|
| `stats` | `StatsData` | Mga headline na istatistika — tingnan ang [trade_stats](trade_stats.md) |
| `charts` | `list[EquityPointData]` | Mga punto ng equity curve — tingnan ang [equity_history](equity_history.md) |
| `trades` | `list[TradeHistoryItemData]` | Closed trades |
| `open_trades` | `list[TradeHistoryItemData]` | Kasalukuyang open trades |

Bawat `TradeHistoryItemData`:

| Field | Python Type | Deskripsyon |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket ng trade |
| `symbol` | `str` | Symbol |
| `is_buy` | `bool` | True = buy, False = sell |
| `lots` | `float` | Volume |
| `open_price` / `close_price` | `float` | Presyo ng entry / exit |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | Oras ng entry / exit |
| `profit` | `float` | Profit ng trade (hindi kasama ang commission/swap) |
| `commission` / `swap` | `float` | Mga gastos |
| `comment` | `str` | Comment ng order |

---

## 🧩 Mga Tala at Tip

* **Isang tawag, tatlong view.** Ang `stats` ang buod, ang `charts` ang curve, ang `trades`/`open_trades` ang raw na row — nananatiling consistent ang lahat dahil iisang snapshot ito.
* **Netong resulta bawat trade** ay `profit + commission + swap` (karaniwang negative ang commission at swap). Huwag kalimutan ang mga gastos kapag nagtutuos.
* **Ang `is_buy` ang side** — walang hiwalay na order-type enum dito; `True` = long, `False` = short.
* **Maaaring malaki.** Lumalaki ang `charts` at `trades` kasabay ng edad ng account — saklawin gamit ang `from_time` at `exclude_same_bars=True` para sa curve.
* **Mas mainam ito kaysa tatlong tawag** kapag kailangan mo ang tatlo nang sabay; gamitin ang indibidwal na method kapag isa lang ang kailangan mo.

---

## 🔗 Mga Halimbawa ng Paggamit

### 1) Buong ulat sa isang round-trip

Kunin ang lahat at mag-print ng compact na header ng ulat.

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── Ulat ───────────────────────────────────")
    print(f" Profit factor : {s.profit_factor:.2f}")
    print(f" Trades        : {s.trades}  (bukas ngayon: {len(r.open_trades)})")
    print(f" Growth        : {s.growth_percent:+.2f}%")
    print(f" Equity points : {len(r.charts)}")
    print(f" Closed trades : {len(r.trades)}")
```

### 2) Talahanayan ng kamakailang closed trades

Ipakita ang huling ilang closed trade kasama ang side, laki, at netong resulta.

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'Ticket':>10} {'Sym':<8} {'Side':<5} {'Lots':>6} {'Net':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) Open exposure ngayon

Ibuod ang kasalukuyang open trades (bilang, lots, floating P/L) diretso mula sa `open_trades`.

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"open trades: {len(r.open_trades)} | lots: {lots:.2f} | floating: {floating:+.2f}")
```

---

## ⚠️ Mga Dapat Bantayan

* **Pinakamabigat na tawag sa grupo.** Ibinabalik nito ang stats + curve + bawat trade — saklawin ito (`from_time`, `exclude_same_bars`) at ibuod sa halip na ilabas ang lahat ng row.
* **Hiwalay ang mga gastos.** Hindi kasama sa `profit` ang `commission` at `swap`; idagdag ang mga ito para sa tunay na neto.
* **Walang laman ang account.** Maaaring empty ang `trades`, `open_trades`, at `charts` — maglagay ng guard bago mag-index.

---

## 🧪 Mga Mungkahi sa Pagsubok

* **Matagumpay na landas (demo na may history).** Ang `stats.trades` ay katumbas ng `len(r.trades)` para sa parehong window; hindi empty ang `charts`.
* **Open vs closed.** Ang `len(open_trades)` ay tumutugma sa iniulat ng [opened_orders](../2. Orders_History/opened_orders.md).
* **Consistency.** Ang `stats` dito ay katumbas ng hiwalay na tawag sa [trade_stats](trade_stats.md) sa parehong `from_time`.

---

## 📚 Tingnan din

* [Buod ng Account](account_summary.md)
* [Istatistika ng Trade](trade_stats.md)
* [Extrema ng Unrealized P/L](trade_unrealized_pl.md)
* [Kurba ng Equity](equity_history.md)

* **Bumalik sa:** [Impormasyon ng Account — Pangkalahatang-ideya](Account_Information.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
