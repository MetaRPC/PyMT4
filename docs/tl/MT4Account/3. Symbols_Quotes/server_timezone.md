# Timezone ng server

> Ang timezone / UTC offset ng trade server — ihanay ang mga timestamp at session sa oras ng broker.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.server_timezone(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **Payload:** `ServerTimezoneData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Ang UTC offset ng server ng broker (at isang label/source para rito).
* **Bakit kailangan mo ito.** Ang mga timestamp ng server ay nasa oras ng broker; pinapayagan ka nitong mag-convert papunta/mula sa UTC at mag-isip tungkol sa trading session.
* **Kailan gagamitin.** Kapag nagpapakita ng oras, nagsi-schedule ayon sa session, o nagkukumpara ng oras ng server sa UTC.

---

## 🎯 Layunin

* UTC offset ng server (segundo)
* Label ng server/timezone
* Impormasyon ng source at validation para sa offset

---

## Lagda ng method

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mensahe ng request:**

```protobuf
message ServerTimezoneRequest {
}
```

**Mensahe ng payload:**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // label ng server / timezone
  int32 utc_offset_seconds = 2;       // offset mula sa UTC, sa segundo
  SERVER_TIMEZONE_SOURCE source = 3;  // enum: paano natukoy ang offset
  Timestamp validated_utc = 4;        // kailan huling na-validate ang offset (UTC)
}
```

---

## 🔽 Input

| Parameter | Type | Paglalarawan |
|-----------|------|-------------|
| `deadline` | datetime, optional | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, optional | I-set para i-abort ang request. |

---

## ⬆️ Output — `ServerTimezoneData`

| Field | Python Type | Paglalarawan |
|-------|-------------|-------------|
| `server` | `str` | Label ng server / timezone |
| `utc_offset_seconds` | `int` | Offset mula sa UTC, sa segundo (hal. 3600 = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | Paano natukoy ang offset (enum, tingnan sa ibaba) |
| `validated_utc` | `datetime` | Kailan huling na-validate ang offset (protobuf Timestamp — gamitin ang `.ToDatetime()`) |

---

## 🧱 Mga kaugnay na enum (mula sa proto)

### `SERVER_TIMEZONE_SOURCE` — field `source`

| Constant | Value | Kahulugan |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | Hindi alam ang source |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | Offset na binasa nang live mula sa server |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | Huling na-validate na offset (naka-cache) |

> I-access sa pamamagitan ng `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE`.

---

## 🧩 Mga tala at tip

* **Ang offset ay nasa segundo.** Hatiin sa 3600 para sa oras (hal. `3600 → UTC+1`, `10800 → UTC+3`).
* **Oras ng server vs UTC.** Ibinabalik ng `account_summary` ang parehong `server_time` at `server_time_utc`; ibinibigay ng tawag na ito ang offset para ikaw mismo ang mag-convert ng anumang timestamp ng server.
* **DST.** Maraming FX server ang nagshi-shift kasama ang daylight saving — basahin ito sa simula ng session sa halip na i-hard-code ang offset.
* **Bihirang magbago sa loob ng session** — kunin nang isang beses at i-cache; i-refresh araw-araw o sa reconnect.

---

## 🔗 Mga halimbawa ng paggamit

### 1) I-print ang offset ng server

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds}s)  source={tz.source}")
    return tz
```

### 2) I-convert ang oras ng server ↔ UTC

Gamitin ang offset para gawing UTC ang timestamp ng server (at pabalik).

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) Weekend ba (oras ng server)?

I-enable o i-disable ang trading ayon sa linggo ng broker gamit ang server-local time.

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # Sab/Lin sa oras ng server
```

---

## ⚠️ Mga dapat iwasan

* **Segundo, hindi oras.** Ang `utc_offset_seconds` ay segundo — i-convert bago i-format.
* **DST drift.** Huwag i-cache ang offset nang lampas sa mga araw; nagshi-shift ang mga broker kasama ang daylight saving.
* **Session math.** Ang trading session at rollover ay tinukoy sa oras ng server — i-convert bago ikumpara sa mga schedule sa UTC.

---

## 🧪 Mga mungkahi sa pagsubok

* **Karaniwang kaso.** Ang `utc_offset_seconds` ay makatwirang value (karaniwang multiple ng 1800) at hindi empty ang `server`.
* **Consistency.** Ang `account_summary().server_time` minus `server_time_utc` ay halos katumbas ng `utc_offset_seconds`.
* **Round-trip ng conversion.** Ibinabalik ng `utc_to_server(server_to_utc(dt))` ang orihinal na datetime.

---

## 📚 Tingnan din

* [Account Summary](../1. Account_Information/account_summary.md)
* [History ng quote (OHLC)](quote_history.md)
* [Mga Symbol](symbols.md)

* **Bumalik sa:** [Mga Symbol at Quote — Pangkalahatang-ideya](Symbols_Quotes.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
