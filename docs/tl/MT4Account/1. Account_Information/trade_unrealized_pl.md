# Extrema ng Unrealized P/L

> Para sa bawat bukas na order, ang **pinakamahusay at pinakamasamang floating P/L** na naabot nito (kasama ang timestamp) — klasikong MFE / MAE excursion data.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.trade_unrealized_pl(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **Payload:** `TradeUnrealizedPLData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Bawat bukas na order, ang maximum favorable (`max_unrealized_pl`) at maximum adverse (`min_unrealized_pl`) na floating P/L na naabot mula nang mabuksan ito, bawat isa ay may timestamp.
* **Bakit mo ito kailangan.** Pagsusuri ng MFE/MAE — gaano kalayo tumatakbo ang trade pabor sa iyo bago ka mag-exit, at gaano kalalim ang pagbaba bago makabawi.
* **Kailan gagamitin.** Pag-tune ng paglalagay ng stop-loss / take-profit at trailing logic mula sa aktwal na kilos ng trade.

---

## 🎯 Layunin

* Tingnan ang peak profit na naabot ng bawat bukas na order (MFE)
* Tingnan ang pinakamalalim na drawdown na nalampasan ng bawat bukas na order (MAE)
* Timestamp ng parehong extrema (server at UTC)
* Gabayan ang mga desisyon sa SL/TP at trailing batay sa data

---

## Lagda ng method

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // ISO-8601 simula; empty = buong history
  string from_utc = 2;   // ISO-8601 simula sa UTC
}
```

**Payload message:**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // kailan naabot ang peak profit
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — pinakamahusay na floating P/L
  Timestamp min_unrealized_time = 6;      // kailan naabot ang pinakamalalim na loss
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — pinakamasamang floating P/L
}
```

---

## 🔽 Input

| Parameter | Type | Deskripsyon |
|-----------|------|-------------|
| `from_time` | datetime, opsyonal | Simula ng window; ise-serialize sa ISO-8601 string. Alisin para sa buong history. |
| `deadline` | datetime, opsyonal | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, opsyonal | Itakda para i-abort ang request. |

---

## ⬆️ Output — `TradeUnrealizedPLData`

| Field | Python Type | Deskripsyon |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | Isang entry bawat order na may excursion data |

Bawat `TradeUnrealizedExtremaData`:

| Field | Python Type | Deskripsyon |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket ng order |
| `symbol` | `str` | Symbol |
| `max_unrealized_pl` | `float` | **MFE** — pinakamataas na floating P/L na naabot |
| `max_unrealized_time` / `_utc` | `datetime` | Kailan nangyari ang MFE (server / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — pinakamababang floating P/L na naabot |
| `min_unrealized_time` / `_utc` | `datetime` | Kailan nangyari ang MAE (server / UTC) |

---

## 🧩 Mga Tala at Tip

* **MFE vs MAE.** Ang `max_unrealized_pl` ay kung gaano kaganda ang naging takbo ng trade (Maximum Favorable Excursion); ang `min_unrealized_pl` ay kung gaano ito naging masama (Maximum Adverse Excursion). Parehong *floating* na value habang bukas ang order, hindi ang realized na resulta.
* **Gamitin ito para sukatin ang stops.** Kung regular na bumababa ang mga panalo sa −15 pips (MAE) bago tumakbo, masyadong masikip ang −10 pip stop. Kung malayo ang MFE sa aktwal mong exit, nag-iiwan ng pera sa mesa ang TP mo.
* **Mahalaga ang sign.** Karaniwang ≥ 0 ang `max_unrealized_pl` at karaniwang ≤ 0 ang `min_unrealized_pl`, pero ang trade na hindi kailanman naging profitable ay maaaring may negative na MFE — huwag ipagpalagay na positive.
* **Protobuf Timestamp ang mga timestamp** — i-convert gamit ang `.ToDatetime()`.
* **Sinasaklaw ng `from_time` ang set**; alisin para sa lahat ng available.

---

## 🔗 Mga Halimbawa ng Paggamit

### 1) Talahanayan ng MFE / MAE

Ipakita, bawat order, kung gaano ito tumakbo pabor sa iyo at gaano kalalim ang pagbaba.

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'Ticket':>10} {'Symbol':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) Masyado bang masikip ang stops ko?

Hanapin ang mga panalo na unang bumaba sa ilalim ng tubig — sinasabi ng MAE nila ang distansya ng stop na talagang kailangan nila.

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # pinakamalalim muna
    print(f"{len(deep)} order ang bumaba sa ibaba ng {threshold:.2f} bago ngayon:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f} noong {when:%Y-%m-%d %H:%M}")
```

### 3) Detector ng naibalik na profit

I-highlight ang mga order na umabot sa matibay na peak — mga kandidato kung saan mas marami sanang na-lock ng trailing stop o mas maagang TP.

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: umabot sa peak na {e.max_unrealized_pl:.2f} "
                  f"(pinakamasama {e.min_unrealized_pl:.2f}) — suriin ang exit/trailing")
```

---

## ⚠️ Mga Dapat Bantayan

* **Mga bukas na order lang.** Inilalarawan ng mga extrema na ito ang paglalakbay hanggang ngayon ng kasalukuyang bukas na order; para sa resulta ng closed trade, gamitin ang [orders_history](../2. Orders_History/orders_history.md) o [trade_stats](trade_stats.md).
* **Floating, hindi realized.** Hindi ibig sabihin ng mataas na MFE na nakuha mo ito — iyon mismo ang punto ng pagsusuri ng naibalik na profit.
* **Empty kapag flat.** Kapag walang bukas na order, empty ang `extrema` — hawakan ang kaso na zero.

---

## 🧪 Mga Mungkahi sa Pagsubok

* **May bukas na order.** Hindi empty ang `extrema`; sa bawat entry, `max_unrealized_pl >= min_unrealized_pl`.
* **Flat na account.** Nagbabalik ng empty na listahan ng `extrema` nang walang error.
* **Sanity/correctness check ng timestamp.** Ang `min_unrealized_time` / `max_unrealized_time` ay nagko-convert sa datetime na kasunod ng open time ng order.

---

## 📚 Tingnan din

* [Buod ng Account](account_summary.md)
* [Istatistika ng Trade](trade_stats.md)
* [Kurba ng Equity](equity_history.md)
* [Stats + Equity + Mga Trade](trade_stats_equity_history.md)

* **Bumalik sa:** [Impormasyon ng Account — Pangkalahatang-ideya](Account_Information.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
