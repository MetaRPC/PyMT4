# តំបន់ពេលវេលា server

> តំបន់ពេលវេលា / offset UTC របស់ server ជួញដូរ — តម្រឹមត្រាពេលវេលា និង session ទៅពេល broker។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.server_timezone(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.ServerTimezone`
* **RPC៖** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **Payload៖** `ServerTimezoneData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** offset UTC របស់ server broker (និងស្លាក/ប្រភពរបស់វា)។
* **ហេតុអ្វីត្រូវការ។** ត្រាពេលវេលា server ស្ថិតក្នុងពេល broker; នេះឱ្យអ្នកបម្លែងទៅ/ពី UTC និងគិតអំពី session ជួញដូរ។
* **ពេលណាត្រូវប្រើ។** ពេលបង្ហាញពេលវេលា, កំណត់ពេលតាម session ឬប្រៀបធៀបពេល server ជាមួយ UTC។

---

## 🎯 គោលបំណង

* offset UTC របស់ server (វិនាទី)
* ស្លាក server/តំបន់ពេលវេលា
* ព័ត៌មានប្រភព និងការផ្ទៀងផ្ទាត់សម្រាប់ offset

---

## ទម្រង់ហៅ

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ request៖**

```protobuf
message ServerTimezoneRequest {
}
```

**សារ payload៖**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // ស្លាក server / តំបន់ពេលវេលា
  int32 utc_offset_seconds = 2;       // offset ពី UTC ជាវិនាទី
  SERVER_TIMEZONE_SOURCE source = 3;  // enum៖ របៀបកំណត់ offset
  Timestamp validated_utc = 4;        // ពេល offset ត្រូវបានផ្ទៀងផ្ទាត់ចុងក្រោយ (UTC)
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `deadline` | datetime, ជាជម្រើស | ពេលកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ជាជម្រើស | កំណត់ដើម្បីបោះបង់ request។ |

---

## ⬆️ ទិន្នន័យចេញ — `ServerTimezoneData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `server` | `str` | ស្លាក server / តំបន់ពេលវេលា |
| `utc_offset_seconds` | `int` | offset ពី UTC ជាវិនាទី (ឧ. 3600 = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | របៀបកំណត់ offset (enum, មើលខាងក្រោម) |
| `validated_utc` | `datetime` | ពេល offset ត្រូវបានផ្ទៀងផ្ទាត់ចុងក្រោយ (protobuf Timestamp — ប្រើ `.ToDatetime()`) |

---

## 🧱 enum ពាក់ព័ន្ធ (ពី proto)

### `SERVER_TIMEZONE_SOURCE` — វាល `source`

| ថេរ | តម្លៃ | អត្ថន័យ |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | ប្រភពមិនស្គាល់ |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | offset អានផ្ទាល់ពី server |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | offset ដែលបានផ្ទៀងផ្ទាត់ចុងក្រោយ (រក្សាទុក) |

> ចូលប្រើតាម `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE`។

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **offset ជាវិនាទី។** ចែកនឹង 3600 ដើម្បីបានម៉ោង (ឧ. `3600 → UTC+1`, `10800 → UTC+3`)។
* **ពេល server និង UTC។** `account_summary` ត្រឡប់ទាំង `server_time` និង `server_time_utc`; ការហៅនេះផ្តល់ offset ដើម្បីឱ្យអ្នកបម្លែងត្រាពេលវេលា server ណាមួយដោយខ្លួនឯង។
* **DST។** server FX ជាច្រើនផ្លាស់តាមម៉ោងពន្លឺថ្ងៃ — អាននេះពេលចាប់ផ្តើម session ជំនួសការសរសេរ offset ជាប់ក្នុងកូដ។
* **កម្រផ្លាស់ប្តូរក្នុង session** — យកម្តងហើយរក្សាទុក; ធ្វើបច្ចុប្បន្នភាពប្រចាំថ្ងៃ ឬពេលភ្ជាប់ឡើងវិញ។

---

## 🔗 ឧទាហរណ៍ប្រើប្រាស់

### 1) បោះពុម្ព offset របស់ server

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds}វិ)  ប្រភព={tz.source}")
    return tz
```

### 2) បម្លែងពេល server ↔ UTC

ប្រើ offset ដើម្បីបម្លែងត្រាពេលវេលា server ទៅ UTC (និងត្រឡប់វិញ)។

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) តើឥឡូវជាចុងសប្តាហ៍ឬទេ (ពេល server)?

បិទការជួញដូរតាមសប្តាហ៍របស់ broker ដោយប្រើពេលមូលដ្ឋានរបស់ server។

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # សៅរ៍/អាទិត្យ តាមពេល server
```

---

## ⚠️ បញ្ហាដែលត្រូវប្រុងប្រយ័ត្ន

* **វិនាទី មិនមែនម៉ោង។** `utc_offset_seconds` ជាវិនាទី — បម្លែងមុនពេលធ្វើទម្រង់។
* **ការរអិល DST។** កុំរក្សា offset ឆ្លងថ្ងៃ; broker ផ្លាស់តាមម៉ោងពន្លឺថ្ងៃ។
* **គណនា session។** session ជួញដូរ និង rollover ត្រូវបានកំណត់តាមពេល server — បម្លែងមុនពេលប្រៀបធៀបជាមួយកាលវិភាគ UTC។

---

## 🧪 ការណែនាំសាកល្បង

* **ផ្លូវធម្មតា។** `utc_offset_seconds` ជាតម្លៃសមហេតុផល (ជាទូទៅពហុគុណនៃ 1800) ហើយ `server` មិនទទេ។
* **ភាពស៊ីសង្វាក់។** `account_summary().server_time` ដក `server_time_utc` ប្រហាក់ប្រហែលស្មើ `utc_offset_seconds`។
* **ការបម្លែងទៅមក។** `utc_to_server(server_to_utc(dt))` ត្រឡប់ datetime ដើម។

---

## 📚 មើលផងដែរ

* [សង្ខេបគណនី](../1. Account_Information/account_summary.md)
* [ប្រវត្តិ quote (OHLC)](quote_history.md)
* [បញ្ជី symbol](symbols.md)

* **ត្រឡប់ទៅ៖** [Symbol និង Quote — ទិដ្ឋភាពទូទៅ](Symbols_Quotes.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅមេ](../MT4Account.Master.Overview.md)
