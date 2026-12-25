# Mga Symbol

> Ang buong listahan ng mga symbol na available sa account — mga pangalan at ang kanilang index.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.symbols(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **Payload:** `SymbolsData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Bawat instrument na inilalabas ng broker sa account na ito, bilang mga pares na `(name, index)`.
* **Bakit kailangan mo ito.** Para matuklasan ang mga tradable na symbol sa runtime at ma-validate ang input ng user.
* **Kailan gagamitin.** Sa startup, kapag gumagawa ng symbol picker, o bago mag-quote/mag-trade ng hindi kilalang pangalan.

---

## 🎯 Layunin

* Buong listahan ng symbol mula sa broker
* I-validate ang pangalan ng symbol bago ito gamitin
* Gumawa ng lookup (name → index) para sa ibang tawag

---

## Lagda ng method

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mensahe ng request:**

```protobuf
message SymbolsRequest {
}
```

**Mensahe ng payload:**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 Input

| Parameter | Type | Paglalarawan |
|-----------|------|-------------|
| `deadline` | datetime, optional | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, optional | I-set para i-abort ang request. |

---

## ⬆️ Output — `SymbolsData`

| Field | Python Type | Paglalarawan |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | Lahat ng available na symbol |

Bawat `SymbolNameInfo`:

| Field | Python Type | Paglalarawan |
|-------|-------------|-------------|
| `symbol_name` | `str` | Pangalan ng symbol (hal. `"EURUSD"`) |
| `symbol_index` | `int` | Index na itinalaga ng broker |

---

## 🧩 Mga tala at tip

* **Tandaan ang pangalan ng field.** Ang repeated field ay `SymbolNameInfos` (PascalCase) — `data.SymbolNameInfos`, hindi `symbol_name_infos`.
* **Ang mga pangalan ay sa broker.** Maaaring may suffix ang mga symbol (`EURUSD.m`, `EURUSD-ECN`) — huwag ipagpalagay na umiiral ang hubad na `"EURUSD"`; tingnan ang listahan.
* **Ito ang catalog, hindi ang mga patakaran.** Para sa lot limits, digits, at trade mode, gamitin ang [symbol_params_many](symbol_params_many.md); para sa mga presyo, gamitin ang [quote](quote.md).
* **Market Watch.** May ilang broker na kailangang mapili muna ang symbol bago ito ma-quote — tingnan ang [symbol_select](symbol_select.md).

---

## 🔗 Mga halimbawa ng paggamit

### 1) Ilista at bilangin

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"{len(names)} na symbol, hal. {names[:8]}")
    return names
```

### 2) Umiiral ba ang symbol (kasama ang mga suffix)?

I-validate ang nais na symbol, at tanggapin ang mga suffix ng broker.

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # bumalik sa unang pangalan na nagsisimula sa base symbol
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"'{wanted}' ay hindi nahanap; ginagamit ang '{matches[0]}'")
        return matches[0]
    raise ValueError(f"walang symbol na tumutugma sa {wanted!r}")
```

### 3) Mapa ng name → index

Gumawa ng lookup na magagamit mo sa ibang bahagi.

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ Mga dapat iwasan

* **Maling pangalan ng field.** Ito ay `SymbolNameInfos` (malaking S, plural) — karaniwang pinagmumulan ng `AttributeError`.
* **Mga suffix.** Huwag i-hard-code ang `"EURUSD"`; i-resolve laban sa tunay na listahan para makaligtas sa mga broker na gumagamit ng suffix.
* **Catalog lang.** Walang presyo o trading rules dito — ipares sa [quote](quote.md) / [symbol_params_many](symbol_params_many.md).

---

## 🧪 Mga mungkahi sa pagsubok

* **Hindi empty.** Sa connected na demo account, maraming entry ang `SymbolNameInfos` at unique ang mga pangalan.
* **Resolution.** Ibinabalik ng `resolve_symbol("EURUSD")` ang tunay na pangalang nasa listahan.
* **Integridad ng mapa.** Ang mapa ng name→index ay may parehong haba gaya ng listahan ng symbol (walang duplicate na pangalan).

---

## 📚 Tingnan din

* [Quote](quote.md)
* [Mga parameter ng symbol](symbol_params_many.md)
* [Pumili ng symbol (Market Watch)](symbol_select.md)

* **Bumalik sa:** [Mga Symbol at Quote — Pangkalahatang-ideya](Symbols_Quotes.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
