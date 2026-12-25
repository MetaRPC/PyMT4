# Symbol များ

> အကောင့်တွင် ရရှိနိုင်သော symbol စာရင်းအပြည့် — အမည်များနှင့် ၎င်းတို့၏ အညွှန်း။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.symbols(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC ဝန်ဆောင်မှု:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **Payload:** `SymbolsData`

## 💬 အဓိကအချက်များ

* **၎င်းသည် အဘယ်နည်း။** ဤအကောင့်တွင် broker က ဖော်ပြသော ကိရိယာတိုင်းကို `(name, index)` အတွဲများအဖြစ် ပေးသည်။
* **အဘယ်ကြောင့် လိုအပ်သနည်း။** လည်ပတ်ချိန်တွင် ကုန်သွယ်နိုင်သော symbol များကို ရှာဖွေရန်နှင့် အသုံးပြုသူ ထည့်သွင်းမှုကို စစ်ဆေးရန်။
* **မည်သည့်အခါ သုံးရမည်နည်း။** စတင်ချိန်၊ symbol ရွေးချယ်စာရင်း တည်ဆောက်ချိန်၊ သို့မဟုတ် မသိသော အမည်ကို quote/ကုန်သွယ်မီ။

---

## 🎯 ရည်ရွယ်ချက်

* broker မှ symbol စာရင်းအပြည့်
* အသုံးမပြုမီ symbol အမည်ကို စစ်ဆေးခြင်း
* အခြားခေါ်ဆိုမှုများအတွက် ရှာဖွေဇယား (အမည် → အညွှန်း) တည်ဆောက်ခြင်း

---

## နည်းလမ်း လက်မှတ်

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**တောင်းဆိုချက် မက်ဆေ့ချ်:**

```protobuf
message SymbolsRequest {
}
```

**Payload မက်ဆေ့ချ်:**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် UTC အချိန်ကန့်သတ်ချက်။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | တောင်းဆိုမှုကို ရပ်တန့်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `SymbolsData`

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | ရရှိနိုင်သော symbol အားလုံး |

`SymbolNameInfo` တစ်ခုချင်းစီ:

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `symbol_name` | `str` | Symbol အမည် (ဥပမာ `"EURUSD"`) |
| `symbol_index` | `int` | Broker က သတ်မှတ်သော အညွှန်း |

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **အကွက်အမည်ကို သတိပြုပါ။** ထပ်ခါတလဲလဲ အကွက်မှာ `SymbolNameInfos` (PascalCase) ဖြစ်သည် — `data.SymbolNameInfos` ကို သုံးပါ၊ `symbol_name_infos` မဟုတ်ပါ။
* **အမည်များသည် broker ၏ အမည်များဖြစ်သည်။** Symbol များတွင် နောက်ဆက်တွဲ ပါနိုင်သည် (`EURUSD.m`၊ `EURUSD-ECN`) — `"EURUSD"` အလွတ်ရှိမည်ဟု မယူဆပါနှင့်၊ စာရင်းကို စစ်ဆေးပါ။
* **ဤသည်မှာ စာရင်းသာဖြစ်ပြီး စည်းမျဉ်းများ မဟုတ်ပါ။** lot ကန့်သတ်ချက်၊ ဒဿမနေရာနှင့် trade mode အတွက် [symbol_params_many](symbol_params_many.md) ကို သုံးပါ၊ ဈေးနှုန်းအတွက် [quote](quote.md) ကို သုံးပါ။
* **Market Watch။** အချို့ broker များသည် quote မပေးမီ symbol ကို ရွေးချယ်ထားရန် လိုအပ်သည် — [symbol_select](symbol_select.md) ကို ကြည့်ပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) စာရင်းပြုစုပြီး ရေတွက်ခြင်း

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"symbol {len(names)} ခု၊ ဥပမာ {names[:8]}")
    return names
```

### 2) Symbol ရှိမရှိ (နောက်ဆက်တွဲ ခွင့်ပြု၍)?

လိုချင်သော symbol ကို စစ်ဆေးပြီး broker နောက်ဆက်တွဲများကို ခွင့်ပြုသည်။

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # အခြေခံ symbol ဖြင့် စတင်သော ပထမအမည်သို့ ပြန်သွားသည်
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"'{wanted}' မတွေ့ပါ; '{matches[0]}' ကို အသုံးပြုမည်")
        return matches[0]
    raise ValueError(f"{wanted!r} နှင့် ကိုက်ညီသော symbol မရှိပါ")
```

### 3) အမည် → အညွှန်း မြေပုံ

အခြားနေရာတွင် ပြန်သုံးနိုင်သော ရှာဖွေဇယား တည်ဆောက်ပါ။

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **အကွက်အမည် မှားခြင်း။** မှန်ကန်သော အမည်မှာ `SymbolNameInfos` (S အကြီး၊ အများကိန်း) ဖြစ်သည် — `AttributeError` ဖြစ်ရသည့် အကြောင်းရင်း အဖြစ်များသည်။
* **နောက်ဆက်တွဲများ။** `"EURUSD"` ကို ပုံသေမရေးပါနှင့်၊ နောက်ဆက်တွဲ သုံးသော broker များတွင် ရှင်သန်ရန် တကယ့်စာရင်းနှင့် ကိုက်ညီအောင် ဖြေရှင်းပါ။
* **စာရင်းသာ။** ဤနေရာတွင် ဈေးနှုန်း သို့မဟုတ် ကုန်သွယ်မှု စည်းမျဉ်း မရှိပါ — [quote](quote.md) / [symbol_params_many](symbol_params_many.md) နှင့် တွဲသုံးပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **ဗလာမဟုတ်။** ချိတ်ဆက်ထားသော demo အကောင့်တွင် `SymbolNameInfos` ၌ အကြောင်းအရာ များစွာရှိပြီး အမည်များ ထပ်မနေပါ။
* **ဖြေရှင်းမှု။** `resolve_symbol("EURUSD")` သည် စာရင်းတွင် တကယ်ရှိသော အမည်ကို ပြန်ပေးသည်။
* **မြေပုံ ခိုင်မာမှု။** အမည်→အညွှန်း မြေပုံ၏ အရှည်သည် symbol စာရင်းနှင့် တူညီသည် (အမည် ထပ်မနေပါ)။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [နောက်ဆုံး Quote](quote.md)
* [Symbol ပါရာမီတာများ](symbol_params_many.md)
* [Symbol ရွေးချယ်ခြင်း (Market Watch)](symbol_select.md)

* **ပြန်သွားရန်:** [Symbol နှင့် Quote — အကျဉ်းချုပ်](Symbols_Quotes.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
