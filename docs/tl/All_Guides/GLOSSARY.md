# Talasalitaan ng PyMT4

> Mga termino at konseptong partikular sa proyekto. Saklaw ng talasalitaang ito ang arkitektura ng PyMT4, mga component, at ang mga termino sa trading automation na ginagamit sa buong codebase.

---

## 🏗️ Mga Termino sa Arkitektura

### Arkitekturang Tatlong Tier

Pangunahing design pattern ng PyMT4 na may tatlong antas ng abstraction:

- **Tier 1 (MT4Account):** Low-level na komunikasyong gRPC sa MT4 terminal
- **Tier 2 (MT4Service):** Typed facade sa ibabaw ng MT4Account na may mga convenience trade helper
- **Tier 3 (MT4Sugar):** High-level na one-liner API na may mga handang pattern

---

### MT4Account

**🔹 Tier 1 - Low-Level API**

Base layer na nagbibigay ng direktang access sa MT4 terminal sa pamamagitan ng gRPC protocol.

**Mga pangunahing katangian:**

- Raw na tawag na gRPC sa MT4 terminal
- Built-in na tibay ng koneksyon na may automatic na reconnection (`execute_with_reconnect`)
- Gumagamit ng protobuf Request/Response objects
- Buong kontrol, pinakamataas na complexity
- **18 pangunahing API method** (account, orders, history, symbols/quotes, trading, streaming) kasama ang connection at stream helpers
- Nagbabalik ng protobuf Data objects
- Pamamahala ng session sa pamamagitan ng terminal session GUID (`terminalInstanceGuid`)

**Kailan gagamitin:** Mga advanced user na kailangan ng granular na kontrol, custom na integration, o pagbuo ng custom na wrapper.

**Lokasyon:** `package/MetaRpcMT4/mt4_account.py` (~1200 linya)

**Dokumentasyon:** [Sanggunian sa MT4Account API](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 Tier 2 - Typed Facade**

Gitnang layer na nagbibigay ng pinasimpleng lagda ng method nang walang proto boilerplate.

**Mga pangunahing katangian:**

- Binabalot ang **lahat ng 18 operasyon ng MT4Account** nang one-to-one (parehong pangalan: `account_summary`, `opened_orders`, `orders_history`, `order_send`, `quote`, …)
- Nagdadagdag ng mga convenience **trade helper**: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`, `close`, `close_by`, `close_partial`, `modify_sl_tp`
- `order_send_with_defaults` / `set_trade_defaults` para sa shared na default ng order
- Inilalantad ang high-level layer sa pamamagitan ng `service.sugar` property
- Pangunahing layunin: architectural middleware layer na pinagbabatayan ng MT4Sugar

**Kailan gagamitin:** Pagbuo ng custom na strategy na kailangan ng mas maraming kontrol kaysa Sugar ngunit mas kaunting boilerplate kaysa MT4Account.

**Lokasyon:** `app/MT4Service.py` (~985 linya)

**Dokumentasyon:** [Pangkalahatang-ideya ng MT4Service](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 Tier 3 - Convenience API**

High-level API para sa mga karaniwang operasyon sa trading.

**Mga pangunahing katangian:**

- Suporta sa async context-manager (`async with MT4Sugar(service) as sugar`)
- Mga helper na pips-first (`sl_pips` / `tp_pips`, `pips_to_price`, `price_to_pips`)
- Pinag-isang order entry (`place_order`) na may matalinong defaults (`set_defaults` / `with_defaults`)
- Mga one-line operation at background watchers
- Type hints sa lahat ng dako
- **~60 high-level na method**
- **Pinakamagandang simula** para sa karamihan ng use case

**Mga pangunahing feature:**

- `buy_market(symbol, lots=...)` - isang linya para magbukas ng market order
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - automatic lot sizing ayon sa risk
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - magbukas na may SL/TP sa pips
- `set_trailing_stop(ticket, distance_pips=...)` - trailing na estilo ng server-side
- `close_all(symbol=...)` - bulk close / emergency exit

**Kailan gagamitin:** Mabilis na development, prototyping, simpleng strategies, mabilisang scripts.

**Lokasyon:** `app/MT4Sugar.py` (~2230 linya)

**Dokumentasyon:** [Sanggunian sa MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 Mga Konseptong Partikular sa Python

### Pattern na Async/Await
Built-in na asynchronous programming model ng Python.

**Lahat ng method sa PyMT4 ay async:**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Gumawa at kumonekta
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # Dapat gumamit ng 'await' sa lahat ng async operations
    summary = await account.account_summary()
    print(f"Balance: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# Patakbuhin ang async function
asyncio.run(main())
```

**Bakit async?**

- Non-blocking I/O para sa mga gRPC call
- Mas magandang performance para sa maraming operations
- Kayang hawakan nang mahusay ang streaming data
- Standard na pattern ng Python para sa network operations

**Dokumentasyon:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclasses
Mga structured data container ng Python.

**Gumagamit ang Strategy layer ng `@dataclass` presets** para sa malinis at typed na configuration:
```python
from dataclasses import dataclass

@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True
    entry_price: float | None = None
    lots: float | None = None
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None

@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None
    be_plus_pips: float | None = None
```

> Ang account data (`account_summary`) ay bumabalik bilang **protobuf object**, hindi dataclass.
> Direktang i-access ang mga typed field nito:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**Mga benepisyo ng dataclasses:**

- Type hints para sa IDE autocomplete
- Malinis na attribute access (walang dict keys)
- Automatic na `__repr__` at `__eq__`

---

### Async Generators
Paraan ng Python para mag-stream ng data nang asynchronous.

**Ang mga low-level streaming method ay nagbabalik ng async generators:**
```python
# Ang streaming ay nagbabalik ng async generator
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # Puwedeng mag-break anumang oras
    if some_condition:
        break

# Automatic cleanup kapag lumabas ang loop
```

**Mga kritikal na panuntunan:**

- Gamitin ang `async for` para ubusin ang data
- Automatic na humihinto ang generator kapag nag-break ka
- Hindi kailangan ng manual cleanup

**Halimbawa na may timeout:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("Timeout sa pagproseso")
```

---

### Pagbasa ng Account State
**Hindi** inilalantad ng MT4Sugar ang balance/equity bilang properties. Ang account state ay galing sa
`account_summary()` (sa pamamagitan ng Service o Account), na nagbabalik ng protobuf object:

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

Para sa live quotes, gamitin ang mga quote helper ng Sugar:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # spread sa pips
```

---

### Context Managers
Pattern ng Python para sa automatic na resource cleanup.

**Sinusuportahan ng MT4Sugar ang `async with`:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)

service = MT4Service(account)

# Gamitin ang sugar na may context manager
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# Inirerekomenda pa rin ang manual channel cleanup
await account.channel.close()
```

**Bakit context managers?**

- Mas malinis na istruktura ng code
- Standard na pattern ng Python
- Scoped na paggamit ng resources

**Mahalaga: Manual channel cleanup**

Ang `account.channel` ay ang gRPC connection sa MT4 terminal. Tawagin ang `await account.channel.close()` para:

- Isara ang persistent gRPC connection
- Palayain ang network resources
- Pigilan ang connection leaks

**Inirerekomendang pattern na may wastong cleanup:**

```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )

    service = MT4Service(account)
    sugar = service.sugar

    # Magtrabaho rito
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # Laging mag-cleanup
```

---

## 📦 Mga Teknikal na Konsepto

### Normalization
Pagsasaayos ng mga trading parameter ayon sa mga requirement ng broker.

**Ano ang nino-normalize:**

- **Volumes (lots):** Niro-round sa volume step ng broker (hal., 0.01)
- **Prices:** Niro-round sa digits/tick size ng symbol (hal., 5 decimal para sa EURUSD)

**Sa PyMT4:** Naglalantad ang MT4Sugar ng tahasang helpers para hindi ka na manghula:

```python
# I-round ang lot size sa volume step ng broker
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# I-round ang presyo sa digits ng symbol
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# Point / pip size para sa symbol
point = await sugar.point("EURUSD")       # hal. 0.00001 (5-digit broker)
pip   = await sugar.pip_size("EURUSD")    # hal. 0.0001
```

> Ang `buy_market` / `buy_limit` / … ay nino-normalize ang lots at prices sa loob, kaya kailangan lang ang manual
> normalization para sa sarili mong mga kalkulasyon.

---

### Pagkalkula ng Lot Ayon sa Risk
Kalkulahin ang position size batay sa account risk sa halip na fixed lot size.

**Mga method (MT4Sugar):**

```python
# Lot size para sa ibinigay na % risk at SL distance sa pips
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# Magbukas gamit ang lot na batay sa risk
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# Monetary risk para sa ibinigay na lot + SL distance
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**Use case:** Consistent na risk management sa lahat ng trades.

---

### Points vs Pips
**Point:** Pinakamaliit na galaw ng presyo para sa isang symbol (1 tick).

**Pip:** Tradisyonal na unit sa forex (0.0001 para sa karamihan ng pairs).

**Relasyon:**

- **5-digit brokers:** 1 pip = 10 points (EURUSD: 1.10000 → 1.10010 = 1 pip)
- **3-digit brokers:** 1 pip = 10 points (USDJPY: 110.000 → 110.010 = 1 pip)

**Sa PyMT4:** Ang MT4Sugar ay **pips-first** — mag-convert gamit ang helpers sa halip na manual na math:

```python
# pip size / point size
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# I-convert ang pips <-> absolute price delta
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### Pip-Based Order Entry
Magbukas ng orders na may SL/TP na ipinahayag sa pips (pamilyar sa mga forex trader).

**Mga method (MT4Sugar):**

```python
# Market orders na may SL/TP sa pips
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# Pending orders: absolute price + SL/TP sa pips
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> Puwede ka ring magpasa ng absolute `sl_price=` / `tp_price=` sa halip na ang mga pip variant.

---

### Trailing Stop
Dynamic na Stop Loss na sumusunod sa presyo sa direksyon ng kita.

**Sa PyMT4:** Pinapatakbo ng MT4Sugar ang background trailing worker para sa iyo:

```python
# Simulan ang trailing: panatilihin ang SL ~20 pips sa likod ng presyo, i-update sa 5-pip steps
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# Itigil ang trailing para sa ticket na iyon
await sugar.unset_trailing_stop(ticket)
```

**Use case:** Pag-lock ng kita sa mga trending market.

---

### Breakeven
Paglipat ng Stop Loss sa (o lampas sa) entry price para alisin ang risk.

**Mga method (MT4Sugar):**
```python
# Kalkulahin ang breakeven price mula sa entry price (sync helper — walang await)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# Automatic na ilipat ang SL sa breakeven kapag sapat na ang kita ng order
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# O manual na ilipat ang SL sa absolute price
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### Hedging
Pagbukas ng kabaligtarang order para i-lock ang kasalukuyang antas ng profit/loss.

**Implementation:**
```python
# Pangunahing order
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... gumalaw ang presyo laban sa iyo ...

# Hedge
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**BABALA:** Hindi lahat ng broker/regulasyon ay pinapayagan ang hedging. Karaniwang hindi ito sinusuportahan ng mga US broker.

---

### Pending Order
Order na automatic na nag-e-execute kapag umabot ang presyo sa tinukoy na level.

**Mga uri:**

- **BUY LIMIT:** Bumili sa presyong MAS MABABA sa kasalukuyan (inaasahan ang pullback, tapos tataas)
- **SELL LIMIT:** Magbenta sa presyong MAS MATAAS sa kasalukuyan (inaasahan ang rally, tapos bababa)
- **BUY STOP:** Bumili sa presyong MAS MATAAS sa kasalukuyan (breakout pataas)
- **SELL STOP:** Magbenta sa presyong MAS MABABA sa kasalukuyan (breakout pababa)

**Mga method (MT4Sugar):**
```python
# Buy limit nang walang SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# Buy limit na may SL/TP sa pips
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# Sell stop na may absolute SL/TP
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# Kanselahin ang pending orders (opsyonal na i-filter ayon sa symbol/magic)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 Mga Termino sa gRPC at Protocol

### gRPC
High-performance na RPC (Remote Procedure Call) framework na gumagamit ng HTTP/2.

**Sa PyMT4:**

- Ang MT4Account tier ay nagpapadala ng gRPC requests sa MetaRPC gateway
- Request/Response pattern para sa lahat ng operations
- Async/await para sa non-blocking calls

**Setup ng connection:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)
```

**Dokumentasyon:** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers - language-neutral na data serialization format ng Google.

**Sa PyMT4:**

- Lahat ng MT4Account methods ay gumagamit ng protobuf Request/Response messages
- Nage-generate sa mga module na `MetaRpcMT4.mt4_term_api_*_pb2`
- Mahusay na binary serialization, type-safe na message structures

**Halimbawa:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# Ang mga ENUM value ay nasa generated pb2 modules
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> Nagbabalik ang MT4Account ng protobuf Data objects. Ina-unwrap ng MT4Service at MT4Sugar ang mga bahaging
> karaniwan mong kailangan papunta sa plain Python types (float, int, dict, int ticket).

---

### Mga Return Code at Error
Paano lumilitaw ang mga trade failure sa PyMT4.

- Ang **MT4Account** ay naglalabas ng `ApiExceptionMT4` kapag nagbalik ng error ang server, at
  `ConnectExceptionMT4` kung tatawag ka ng method bago kumonekta.
- Ang **MT4Sugar** ay naglalabas ng mga subclass ng `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`) na may structured details.
- Ang mga order helper ay nagbabalik ng **ticket number** (`int`) kapag successful.

**Halimbawa:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Matagumpay ang trade! Ticket: {ticket}")
except OrderRejected as e:
    print(f"Tinanggihan ang order: {e}")
except ApiExceptionMT4 as e:
    print(f"Error sa server: {e}")
```

**Dokumentasyon:** [Sanggunian sa Return Code](RETURN_CODES_REFERENCE.md)

---

### 📡 Streaming Pattern
Real-time data streams.

**Low-level (async generators sa MT4Account):**
```python
# I-stream ang tick data
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # automatic cleanup

# I-stream ang trade events
async for ev in account.on_trade():
    print(f"Uri: {ev.type}")

# I-stream ang P&L updates ng open-order
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**High-level (callback watchers sa MT4Sugar):**
```python
# Magrehistro ng callback; nagbabalik ng watch id
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... mamaya ...
await sugar.unwatch(watch_id)
```

**May timeout (Python 3.11+):**
```python
import asyncio

async with asyncio.timeout(60):  # 60 segundo max
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**Dokumentasyon:** [Pamamahala ng gRPC Stream](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ Mga Termino sa Trading

### Pangunahing Termino sa Trading

Mga core trading concept na dapat maunawaan ng bawat trader bago magtrabaho sa MT4.

| Termino | Paglalarawan | Halimbawa / Detalye |
|------|-------------|-------------------|
| **Bid** | Presyo kung saan **bumibili** ang broker mula sa iyo (ikaw ay **nagbebenta** sa Bid) | EURUSD Bid: 1.10000 |
| **Ask** | Presyo kung saan **nagbebenta** ang broker sa iyo (ikaw ay **bumibili** sa Ask) | EURUSD Ask: 1.10002 |
| **Spread** | Pagkakaiba ng Ask at Bid (komisyon ng broker) | Ask 1.10002 − Bid 1.10000 = 2 pips spread |
| **Long / Buy** | Pagbukas ng BUY order (kumikita kapag tumaas ang presyo) | Bumili ng EURUSD sa 1.10000, isara sa 1.10050 = +50 pips |
| **Short / Sell** | Pagbukas ng SELL order (kumikita kapag bumaba ang presyo) | Magbenta ng EURUSD sa 1.10000, isara sa 1.09950 = +50 pips |
| **Order** | Isang trade sa account — market o pending (iisang order list ang MT4) | BUY 0.1 lot EURUSD sa 1.10000 |
| **Market Order** | Order na agad nag-e-execute sa kasalukuyang presyo | BUY EURUSD sa kasalukuyang Ask price |
| **Pending Order** | Order na automatic na nagti-trigger kapag umabot ang presyo sa isang level | BUY LIMIT sa 1.09950 |
| **Lot / Volume** | Laki ng position (1 lot = 100,000 units ng base currency) | 0.01 lot = 1,000 units (micro lot) |
| **Stop Loss (SL)** | Price level para sa automatic na exit na naglilimita ng loss | Ang SL sa 1.09950 ay nililimitahan ang loss sa 50 pips |
| **Take Profit (TP)** | Price level para sa automatic na exit na kumukuha ng kita | Ang TP sa 1.10050 ay naglo-lock ng 50 pips na kita |
| **Pip** | Standard na unit ng galaw ng presyo (0.0001 para sa karamihan ng forex) | EURUSD: 1.10000 → 1.10010 = 1 pip |
| **Point** | Pinakamaliit na galaw ng presyo (1 tick) | Para sa 5-digit broker: 1 pip = 10 points |
| **Leverage** | Hiniram na kapital mula sa broker (hal., 1:100) | Sa 1:100, kontrolin ang $100,000 gamit ang $1,000 margin |
| **Margin** | Mga pondong naka-lock bilang collateral para sa open orders | 1 lot EURUSD sa 1:100 ≈ $1,000 margin |
| **Free Margin** | Mga pondong available para magbukas ng bagong orders | Equity − Margin |
| **Balance** | Mga pondo sa account nang hindi isinasaalang-alang ang open orders | Initial deposit + P/L ng closed trades |
| **Equity** | Kasalukuyang halaga ng account (Balance ± floating P/L) | Balance $10,000 + Floating $500 = Equity $10,500 |
| **Floating P/L** | Hindi pa realized na profit/loss ng open orders | Ang order ay kasalukuyang +$50 (hindi pa closed) |
| **Margin Level** | Ratio ng Equity sa Margin (%) | Equity $10,500 / Margin $1,000 = 1050% |
| **Margin Call** | Babala kapag bumaba ang Margin Level sa ilalim ng threshold | Nagbababala ang broker sa 100% Margin Level |
| **Stop Out** | Sapilitang pagsasara kapag kritikal na mababa ang Margin Level | Isinasara ng broker ang orders sa ~50% Margin Level |
| **Drawdown** | Pagbaba mula sa peak balance/equity | Peak $11,000 → $10,000 = $1,000 drawdown |
| **Slippage** | Pagkakaiba ng inaasahang presyo at ng na-execute na presyo | Hiniling ang 1.10000, na-fill sa 1.10003 = 3 pts slippage |

**Kritikal para sa paggamit ng API:**

```python
# Mga presyo
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# Account state
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# Open orders
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# Isara ang order
await sugar.close(buy_ticket)

# Baguhin ang SL/TP (absolute prices)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### Risk Amount
Halaga sa account na handa mong i-risk kung tatama ang Stop Loss.

**Ginagamit sa:**

```python
# Lot size para sa 2% risk na may 50-pip SL
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# Magbukas gamit ang lot na batay sa risk
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### Grid Trading
Strategy na naglalagay ng maraming pending orders sa pantay na interval sa paligid ng kasalukuyang presyo.

**Paano ito gumagana:**

1. Maglagay ng Buy Limit orders sa ibaba ng kasalukuyang presyo (hal., bawat 20 pips)
2. Maglagay ng Sell Limit orders sa itaas ng kasalukuyang presyo (hal., bawat 20 pips)
3. Habang umiikot ang presyo, nagti-trigger ang orders at nagsasara sa TP
4. Pinakamahusay sa ranging markets

**Implementation:**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Buy Limit sa ibaba ng Ask
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Sell Limit sa itaas ng Bid
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> May handang `grid_dca` orchestrator ang proyekto — tingnan ang dokumentasyon ng Strategies.

**BABALA:** Ang mataas na volatility ay puwedeng mag-trigger ng maraming orders, na nagpapataas ng exposure.

---

### Scalping
Mabilis na strategy na may maliliit na kita (5–25 pips) at masikip na stops (10–20 pips).

**Implementation:**
```python
# Mag-scalp na may 10-pip SL, 15-pip TP
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### News Trading (OCO Straddle)
Paglalagay ng stop orders sa magkabilang panig ng presyo bago ang malaking news event.

**Implementation:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pips

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... pagkatapos mag-trigger ang isang panig, alisin ang natitirang pending order ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> May handang `oco_straddle` orchestrator ang proyekto — tingnan ang dokumentasyon ng Strategies.

**BABALA:** Ang slippage habang may news ay puwedeng mag-trigger sa parehong orders.

---

### Volume Limits
Mga restriksyon ng broker sa laki ng order (min / max / step).

**Sa PyMT4:** Inaayos ng `normalize_lot` ang anumang value papunta sa pinapayagang range at step ng broker:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (step 0.01)
```

Ang raw min/max/step ay galing sa `symbol_params_many` sa antas ng MT4Account kung
kailangan mo ang mga ito nang tahasan.

---

## 🔑 Mga Termino sa Configuration

### Settings File
Binabasa ng mga example ang connection settings mula sa `examples/0_common/settings.json`:

```json
{
  "user": 12345678,
  "password": "YOUR_MT4_PASSWORD",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

Nilo-load ng `examples/0_common/demo_helpers.py` ang file na ito at sinusunod din ang dalawang environment
variable na nag-o-override sa file kapag naka-set:

```bash
MRPC_API_KEY=mrpc_live_...        # nag-o-override sa api_key
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # nag-o-override sa grpc_server
```

**I-load sa Python:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **Huwag kailanman i-commit ang totoong credentials.** Ang naka-commit na `settings.json` ay may
> placeholders; ang `.terminal_id` ay git-ignored.

---

## Mga Termino sa Cross-Component

### Batch Operations
Pagsasagawa ng isang aksyon sa maraming orders nang sabay-sabay.

**Mga method (MT4Sugar):**
```python
# Isara ang lahat ng open orders (opsyonal na i-filter)
await sugar.close_all()                    # lahat
await sugar.close_all(symbol="EURUSD")     # ayon sa symbol
await sugar.close_all(only_profit=True)    # profitable lang

# Kanselahin ang pending orders
await sugar.cancel_pendings(symbol="EURUSD")
```

**Use case:** Emergency exits, cleanup sa dulo ng session, strategy resets.

---

### 📝 History Queries
Pagkuha ng mga nakaraang order para sa analysis.

**Low-level (MT4Account):**
```python
from datetime import datetime, timedelta, timezone
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

to_time = datetime.now(timezone.utc)
from_time = to_time - timedelta(days=30)

history = await account.orders_history(
    sort_mode=account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time=from_time,
    to_time=to_time,
    page_number=0,
    items_per_page=100,
)
```

**High-level (MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**Use case:** Performance analysis, trade logs, strategy validation.

---

### Educational Project

Ang mga example at helper ng PyMT4 ay educational materials at API demonstrations, HINDI production trading systems.

**Mga implikasyon:**

- Pag-aralan ang code at mga pattern ✅
- Baguhin ayon sa iyong pangangailangan ✅
- Subukan sa demo accounts ✅
- Gamitin bilang templates para sa iyong strategies ✅
- Huwag gamitin nang as-is gamit ang totoong pera ❌
- Huwag umasa ng production-grade risk management ❌

**Tandaan:** Ito ay educational examples, hindi battle-tested production systems.

---

## Mga Pattern na Partikular sa Python

### Exception Handling
Mekanismo ng Python sa paghawak ng error para sa API errors.

**Connection / API exceptions:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"Nabigo ang connection: {e}")
except ApiExceptionMT4 as e:
    print(f"Error sa API: {e}")
```

**Mga error sa trading-operation (Sugar layer):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Nabuksan ang order: ticket {ticket}")
except OrderRejected as e:
    print(f"Tinanggihan ang order: {e}")
except MT4Error as e:
    print(f"Error sa SDK: {e}")
```

---

### Type Hints
Opsiyonal na static typing ng Python para sa mas magandang IDE support.

**Lahat ng code ng PyMT4 ay gumagamit ng type hints:**
```python
from typing import Optional

async def buy_market(
    self,
    symbol: str | None = None,
    *,
    lots: float | None = None,
    sl_pips: float | None = None,
    tp_pips: float | None = None,
) -> int:
    """Magbukas ng BUY market order. Ibinabalik ang ticket number."""
    ...
```

**Mga benepisyo:**

- IDE autocomplete
- Static type checking (mypy)
- Mahuli ang mga error bago ang runtime

---

### 🧱 Enums
Mga named constant para sa protobuf values.

**Ang mga enum ng PyMT4 ay nasa generated `mt4_term_api_*_pb2` modules:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# Order operation (ginagamit ng order_send)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# History sort mode
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> Sa antas ng Sugar, bihira kang direktang humawak ng enums — nagpapasa ka ng `"buy"` / `"sell"`,
> pip distances at prices, at minamapa ng SDK ang mga ito sa tamang enum values.

**Dokumentasyon:** [Sanggunian sa Paggamit ng Enums](ENUMS_USAGE_REFERENCE.md)

---

## Tingnan Din

- **[Sanggunian sa MT4Account API](../MT4Account/MT4Account.Master.Overview.md)** - Sanggunian sa low-level API
- **[Pangkalahatang-ideya ng MT4Service](../MT4Service/MT4Service.Overview.md)** - Typed facade API
- **[Sanggunian sa MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** - High-level Sugar API
- **[Pamamahala ng gRPC Stream](GRPC_STREAM_MANAGEMENT.md)** - Gabay sa streaming subscriptions
- **[Sanggunian sa Return Code](RETURN_CODES_REFERENCE.md)** - Sanggunian sa return codes
- **[Gabay sa User Code Sandbox](USERCODE_SANDBOX_GUIDE.md)** - Paano magsulat ng custom code
- **[Ang Una Mong Proyekto](Your_First_Project.md)** - Gabay sa setup at mabilisang simula
- **[Sanggunian sa Paggamit ng Enums](ENUMS_USAGE_REFERENCE.md)** - Lahat ng available na enums
- **[Gabay sa Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)** - Galugarin ang mga protobuf type

---

"Mag-trade nang ligtas, mag-code nang malinis, at nawa'y laging mag-await nang maayos ang iyong mga async function."
