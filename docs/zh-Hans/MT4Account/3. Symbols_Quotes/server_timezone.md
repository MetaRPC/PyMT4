# 服务器时区

> 获取交易服务器的时区/UTC 偏移量，以便将时间戳和交易时段统一换算到经纪商时间。

**API 信息：**

* **底层 API：** `MT4Account.server_timezone(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.ServerTimezone`
* **RPC：** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **Payload：** `ServerTimezoneData`

## 💬 要点速览

* **功能。**返回经纪商服务器相对 UTC 的偏移量，以及对应的标签/来源。
* **用途。**服务器时间戳使用经纪商时区；通过此偏移量可与 UTC 相互换算，并判断交易时段。
* **适用时机。**显示时间、安排交易时段相关操作，或比较服务器时间与 UTC 时使用。

---

## 🎯 用途

* 获取服务器相对 UTC 的偏移量（秒）
* 获取服务器/时区标签
* 获取偏移量的来源和校验信息

---

## 方法签名

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message ServerTimezoneRequest {
}
```

**Payload 消息：**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // 服务器/时区标签
  int32 utc_offset_seconds = 2;       // 相对 UTC 的偏移量，单位为秒
  SERVER_TIMEZONE_SOURCE source = 3;  // enum：偏移量的判定来源
  Timestamp validated_utc = 4;        // 上次校验偏移量的时间（UTC）
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `ServerTimezoneData`

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `server` | `str` | 服务器/时区标签 |
| `utc_offset_seconds` | `int` | 相对 UTC 的偏移量，单位为秒（例如 3600 = UTC+1） |
| `source` | `SERVER_TIMEZONE_SOURCE`（`int`） | 偏移量的判定来源（enum，见下文） |
| `validated_utc` | `datetime` | 上次校验偏移量的时间（protobuf Timestamp，可使用 `.ToDatetime()`） |

---

## 🧱 相关 enum（来自 proto）

### `SERVER_TIMEZONE_SOURCE` — 字段 `source`

| 常量 | 值 | 含义 |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | 来源未知 |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | 从服务器实时读取偏移量 |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | 上次校验的偏移量（缓存值） |

> 通过 `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE` 访问。

---

## 🧩 注意事项与提示

* **偏移量单位是秒。**除以 3600 可换算为小时（例如 `3600 → UTC+1`，`10800 → UTC+3`）。
* **服务器时间与 UTC。**`account_summary` 同时返回 `server_time` 和 `server_time_utc`；此方法提供偏移量，便于自行换算任意服务器时间戳。
* **夏令时。**许多外汇服务器会随夏令时调整；应在交易时段开始时读取偏移量，不要将其写死。
* **一个交易时段内通常不会变化。**读取一次并缓存即可；每天或重新连接时更新。

---

## 🔗 使用示例

### 1）打印服务器偏移量

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f}（{tz.utc_offset_seconds} 秒），来源={tz.source}")
    return tz
```

### 2）服务器时间与 UTC 相互换算

使用偏移量将服务器时间戳换算成 UTC，也可反向换算。

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3）现在是周末吗（按服务器时间判断）？

根据经纪商所在时区的时间，在周末暂停交易。

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # 服务器时间的周六/周日
```

---

## ⚠️ 常见问题

* **单位是秒，不是小时。**`utc_offset_seconds` 的单位为秒；格式化前请先换算。
* **夏令时导致偏移变化。**不要跨日缓存同一偏移量；经纪商的服务器时间可能随夏令时调整。
* **交易时段计算。**交易时段和隔夜结算时间均按服务器时间定义；与 UTC 时间表比较前先进行换算。

---

## 🧪 测试建议

* **正常情况。**`utc_offset_seconds` 应为合理值（通常是 1800 的倍数），且 `server` 不为空。
* **一致性。**`account_summary().server_time` 与 `server_time_utc` 的差值应大致等于 `utc_offset_seconds`。
* **换算往返。**`utc_to_server(server_to_utc(dt))` 应返回原始 datetime。

---

## 📚 另请参阅

* [账户摘要](../1. Account_Information/account_summary.md)
* [报价历史（OHLC）](quote_history.md)
* [品种列表](symbols.md)

* **返回：**[品种与报价概览](Symbols_Quotes.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
