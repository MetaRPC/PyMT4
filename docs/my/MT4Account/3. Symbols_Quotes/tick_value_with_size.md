# Tick တန်ဖိုးနှင့် အရွယ်အစား

> Symbol တစ်ခုချင်းစီ၏ tick တန်ဖိုး၊ tick အရွယ်အစားနှင့် contract အရွယ်အစား — P/L နှင့် risk အခြေခံ position sizing အတွက် ထည့်သွင်းချက်များ။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.tick_value_with_size(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC ဝန်ဆောင်မှု:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **Payload:** `TickValueWithSizeData`

## 💬 အဓိကအချက်များ

* **၎င်းသည် အဘယ်နည်း။** တောင်းဆိုထားသော symbol တစ်ခုချင်းစီအတွက်: tick တစ်ခု၏ ငွေတန်ဖိုး၊ tick တစ်ခု၏ ဈေးနှုန်းအရွယ်အစားနှင့် contract အရွယ်အစား (lot တစ်ခုလျှင် ယူနစ်)။
* **အဘယ်ကြောင့် လိုအပ်သနည်း။** pip ကို ငွေသို့ ပြောင်းရန် — pip တစ်ခုလျှင် ငွေ၊ P/L ခန့်မှန်းချက်နှင့် risk အခြေခံ lot sizing။
* **မည်သည့်အခါ သုံးရမည်နည်း။** ဒေါ်လာ/ရာခိုင်နှုန်း risk မှ position အရွယ်အစား တွက်ချက်ချိန်၊ သို့မဟုတ် ရွေ့လျားမှု တန်ဖိုးသတ်မှတ်ချိန်။

---

## 🎯 ရည်ရွယ်ချက်

* Tick တန်ဖိုး (lot ၁ ခုအတွက် tick တစ်ခုလျှင် ငွေ)
* Tick အရွယ်အစား (tick တစ်ခု၏ ဈေးနှုန်း ပြောင်းလဲမှု)
* Contract အရွယ်အစား (lot တစ်ခုလျှင် ယူနစ်)
* ပေါ့ပါးသည် — sizing အတွက် လိုအပ်သော နံပါတ်များသာ

---

## နည်းလမ်း လက်မှတ်

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**တောင်းဆိုချက် မက်ဆေ့ချ်:**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**Payload မက်ဆေ့ချ်:**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // tick တစ်ခုလျှင် ငွေ၊ lot ၁ ခု
  double TradeTickSize = 4;       // tick တစ်ခုလျှင် ဈေးနှုန်း ပြောင်းလဲမှု
  double TradeContractSize = 5;   // lot တစ်ခုလျှင် ယူနစ်
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | မေးမြန်းမည့် symbol များ၊ ဥပမာ `["EURUSD", "XAUUSD"]`။ |
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် UTC အချိန်ကန့်သတ်ချက်။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | တောင်းဆိုမှုကို ရပ်တန့်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `TickValueWithSizeData`

`infos` — `SymbolTickValueWithSizeInfo` စာရင်း:

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `symbolName` | `str` | Symbol (camelCase ကို သတိပြုပါ) |
| `TradeTickValue` | `float` | Tick တစ်ခု၏ ငွေတန်ဖိုး၊ lot ၁ ခုအတွက် (အပ်ငွေ ငွေကြေးဖြင့်) |
| `TradeTickSize` | `float` | Tick တစ်ခု၏ ဈေးနှုန်း ပြောင်းလဲမှု |
| `TradeContractSize` | `float` | Lot တစ်ခုလျှင် ယူနစ် |
| `index` | `int` | တောင်းဆိုမှုအတွင်း နေရာ |

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **ဤသည်မှာ sizing အတွက် လိုအပ်သော [symbol_params_many](symbol_params_many.md) ၏ အစိတ်အပိုင်းဖြစ်သည်** — symbol များစွာအတွက် tick/contract နံပါတ်များသာ လိုအပ်ချိန်တွင် ဤနည်းကို သုံးပါ။
* **Pip တစ်ခုလျှင် ငွေ** = `TradeTickValue × (pip_size / TradeTickSize)`၊ ၅/၃ ဒဿမ FX တွင် `pip_size` သည် 10 × point ဖြစ်သည် (`Point`/`Digits` ကို [symbol_params_many](symbol_params_many.md) မှ ရယူပါ)။
* **အကွက်အမည်များ စာလုံးအကြီးအသေး ရောနှောသည်။** `symbolName` သည် camelCase ဖြစ်ပြီး `TradeTickValue` / `TradeTickSize` / `TradeContractSize` သည် PascalCase ဖြစ်သည်။
* **တန်ဖိုးများသည် lot ၁ ခုအတွက်** အကောင့်၏ အပ်ငွေ ငွေကြေးဖြင့် ဖြစ်သည် — သင့် lot အရွယ်အစားဖြင့် မြှောက်ပါ။
* **MT4Sugar သည် ဤနည်းပေါ်တွင် တည်ဆောက်သည်** `calc_lot_by_risk` / `calc_cash_risk` အတွက်။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) အစုတစ်ခုအတွက် tick တန်ဖိုး

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} tick_value={i.TradeTickValue:.5f} "
              f"tick_size={i.TradeTickSize:.5f} contract={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) Pip တစ်ခုလျှင် ငွေ

Tick တန်ဖိုးကို pip တစ်ခုလျှင် တန်ဖိုးသို့ ပြောင်းပါ (symbol ၏ pip အရွယ်အစား လိုအပ်သည်)။

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: lot {lots} အတွက် pip တစ်ခုလျှင် {value:.2f}")
    return value
```

### 3) Risk အခြေခံ lot အရွယ်အစား

Stop-loss ထိပါက ပုံသေပမာဏ ကုန်ကျစေရန် position အရွယ်အစား သတ်မှတ်ပါ။

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # lot ၁ ခုအတွက် pip တစ်ခုလျှင်
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # broker ၏ volume အဆင့်သို့ ပတ်ဝိုင်းပါ
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"risk {risk_amount:.2f} @ SL {sl_pips} pip -> lot {lots:.2f}")
    return round(lots, 2)
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **စာလုံးအကြီးအသေး ရောနှောသော အကွက်များ။** `symbolName` (camelCase) သို့သော် `TradeTickValue` (PascalCase) — အတိအကျ ကိုက်ညီအောင် သုံးပါ။
* **Lot ၁ ခုအတွက်။** lot အရွယ်အစားဖြင့် ချဲ့ရန် မမေ့ပါနှင့်၊ မူရင်းတန်ဖိုးများသည် lot တစ်ခုကို ယူဆသည်။
* **Pip နှင့် tick။** Tick သည် pip မဟုတ်ပါ။ symbol ၏ pip အရွယ်အစားဖြင့် ပြောင်းပါ (`Point`/`Digits` ကို [symbol_params_many](symbol_params_many.md) မှ)။
* **အပ်ငွေ ငွေကြေး။** `TradeTickValue` သည် သင့်အကောင့် ငွေကြေးဖြင့် ပြီးသားဖြစ်သည် — FX ပြောင်းလဲမှု မလိုပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **သိထားသော symbol။** USD အကောင့်ရှိ EURUSD အတွက် tick အရွယ်အစား 0.00001 တွင် lot ၁ ခု၏ `TradeTickValue` ≈ 1.0 ဖြစ်သည်။
* **အစုလိုက်။** symbol ၃ ခု တောင်းဆိုပါက `infos` အများဆုံး ၃ ခု ပြန်ပေးသည်၊ `symbolName` ဖြင့် ကိုက်ညီပါ။
* **Sizing ဆင်ခြင်မှု။** EURUSD တွင် `lot_for_risk(risk=50, sl_pips=50)` သည် lot ~0.10 ပြန်ပေးသည် (≈ $1/pip) — တကယ့် tick တန်ဖိုးအလိုက် ချိန်ညှိပါ။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [Symbol ပါရာမီတာများ](symbol_params_many.md)
* [Symbol များ](symbols.md)
* [အကောင့် အကျဉ်းချုပ်](../1. Account_Information/account_summary.md)

* **ပြန်သွားရန်:** [Symbol နှင့် Quote — အကျဉ်းချုပ်](Symbols_Quotes.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
