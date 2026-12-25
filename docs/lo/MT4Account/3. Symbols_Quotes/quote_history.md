# ປະຫວັດລາຄາ (OHLC)

> ປະຫວັດແທ່ງ OHLC ຂອງສັນຍາລັກ ແລະ timeframe ໃນຊ່ວງເວລາ — ແທ່ງທຽນສຳລັບກຣາຟ, ຕົວຊີ້ວັດ ແລະ backtest.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.quote_history(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **Payload:** `QuoteHistoryData`

## 💬 ຈຸດສຳຄັນ

* **ຄືຫຍັງ.** ລາຍການແທ່ງ OHLC ຂອງສັນຍາລັກໜຶ່ງ ໃນ timeframe ທີ່ເລືອກ, ລະຫວ່າງ `from_time` ແລະ `to_time`.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ການວາດກຣາຟ, ຕົວຊີ້ວັດ (SMA/ATR/…), ແລະ backtest.
* **ໃຊ້ເມື່ອໃດ.** ການວິເຄາະໃດກໍຕາມທີ່ຕ້ອງການແທ່ງທຽນ ແທນລາຄາສົດດຽວ.

---

## 🎯 ຈຸດປະສົງ

* ແທ່ງ OHLC ຂອງ timeframe (M1 … MN1)
* ຈຳກັດດ້ວຍຊ່ວງເວລາ from/to
* tick volume ແລະ spread ຕໍ່ແທ່ງ
* ສົ່ງຂໍ້ມູນໃຫ້ຕົວຊີ້ວັດ, ກຣາຟ ແລະ backtest

---

## ລາຍເຊັນວິທີ

```python
async def quote_history(
    self,
    symbol: str,
    timeframe: ENUM_QUOTE_HISTORY_TIMEFRAME,
    from_time: datetime,
    to_time: datetime,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // ໝາຍເຫດ camelCase
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**ຂໍ້ຄວາມ payload:**

```protobuf
message QuoteHistoryData {
  repeated HistoryQuote historical_quotes = 1;
}

message HistoryQuote {
  string symbol = 1;
  int32 index = 2;
  Timestamp time = 3;
  double open = 4;
  double close = 5;
  double high = 6;
  double low = 7;
  int64 real_volume = 8;
  int64 tick_volume = 9;
  int32 spread = 10;
  Timestamp time_utc = 11;
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `symbol` | `str` | ຊື່ສັນຍາລັກ. |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | timeframe ຂອງແທ່ງ (`QH_PERIOD_*`). |
| `from_time` | datetime | ຈຸດເລີ່ມຂອງຊ່ວງ (UTC). |
| `to_time` | datetime | ຈຸດສິ້ນຂອງຊ່ວງ (UTC). |
| `deadline` | datetime, ທາງເລືອກ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນຂອງການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຍົກເລີກ request. |

---

## ⬆️ ຂໍ້ມູນອອກ — `QuoteHistoryData`

`historical_quotes` — ລາຍການແທ່ງ `HistoryQuote`:

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | ເວລາເປີດແທ່ງ (ເຊີບເວີ / UTC) |
| `open` / `high` / `low` / `close` | `float` | ລາຄາ OHLC |
| `tick_volume` | `int` | ຈຳນວນ tick ໃນແທ່ງ |
| `real_volume` | `int` | ປະລິມານຈິງ (0 ຖ້ານາຍໜ້າບໍ່ໃຫ້) |
| `spread` | `int` | Spread ຂອງແທ່ງ, ເປັນ points |
| `symbol` | `str` | ສັນຍາລັກ |
| `index` | `int` | ດັດຊະນີແທ່ງໃນຊຸດ |

---

## 🧱 enum ທີ່ກ່ຽວຂ້ອງ (ຈາກ proto)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — ຂໍ້ມູນເຂົ້າ `timeframe`

| ຄ່າຄົງທີ່ | ຄວາມໝາຍ |
|----------|---------|
| `QH_PERIOD_M1` | 1 ນາທີ |
| `QH_PERIOD_M5` | 5 ນາທີ |
| `QH_PERIOD_M15` | 15 ນາທີ |
| `QH_PERIOD_M30` | 30 ນາທີ |
| `QH_PERIOD_H1` | 1 ຊົ່ວໂມງ |
| `QH_PERIOD_H4` | 4 ຊົ່ວໂມງ |
| `QH_PERIOD_D1` | 1 ມື້ |
| `QH_PERIOD_W1` | 1 ອາທິດ |
| `QH_PERIOD_MN1` | 1 ເດືອນ |

> ເຂົ້າເຖິງຜ່ານ `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1`. (ໝາຍເຫດ: ນີ້ແມ່ນ
> enum ຂອງ `market_info` ທີ່ວິທີນີ້ຕ້ອງການ — ບໍ່ແມ່ນ `QHB_PERIOD_*` ທີ່ຊື່ຄ້າຍກັນຈາກ
> ໂມດູນ `quote_history` ແຍກຕ່າງຫາກ.)

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ໃຊ້ enum ທີ່ຖືກ.** ວິທີນີ້ຕ້ອງການ `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`). ການສົ່ງຄ່າຈາກໂມດູນອື່ນຈະບໍ່ກົງ.
* **`from_time` / `to_time` ຕ້ອງມີ** ແລະ ເປັນ datetime (UTC) — ຊ່ວງນີ້ຈຳກັດຈຳນວນແທ່ງທີ່ໄດ້ກັບມາ.
* **`tick_volume` ກັບ `real_volume`.** ໃນ FX ນາຍໜ້າສ່ວນໃຫຍ່ລາຍງານ tick volume; `real_volume` ມັກເປັນ 0.
* **ແທ່ງຖືກຈັດຕາມເວລາ** ໂດຍ `time`; `index` ແມ່ນຕຳແໜ່ງໃນຊຸດ.
* **ສຳລັບລາຄາສົດດຽວ** ໃຊ້ [quote](quote.md); ສຳລັບ stream ສົດ ໃຊ້ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ດຶງແທ່ງລາຍຊົ່ວໂມງ N ແທ່ງຫຼ້າສຸດ

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def recent_bars(account, symbol: str = "EURUSD", hours: int = 48):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=hours), end,
    )
    bars = data.historical_quotes
    print(f"ໄດ້ {len(bars)} ແທ່ງ H1")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} vol={b.tick_volume}")
    return bars
```

### 2) ຄ່າສະເລ່ຍເຄື່ອນທີ່ແບບງ່າຍຂອງລາຄາປິດ

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def sma(account, symbol: str, period: int = 20):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=period * 2), end,
    )
    closes = [b.close for b in data.historical_quotes][-period:]
    if len(closes) < period:
        return None
    value = sum(closes) / period
    print(f"SMA({period}) {symbol} = {value:.5f}")
    return value
```

### 3) ຊ່ວງລາຍມື້ສະເລ່ຍ (14 ມື້ຫຼ້າສຸດ)

ການອ່ານຄວາມຜັນຜວນແບບ ATR ຢ່າງໄວຈາກແທ່ງລາຍມື້.

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def avg_daily_range(account, symbol: str = "EURUSD", days: int = 14):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_D1,
        end - timedelta(days=days * 2), end,
    )
    ranges = [b.high - b.low for b in data.historical_quotes][-days:]
    adr = sum(ranges) / len(ranges) if ranges else 0.0
    print(f"ADR({days}) {symbol} = {adr:.5f}")
    return adr
```

---

## ⚠️ ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

* **enum timeframe ຜິດ.** ໃຊ້ `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*` — ບໍ່ແມ່ນ `QHB_PERIOD_*` ຈາກໂມດູນອື່ນ.
* **ຊ່ວງກວ້າງເກີນໄປ.** timeframe ແຄບໃນຊ່ວງຍາວຈະສົ່ງຄືນແທ່ງຫຼາຍ — ຈຳກັດຊ່ວງໃຫ້ເທົ່າທີ່ຕ້ອງການ.
* **ແທ່ງສຸດທ້າຍຍັງບໍ່ຄົບ.** ແທ່ງຫຼ້າສຸດອາດຍັງກຳລັງສ້າງ; ໃຫ້ຖືວ່າເປັນຂໍ້ມູນຊົ່ວຄາວ.
* **ຜົນວ່າງ.** ວັນສຸດສັບປະດາ/ວັນພັກ ຫຼື ຊ່ວງນອກ session ອາດໄດ້ແທ່ງນ້ອຍ ຫຼື ບໍ່ມີ — ກວດກ່ອນດັດຊະນີ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ກໍລະນີປົກກະຕິ.** H1 ໃນ 48 ຊົ່ວໂມງຫຼ້າສຸດ ສົ່ງຄືນຈຳນວນແທ່ງທີ່ສົມເຫດສົມຜົນ ພ້ອມ `high >= low` ແລະ `low <= close <= high`.
* **ລຳດັບ.** ແທ່ງຂຶ້ນຕາມ `time`; ເວລາຂອງແທ່ງສຸດທ້າຍໃກ້ກັບຕອນນີ້.
* **ການປ່ຽນ timeframe.** D1 ໃນ 14 ມື້ ສົ່ງຄືນປະມານ 10–14 ແທ່ງ (ມື້ເທຣດ), ນ້ອຍກວ່າ H1 ຫຼາຍ.

---

## 📚 ເບິ່ງເພີ່ມ

* [ລາຄາ](quote.md)
* [ລາຄາຫຼາຍສັນຍາລັກ](quote_many.md)
* [On Symbol Tick (stream)](../5. Streaming_Methods/on_symbol_tick.md)

* **ກັບໄປຫາ:** [ສັນຍາລັກ ແລະ ລາຄາ — ພາບລວມ](Symbols_Quotes.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
