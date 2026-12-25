# 帳戶摘要（建議）

> 一次呼叫取得完整帳戶快照（餘額、淨值、保證金、槓桿、貨幣、伺服器時間）。

**API 資訊：**

* **低階 API：** `MT4Account.account_summary(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **Payload：** `AccountSummaryData`

## 💬 核心要點

* **功能。** 一次呼叫即可傳回所有必要的帳戶屬性。
* **用途。** 一次讀取餘額／淨值／保證金的最高效方式——只需一次呼叫，不必為單一欄位分別呼叫。
* **使用時機。** 工作階段開始時（顯示帳戶資訊／確認狀態），以及任何風險判斷或下單之前。

---

## 🎯 用途

* 讀取帳戶狀態的建議方式
* 一次呼叫取得餘額、淨值與信用額度
* 登入帳號、名稱、伺服器與公司
* 槓桿與交易模式（DEMO/REAL）
* 貨幣與伺服器時間

---

## 方法簽章

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message AccountSummaryRequest {
}
```

**Payload 訊息：**

```protobuf
message AccountSummaryData {
  int64 account_login = 1;
  double account_balance = 2;
  double account_equity = 3;
  string account_user_name = 4;
  int64 account_leverage = 5;
  EnumAccountTradeMode account_trade_mode = 6;
  string account_company_name = 7;
  string account_currency = 8;
  Timestamp server_time = 9;
  Timestamp server_time_utc = 15;
  double account_credit = 10;
  bool is_investor = 11;
  int32 utc_server_time_shift_minutes = 12;
  int32 server_utc_offset_seconds = 14;
  double account_margin = 13;
  double account_margin_free = 16;
  double account_margin_level = 17;
  EnumAccountMarginMode account_margin_mode = 18;
  bool account_trade_allowed = 19;
  bool account_trade_expert = 20;
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `deadline` | datetime，選填 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，選填 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `AccountSummaryData`

| 欄位 | Proto 型別 | Python 型別 | 說明 |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | 帳戶編號 |
| `account_balance` | double | `float` | 以入金貨幣計的餘額（不含浮動 P/L） |
| `account_equity` | double | `float` | 淨值 = 餘額 + 未結訂單的浮動 P/L |
| `account_user_name` | string | `str` | 帳戶持有人 |
| `account_leverage` | int64 | `int` | 槓桿（例如 100 = 1:100） |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | 經紀商名稱 |
| `account_currency` | string | `str` | 入金貨幣（例如 USD） |
| `server_time` | Timestamp | `datetime` | 目前伺服器時間 |
| `server_time_utc` | Timestamp | `datetime` | 目前伺服器時間（UTC） |
| `account_credit` | double | `float` | 以入金貨幣計的信用額度 |
| `is_investor` | bool | `bool` | 以投資人（唯讀）密碼連線時為 True |
| `utc_server_time_shift_minutes` | int32 | `int` | 伺服器時間相對 UTC 的偏移（分鐘） |
| `server_utc_offset_seconds` | int32 | `int` | 伺服器 UTC 偏移（秒） |
| `account_margin` | double | `float` | 未結訂單目前占用的保證金 |
| `account_margin_free` | double | `float` | 可用於新訂單的可用保證金 |
| `account_margin_level` | double | `float` | 保證金水準 % = 淨值 / 保證金 × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | 保證金計算模式 |
| `account_trade_allowed` | bool | `bool` | 帳戶是否允許交易 |
| `account_trade_expert` | bool | `bool` | 是否允許 Expert／自動交易 |

---

## 🧱 相關 enum（來自 proto）

### `EnumAccountTradeMode`

| 常數 | 值 | 含義 |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | 模擬／練習帳戶 |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | 競賽帳戶 |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | 真實（實盤）帳戶 |

### `EnumAccountMarginMode`

| 常數 | 值 | 含義 |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | 零售帳戶，淨額結算 |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | 交易所保證金模型 |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | 零售帳戶，避險模式（MT4 常見） |

> 在 Python 中透過 pb2 模組存取這些值，例如 `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`。

---

## 🧩 注意事項與提示

* **一次呼叫勝過多次。** `account_summary()` 會同時傳回餘額、淨值、保證金、可用保證金與保證金水準——不要為這些欄位拆成多次呼叫。
* **`balance` 與 `equity`。** 餘額不含未結訂單；淨值則包含其浮動 P/L。沒有未結訂單時兩者相等；有未結訂單時，`equity − balance` 就是目前的浮動 P/L。
* **金額以入金貨幣計價。** 每個金額欄位都使用 `account_currency`。未經換算，不要與商品的報價貨幣混用。
* **沒有未結訂單時 `margin_level` 為 0**（保證金為 0 時相除會回報為 0），因此與強制平倉門檻比較前應先檢查。
* **伺服器時間。** `server_time` / `server_time_utc` 是 protobuf Timestamp——請使用 `.ToDatetime()`；`server_utc_offset_seconds` 表示經紀商的時區偏移。
* **唯讀工作階段。** 若 `is_investor` 為 true（投資人密碼）或 `account_trade_allowed` 為 false，交易呼叫會被拒絕——下單前請先檢查這兩個欄位。

---

## 🔗 使用範例

### 1) 工作階段開始時顯示帳戶資訊

機器人連線後列印清楚的帳戶資訊，方便寫入日誌並確認狀態。

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

MODE = {
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_DEMO: "DEMO",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_CONTEST: "CONTEST",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL: "REAL",
}

async def print_banner(account):
    s = await account.account_summary()
    floating = s.account_equity - s.account_balance
    print("=" * 52)
    print(f" 帳戶 #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" 經紀商：{s.account_company_name}")
    print(f" 餘額：{s.account_balance:,.2f} {s.account_currency}")
    print(f" 淨值：{s.account_equity:,.2f}  （浮動 {floating:+,.2f}）")
    print(f" 保證金：已用 {s.account_margin:,.2f} / 可用保證金 {s.account_margin_free:,.2f}")
    print(f" 槓桿 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) 下單前的風險檢查

除非帳戶確實能承受，否則拒絕開立新訂單——每次進場前都應呼叫此檢查。

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("此帳戶不允許交易（唯讀／已停用）。")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"可用保證金過低：{s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # 沒有未結訂單時 margin_level 為 0——只有已占用保證金時才強制檢查
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"保證金水準過低：{s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# 用法：
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) 淨值／回撤監控

依固定間隔輪詢淨值，當相對工作階段峰值的回撤超過上限時發出提醒。

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"淨值={eq:,.2f} 峰值={peak:,.2f} 回撤={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[ALERT] 回撤 {dd:.2f}% ≥ {max_dd_percent}% — 建議降低風險")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ 常見陷阱

* **這是快照，不是串流。** 淨值／保證金是某一時刻的讀值——風險檢查或下單前應重新查詢，不要跨時間快取。
* **沒有未結訂單時 `margin_level` == 0。** 將水準與強制平倉／進場門檻比較前，先確認 `account_margin > 0`。
* **貨幣不一致。** 所有金額欄位都使用 `account_currency`；將商品 P/L 換算成帳戶貨幣需自行處理。
* **唯讀／已停用帳戶。** `is_investor` 或 `account_trade_allowed == False` 代表即使此呼叫成功，訂單仍會被拒絕。

---

## 🧪 測試建議

* **成功路徑（模擬帳戶）。** 欄位皆有值；`account_currency` 不為空；沒有未結訂單時 `equity == balance` 且 `account_margin == 0`。
* **有未結訂單時。** `equity != balance`、`account_margin > 0`，且 `account_margin_level` 為合理的百分比。
* **風險檢查。** 以合成摘要（可用保證金過低、投資人工作階段、禁止交易）對 `can_open()` 做單元測試，並確認它會拒絕開倉。

---

## 📚 另請參閱

* [交易統計](trade_stats.md)
* [未實現 P/L 極值](trade_unrealized_pl.md)
* [淨值曲線](equity_history.md)
* [統計 + 淨值 + 交易](trade_stats_equity_history.md)

* **返回：** [帳戶資訊 — 概覽](Account_Information.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
