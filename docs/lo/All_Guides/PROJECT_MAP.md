# 🗺️ ແຜນຜັງ project PyMT4

> project ທັງໝົດເປັນຕົ້ນໄມ້ທີ່ມີຄຳອະທິບາຍ ແລະລິ້ງ. **ລິ້ງຊີ້ໄປຫາ *ພາບລວມ* ຂອງແຕ່ລະສ່ວນ ບໍ່ແມ່ນໜ້າ method ແຕ່ລະຕົວ** — ເປີດພາບລວມເພື່ອເຈາະລົງໄປຫາ method ຂອງມັນ.

---

## 🧱 ສາມຊັ້ນ

PyMT4 ຖືກສ້າງເປັນສາມຊັ້ນທີ່ແຍກອອກຈາກກັນ. code ຂອງທ່ານສາມາດເຂົ້າໄດ້ທີ່ຊັ້ນໃດກໍໄດ້.

| ຊັ້ນ | ແຫຼ່ງ | ສິ່ງທີ່ມັນເຮັດ | ພາບລວມ |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | ຄວາມສະດວກຢູ່ເທິງ Service: SL/TP ອີງ pips, ຄຳນວນຂະໜາດຕາມຄວາມສ່ຽງ, ການປັບລາຄາ/ປະລິມານໃຫ້ເປັນມາດຕະຖານ, trailing/breakeven, ປິດ/ຍົກເລີກແບບຊຸດ, watchers. | [ພາບລວມ MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | facade ທີ່ມີປະເພດ: ລາຍເຊັນທີ່ໃຊ້ງ່າຍ (timeframe ແບບສະຕຣິງ, mask, ການຈັດລຳດັບ), ຂໍ້ມູນ Python ທີ່ແຍກອອກແລ້ວ (ບໍ່ມີ proto ດິບ). ສິ່ງທີ່ code ສ່ວນໃຫຍ່ໃຊ້. | [ພາບລວມ MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | gRPC ລະດັບຕ່ຳ: proto request/reply, ເຊື່ອມຕໍ່/session, ເຊື່ອມຕໍ່ໃໝ່ອັດຕະໂນມັດ, streaming. ທຸກສິ່ງອື່ນສ້າງຢູ່ເທິງຊັ້ນນີ້. | [ພາບລວມ MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
code ຂອງທ່ານ  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  MetaRPC gateway → MT4 terminal
```

---

## 🌳 ຕົ້ນໄມ້ຂອງ repository

- **`PyMT4/`** — ຮາກຂອງ repo (ຊັ້ນ SDK + project ສາທິດທີ່ຮັນໄດ້)
  - **`app/`** — ຊັ້ນລະດັບກາງ/ລະດັບສູງ
    - `MT4Service.py` — ແຫຼ່ງ **ຊັ້ນ 2** → [ພາບລວມ MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — ແຫຼ່ງ **ຊັ້ນ 3** → [ພາບລວມ MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (exception ຂອງໂດເມນ), `rate_limit.py`
  - **`package/MetaRpcMT4/`** — ຊັ້ນ gRPC ລະດັບຕ່ຳ (ມາພ້ອມ repo)
    - `mt4_account.py` — ແຫຼ່ງ **ຊັ້ນ 1** → [ພາບລວມ MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — stub gRPC / protobuf ທີ່ສ້າງຂຶ້ນ (ສັນຍາດິບ)
  - **`Strategy/`** — library ຍຸດທະສາດ (ຖືກນຳເຂົ້າໂດຍຕົວຢ່າງ orchestrator)
    - **`orchestrator/`** — orchestrator ທັງຫ້າຕົວ → [ພາບລວມຍຸດທະສາດ](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — preset ຍຸດທະສາດ ແລະ ຄວາມສ່ຽງ
  - **`examples/`** — ສາທິດທີ່ຮັນໄດ້ (ເມນູມີເລກ), ເປີດຈາກ `main.py`
    - `main.py` — ເມນູໂຕ້ຕອບ / ຕົວຮັນ CLI → [ເລີ່ມຕົ້ນໃຊ້](GETTING_STARTED.md)
    - **`0_common/`** — ຕົວຊ່ວຍຮ່ວມ (`demo_helpers.py`, `progress_bar.py`) + `settings.json` (ຂໍ້ມູນຢືນຢັນ MT4 ຂອງທ່ານ) · protobuf inspector (18) → [Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [ພາບລວມ MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [ພາບລວມ MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [ພາບລວມ MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [ພາບລວມຍຸດທະສາດ](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [UserCode Sandbox](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — ເວັບເອກະສານນີ້ (ເບິ່ງແຜນຜັງດ້ານລຸ່ມ)
  - `mkdocs.yml` — ການຕັ້ງຄ່າເວັບເອກະສານ · `.github/workflows/` — CI

---

## 📚 ຕົ້ນໄມ້ເອກະສານ

- **`docs/`**
  - [ໜ້າຫຼັກ](../index.md) — ໜ້າເລີ່ມຕົ້ນ
  - **`All_Guides/`** — ຄູ່ມື (ເລີ່ມຕົ້ນໃຊ້, project ທຳອິດຂອງທ່ານ, ຄຳສັບສະເພາະ, sync ກັບ async, gRPC Streaming, ENUM, ລະຫັດສົ່ງຄືນ, …); ເປີດເບິ່ງໃນແຖບນຳທາງຊ້າຍ ຫຼືໃນ [ເວັບເອກະສານ](https://metarpc.github.io/PyMT4/)
  - **`MT4Account/`** — ເອກະສານ gRPC ລະດັບຕ່ຳ → [ພາບລວມ](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(ມີໜ້າ method ແຕ່ລະຕົວຢູ່ພາຍໃນ)*
  - **`MT4Service/`** — ເອກະສານ facade ທີ່ມີປະເພດ → [ພາບລວມ](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(ມີໜ້າກຸ່ມແຕ່ລະກຸ່ມຢູ່ພາຍໃນ)*
  - **`MT4Sugar/`** — ເອກະສານ API ຄວາມສະດວກ → [ພາບລວມ](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(ມີໜ້າກຸ່ມແຕ່ລະກຸ່ມຢູ່ພາຍໃນ)*
  - **`Strategies/`** — orchestrator → [ພາບລວມ](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(ມີໜ້າຍຸດທະສາດແຕ່ລະຕົວຢູ່ພາຍໃນ)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — ຊັບພະຍາກອນ ແລະ ທີມ

> ໂຟນເດີ `MT4Account/`, `MT4Service/`, `MT4Sugar/` ແລະ `Strategies/` ເກັບໜ້າລາຍລະອຽດ. ແຜນຜັງນີ້ອອກແບບໃຫ້ລິ້ງພຽງ **ພາບລວມ** ຂອງພວກມັນ — ແຕ່ລະພາບລວມແມ່ນດັດຊະນີໄປຫາໜ້າຂອງມັນເອງ.

---

## 🎯 ຄວນໃຊ້ຊັ້ນໃດ?

- **ແອັບເທຣດສ່ວນໃຫຍ່ → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/).** SL/TP ອີງ pips, ການຄຳນວນຂະໜາດຕາມຄວາມສ່ຽງ ແລະການປັບຄ່າໃຫ້ເປັນມາດຕະຖານອັດຕະໂນມັດ ປົກປ້ອງທ່ານຈາກການຖືກປະຕິເສດເພາະລາຄາບໍ່ກົງ ຫຼືປະລິມານບໍ່ຖືກຕ້ອງ.
- **ການປະຕິບັດແບບກຳນົດເອງ → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/).** ການເອີ້ນທີ່ມີປະເພດ ເມື່ອທ່ານຈັດການຂະໜາດ/ການປັບຄ່າເອງ.
- **ການຄວບຄຸມລະດັບໂປຣໂຕຄອນ → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/).** ໂຄງສ້າງ proto ດິບ ແລະ stream.
