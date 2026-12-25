# Server நேர மண்டலம்

> வர்த்தக server-இன் நேர மண்டலம் / UTC offset — timestamp-களையும் session-களையும் broker நேரத்திற்குச் சீரமைக்கவும்.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.server_timezone(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **Payload:** `ServerTimezoneData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** Broker server-இன் UTC offset (மற்றும் அதற்கான சிட்டை/மூலம்).
* **இது ஏன் தேவை.** Server timestamp-கள் broker நேரத்தில் உள்ளன; இது UTC-க்கு/இலிருந்து மாற்றவும், வர்த்தக session-களைப் புரிந்துகொள்ளவும் உதவும்.
* **எப்போது பயன்படுத்த வேண்டும்.** நேரங்களைக் காட்டும்போது, session-களைச் சுற்றி திட்டமிடும்போது, அல்லது server நேரத்தை UTC-உடன் ஒப்பிடும்போது.

---

## 🎯 நோக்கம்

* Server UTC offset (வினாடிகள்)
* Server/நேர மண்டல சிட்டை
* Offset-க்கான மூலமும் சரிபார்ப்புத் தகவலும்

---

## Method கையொப்பம்

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message ServerTimezoneRequest {
}
```

**Payload செய்தி:**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // server / நேர மண்டல சிட்டை
  int32 utc_offset_seconds = 2;       // UTC-இலிருந்து offset, வினாடிகளில்
  SERVER_TIMEZONE_SOURCE source = 3;  // enum: offset எவ்வாறு தீர்மானிக்கப்பட்டது
  Timestamp validated_utc = 4;        // offset கடைசியாகச் சரிபார்க்கப்பட்ட நேரம் (UTC)
}
```

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `ServerTimezoneData`

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `server` | `str` | Server / நேர மண்டல சிட்டை |
| `utc_offset_seconds` | `int` | UTC-இலிருந்து offset, வினாடிகளில் (எ.கா. 3600 = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | Offset எவ்வாறு தீர்மானிக்கப்பட்டது (enum, கீழே பார்க்கவும்) |
| `validated_utc` | `datetime` | Offset கடைசியாகச் சரிபார்க்கப்பட்ட நேரம் (protobuf Timestamp — `.ToDatetime()` பயன்படுத்தவும்) |

---

## 🧱 தொடர்புடைய enum-கள் (proto-இலிருந்து)

### `SERVER_TIMEZONE_SOURCE` — புலம் `source`

| மாறிலி | மதிப்பு | பொருள் |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | மூலம் தெரியவில்லை |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | Server-இலிருந்து நேரடியாகப் படிக்கப்பட்ட offset |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | கடைசியாகச் சரிபார்க்கப்பட்ட offset (cache செய்யப்பட்டது) |

> `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE` வழியாக அணுகவும்.

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **Offset வினாடிகளில் உள்ளது.** மணிகளுக்கு 3600-ஆல் வகுக்கவும் (எ.கா. `3600 → UTC+1`, `10800 → UTC+3`).
* **Server நேரம் மற்றும் UTC.** `account_summary` `server_time` மற்றும் `server_time_utc` இரண்டையும் திருப்பி அளிக்கும்; எந்த server timestamp-ஐயும் நீங்களே மாற்ற இந்த அழைப்பு offset-ஐத் தரும்.
* **DST.** பல FX server-கள் பகல்நேர சேமிப்புடன் மாறும் — offset-ஐ hard-code செய்வதற்குப் பதிலாக session தொடக்கத்தில் இதைப் படியுங்கள்.
* **Session-க்குள் அரிதாகவே மாறும்** — ஒருமுறை பெற்று cache செய்யுங்கள்; தினசரி அல்லது மறுஇணைப்பில் புதுப்பிக்கவும்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) Server offset-ஐ அச்சிடுதல்

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds}s)  source={tz.source}")
    return tz
```

### 2) Server நேரம் ↔ UTC மாற்றுதல்

Server timestamp-ஐ UTC-ஆக (மற்றும் திரும்ப) மாற்ற offset-ஐப் பயன்படுத்துங்கள்.

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) வார இறுதியா (server நேரம்)?

Server-உள்ளூர் நேரத்தைப் பயன்படுத்தி broker-இன் வாரத்தைச் சுற்றி வர்த்தகத்தைக் கட்டுப்படுத்துங்கள்.

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # server நேரத்தில் சனி/ஞாயிறு
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **வினாடிகள், மணிகள் அல்ல.** `utc_offset_seconds` வினாடிகள் — வடிவமைக்கும் முன் மாற்றவும்.
* **DST நகர்வு.** நாட்களுக்கு இடையே offset-ஐ cache செய்ய வேண்டாம்; broker-கள் பகல்நேர சேமிப்புடன் மாறும்.
* **Session கணக்கீடு.** வர்த்தக session-களும் rollover-உம் server நேரத்தில் வரையறுக்கப்படுகின்றன — UTC அட்டவணைகளுடன் ஒப்பிடும் முன் மாற்றவும்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **இயல்பான பாதை.** `utc_offset_seconds` நம்பத்தகுந்த மதிப்பு (பொதுவாக 1800-இன் பெருக்கம்) மேலும் `server` காலியாக இல்லை.
* **ஒத்திசைவு.** `account_summary().server_time` கழித்தல் `server_time_utc` ஏறக்குறைய `utc_offset_seconds`-க்குச் சமம்.
* **மாற்ற round-trip.** `utc_to_server(server_to_utc(dt))` அசல் datetime-ஐத் திருப்பி அளிக்கும்.

---

## 📚 மேலும் பார்க்க

* [கணக்குச் சுருக்கம்](../1. Account_Information/account_summary.md)
* [Quote வரலாறு (OHLC)](quote_history.md)
* [Symbol-கள்](symbols.md)

* **திரும்ப:** [Symbol-கள் மற்றும் Quote-கள் — மேலோட்டம்](Symbols_Quotes.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
