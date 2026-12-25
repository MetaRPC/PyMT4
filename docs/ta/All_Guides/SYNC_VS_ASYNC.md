# ஒத்திசைவு vs ஒத்திசைவற்ற method-கள் - எதை எப்போது பயன்படுத்துவது (Python)

> PyMT4-இன் செயலாக்க மாதிரியைப் புரிந்துகொள்ளுதல்: இது **async-first**, மேலும் script-கள், notebook-கள் மற்றும் bot-களிலிருந்து இதை எவ்வாறு இயக்குவது.

---

## 🎯 சுருக்கமான பதிப்பு

**PyMT4 முழுவதும் ஒத்திசைவற்றது.** `MT4Account`,
`MT4Service` மற்றும் `MT4Sugar`-இல் உள்ள ஒவ்வொரு பிணைய method-உம் `async def` ஆகும்; asyncio event loop-க்குள்
`await` செய்யப்பட வேண்டும். **தடுக்கும் ஒத்திசைவு பிணைய wrapper-கள் எதுவும் இல்லை** — ஒத்திசைவற்றவை அல்லாத
ஒரே உறுப்புகள் சிறிய உள்ளூர் helper-கள் (`set_defaults` போன்ற உள்ளமைவு setter-கள்,
`breakeven_price` போன்ற உள்ளகக் கணக்கீடுகள்).

எனவே PyMT4-இல் "sync vs async" என்பது உண்மையில் இரண்டு நடைமுறைக் கேள்விகள்:

1. **event loop-ஐ எவ்வாறு இயக்குவது?** — script-இல் `asyncio.run(...)`, notebook-இல் நேரடி `await`
   (Jupyter/IPython ஏற்கனவே ஒரு loop-ஐ இயக்குகிறது).
2. **வரிசையாகவா அல்லது ஒருங்கேயா?** — சாதாரண `await` அழைப்புகள் ஒன்றன் பின் ஒன்றாக இயங்கும்;
   `asyncio.gather` மற்றும் `async for` stream-கள் வேலையை ஒருங்கே இயக்கும்.

---

## 🧭 ஒரு முறையைத் தேர்ந்தெடுத்தல்

| அம்சம் | வரிசை `await` | ஒருங்கே (`gather` / streaming) |
|--------|--------------------|-----------------------------------|
| **Thread தடுப்பு** | தடுக்காது (await-கள் loop-ஐ விட்டுக்கொடுக்கும்) | தடுக்காது |
| **Throughput** | ஒரு நேரத்தில் ஒரு செயல்பாடு | பல செயல்பாடுகள் / நிகழ்வுகள் நடப்பில் |
| **நேரடித் தரவு** | ⚠️ தொடர்ச்சியான stream-களுக்கு ஏற்றதல்ல | ✅ tick மற்றும் வர்த்தக stream-களுக்குச் சிறந்தது |
| **எளிமை** | எளிமையானது, நேரியல் வாசிப்பு | வரிசை/ரத்து குறித்து கவனம் தேவை |
| **பயன்பாடு** | Script-கள், notebook-கள், ஒருமுறை வேலைகள் | Bot-கள், பல symbol வர்த்தகம், சேவைகள் |

---

## ▶️ Script-இலிருந்து இயக்குதல்

loop-ஐத் தொடங்க `asyncio.run()`-ஐப் பயன்படுத்தி, பின்னர் உள்ளே `await` செய்யுங்கள்:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"Balance: {summary.account_balance}, Equity: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 Notebook-இலிருந்து இயக்குதல் (Jupyter / IPython)

Notebook ஏற்கனவே ஒரு event loop-ஐ இயக்குகிறது, எனவே நேரடியாக `await` செய்யுங்கள் — `asyncio.run()`-ஐ
**அழைக்க வேண்டாம்** (அது "event loop is already running" பிழையைத் தரும்):

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 ஒருங்கே இயக்க முறைகள்

### 1. சந்தைத் தரவு streaming

Tick-கள் தொடர்ந்து வரும். உங்கள் loop ஒருபோதும் தடுக்காதபடி `async for` மூலம் அவற்றைப் பெறுங்கள்:

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

ரத்து மற்றும் சுத்தம் செய்வதற்கு [gRPC Stream மேலாண்மை](GRPC_STREAM_MANAGEMENT.md)-ஐப் பார்க்கவும்.

### 2. Symbol-கள் முழுவதும் ஒருங்கே request-கள்

ஒவ்வொன்றாக await செய்வதற்குப் பதிலாக `asyncio.gather` மூலம் சுயாதீன அழைப்புகளை ஒரே நேரத்தில் இயக்குங்கள்:

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 சுருக்கம்

- பிணையத்தைத் தொடும் அனைத்தும் `async` — எப்போதும் `await` செய்யுங்கள்.
- ஒரு **script**-இல், உங்கள் code-ஐ `async def`-இல் சுற்றி `asyncio.run()` மூலம் தொடங்குங்கள்.
- ஒரு **notebook**-இல், நேரடியாக `await` செய்யுங்கள் (loop ஏற்கனவே உள்ளது).
- ஒருங்கே இயக்கம் அல்லது நேரடி stream-கள் தேவைப்படும்போது `asyncio.gather` மற்றும் `async for`-ஐப் பயன்படுத்துங்கள்.
