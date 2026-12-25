# Buod ng Account (RECOMMENDED)

> Kumpletong snapshot ng account (balance, equity, margin, leverage, currency, oras ng server) sa iisang tawag.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.account_summary(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **Payload:** `AccountSummaryData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Isang tawag na nagbabalik ng bawat mahalagang property ng account.
* **Bakit mo ito kailangan.** Pinakamabisang paraan para basahin ang balance/equity/margin nang sabay — isang round-trip sa halip na maraming tawag para sa iisang field.
* **Kailan gagamitin.** Sa simula ng session (banner / pagsusuri ng kawastuhan), at bago ang anumang desisyon sa risk o order.

---

## 🎯 Layunin

* RECOMMENDED na paraan para basahin ang estado ng account
* Balance, equity, at credit sa isang round-trip
* Login, pangalan, server, kumpanya
* Leverage at trade mode (DEMO/REAL)
* Currency at oras ng server

---

## Lagda ng method

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message AccountSummaryRequest {
}
```

**Payload message:**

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

## 🔽 Input

| Parameter | Type | Deskripsyon |
|-----------|------|-------------|
| `deadline` | datetime, opsyonal | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, opsyonal | Itakda para i-abort ang request. |

---

## ⬆️ Output — `AccountSummaryData`

| Field | Proto Type | Python Type | Deskripsyon |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | Numero ng account |
| `account_balance` | double | `float` | Balance sa deposit currency (hindi kasama ang floating P/L) |
| `account_equity` | double | `float` | Equity = balance + floating P/L ng mga bukas na order |
| `account_user_name` | string | `str` | May-ari ng account |
| `account_leverage` | int64 | `int` | Leverage (hal. 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | Pangalan ng broker |
| `account_currency` | string | `str` | Deposit currency (hal. USD) |
| `server_time` | Timestamp | `datetime` | Kasalukuyang oras ng server |
| `server_time_utc` | Timestamp | `datetime` | Kasalukuyang oras ng server sa UTC |
| `account_credit` | double | `float` | Credit sa deposit currency |
| `is_investor` | bool | `bool` | True kung kumonekta gamit ang investor (read-only) password |
| `utc_server_time_shift_minutes` | int32 | `int` | Paglipat ng oras ng server mula sa UTC, sa minuto |
| `server_utc_offset_seconds` | int32 | `int` | UTC offset ng server, sa segundo |
| `account_margin` | double | `float` | Margin na kasalukuyang ginagamit ng mga bukas na order |
| `account_margin_free` | double | `float` | Margin na available para sa bagong order |
| `account_margin_level` | double | `float` | Margin level % = equity / margin × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | Mode ng pagkalkula ng margin |
| `account_trade_allowed` | bool | `bool` | Pinapayagan ang trading sa account |
| `account_trade_expert` | bool | `bool` | Pinapayagan ang expert/automated trading |

---

## 🧱 Mga kaugnay na enum (mula sa proto)

### `EnumAccountTradeMode`

| Constant | Value | Kahulugan |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | Demo / practice account |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | Contest account |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | Real (live) account |

### `EnumAccountMarginMode`

| Constant | Value | Kahulugan |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | Retail, netting |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | Exchange margin model |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | Retail, hedging (karaniwan sa MT4) |

> Sa Python, i-access ang mga value sa pamamagitan ng pb2 module, hal. `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`.

---

## 🧩 Mga Tala at Tip

* **Mas mainam ang isang tawag kaysa marami.** Ibinabalik ng `account_summary()` ang balance, equity, margin, available margin, at margin level nang sabay — huwag hatiin ang mga ito sa ilang magkakahiwalay na tawag.
* **`balance` vs `equity`.** Hindi isinasama ng balance ang mga bukas na order; kasama sa equity ang floating P/L nila. Sa flat na account, magkapareho sila; kapag may bukas na order, ang `equity − balance` ang kasalukuyang floating P/L mo.
* **Nasa deposit currency ang pera.** Bawat monetary field ay nasa `account_currency`. Huwag itong ihalo sa quote currency ng instrument nang walang conversion.
* **Ang `margin_level` ay 0 kapag walang bukas na order** (ang paghahati sa zero margin ay iniuulat bilang 0), kaya maglagay ng guard bago ito ikumpara sa stop-out threshold.
* **Oras ng server.** Ang `server_time` / `server_time_utc` ay protobuf Timestamp — gamitin ang `.ToDatetime()`; sinasabi ng `server_utc_offset_seconds` ang offset ng broker.
* **Read-only na session.** Kung true ang `is_investor` (investor password) o false ang `account_trade_allowed`, tatanggihan ang mga trading call — suriin ang mga ito bago maglagay ng order.

---

## 🔗 Mga Halimbawa ng Paggamit

### 1) Banner sa simula ng session

Mag-print ng malinis na banner ng account kapag kumonekta ang bot mo — kapaki-pakinabang para sa logs at pagsusuri ng kawastuhan.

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
    print(f" Account #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" Broker : {s.account_company_name}")
    print(f" Balance: {s.account_balance:,.2f} {s.account_currency}")
    print(f" Equity : {s.account_equity:,.2f}  (floating {floating:+,.2f})")
    print(f" Margin : ginamit {s.account_margin:,.2f} / available {s.account_margin_free:,.2f}")
    print(f" Leverage 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) Risk check bago mag-trade

Tanggihan ang pagbubukas ng bagong order maliban kung kaya talaga ito ng account — isang guard na tatawagin mo bago ang bawat entry.

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("Hindi pinapayagan ang trading sa account na ito (read-only / naka-disable).")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"Masyadong mababa ang available margin: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # 0 ang margin_level kapag walang bukas — ipatupad lang ito kapag may ginagamit nang margin
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"Masyadong mababa ang margin level: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# paggamit:
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) Monitor ng equity / drawdown

I-poll ang equity sa isang interval at mag-alert kapag tumawid sa limit ang drawdown mula sa peak ng session.

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"equity={eq:,.2f} peak={peak:,.2f} drawdown={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[ALERT] drawdown {dd:.2f}% ≥ {max_dd_percent}% — isaalang-alang ang pagbawas ng risk")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ Mga Dapat Bantayan

* **Snapshot ito, hindi stream.** Ang equity/margin ay basahin sa isang sandali — muling i-query bago ang risk check o order, huwag i-cache ang mga ito sa paglipas ng oras.
* **`margin_level` == 0 kapag walang bukas.** I-guard ang `account_margin > 0` bago ikumpara ang level sa stop-out/entry threshold.
* **Hindi tugma ang currency.** Lahat ng money field ay nasa `account_currency`; nasa iyo ang pag-convert ng P/L ng instrument papunta sa currency ng account.
* **Read-only / naka-disable na account.** Ang `is_investor` o `account_trade_allowed == False` ay nangangahulugang tatanggihan ang mga order kahit magtagumpay ang tawag na ito.

---

## 🧪 Mga Mungkahi sa Pagsubok

* **Matagumpay na landas (demo).** May laman ang mga field; hindi empty ang `account_currency`; sa flat na account, `equity == balance` at `account_margin == 0`.
* **May bukas na order.** `equity != balance`, `account_margin > 0`, at ang `account_margin_level` ay makatwirang porsyento.
* **Risk check.** I-unit-test ang `can_open()` laban sa synthetic na summary (mababang available margin, investor session, naka-disable ang trading) at i-assert na tumatanggi ito.

---

## 📚 Tingnan din

* [Istatistika ng Trade](trade_stats.md)
* [Extrema ng Unrealized P/L](trade_unrealized_pl.md)
* [Kurba ng Equity](equity_history.md)
* [Stats + Equity + Mga Trade](trade_stats_equity_history.md)

* **Bumalik sa:** [Impormasyon ng Account — Pangkalahatang-ideya](Account_Information.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
