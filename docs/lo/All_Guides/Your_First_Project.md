# project ທຳອິດຂອງທ່ານໃນ 10 ນາທີ (Python)

> **ເລີ່ມໄວແບບລົງມືເຮັດ** — ສ້າງ project ເທຣດທີ່ໃຊ້ໄດ້ຈິງດ້ວຍ MetaTrader 4 ແລະ PyMT4 ຈາກສູນ.

---

## ຂັ້ນຕອນທີ 0: ຮັບ API Key ຂອງທ່ານ

ເພື່ອເຊື່ອມຕໍ່ໄປຍັງ endpoint ຂອງ MetaRPC (`mt4.mrpc.pro:443`), ໃຫ້ຮັບ API key ຂອງທ່ານ:
1. ລົງທະບຽນຟຣີທີ່ [https://mrpc.pro/signup](https://mrpc.pro/signup).
2. ສ້າງ API token ໃນ dashboard ຂອງທ່ານທີ່ [https://mrpc.pro/my](https://mrpc.pro/my).
3. ຕັ້ງ token ໃນສະພາບແວດລ້ອມ ຫຼືໃນການຕັ້ງຄ່າການເຊື່ອມຕໍ່.

---

## ຂັ້ນຕອນທີ 1: ສ້າງ project ຂອງທ່ານ

ສ້າງໂຟນເດີໃໝ່ສຳລັບ bot ເທຣດຂອງທ່ານ:

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

ຕິດຕັ້ງແພັກເກັດ:

```bash
pip install MetaRpcMT4
```

---

## ຂັ້ນຕອນທີ 2: ຂຽນ code ເທຣດຂອງທ່ານ

ສ້າງ `main.py` ແລະວາງໂປຣແກຣມຄົບຊຸດຕໍ່ໄປນີ້:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # ການສ້າງ Session ID ເມື່ອ Connect ແລະການຢືນຢັນຕົວຕົນຖືກຈັດການໃຫ້ອັດຕະໂນມັດ
    account = MT4Account(
        user=12345678,            # ບັນຊີເຂົ້າສູ່ລະບົບ MT4 ຂອງທ່ານ
        password="your_password",   # ລະຫັດຜ່ານ MT4 ຂອງທ່ານ
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # ຫຼື key ຂອງທ່ານຈາກ mrpc.pro/my
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # ຊື່ເຊີບເວີ MT4 ຂອງ broker ທ່ານ
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"ຍອດເງິນ: {summary.account_balance}, ມູນຄ່າສຸດທິ: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## ຂັ້ນຕອນທີ 3: ຮັນໂປຣແກຣມ

ຮັນ application ຂອງທ່ານ:

```bash
python main.py
```

ຜົນທີ່ຄາດວ່າຈະໄດ້ (ຄ່າຂຶ້ນກັບບັນຊີຂອງທ່ານ):

```text
ຍອດເງິນ: 10000.00, ມູນຄ່າສຸດທິ: 10000.00
```

---

## 🚀 ຂັ້ນຕອນຕໍ່ໄປ

ຂໍສະແດງຄວາມຍິນດີ! ທ່ານໄດ້ສ້າງການເຊື່ອມຕໍ່ gRPC ໂດຍກົງໄປຍັງ MetaTrader 4 ສຳເລັດແລ້ວ. ຕໍ່ໄປ:
- ສຳຫຼວດ **[gRPC Streaming](GRPC_STREAM_MANAGEMENT.md)** ເພື່ອຟັງ tick ສົດ.
- ເບິ່ງ **[ເອກະສານອ້າງອີງ API](../MT4Account/MT4Account.Master.Overview.md)** ສຳລັບ method ຫຼັກຂອງ terminal ທັງ 18 ຕົວ.
- ຮຽນຮູ້ກ່ຽວກັບການຈັດການຄວາມສ່ຽງລະດັບສູງ ແລະການປັບຄ່າໃຫ້ເປັນມາດຕະຖານອັດຕະໂນມັດໃນ **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)**.
