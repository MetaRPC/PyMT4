# Maraming quote

> Pinakabagong quote para sa ilang symbol sa iisang round-trip.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.quote_many(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **Payload:** `QuoteManyData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Batch na pagbasa ng presyo — isang tawag ang nagbabalik ng `QuoteData` para sa bawat hininging symbol.
* **Bakit kailangan mo ito.** Isang round-trip para sa basket sa halip na N na hiwalay na tawag sa [quote](quote.md).
* **Kailan gagamitin.** Mga dashboard, multi-symbol na strategy, correlation/spread scans.

---

## 🎯 Layunin

* Mga quote para sa listahan ng symbol nang sabay-sabay
* Mas kaunting round-trip kaysa sa pag-loop ng [quote](quote.md)
* Parehong field bawat symbol gaya ng iisang quote

---

## Lagda ng method

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mensahe ng request:**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**Mensahe ng payload:**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // isang QuoteData bawat symbol
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 Input

| Parameter | Type | Paglalarawan |
|-----------|------|-------------|
| `symbols` | `list[str]` | Mga pangalan ng symbol, hal. `["EURUSD", "GBPUSD"]`. |
| `deadline` | datetime, optional | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, optional | I-set para i-abort ang request. |

---

## ⬆️ Output — `QuoteManyData`

| Field | Python Type | Paglalarawan |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | Isang quote bawat hininging symbol |

Bawat `QuoteData` ay may `symbol`, `bid`, `ask`, `high`, `low`, `date_time` / `date_time_utc` — tingnan ang [quote](quote.md) para sa detalye ng field.

---

## 🧩 Mga tala at tip

* **Mas mainam ito kaysa sa loop.** Para sa ilang symbol, ang isang `quote_many` ay mas maganda kaysa sa N na tawag sa `quote` — mas kaunting round-trip at consistent na snapshot.
* **Itugma ayon sa `symbol`, hindi sa posisyon.** I-index ang resulta ayon sa `q.symbol` sa halip na ipagpalagay na tumutugma ang order ng response sa order ng request.
* **Parehong hugis gaya ng iisang quote** — ang spread ay `ask − bid`, ang mga oras ay protobuf Timestamp.
* **Malalaking basket.** Ayos lang humiling ng maraming symbol, pero panatilihin ang listahan sa talagang ginagamit mo.

---

## 🔗 Mga halimbawa ng paggamit

### 1) I-quote ang basket papunta sa dict

I-index ayon sa symbol para independent sa order ang mga lookup.

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} bid={bid} ask={ask}")
    return by_symbol
```

### 2) I-rank ang mga symbol ayon sa spread

Alamin kung aling instrument ang pinakamura/pinakamahal pasukan ngayon.

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} spread={sp:.5f}")
    return rows
```

### 3) I-refresh ang snapshot ng watchlist

Kunin ang buong watchlist nang sabay-sabay para sa tick ng dashboard.

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}  (bid {q.bid:.5f} / ask {q.ask:.5f})")
```

---

## ⚠️ Mga dapat iwasan

* **Huwag ipagpalagay ang order.** I-map ang mga resulta ayon sa `q.symbol`; maaaring hindi tumugma ang listahan ng response sa order ng request, at maaaring laktawan ang hindi kilalang symbol.
* **Snapshot, hindi stream.** Para sa tuloy-tuloy na update, gamitin ang [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) na may listahan ng symbol.
* **Nag-iiba ang spread ayon sa symbol.** Magkumpara sa pips (sa pamamagitan ng [symbol_params_many](symbol_params_many.md)) kapag nagra-rank sa mga instrument na may magkaibang pip size.

---

## 🧪 Mga mungkahi sa pagsubok

* **Coverage.** Ang paghiling ng 3 valid na symbol ay nagbabalik ng hanggang 3 quote; bawat `symbol` ay isa sa mga hiniling.
* **Independence sa order.** Buuin ang dict at i-assert na gumagana ang lookup ayon sa pangalan anuman ang order ng response.
* **Parity sa iisang quote.** Ang entry ng isang symbol sa `quote_many` ay tumutugma sa hiwalay na tawag sa [quote](quote.md) na kinuha sa parehong sandali (sa loob ng tick noise).

---

## 📚 Tingnan din

* [Quote](quote.md)
* [History ng quote (OHLC)](quote_history.md)
* [Stream ng Symbol Tick](../5. Streaming_Methods/on_symbol_tick.md)

* **Bumalik sa:** [Mga Symbol at Quote — Pangkalahatang-ideya](Symbols_Quotes.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
