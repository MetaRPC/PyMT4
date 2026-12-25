# Istatistika ng Trade

> Pinagsama-samang istatistika ng trade — profit factor, panalo/talo, drawdown, expectancy, at breakdown bawat market, sa iisang tawag.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.trade_stats(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **Payload:** `StatsData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Buod ng performance ng trading mo: mga headline ratio, drawdown, at breakdown bawat market.
* **Bakit mo ito kailangan.** Ang mga numerong kailangan ng dashboard o lingguhang review — nang hindi mo kinukuwenta ang mga ito mula sa raw history.
* **Kailan gagamitin.** Reporting, pana-panahong pagsusuri ng performance, mga screen na "kumusta ang takbo ko?"

---

## 🎯 Layunin

* Profit factor, expectancy, Sharpe ratio, GHPR, Z-score
* Bilang at porsyento ng panalo/talo
* Drawdown ng balance at equity (absolute at relative)
* Breakdown bawat market (trades, lots, profit, win rate)
* Kabuuan ng account: deposit, withdrawal, growth %

---

## Lagda ng method

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message TradeStatsRequest {
  string from = 1;       // ISO-8601 simula; empty = buong history
  string from_utc = 2;   // ISO-8601 simula sa UTC
}
```

**Payload message (pinakamataas na antas):**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // open/araw/linggo/buwan/kabuuang profit
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // porsyento
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // porsyento
  repeated MarketTradeCountData markets = 6; // breakdown bawat symbol
  ProfitabilityData profitability = 7;       // bilang at porsyento ng panalo/talo
  double pips = 8;
  double lots = 9;
  double comissions = 10;
  AveragePipsUsdData average_win = 11;
  AveragePipsUsdData average_lost = 12;
  WonData longs_won = 13;
  WonData shorts_won = 14;
  ProfitData best_trade = 15;
  ProfitData worst_trade = 16;
  ProfitData best_trade_pips = 17;
  ProfitData worst_trade_pips = 18;
  string average_trade_length = 19;
  double profit_factor = 20;
  double standard_deviation = 21;
  double sharpe_ratio = 22;
  ZScoreData z_score = 23;
  ExpectancyData expectancy = 24;            // pips at dolyar
  double ghpr = 25;                          // geometric holding period return
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
}
```

---

## 🔽 Input

| Parameter | Type | Deskripsyon |
|-----------|------|-------------|
| `from_time` | datetime, opsyonal | Simula ng window; ise-serialize sa ISO-8601 string. Alisin para sa buong history. |
| `deadline` | datetime, opsyonal | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, opsyonal | Itakda para i-abort ang request. |

---

## ⬆️ Output — `StatsData`

Mga headline na **scalar**:

| Field | Python Type | Deskripsyon |
|-------|-------------|-------------|
| `profit_factor` | `float` | Gross profit ÷ gross loss (> 1 ay profitable) |
| `expectancy` | `ExpectancyData` | Inaasahang resulta bawat trade (`.pips`, `.dollar`) |
| `sharpe_ratio` | `float` | Return na naka-adjust sa risk |
| `ghpr` | `float` | Geometric holding-period return |
| `standard_deviation` | `float` | Std-dev ng mga resulta ng trade |
| `pips` / `lots` / `comissions` | `float` | Kabuuang pips, lots na na-trade, commission |
| `trades` | `int` | Kabuuang bilang ng trade |
| `growth_percent` | `float` | Paglago ng account, % |
| `deposits` / `withdrawals` | `float` | Kabuuan sa deposit currency |
| `max_balance_drawdown_raw` | `float` | Pinakamasamang drawdown ng balance (pera) |
| `max_balance_drawdown_relative` | `float` | Pinakamasamang drawdown ng balance (%) |
| `max_equity_drawdown_raw` | `float` | Pinakamasamang drawdown ng equity (pera) |
| `max_equity_drawdown_relative` | `float` | Pinakamasamang drawdown ng equity (%) |
| `average_trade_length` | `str` | Average na oras ng paghawak |

Mga nested na **submessage**:

| Field | Message | Mga pangunahing field |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 Mga Tala at Tip

* **Ang `summary` ang block na "ngayon / ngayong linggo / ngayong buwan"** — akma para sa compact na P/L widget, hiwalay sa all-time na mga ratio.
* **Dalawang uri ang drawdown:** balance vs equity, bawat isa bilang raw na pera at relative %. Karaniwang ang equity drawdown ang mahalaga para sa risk.
* **Ang `markets` ang attribution mo bawat symbol** — i-iterate ito para makita kung aling instrument ang talagang kumikita o nalulugi.
* **Bantayan ang spelling sa proto.** Dala ng mga pangalan ng field ang spelling ng server: `comissions`, `tiket`, `won_persent` — gamitin ang mga ito nang ganoon.
* **Pinuputol ng `from_time` ang window.** Alisin ito para sa buong history ng account; ipasa ito para saklawin ang stats sa isang panahon (hal. ngayong buwan) — ipinapadala ito bilang ISO-8601 string.
* **Kasama ng [equity_history](equity_history.md).** Gamitin ang `trade_stats` para sa mga numero at ang `equity_history` para sa curve, o ang [trade_stats_equity_history](trade_stats_equity_history.md) para makuha ang dalawa sa isang round-trip.

---

## 🔗 Mga Halimbawa ng Paggamit

### 1) Lingguhang ulat ng performance

Gawing nababasang linya ng ulat ang stats — ang uri na nilo-log mo o ipino-post sa channel.

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── Performance ──────────────────────────────")
    print(f" Trades        : {s.trades}  (win {win_rate:.1f}%)")
    print(f" Profit factor : {s.profit_factor:.2f}")
    print(f" Expectancy    : {s.expectancy.dollar:+.2f} / trade")
    print(f" Growth        : {s.growth_percent:+.2f}%")
    print(f" Max DD (eq)   : {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" Ngayong linggo: {s.summary.week_profit:+,.2f}")
```

### 2) Aling market ang kumikita?

I-rank ang breakdown bawat market para maputol mo ang mga talunan at palakihin ang laki sa mga panalo.

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'Symbol':<10}{'Trades':>7}{'Win%':>7}{'Profit':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"Pinakamasama: {worst.market_name} ({worst.profit:,.2f}) — suriin o i-disable")
```

### 3) Pagsusuri ng status mula simula ng buwan

Saklawin ang stats sa kasalukuyang buwan at i-flag ang mahinang profit factor.

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"MTD: trades={s.trades} PF={s.profit_factor:.2f} "
          f"result={s.summary.month_profit:+,.2f} -> {'OK' if ok else 'MAHINA'}")
    return ok
```

---

## ⚠️ Mga Dapat Bantayan

* **Walang laman ang history.** Ang bagong account na walang closed trade ay nagbabalik ng zeroed stats — i-guard ang mga paghahati (hal. huwag pagkatiwalaan ang `profit_factor` kapag `trades == 0`).
* **Maaaring mabigat.** Lumalaki ang listahan ng `markets` kasabay ng bilang ng na-trade na symbol; ayos lang na ibuod sa halip na i-print ang lahat.
* **Kakaibang spelling.** Ang `comissions`, `tiket`, `won_persent` ang tunay na pangalan ng field — tama ang attribute access na mukhang typo.
* **Kamalayan sa saklaw.** Sinasalamin ng mga numero ang window ng `from_time` (o ang buong history kung inalis) — huwag ikumpara ang tawag na saklaw ng isang buwan sa all-time na tawag.

---

## 🧪 Mga Mungkahi sa Pagsubok

* **Matagumpay na landas (demo na may history).** `trades > 0`, finite ang `profit_factor`, `len(markets) >= 1`.
* **Bagong account.** Kapag walang closed trade, i-assert na nagtatagumpay pa rin ang tawag at hinahawakan ng ulat mo ang mga zero nang hindi nahahati sa zero.
* **Windowing.** Ang `from_time` na ngayon vs isang taon ang nakalipas ay nagbabalik ng magkaibang bilang ng `trades`; i-assert na ang scoped count ≤ ang full count.

---

## 📚 Tingnan din

* [Buod ng Account](account_summary.md)
* [Extrema ng Unrealized P/L](trade_unrealized_pl.md)
* [Kurba ng Equity](equity_history.md)
* [Stats + Equity + Mga Trade](trade_stats_equity_history.md)

* **Bumalik sa:** [Impormasyon ng Account — Pangkalahatang-ideya](Account_Information.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
