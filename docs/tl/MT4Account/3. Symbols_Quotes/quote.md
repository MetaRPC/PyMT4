# Quote

> Ang pinakabagong quote para sa isang symbol — bid, ask, high/low ng araw, at timestamp.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.quote(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **Payload:** `QuoteData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Isang one-shot na pagbasa ng presyo para sa isang symbol: kasalukuyang `bid`/`ask`, `high`/`low` ng session, at oras ng quote.
* **Bakit kailangan mo ito.** Para basahin ang market bago maglagay o mamahala ng order.
* **Kailan gagamitin.** Mga iisang pagbasa. Para sa tuloy-tuloy na feed, gamitin ang [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).

---

## 🎯 Layunin

* Kasalukuyang bid / ask para sa isang symbol
* High / low ng session
* Timestamp ng quote (server / UTC)
* Kuwentahin ang spread at suriin kung tradable

---

## Lagda ng method

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mensahe ng request:**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**Mensahe ng payload:**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // high ng session
  double low = 6;       // low ng session
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 Input

| Parameter | Type | Paglalarawan |
|-----------|------|-------------|
| `symbol` | `str` | Pangalan ng symbol, hal. `"EURUSD"`. |
| `deadline` | datetime, optional | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, optional | I-set para i-abort ang request. |

---

## ⬆️ Output — `QuoteData`

| Field | Python Type | Paglalarawan |
|-------|-------------|-------------|
| `symbol` | `str` | Symbol |
| `bid` | `float` | Kasalukuyang bid (nagbebenta ka sa bid) |
| `ask` | `float` | Kasalukuyang ask (bumibili ka sa ask) |
| `high` / `low` | `float` | High / low ng session |
| `date_time` / `date_time_utc` | `datetime` | Oras ng quote (server / UTC) |

---

## 🧩 Mga tala at tip

* **Spread = `ask − bid`.** Sa termino ng presyo; hatiin sa pip size ng symbol para ipahayag ito sa pips.
* **Bumili sa ask, magbenta sa bid.** Ang market buy ay napupuno malapit sa `ask`, ang market sell malapit sa `bid` — ang spread ang agarang gastos sa pagpasok.
* **Ang time field ay `date_time`** (hindi `time`). Ito ay protobuf Timestamp — i-convert gamit ang `.ToDatetime()`.
* **Isang symbol bawat tawag.** Para sa ilang symbol, gamitin ang [quote_many](quote_many.md); para sa live stream, gamitin ang [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).
* **Market Watch.** Kung walang ibinabalik na presyo ang broker, maaaring kailangang piliin muna ang symbol — tingnan ang [symbol_select](symbol_select.md).

---

## 🔗 Mga halimbawa ng paggamit

### 1) Bid / ask / spread

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: bid={q.bid:.5f} ask={q.ask:.5f} spread={spread:.5f}")
    return q
```

### 2) Mag-trade lang kapag masikip ang spread

Isang guard na tatawagin bago pumasok — laktawan ang entry kapag abnormal na malapad ang spread (news, mga oras na mababa ang liquidity).

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: spread {spread:.5f} > {max_spread:.5f} — laktawan ang entry")
        return False
    return True

# paggamit: if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) Nasaan ang presyo sa range ngayong araw?

Iposisyon ang kasalukuyang mid sa loob ng high/low ng session (0% = low, 100% = high).

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: mid={mid:.5f} sa [{q.low:.5f}, {q.high:.5f}] -> {pct:.0f}% ng range")
    return pct
```

---

## ⚠️ Mga dapat iwasan

* **Snapshot, hindi stream.** Ang quote ay ang presyo sa oras ng tawag; huwag itong i-poll sa masikip na loop — gamitin ang [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) para sa live updates.
* **Ang spread ay nasa price units.** I-convert sa pips gamit ang pip size ng symbol (tingnan ang [symbol_params_many](symbol_params_many.md)) bago magkumpara sa iba't ibang symbol.
* **Mga hindi napiling symbol.** May ilang broker na nagbabalik ng error/empty na presyo hangga't wala ang symbol sa Market Watch.

---

## 🧪 Mga mungkahi sa pagsubok

* **Karaniwang kaso.** `ask >= bid`, parehong positibo; `low <= bid <= high` (halos) sa panahon ng session.
* **Hindi kilalang symbol.** Ang pekeng pangalan ay naglalabas ng `ApiExceptionMT4`, hindi tahimik na zero.
* **Pagsusuri ng spread.** Ibinabalik ng `spread_ok()` ang False para sa napakaliit na `max_spread` at True para sa maluwag.

---

## 📚 Tingnan din

* [Maraming quote](quote_many.md)
* [History ng quote (OHLC)](quote_history.md)
* [Stream ng Symbol Tick](../5. Streaming_Methods/on_symbol_tick.md)

* **Bumalik sa:** [Mga Symbol at Quote — Pangkalahatang-ideya](Symbols_Quotes.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
