# ເລີ່ມຕົ້ນໃຊ້ PyMT4

> **ຕັ້ງຄ່າໄວ ແລະ ພາບລວມ** — ເລີ່ມອັດຕະໂນມັດການເທຣດຂອງທ່ານດ້ວຍ PyMT4 (Python ສຳລັບ MetaTrader 4) ໄດ້ໃນບໍ່ກີ່ນາທີ.

---

## 🎯 PyMT4 ແມ່ນຫຍັງ?

**PyMT4** ແມ່ນ library Python ຝັ່ງລູກຄ້າສຳລັບໃຊ້ງານຈິງ ທີ່ປອດໄພດ້ານປະເພດ ໃຊ້ເຊື່ອມຕໍ່ກັບ terminal **MetaTrader 4** ຜ່ານ **gRPC** ປະສິດທິພາບສູງ. ມັນບໍ່ຕ້ອງໃຊ້ wrapper C++ DLL ທີ່ຊັບຊ້ອນ ແລະໃຫ້ເທຣດຜ່ານໂປຣແກຣມໄດ້ໂດຍກົງ ແລະໜ້າເຊື່ອຖື.

### 🌟 ຂໍ້ດີຫຼັກ
- **ປະລິມານຜ່ານສູງ**: gRPC streaming ແບບ native ສຳລັບ tick ລາຄາ ແລະການປະຕິບັດການເທຣດທີ່ໃຊ້ເວລາຕ່ຳກວ່າມິນລິວິນາທີ.
- **ສະຖາປັດຕະຍະກຳສາມຊັ້ນ**: gRPC ລະດັບຕ່ຳ (`MT4Account`), method wrapper ທີ່ມີປະເພດ (`MT4Service`), ແລະຄວາມສະດວກລະດັບສູງ (`MT4Sugar`).
- **ການເຊື່ອມຕໍ່ທີ່ທົນທານ**: ເຊື່ອມຕໍ່ໃໝ່ອັດຕະໂນມັດ, exponential backoff, ແລະການຟື້ນຟູ channel ແບບໂປ່ງໃສ.
- **ພ້ອມໃຊ້ງານຈິງ**: ຜ່ານການຢືນຢັນຄົບຖ້ວນໃນບັນຊີສະຖາບັນ, ລະບົບ hedge fund, ແລະ bot ຂາຍຍ່ອຍແບບອັດຕະໂນມັດ.

---

## 📦 ການຕິດຕັ້ງ

ຕິດຕັ້ງ PyMT4 ຜ່ານຕົວຈັດການແພັກເກັດ Python ມາດຕະຖານຂອງທ່ານ:

```bash
pip install MetaRpcMT4
```

---

## 🔑 API Key ແລະ ການຢືນຢັນຕົວຕົນ

ການເຊື່ອມຕໍ່ໄປຍັງ endpoint ການຜະລິດຂອງ MetaRPC (`mt4.mrpc.pro:443`) ຕ້ອງໃຊ້ API key:

1. **ລົງທະບຽນ**: ສ້າງບັນຊີຟຣີທີ່ [https://mrpc.pro/signup](https://mrpc.pro/signup).
2. **ສ້າງ API Key**: ໃນ dashboard ຂອງ MetaRPC Portal ທີ່ [https://mrpc.pro/my](https://mrpc.pro/my), ໄປທີ່ **API Keys** ເພື່ອສ້າງ ແລະສຳເນົາ API token ສ່ວນຕົວຂອງທ່ານ.
3. **ຕັ້ງຄ່າການເຊື່ອມຕໍ່**: ສົ່ງ API key / token ພ້ອມທີ່ຢູ່ເຊີບເວີ (`mt4.mrpc.pro:443`) ໃນການຕັ້ງຄ່າການເຊື່ອມຕໍ່ຂອງທ່ານ.

---

## 🆔 Account ID ອັດຕະໂນມັດ ແລະ ການຢືນຢັນຕົວຕົນ

endpoint ຂອງ MetaRPC ຕ້ອງການການຢືນຢັນຕົວຕົນ ແລະການຈັດການ session:
1. **`APIKey`**: token ຢືນຢັນຕົວຕົນສ່ວນຕົວຂອງທ່ານຈາກ [https://mrpc.pro/my](https://mrpc.pro/my) (ໄດ້ມາໂດຍການລົງທະບຽນທີ່ [https://mrpc.pro/signup](https://mrpc.pro/signup)). ສົ່ງໃນ header `APIKey`.
2. **`id`**: GUID ຂອງ terminal session ທີ່ `Connect` / `ConnectEx` ສົ່ງກັບມາ (`terminalInstanceGuid`).

> 💡 **ອັດຕະໂນມັດແບບລຽບງ່າຍ**: ທ່ານບໍ່ຈຳເປັນຕ້ອງເອີ້ນ `GetId` ຫຼືໃຫ້ header `id` ເມື່ອເຊື່ອມຕໍ່. ເຊີບເວີຈະສ້າງ session GUID ໃຫ້ອັດຕະໂນມັດເມື່ອເຊື່ອມຕໍ່ ແລະສົ່ງກັບໃຫ້ຜູ້ເອີ້ນ. SDK ຈະຈັບ Session ID ນີ້ໂດຍອັດຕະໂນມັດ ແລະແນບໄປພ້ອມ `APIKey` ຂອງທ່ານໃນທຸກ request ແລະ streaming subscription ຕໍ່ໄປ.

## 🔌 ຕົວຢ່າງການເຊື່ອມຕໍ່ແບບນ້ອຍທີ່ສຸດ

ນີ້ຄືຄວາມງ່າຍໃນການເລີ່ມຕົ້ນ `MT4Account`, ເຊື່ອມຕໍ່ກັບ terminal MetaTrader ຂອງທ່ານ, ແລະດຶງຍອດເງິນບັນຊີ:

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(f"ຍອດເງິນ: {summary.account_balance}, ມູນຄ່າສຸດທິ: {summary.account_equity}")
```

---

## 🗺️ ແຜນທາງການອ່ານເອກະສານ

ເພື່ອໃຊ້ PyMT4 ໃຫ້ໄດ້ປະໂຫຍດສູງສຸດ, ໃຫ້ອ່ານຕາມລຳດັບທີ່ແນະນຳນີ້:

1. **[project ທຳອິດຂອງທ່ານ](Your_First_Project.md)** — ສ້າງ ແລະຮັນ project ທີ່ໃຊ້ໄດ້ຈິງໃນ 10 ນາທີ.
2. **[ແຜນຜັງ project](PROJECT_MAP.md)** — ເຂົ້າໃຈສາມຊັ້ນສະຖາປັດຕະຍະກຳ ແລະລຳດັບການໂຕ້ຕອບ.
3. **[ຄຳສັບສະເພາະ](GLOSSARY.md)** — ຄຳສັບສຳຄັນຂອງ MetaTrader 4 ແລະການເທຣດແບບອັລກໍຣິທຶມ.
4. **[MT4 ສຳລັບຜູ້ເລີ່ມຕົ້ນ](MT4_For_Beginners.md)** — ຄູ່ມືຕັ້ງຄ່າ terminal ແລະບັນຊີສາທິດແບບເປັນຂັ້ນຕອນ.
5. **[gRPC Streaming](GRPC_STREAM_MANAGEMENT.md)** — ສະໝັກຮັບ tick, ເຫດການເທຣດ, ແລະການອັບເດດ ticket / ກຳໄລຂອງ order.
6. **[ລະຫັດສົ່ງຄືນ](RETURN_CODES_REFERENCE.md)** — ເອກະສານອ້າງອີງຄົບຖ້ວນຂອງລະຫັດສົ່ງຄືນຈາກ broker ແລະ gateway.
