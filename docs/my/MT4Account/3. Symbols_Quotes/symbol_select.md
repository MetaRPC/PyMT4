# Symbol ရွေးချယ်ခြင်း (Market Watch)

> symbol တစ်ခုကို Market Watch သို့ ထည့်သည် သို့မဟုတ် ဖယ်ရှားသည်။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.symbol_select(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC ဝန်ဆောင်မှု:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **Payload:** `SymbolSelectData`

## 💬 အဓိကအချက်များ

* **၎င်းသည် အဘယ်နည်း။** terminal ၏ Market Watch တွင် symbol ကို ပြောင်းလဲသည် (select = ထည့်၊ deselect = ဖယ်ရှား)။
* **အဘယ်ကြောင့် လိုအပ်သနည်း။** အချို့ broker များသည် symbol ကို ရွေးချယ်မထားမချင်း quote မပေး သို့မဟုတ် ကုန်သွယ်ခွင့် မပြုပါ။
* **မည်သည့်အခါ သုံးရမည်နည်း။** Market Watch တွင် မရှိသေးနိုင်သော symbol ကို quote/ကုန်သွယ်မီ။

---

## 🎯 ရည်ရွယ်ချက်

* symbol တစ်ခုကို Market Watch သို့ ထည့်ခြင်း
* symbol တစ်ခုကို Market Watch မှ ဖယ်ရှားခြင်း
* `success` ဖြင့် လုပ်ဆောင်ချက်ကို အတည်ပြုခြင်း

---

## နည်းလမ်း လက်မှတ်

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**တောင်းဆိုချက် မက်ဆေ့ချ်:**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = Market Watch သို့ ထည့်၊ False = ဖယ်ရှား
}
```

**Payload မက်ဆေ့ချ်:**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `symbol` | `str` | Symbol အမည်။ |
| `select` | `bool` | Market Watch သို့ ထည့်ရန် `True`၊ ဖယ်ရှားရန် `False`။ မူလတန်ဖိုး `True`။ |
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် UTC အချိန်ကန့်သတ်ချက်။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | တောင်းဆိုမှုကို ရပ်တန့်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `SymbolSelectData`

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `success` | `bool` | ရွေးချယ်/ပယ်ဖျက်မှု အသုံးချပြီးပါက True |

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **quote/ကုန်သွယ်မီ ရွေးချယ်ပါ** — Market Watch တွင် မရှိသော symbol များအတွက် အချို့ broker များသည် မရွေးချယ်ရသေးသော symbol များ၏ ဒေတာ/order ကို ငြင်းပယ်သည်။
* **သန့်ရှင်းရန် ပယ်ဖျက်ပါ** (`select=False`)၊ သို့သော် ဖွင့်ထားသော order သို့မဟုတ် တက်ကြွသော subscription ရှိသေးသော symbol ကို မဖယ်ရှားပါနှင့်။
* **အကြိမ်ကြိမ်လုပ်လည်း ရလဒ်တူသည်။** ရွေးချယ်ပြီးသား symbol ကို ထပ်ရွေးပါက `success=True` သာ ပြန်ပေးသည်။
* **အမည်ကို ဦးစွာ စစ်ဆေးပါ** [symbols](symbols.md) ဖြင့် — မရှိသော symbol ကို ရွေးချယ်ပါက မအောင်မြင်ပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) Symbol အသုံးပြုရန် အဆင်သင့်ဖြစ်အောင် သေချာစေခြင်း

မရင်းနှီးသော symbol ကို quote/ကုန်သွယ်မီ ခေါ်ရန် အကူအညီပေးသော function။

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"{symbol} ကို ရွေးချယ်၍ မရပါ")
    return res.success

# အသုံးပြုပုံ:
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2) ထည့်ပြီးမှ ဖယ်ရှားခြင်း

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: bid={q.bid} ask={q.ask}")
    await account.symbol_select(symbol, False)   # သန့်ရှင်းရေး
```

### 3) စောင့်ကြည့်စာရင်း ပြင်ဆင်ခြင်း

strategy က လိုအပ်သော အရာအားလုံးကို ကြိုတင်ရွေးချယ်ပါ။

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("ရွေးချယ်၍ မရပါ:", missing)
    return ok
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **မမှန်ကန်သော symbol။** အကောင့်တွင် မရှိသော အမည်ကို ရွေးချယ်ပါက မအောင်မြင်ပါ (သို့မဟုတ် exception တက်သည်) — ဦးစွာ [symbols](symbols.md) နှင့် ကိုက်ညီအောင် ဖြေရှင်းပါ။
* **တက်ကြွသော symbol များကို မပယ်ဖျက်ပါနှင့်။** ဖွင့်ထားသော order သို့မဟုတ် live stream ရှိသော symbol ကို ဖယ်ရှားပါက ၎င်းတို့ကို အနှောင့်အယှက် ဖြစ်စေနိုင်သည်။
* **ရွေးချယ်မှုသည် ဒေတာအာမခံ မဟုတ်ပါ။** `success=True` သည် Market Watch တွင် ရှိသည်ဟု ဆိုသည်၊ ပထမ quote သည် ဒေတာ ဖြည့်နေစဉ် ခဏ နှောင့်နှေးနိုင်သေးသည်။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **မှန်ကန်သော symbol ကို ရွေးချယ်ခြင်း။** `success=True` ပြန်ပေးသည်၊ နောက်ဆက်တွဲ [quote](quote.md) အလုပ်လုပ်သည်။
* **ပယ်ဖျက်ခြင်း။** ရွေးချယ်ထားသော symbol အတွက် `select=False` သည် `success=True` ပြန်ပေးသည်။
* **မမှန်ကန်သော အမည်။** မရှိသော symbol သည် `success=False` ပြန်ပေးသည် သို့မဟုတ် `ApiExceptionMT4` တက်သည်။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [Symbol များ](symbols.md)
* [နောက်ဆုံး Quote](quote.md)
* [Symbol ပါရာမီတာများ](symbol_params_many.md)

* **ပြန်သွားရန်:** [Symbol နှင့် Quote — အကျဉ်းချုပ်](Symbols_Quotes.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
