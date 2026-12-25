# Server အချိန်ဇုန်

> ကုန်သွယ်မှု server ၏ အချိန်ဇုန် / UTC offset — အချိန်တံဆိပ်နှင့် session များကို broker အချိန်နှင့် ကိုက်ညီအောင် ညှိရန်။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.server_timezone(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC ဝန်ဆောင်မှု:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **Payload:** `ServerTimezoneData`

## 💬 အဓိကအချက်များ

* **၎င်းသည် အဘယ်နည်း။** broker server ၏ UTC offset (နှင့် ၎င်းအတွက် အညွှန်း/ရင်းမြစ်)။
* **အဘယ်ကြောင့် လိုအပ်သနည်း။** Server အချိန်တံဆိပ်များသည် broker အချိန်ဖြစ်သည်၊ ဤနည်းဖြင့် UTC သို့/မှ ပြောင်းနိုင်ပြီး ကုန်သွယ်မှု session များကို ဆင်ခြင်နိုင်သည်။
* **မည်သည့်အခါ သုံးရမည်နည်း။** အချိန်များ ပြသချိန်၊ session ပတ်လည် အချိန်ဇယားဆွဲချိန်၊ သို့မဟုတ် server အချိန်ကို UTC နှင့် နှိုင်းယှဉ်ချိန်။

---

## 🎯 ရည်ရွယ်ချက်

* Server UTC offset (စက္ကန့်)
* Server/အချိန်ဇုန် အညွှန်း
* Offset အတွက် ရင်းမြစ်နှင့် စစ်ဆေးမှု အချက်အလက်

---

## နည်းလမ်း လက်မှတ်

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**တောင်းဆိုချက် မက်ဆေ့ချ်:**

```protobuf
message ServerTimezoneRequest {
}
```

**Payload မက်ဆေ့ချ်:**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // server / အချိန်ဇုန် အညွှန်း
  int32 utc_offset_seconds = 2;       // UTC မှ offset၊ စက္ကန့်ဖြင့်
  SERVER_TIMEZONE_SOURCE source = 3;  // enum: offset ကို မည်သို့ သတ်မှတ်ခဲ့သည်
  Timestamp validated_utc = 4;        // offset ကို နောက်ဆုံး စစ်ဆေးခဲ့သည့်အချိန် (UTC)
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် UTC အချိန်ကန့်သတ်ချက်။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | တောင်းဆိုမှုကို ရပ်တန့်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `ServerTimezoneData`

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `server` | `str` | Server / အချိန်ဇုန် အညွှန်း |
| `utc_offset_seconds` | `int` | UTC မှ offset၊ စက္ကန့်ဖြင့် (ဥပမာ 3600 = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | Offset ကို မည်သို့ သတ်မှတ်ခဲ့သည် (enum၊ အောက်တွင် ကြည့်ပါ) |
| `validated_utc` | `datetime` | Offset ကို နောက်ဆုံး စစ်ဆေးခဲ့သည့်အချိန် (protobuf Timestamp — `.ToDatetime()` သုံးပါ) |

---

## 🧱 ဆက်စပ် enum များ (proto မှ)

### `SERVER_TIMEZONE_SOURCE` — အကွက် `source`

| ကိန်းသေ | တန်ဖိုး | အဓိပ္ပာယ် |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | ရင်းမြစ် မသိ |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | Server မှ live ဖတ်ထားသော offset |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | နောက်ဆုံး စစ်ဆေးထားသော offset (cache) |

> `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE` မှတစ်ဆင့် ဝင်ရောက်ပါ။

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **Offset သည် စက္ကန့်ဖြစ်သည်။** နာရီအတွက် 3600 ဖြင့် စားပါ (ဥပမာ `3600 → UTC+1`၊ `10800 → UTC+3`)။
* **Server အချိန်နှင့် UTC။** `account_summary` သည် `server_time` နှင့် `server_time_utc` နှစ်ခုစလုံး ပြန်ပေးသည်၊ ဤခေါ်ဆိုမှုသည် server အချိန်တံဆိပ် မည်သည့်အရာကိုမဆို ကိုယ်တိုင် ပြောင်းရန် offset ကို ပေးသည်။
* **DST။** FX server များစွာသည် နေ့အလင်းရောင် ချွေတာချိန်နှင့်အတူ ရွှေ့သည် — offset ကို ပုံသေမရေးဘဲ session စတင်ချိန်တွင် ဖတ်ပါ။
* **Session အတွင်း ရှားရှားပါးပါး ပြောင်းသည်** — တစ်ကြိမ် ရယူပြီး cache လုပ်ပါ၊ နေ့စဉ် သို့မဟုတ် ပြန်ချိတ်ဆက်ချိန်တွင် ပြန်လည်ရယူပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) Server offset ကို ပုံနှိပ်ခြင်း

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds} စက္ကန့်)  ရင်းမြစ်={tz.source}")
    return tz
```

### 2) Server အချိန် ↔ UTC ပြောင်းခြင်း

Server အချိန်တံဆိပ်ကို UTC သို့ ပြောင်းရန် (နှင့် ပြန်ပြောင်းရန်) offset ကို သုံးပါ။

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) စနေ/တနင်္ဂနွေ ဖြစ်သလား (server အချိန်)?

Server ဒေသခံ အချိန်ကို အသုံးပြု၍ broker ၏ အပတ်ပတ်လည် ကုန်သွယ်မှုကို ကန့်သတ်ပါ။

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # server အချိန်ဖြင့် စနေ/တနင်္ဂနွေ
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **စက္ကန့်ဖြစ်ပြီး နာရီ မဟုတ်ပါ။** `utc_offset_seconds` သည် စက္ကန့်ဖြစ်သည် — ပုံစံချမီ ပြောင်းပါ။
* **DST ရွေ့လျားမှု။** နေ့ရက်များအကြား offset ကို cache မလုပ်ပါနှင့်၊ broker များသည် နေ့အလင်းရောင် ချွေတာချိန်နှင့်အတူ ရွှေ့သည်။
* **Session တွက်ချက်မှု။** ကုန်သွယ်မှု session နှင့် rollover ကို server အချိန်ဖြင့် သတ်မှတ်သည် — UTC အချိန်ဇယားနှင့် နှိုင်းယှဉ်မီ ပြောင်းပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **ပုံမှန်လမ်းကြောင်း။** `utc_offset_seconds` သည် ဖြစ်နိုင်သော တန်ဖိုးဖြစ်သည် (ပုံမှန်အားဖြင့် 1800 ၏ ဆတိုးကိန်း) နှင့် `server` ဗလာမဟုတ်ပါ။
* **ကိုက်ညီမှု။** `account_summary().server_time` မှ `server_time_utc` နုတ်ခြင်းသည် `utc_offset_seconds` နှင့် ခန့်မှန်းခြေ တူညီသည်။
* **ပြောင်းလဲမှု အပြန်အလှန်။** `utc_to_server(server_to_utc(dt))` သည် မူရင်း datetime ကို ပြန်ပေးသည်။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [အကောင့် အကျဉ်းချုပ်](../1. Account_Information/account_summary.md)
* [Quote မှတ်တမ်း (OHLC)](quote_history.md)
* [Symbol များ](symbols.md)

* **ပြန်သွားရန်:** [Symbol နှင့် Quote — အကျဉ်းချုပ်](Symbols_Quotes.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
