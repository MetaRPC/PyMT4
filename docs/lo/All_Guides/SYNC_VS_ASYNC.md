# method ແບບ synchronous ກັບ asynchronous — ໃຊ້ອັນໃດເມື່ອໃດ (Python)

> ເຂົ້າໃຈແບບຈຳລອງການປະຕິບັດໃນ PyMT4: ມັນເນັ້ນ **async ກ່ອນ**, ແລະວິທີຂັບເຄື່ອນຈາກ script, notebook ແລະ bot.

---

## 🎯 ສະບັບສັ້ນ

**PyMT4 ເປັນ asynchronous ຕັ້ງແຕ່ຕົ້ນຈົນຈົບ.** ທຸກ method ເຄືອຂ່າຍໃນ `MT4Account`,
`MT4Service` ແລະ `MT4Sugar` ແມ່ນ `async def` ແລະຕ້ອງຖືກ `await` ພາຍໃນ
event loop ຂອງ asyncio. **ບໍ່ມີ wrapper ເຄືອຂ່າຍແບບ synchronous ທີ່ບລັອກ** — ສະມາຊິກທີ່ບໍ່ແມ່ນ async
ມີພຽງຕົວຊ່ວຍທ້ອງຖິ່ນຂະໜາດນ້ອຍ (ຕົວຕັ້ງຄ່າເຊັ່ນ `set_defaults`,
ການຄຳນວນພາຍໃນເຊັ່ນ `breakeven_price`).

ດັ່ງນັ້ນ "sync vs async" ໃນ PyMT4 ແທ້ຈິງແລ້ວແມ່ນສອງຄຳຖາມທີ່ໃຊ້ງານໄດ້:

1. **ຂ້ອຍຈະຮັນ event loop ແນວໃດ?** — `asyncio.run(...)` ໃນ script, `await` ໂດຍກົງ
   ໃນ notebook (Jupyter/IPython ຮັນ loop ຢູ່ແລ້ວ).
2. **ຕາມລຳດັບ ຫຼື ພ້ອມກັນ?** — ການເອີ້ນ `await` ທຳມະດາແລ່ນທີລະອັນ;
   `asyncio.gather` ແລະ stream `async for` ແລ່ນວຽກພ້ອມກັນ.

---

## 🧭 ການເລືອກຮູບແບບ

| ດ້ານ | `await` ຕາມລຳດັບ | ພ້ອມກັນ (`gather` / streaming) |
|--------|--------------------|-----------------------------------|
| **ການບລັອກ thread** | ບໍ່ບລັອກ (await ຄືນຄວບຄຸມໃຫ້ loop) | ບໍ່ບລັອກ |
| **ປະລິມານຜ່ານ** | ທີລະການດຳເນີນການ | ຫຼາຍການດຳເນີນການ / ເຫດການກຳລັງດຳເນີນ |
| **ຂໍ້ມູນເວລາຈິງ** | ⚠️ ບໍ່ເໝາະສຳລັບ stream ຕໍ່ເນື່ອງ | ✅ ເໝາະສຳລັບ stream ຂອງ tick ແລະການເທຣດ |
| **ຄວາມງ່າຍ** | ງ່າຍທີ່ສຸດ, ອ່ານເປັນເສັ້ນຊື່ | ຕ້ອງລະວັງລຳດັບ/ການຍົກເລີກ |
| **ໃຊ້ສຳລັບ** | script, notebook, ວຽກຄັ້ງດຽວ | bot, ການເທຣດຫຼາຍສັນຍາລັກ, ບໍລິການ |

---

## ▶️ ການຮັນຈາກ script

ໃຊ້ `asyncio.run()` ເພື່ອເລີ່ມ loop, ແລ້ວ `await` ພາຍໃນ:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"ຍອດເງິນ: {summary.account_balance}, ມູນຄ່າສຸດທິ: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 ການຮັນຈາກ notebook (Jupyter / IPython)

notebook ຮັນ event loop ຢູ່ແລ້ວ, ດັ່ງນັ້ນທ່ານ `await` ໂດຍກົງ — **ຢ່າ** ເອີ້ນ
`asyncio.run()` (ມັນຈະຜິດພາດດ້ວຍ "event loop ກຳລັງແລ່ນຢູ່ແລ້ວ"):

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 ຮູບແບບການເຮັດວຽກພ້ອມກັນ

### 1. streaming ຂໍ້ມູນຕະຫຼາດ

tick ມາຮອດຢ່າງຕໍ່ເນື່ອງ. ຮັບພວກມັນດ້ວຍ `async for` ເພື່ອໃຫ້ loop ຂອງທ່ານບໍ່ບລັອກ:

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

ເບິ່ງ [ການຈັດການ stream gRPC](GRPC_STREAM_MANAGEMENT.md) ສຳລັບການຍົກເລີກ ແລະການທຳຄວາມສະອາດ.

### 2. ຄຳຮ້ອງຂໍພ້ອມກັນຫຼາຍສັນຍາລັກ

ຮັນການເອີ້ນທີ່ເປັນອິດສະຫຼະພ້ອມກັນດ້ວຍ `asyncio.gather` ແທນການ await
ທີລະອັນ:

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 ສະຫຼຸບ

- ທຸກສິ່ງທີ່ແຕະເຄືອຂ່າຍແມ່ນ `async` — ໃຫ້ `await` ສະເໝີ.
- ໃນ **script**, ຫໍ່ code ຂອງທ່ານໃນ `async def` ແລະເປີດດ້ວຍ `asyncio.run()`.
- ໃນ **notebook**, `await` ໂດຍກົງ (loop ມີຢູ່ແລ້ວ).
- ໃຊ້ `asyncio.gather` ແລະ `async for` ເມື່ອທ່ານຕ້ອງການການເຮັດວຽກພ້ອມກັນ ຫຼື stream ສົດ.
