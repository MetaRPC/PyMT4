# server の timezone を取得する

> 取引 server の timezone と UTC offset を取得します。timestamp や取引 session の時刻を broker の現地時刻に合わせる際に使えます。

**API 情報：**

* **low-level API：** `MT4Account.server_timezone(...)` (`package/MetaRpcMT4/mt4_account.py` で定義)
* **gRPC service:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **Payload:** `ServerTimezoneData`

## 💬 要点

* **概要：** broker server の UTC offset、server 名または timezone 名、offset の取得元を返します。
* **利用する理由：** server timestamp は broker の現地時刻です。この値を使って UTC と相互変換したり、取引 session の時刻を確認したりできます。
* **利用する場面：** 時刻の表示、session に合わせた schedule の作成、server 時刻と UTC の比較に使います。

---

## 🎯 取得できる情報

* server の UTC offset（秒）
* server 名またはtimezone の識別名
* offset の取得元と検証情報

---

## method の形式

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**request message：**

```protobuf
message ServerTimezoneRequest {
}
```

**payload message：**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // server 名または timezone 名
  int32 utc_offset_seconds = 2;       // UTC からの offset（秒）
  SERVER_TIMEZONE_SOURCE source = 3;  // enum：offset の判定方法
  Timestamp validated_utc = 4;        // 最終検証時刻（UTC）
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline です。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `ServerTimezoneData`

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `server` | `str` | server 名またはtimezone の識別名 |
| `utc_offset_seconds` | `int` | UTC からの offset（秒。例：3600 = UTC+1） |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | offset の取得元（下記enum） |
| `validated_utc` | `datetime` | offset を最後に検証した時刻（protobuf Timestamp。`.ToDatetime()`で変換） |

---

## 🧱 関連 enum（proto 定義）

### `SERVER_TIMEZONE_SOURCE` — field `source`

| Constant | Value | 意味 |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | 取得元不明 |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | server から取得した最新 offset |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | 最後に検証された offset（cache） |

> `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE` のように参照します。

---

## 🧩 補足とヒント

* **offset の単位は秒です。** 時間に換算するには3600で割ります（例：`3600 → UTC+1`、`10800 → UTC+3`）。
* **server 時刻と UTC：** `account_summary` は `server_time` と `server_time_utc` の両方を返します。この method の offset を使えば、ほかの server timestamp も変換できます。
* **DST：** 多くの FX server では daylight saving time に合わせて offset が変わります。固定値として扱わず、session 開始時に取得してください。
* **session 中に変わることはまれです。** 一度取得して cache し、毎日または reconnect 時に更新してください。

---

## 🔗 使用例

### 1）server の offset を表示

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f}（{tz.utc_offset_seconds}秒） 取得元={tz.source}")
    return tz
```

### 2）server 時刻と UTC を相互変換

offset を使い、server timestampをUTCに、またはUTCをserver 時刻に変換します。

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3）server 時刻で週末かどうかを確認

broker の現地時刻で週末かを判定し、週末の取引を制御します。

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # server 時刻で土曜／日曜
```

---

## ⚠️ 注意点

* **単位は時間ではなく秒です。** `utc_offset_seconds` は秒単位です。表示する前に時間へ換算してください。
* **DST によって変わります。** broker はdaylight saving timeに合わせてoffset を変更します。日をまたいで同じ値をcache し続けないでください。
* **session時刻の計算：** 取引sessionとrolloverはserver 時刻で定義されます。UTCのscheduleと比較する前に変換してください。

---

## 🧪 確認項目

* **正常値：** `utc_offset_seconds` が妥当な値（通常は1800の倍数）で、`server` が空でないこと。
* **整合性：** `account_summary().server_time` と `server_time_utc` の差が、おおむね `utc_offset_seconds` と一致すること。
* **相互変換：** `utc_to_server(server_to_utc(dt))` で元の datetime に戻ること。

---

## 📚 関連項目

* [口座サマリー](../1. Account_Information/account_summary.md)
* [quote 履歴（OHLC）](quote_history.md)
* [symbol 一覧](symbols.md)

* **戻る：** [symbol と quote — 概要](Symbols_Quotes.Overview.md) · [MT4Account — Master Overview](../MT4Account.Master.Overview.md)
