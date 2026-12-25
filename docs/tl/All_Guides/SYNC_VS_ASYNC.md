# Mga Synchronous at Asynchronous na Method - Kailan Gagamitin ang Alin (Python)

> Pag-unawa sa execution model sa PyMT4: **async-first** ito, at kung paano ito patakbuhin mula sa scripts, notebooks, at bots.

---

## 🎯 Ang maikling bersyon

**Asynchronous ang PyMT4 mula simula hanggang dulo.** Bawat network method sa `MT4Account`,
`MT4Service` at `MT4Sugar` ay `async def` at kailangang i-`await` sa loob ng
asyncio event loop. **Walang blocking synchronous network wrappers** — ang tanging
non-async members ay maliliit na local helpers (config setters tulad ng `set_defaults`,
internal calculations tulad ng `breakeven_price`).

Kaya ang "sync vs async" sa PyMT4 ay talagang dalawang praktikal na tanong:

1. **Paano ko patatakbuhin ang event loop?** — `asyncio.run(...)` sa script, direktang `await`
   sa notebook (may tumatakbo nang loop ang Jupyter/IPython).
2. **Sunod-sunod o sabay-sabay?** — ang plain `await` calls ay tumatakbo nang isa-isa;
   ang `asyncio.gather` at `async for` streams ay nagpapatakbo ng trabaho nang sabay-sabay.

---

## 🧭 Pagpili ng pattern

| Aspekto | Sunod-sunod na `await` | Sabay-sabay (`gather` / streaming) |
|--------|--------------------|-----------------------------------|
| **Pag-block ng thread** | Non-blocking (ibinibigay ng awaits ang loop) | Non-blocking |
| **Throughput** | Isang operation sa isang pagkakataon | Maraming operation / event na tumatakbo |
| **Real-time data** | ⚠️ Hindi ideal para sa tuloy-tuloy na streams | ✅ Perpekto para sa tick at trade streams |
| **Pagiging simple** | Pinakasimple, linear basahin | Kailangan ng ingat sa ordering/cancellation |
| **Gamitin para sa** | Scripts, notebooks, one-offs | Bots, multi-symbol trading, services |

---

## ▶️ Pagpapatakbo mula sa script

Gamitin ang `asyncio.run()` para simulan ang loop, pagkatapos ay mag-`await` sa loob:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"Balance: {summary.account_balance}, Equity: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 Pagpapatakbo mula sa notebook (Jupyter / IPython)

May tumatakbo nang event loop ang notebook, kaya direktang mag-`await` — **huwag** tawagin
ang `asyncio.run()` (mag-e-error ito nang "event loop is already running"):

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 Mga pattern ng concurrency

### 1. Streaming ng market data

Tuloy-tuloy dumarating ang ticks. Kunin ang mga ito gamit ang `async for` para hindi ma-block ang loop mo:

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

Tingnan ang [Pamamahala ng gRPC Stream](GRPC_STREAM_MANAGEMENT.md) para sa cancellation at cleanup.

### 2. Sabay-sabay na request sa iba't ibang symbol

Patakbuhin ang independent calls nang sabay gamit ang `asyncio.gather`, nang hindi
hinihintay ang mga ito nang isa-isa:

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 Buod

- Lahat ng humahawak sa network ay `async` — laging i-`await` ito.
- Sa **script**, ibalot ang code sa `async def` at ilunsad gamit ang `asyncio.run()`.
- Sa **notebook**, direktang mag-`await` (may loop na).
- Gamitin ang `asyncio.gather` at `async for` kapag kailangan mo ng concurrency o live streams.
