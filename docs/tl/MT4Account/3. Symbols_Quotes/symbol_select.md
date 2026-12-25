# Pumili ng symbol (Market Watch)

> Magdagdag ng symbol sa Market Watch, o alisin ito rito.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.symbol_select(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **Payload:** `SymbolSelectData`

## 💬 Ang mahahalaga lang

* **Ano ito.** I-toggle ang symbol sa Market Watch ng terminal (select = idagdag, deselect = alisin).
* **Bakit kailangan mo ito.** May ilang broker na hindi magko-quote o magte-trade ng symbol hangga't hindi ito napipili.
* **Kailan gagamitin.** Bago mag-quote/mag-trade ng symbol na maaaring wala pa sa Market Watch.

---

## 🎯 Layunin

* Magdagdag ng symbol sa Market Watch
* Mag-alis ng symbol mula sa Market Watch
* Kumpirmahin ang operasyon sa pamamagitan ng `success`

---

## Lagda ng method

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mensahe ng request:**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = idagdag sa Market Watch, False = alisin
}
```

**Mensahe ng payload:**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 Input

| Parameter | Type | Paglalarawan |
|-----------|------|-------------|
| `symbol` | `str` | Pangalan ng symbol. |
| `select` | `bool` | `True` para idagdag sa Market Watch, `False` para alisin. Default ay `True`. |
| `deadline` | datetime, optional | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, optional | I-set para i-abort ang request. |

---

## ⬆️ Output — `SymbolSelectData`

| Field | Python Type | Paglalarawan |
|-------|-------------|-------------|
| `success` | `bool` | True kung na-apply ang select/deselect |

---

## 🧩 Mga tala at tip

* **Pumili muna bago mag-quote/mag-trade** ng mga symbol na wala sa Market Watch — may ilang broker na tumatanggi sa data/order para sa mga hindi napiling symbol.
* **Mag-deselect para linisin** (`select=False`), pero huwag alisin ang symbol na may open order o aktibong subscription pa.
* **Halos idempotent.** Ang pagpili ng symbol na napili na ay nagbabalik lang ng `success=True`.
* **I-validate muna ang pangalan** gamit ang [symbols](symbols.md) — nabibigo ang pagpili ng symbol na hindi umiiral.

---

## 🔗 Mga halimbawa ng paggamit

### 1) Tiyaking handa nang gamitin ang symbol

Isang helper na tatawagin bago mag-quote/mag-trade ng hindi pamilyar na symbol.

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"hindi mapili ang {symbol}")
    return res.success

# paggamit:
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2) Idagdag tapos alisin

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: bid={q.bid} ask={q.ask}")
    await account.symbol_select(symbol, False)   # linisin
```

### 3) Ihanda ang watchlist

Piliin agad ang lahat ng kailangan ng strategy.

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("nabigong piliin:", missing)
    return ok
```

---

## ⚠️ Mga dapat iwasan

* **Invalid na symbol.** Ang pagpili ng pangalang wala sa account ay nabibigo (o naglalabas ng exception) — i-resolve muna ito laban sa [symbols](symbols.md).
* **Huwag i-deselect ang mga aktibong symbol.** Ang pag-alis ng symbol na may open order o live stream ay maaaring makagambala sa mga iyon.
* **Ang pagpili ay hindi garantiya ng data.** Ibig sabihin ng `success=True` na nasa Market Watch na ito; maaaring mag-lag pa nang sandali ang unang quote habang napupuno ito.

---

## 🧪 Mga mungkahi sa pagsubok

* **Pumili ng valid na symbol.** Nagbabalik ng `success=True`; gumagana ang susunod na [quote](quote.md).
* **Mag-deselect.** Ang `select=False` ay nagbabalik ng `success=True` para sa napiling symbol.
* **Invalid na pangalan.** Ang pekeng symbol ay nagbabalik ng `success=False` o naglalabas ng `ApiExceptionMT4`.

---

## 📚 Tingnan din

* [Mga Symbol](symbols.md)
* [Quote](quote.md)
* [Mga parameter ng symbol](symbol_params_many.md)

* **Bumalik sa:** [Mga Symbol at Quote — Pangkalahatang-ideya](Symbols_Quotes.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
