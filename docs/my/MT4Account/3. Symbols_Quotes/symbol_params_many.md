# Symbol ပါရာမီတာများ

> Symbol တစ်ခုချင်းစီ၏ စည်းမျဉ်းစာအုပ်: ဒဿမနေရာ၊ lot ကန့်သတ်ချက်၊ stops အဆင့်၊ tick တန်ဖိုး၊ trade mode နှင့် အခြားအရာများ — symbol တစ်ခု သို့မဟုတ် အားလုံးအတွက်။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.symbol_params_many(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC ဝန်ဆောင်မှု:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **Payload:** `SymbolParamsManyData`

## 💬 အဓိကအချက်များ

* **၎င်းသည် အဘယ်နည်း။** Symbol များ၏ ကုန်သွယ်မှု သတ်မှတ်ချက် — order အရွယ်အစား သတ်မှတ်ရန်၊ ပတ်ဝိုင်းရန်နှင့် စစ်ဆေးရန် လိုအပ်သော နံပါတ်များ။
* **အဘယ်ကြောင့် လိုအပ်သနည်း။** volume/ဈေးနှုန်းကို ပုံမှန်ပြုလုပ်ရန်၊ broker ၏ အနည်းဆုံး stop အကွာအဝေးကို လိုက်နာရန်နှင့် pip တစ်ခုလျှင် ငွေ တွက်ချက်ရန်။
* **မည်သည့်အခါ သုံးရမည်နည်း။** အရွယ်အစား သတ်မှတ်ခြင်း သို့မဟုတ် order ပို့ခြင်းမပြုမီ၊ ရလဒ်ကို cache လုပ်ပြီး အခါအားလျော်စွာ ပြန်လည်ရယူပါ။

---

## 🎯 ရည်ရွယ်ချက်

* Volume အနည်းဆုံး / အများဆုံး / အဆင့် / ကန့်သတ်ချက်
* ဒဿမနေရာနှင့် point အရွယ်အစား (တိကျမှု)
* Stops နှင့် freeze အဆင့်များ (အနည်းဆုံး SL/TP အကွာအဝေး)
* Tick တန်ဖိုး / tick အရွယ်အစား / contract အရွယ်အစား (P/L တွက်ချက်မှု)
* Trade mode၊ execution mode၊ margin တွက်ချက်မှု mode
* Swap၊ margin၊ အခြေခံ/အမြတ်/margin ငွေကြေးများ

---

## နည်းလမ်း လက်မှတ်

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**တောင်းဆိုချက် မက်ဆေ့ချ်:**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // symbol တစ်ခု; အားလုံးအတွက် ချန်ထား/ဗလာ
}
```

**Payload မက်ဆေ့ချ်:**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo` တွင် အကွက် ၆၇ ခု ရှိသည်၊ ကုန်သွယ်မှုနှင့် သက်ဆိုင်သော အကွက်များကို အောက်တွင် ဖော်ပြထားသည်။

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `symbol_name` | str၊ ရွေးချယ်နိုင် | symbol တစ်ခုသာ ကန့်သတ်ပါ၊ symbol အားလုံးအတွက် ချန်ထားပါ။ |
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် UTC အချိန်ကန့်သတ်ချက်။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | တောင်းဆိုမှုကို ရပ်တန့်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `SymbolParamsManyData`

`symbol_infos` — `SymbolParamsManyInfo` စာရင်း။ အဓိက အကွက်များ (PascalCase အမည်များကို သတိပြုပါ):

**အထောက်အထားနှင့် တိကျမှု**

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `SymbolName` | `str` | Symbol အမည် |
| `Digits` | `int` | ဈေးနှုန်း ဒဿမနေရာ |
| `Point` | `float` | Point အရွယ်အစား (ဥပမာ 0.00001) |
| `SymDescription` | `str` | လူဖတ်နိုင်သော ဖော်ပြချက် |
| `Path` | `str` | Market Watch လမ်းကြောင်း/အမျိုးအစား |

**Volume (lot များ)**

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | Order တစ်ခုလျှင် အနည်းဆုံး / အများဆုံး lot |
| `VolumeStep` | `float` | Lot တိုးနှုန်း |
| `VolumeLimit` | `float` | Symbol တစ်ခုလျှင် စုစုပေါင်း volume အများဆုံး (0 = မရှိ) |

**ကုန်သွယ်မှု စည်းမျဉ်းများ**

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | ဈေးနှုန်းမှ SL/TP အတွက် အနည်းဆုံး အကွာအဝေး (point) |
| `TradeFreezeLevel` | `int` | ဈေးနှုန်းအနီး freeze အကွာအဝေး (point) |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | ခွင့်ပြုသည့်အရာ (အပြည့် / long သာ / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | Execution ပုံစံ |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | Margin တွက်ချက်မှု mode |

**P/L နှင့် ကုန်ကျစရိတ် တွက်ချက်မှု**

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | Lot ၁ ခုအတွက် tick တစ်ခုလျှင် ငွေ |
| `TradeTickSize` | `float` | Tick တစ်ခု၏ ဈေးနှုန်း ပြောင်းလဲမှု |
| `TradeContractSize` | `float` | Lot တစ်ခုလျှင် ယူနစ် |
| `SwapLong` / `SwapShort` | `float` | Swap နှုန်းများ |
| `MarginInitial` | `float` | Lot တစ်ခုလျှင် ကနဦး margin |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | Symbol ငွေကြေးများ |

**ဈေးနှုန်းများ** (`Bid`၊ `BidHigh`၊ `BidLow`၊ `AskHigh`၊ `AskLow`၊ `SessionOpen`၊ `SessionClose`၊ …) ကိုလည်း အဆင်ပြေစေရန် ထည့်ထားသည်။

---

## 🧱 ဆက်စပ် enum များ (proto မှ)

### `SP_ENUM_SYMBOL_TRADE_MODE` — အကွက် `TradeMode`

| ကိန်းသေ | တန်ဖိုး | အဓိပ္ပာယ် |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | ကုန်သွယ်မှု ပိတ်ထားသည် |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | Long သာ |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | Short သာ |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | ပိတ်ခြင်းသာ |
| `SYMBOL_TRADE_MODE_FULL` | 4 | အပြည့်အဝ ဝင်ရောက်ခွင့် |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — အကွက် `TradeExeMode`

| ကိန်းသေ | တန်ဖိုး | အဓိပ္ပာယ် |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | Request execution |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | ချက်ချင်း execution |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | Market execution |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | Exchange execution |

### `SP_ENUM_TRADE_CALC_MODE` — အကွက် `TradeCalcMode`

| ကိန်းသေ | တန်ဖိုး | အဓိပ္ပာယ် |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | Forex margin တွက်ချက်မှု |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | Futures margin တွက်ချက်မှု |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | CFD margin တွက်ချက်မှု |

> `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL` စသည်ဖြင့် ဝင်ရောက်ပါ။

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **PascalCase အကွက်အမည်များ။** အကွက်အများစုမှာ `Digits`၊ `Point`၊ `VolumeMin`၊ `TradeMode` ဖြစ်ပြီး စာလုံးအကြီးဖြင့် စသည်၊ API ၏ အခြားနေရာရှိ snake_case နှင့် မတူပါ။
* **Stops အဆင့်သည် point ဖြစ်ပြီး pip မဟုတ်ပါ။** `TradeStopsLevel` သည် point ဖြင့် အနည်းဆုံး SL/TP အကွာအဝေးဖြစ်သည် — `Point` ဖြင့် ပြောင်းပါ (၅ ဒဿမ symbol တွင် 1 pip = 10 points ဖြစ်ကြောင်း မှတ်ထားပါ)။
* **ဤသည်မှာ ပုံမှန်ပြုလုပ်မှု၏ ရင်းမြစ်ဖြစ်သည်။** `VolumeMin/Max/Step` သည် lot ကို ပတ်ဝိုင်းသည်၊ `Digits`/`Point` သည် ဈေးနှုန်းကို ပတ်ဝိုင်းသည်။ MT4Sugar ၏ `normalize_lot` / `normalize_price` သည် ဤအရာများပေါ်တွင် တည်ဆောက်ထားသည်။
* **တစ်ခု သို့မဟုတ် အားလုံး တောင်းဆိုပါ။** symbol တစ်ခုအတွက် `symbol_name` ပို့ပါ၊ ဇယားတစ်ခုလုံး ရယူရန် ချန်ထားပါ (ကြီးနိုင်သည်)။
* **Cache လုပ်ပါ။** ဤအရာများသည် နေ့တွင်း ရှားရှားပါးပါး ပြောင်းသည် — တစ်ကြိမ် ရယူပြီး ပြန်သုံးပါ၊ အခါအားလျော်စွာ ပြန်လည်ရယူပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) Broker စည်းမျဉ်းအတိုင်း lot ကို ပုံမှန်ပြုလုပ်ခြင်း

လိုချင်သော volume ကို မှန်ကန်သော အဆင့်ပေါ်တွင် ခွင့်ပြုထားသော `[min, max]` အပိုင်းအခြားသို့ ပတ်ဝိုင်းပါ။

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) ကျွန်ုပ်၏ SL သည် ဈေးနှုန်းမှ လုံလောက်စွာ ဝေးသလား?

Order မပို့မီ `TradeStopsLevel` နှင့် stop အကွာအဝေးကို စစ်ဆေးပါ။

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL နီးလွန်းသည်: {sl_distance_price:.5f} < အနည်းဆုံး {min_distance:.5f}")
        return False
    return True
```

### 3) Lot တစ်ခုအတွက် pip တစ်ခုလျှင် ငွေ

Risk အလိုက် အရွယ်အစား သတ်မှတ်ရန် pip တစ်ခု၏ P/L တန်ဖိုးကို တွက်ချက်ပါ။

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # ၅/၃ ဒဿမ symbol တွင် pip = point ၁၀ ခု၊ အခြားအခါ point ၁ ခု
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: lot {lots} အတွက် pip တစ်ခုလျှင် ~{value:.2f} {info.CurrencyProfit}")
    return value
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **PascalCase ဖြစ်ပြီး snake_case မဟုတ်ပါ။** `info.VolumeMin` ကို သုံးပါ၊ `info.volume_min` မဟုတ်ပါ — `AttributeError` လွယ်ကူစွာ ဖြစ်နိုင်သည်။
* **Point နှင့် pip။** `TradeStopsLevel`၊ `TradeFreezeLevel` နှင့် `Point` သည် point ဖြစ်သည်၊ pip အခြေခံ SL/TP နှင့် နှိုင်းယှဉ်မီ pip သို့ ပြောင်းပါ။
* **`TradeStopsLevel` သည် 0 ဖြစ်နိုင်သည်။** အချို့ broker များသည် 0 (အနည်းဆုံး မရှိ) ဟု အစီရင်ခံသည် — ထိုအခါ SL/TP သည် မည်သည့်နေရာတွင်မဆို ရှိနိုင်သော်လည်း `Digits` သို့ ပုံမှန်ပြုလုပ်ပါ။
* **"အားလုံး" အတွက် payload ကြီးသည်။** `symbol_name` ချန်ထားပါက symbol တိုင်း ပြန်ပေးသည် — တစ်ခုသာ လိုအပ်ပါက တစ်ခုသာ တောင်းဆိုပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **Symbol တစ်ခု။** `symbol_params_many("EURUSD").symbol_infos` တွင် `SymbolName == "EURUSD"` ရှိသော အကြောင်းအရာ တစ်ခု ရှိသည်။
* **ပုံမှန်ပြုလုပ်မှု။** `normalize_lot(..., 0.0234)` သည် `[VolumeMin, VolumeMax]` အတွင်း `VolumeStep` ၏ ဆတိုးကိန်းကို ပြန်ပေးသည်။
* **Symbol အားလုံး။** `symbol_name` ချန်ထားပါက အကြောင်းအရာ များစွာ ပြန်ပေးသည်၊ တစ်ခုချင်းစီတွင် အပေါင်း `Digits` နှင့် `VolumeStep` ရှိသည်။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [Tick တန်ဖိုးနှင့် အရွယ်အစား](tick_value_with_size.md)
* [Symbol များ](symbols.md)
* [နောက်ဆုံး Quote](quote.md)

* **ပြန်သွားရန်:** [Symbol နှင့် Quote — အကျဉ်းချုပ်](Symbols_Quotes.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
