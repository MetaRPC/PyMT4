# ເຂດເວລາເຊີບເວີ

> ເຂດເວລາ / ຄ່າຊົດເຊີຍ UTC ຂອງເຊີບເວີເທຣດ — ຈັດເວລາປະທັບ ແລະ session ໃຫ້ກົງກັບເວລານາຍໜ້າ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.server_timezone(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **Payload:** `ServerTimezoneData`

## 💬 ຈຸດສຳຄັນ

* **ຄືຫຍັງ.** ຄ່າຊົດເຊີຍ UTC ຂອງເຊີບເວີນາຍໜ້າ (ແລະ ປ້າຍ/ແຫຼ່ງຂອງມັນ).
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ເວລາປະທັບຂອງເຊີບເວີຢູ່ໃນເວລານາຍໜ້າ; ສິ່ງນີ້ໃຫ້ທ່ານແປງໄປ/ມາຈາກ UTC ແລະ ຄິດເລື່ອງ session ການເທຣດ.
* **ໃຊ້ເມື່ອໃດ.** ເມື່ອສະແດງເວລາ, ຈັດຕາຕະລາງຕາມ session, ຫຼື ປຽບເວລາເຊີບເວີກັບ UTC.

---

## 🎯 ຈຸດປະສົງ

* ຄ່າຊົດເຊີຍ UTC ຂອງເຊີບເວີ (ວິນາທີ)
* ປ້າຍເຊີບເວີ/ເຂດເວລາ
* ຂໍ້ມູນແຫຼ່ງ ແລະ ການຢືນຢັນຂອງຄ່າຊົດເຊີຍ

---

## ລາຍເຊັນວິທີ

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message ServerTimezoneRequest {
}
```

**ຂໍ້ຄວາມ payload:**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // ປ້າຍເຊີບເວີ / ເຂດເວລາ
  int32 utc_offset_seconds = 2;       // ຄ່າຊົດເຊີຍຈາກ UTC, ເປັນວິນາທີ
  SERVER_TIMEZONE_SOURCE source = 3;  // enum: ວິທີກຳນົດຄ່າຊົດເຊີຍ
  Timestamp validated_utc = 4;        // ເວລາຢືນຢັນຄ່າຊົດເຊີຍຄັ້ງຫຼ້າສຸດ (UTC)
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `deadline` | datetime, ທາງເລືອກ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນຂອງການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຍົກເລີກ request. |

---

## ⬆️ ຂໍ້ມູນອອກ — `ServerTimezoneData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `server` | `str` | ປ້າຍເຊີບເວີ / ເຂດເວລາ |
| `utc_offset_seconds` | `int` | ຄ່າຊົດເຊີຍຈາກ UTC, ເປັນວິນາທີ (ເຊັ່ນ 3600 = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | ວິທີກຳນົດຄ່າຊົດເຊີຍ (enum, ເບິ່ງດ້ານລຸ່ມ) |
| `validated_utc` | `datetime` | ເວລາຢືນຢັນຄ່າຊົດເຊີຍຄັ້ງຫຼ້າສຸດ (protobuf Timestamp — ໃຊ້ `.ToDatetime()`) |

---

## 🧱 enum ທີ່ກ່ຽວຂ້ອງ (ຈາກ proto)

### `SERVER_TIMEZONE_SOURCE` — ຟິວ `source`

| ຄ່າຄົງທີ່ | ຄ່າ | ຄວາມໝາຍ |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | ບໍ່ຮູ້ແຫຼ່ງ |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | ອ່ານຄ່າຊົດເຊີຍສົດຈາກເຊີບເວີ |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | ຄ່າຊົດເຊີຍທີ່ຢືນຢັນຄັ້ງຫຼ້າສຸດ (cache) |

> ເຂົ້າເຖິງຜ່ານ `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE`.

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ຄ່າຊົດເຊີຍເປັນວິນາທີ.** ຫານດ້ວຍ 3600 ເພື່ອໄດ້ຊົ່ວໂມງ (ເຊັ່ນ `3600 → UTC+1`, `10800 → UTC+3`).
* **ເວລາເຊີບເວີ ກັບ UTC.** `account_summary` ສົ່ງຄືນທັງ `server_time` ແລະ `server_time_utc`; ການເອີ້ນນີ້ໃຫ້ຄ່າຊົດເຊີຍເພື່ອແປງເວລາປະທັບຂອງເຊີບເວີໃດກໍໄດ້ດ້ວຍຕົນເອງ.
* **DST.** ເຊີບເວີ FX ຫຼາຍແຫ່ງປ່ຽນຕາມເວລາອອມແສງ — ອ່ານຕອນເລີ່ມ session ແທນການຂຽນຄ່າຊົດເຊີຍຕາຍ.
* **ປ່ຽນນ້ອຍໃນ session** — ດຶງຄັ້ງດຽວແລ້ວເກັບໄວ້; ຣີເຟຣຊລາຍມື້ ຫຼື ເມື່ອເຊື່ອມຕໍ່ໃໝ່.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ພິມຄ່າຊົດເຊີຍຂອງເຊີບເວີ

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds}ວິ)  ແຫຼ່ງ={tz.source}")
    return tz
```

### 2) ແປງເວລາເຊີບເວີ ↔ UTC

ໃຊ້ຄ່າຊົດເຊີຍເພື່ອແປງເວລາປະທັບຂອງເຊີບເວີເປັນ UTC (ແລະ ກັບຄືນ).

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) ເປັນວັນສຸດສັບປະດາບໍ (ເວລາເຊີບເວີ)?

ຈຳກັດການເທຣດຕາມສັບປະດາຂອງນາຍໜ້າ ໂດຍໃຊ້ເວລາທ້ອງຖິ່ນຂອງເຊີບເວີ.

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # ເສົາ/ອາທິດ ຕາມເວລາເຊີບເວີ
```

---

## ⚠️ ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

* **ວິນາທີ, ບໍ່ແມ່ນຊົ່ວໂມງ.** `utc_offset_seconds` ເປັນວິນາທີ — ແປງກ່ອນຈັດຮູບແບບ.
* **ການເລື່ອນຂອງ DST.** ຢ່າເກັບຄ່າຊົດເຊີຍຂ້າມມື້; ນາຍໜ້າປ່ຽນຕາມເວລາອອມແສງ.
* **ຄຳນວນ session.** session ການເທຣດ ແລະ rollover ຖືກກຳນົດໃນເວລາເຊີບເວີ — ແປງກ່ອນປຽບກັບຕາຕະລາງ UTC.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ກໍລະນີປົກກະຕິ.** `utc_offset_seconds` ເປັນຄ່າທີ່ສົມເຫດສົມຜົນ (ປົກກະຕິເປັນຕົວຄູນຂອງ 1800) ແລະ `server` ບໍ່ວ່າງ.
* **ຄວາມສອດຄ່ອງ.** `account_summary().server_time` ລົບ `server_time_utc` ປະມານເທົ່າກັບ `utc_offset_seconds`.
* **ແປງໄປແລ້ວແປງກັບ.** `utc_to_server(server_to_utc(dt))` ສົ່ງຄືນ datetime ເດີມ.

---

## 📚 ເບິ່ງເພີ່ມ

* [ສະຫຼຸບບັນຊີ](../1. Account_Information/account_summary.md)
* [ປະຫວັດລາຄາ (OHLC)](quote_history.md)
* [ສັນຍາລັກ](symbols.md)

* **ກັບໄປຫາ:** [ສັນຍາລັກ ແລະ ລາຄາ — ພາບລວມ](Symbols_Quotes.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
