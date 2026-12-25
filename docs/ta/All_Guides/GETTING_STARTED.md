# PyMT4 தொடக்க வழிகாட்டி

> **விரைவு அமைப்பு மற்றும் மேலோட்டம்** - PyMT4 (MetaTrader 4-க்கான Python) மூலம் சில நிமிடங்களில் உங்கள் வர்த்தகத்தைத் தானியக்கமாக்கத் தொடங்குங்கள்.

---

## 🎯 PyMT4 என்றால் என்ன?

**PyMT4** என்பது உயர் செயல்திறன் கொண்ட **gRPC** வழியாக **MetaTrader 4** terminal-களுடன் தொடர்பு கொள்ளும், production பயன்பாட்டிற்கு ஏற்ற, type-safe Python client நூலகம். இது சிக்கலான C++ DLL wrapper-களை நீக்கி, நேரடியான, நம்பகமான நிரல்வழி வர்த்தகத்தை வழங்குகிறது.

### 🌟 முக்கிய நன்மைகள்
-  **உயர் throughput**: மில்லிவிநாடிக்கும் குறைவான விலை tick-களுக்கும் வர்த்தகச் செயலாக்கத்திற்கும் native gRPC streaming.
-  **மூன்று அடுக்கு கட்டமைப்பு**: கீழ்நிலை gRPC (`MT4Account`), type கொண்ட wrapper method-கள் (`MT4Service`), மற்றும் உயர்நிலை வசதி (`MT4Sugar`).
-  **மீள்திறன் கொண்ட இணைப்பு**: தானியங்கி மறுஇணைப்பு, exponential backoff, மற்றும் வெளிப்படையான channel சீரமைப்பு.
-  **Production-க்குத் தயார்**: நிறுவனக் கணக்குகள், hedge fund அமைப்புகள், மற்றும் தானியங்கி சில்லறை bot-களில் முழுமையாகச் சரிபார்க்கப்பட்டது.

---

## 📦 நிறுவல்

உங்கள் வழக்கமான Python package manager மூலம் PyMT4-ஐ நிறுவுங்கள்:

```bash
pip install MetaRpcMT4
```

---

## 🔑 API Key மற்றும் அங்கீகாரம்

MetaRPC production endpoint-களுடன் (`mt4.mrpc.pro:443`) இணைவதற்கு API key தேவை:

1. **பதிவு செய்க**: [https://mrpc.pro/signup](https://mrpc.pro/signup)-இல் இலவசமாகக் கணக்கை உருவாக்குங்கள்.
2. **API Key உருவாக்குக**: [https://mrpc.pro/my](https://mrpc.pro/my)-இல் உள்ள உங்கள் MetaRPC Portal dashboard-இல் **API Keys**-க்குச் சென்று, உங்கள் தனிப்பட்ட API token-ஐ உருவாக்கி நகலெடுக்கவும்.
3. **இணைப்பை உள்ளமைக்கவும்**: உங்கள் இணைப்பு அமைப்புகளில் server முகவரியுடன் (`mt4.mrpc.pro:443`) உங்கள் API key / token-ஐ அனுப்புங்கள்.

---

## 🆔 தானியங்கி Account ID மற்றும் அங்கீகாரம்

MetaRPC endpoint-களுக்கு அங்கீகாரமும் session மேலாண்மையும் தேவை:
1. **`APIKey`**: [https://mrpc.pro/my](https://mrpc.pro/my)-இலிருந்து உங்கள் தனிப்பட்ட அங்கீகார token ([https://mrpc.pro/signup](https://mrpc.pro/signup)-இல் பதிவு செய்து பெறப்படுகிறது). `APIKey` header-இல் அனுப்பப்படும்.
2. **`id`**: `Connect` / `ConnectEx` திருப்பி அனுப்பும் terminal session GUID (`terminalInstanceGuid`).

> 💡 **தடையற்ற தானியக்கம்**: இணைக்கும்போது `GetId`-ஐ அழைக்கவோ `id` header-ஐ வழங்கவோ தேவையில்லை. இணைப்பின்போது server தானாகவே session GUID-ஐ உருவாக்கி அழைப்பவருக்குத் திருப்பி அனுப்பும். SDK இந்த session ID-ஐத் தானாகப் பிடித்து, அடுத்தடுத்த அனைத்து request-களிலும் streaming subscription-களிலும் உங்கள் `APIKey`-உடன் இணைக்கும்.

## 🔌 குறைந்தபட்ச இணைப்பு எடுத்துக்காட்டு

`MT4Account`-ஐத் தொடங்கி, உங்கள் MetaTrader terminal-உடன் இணைந்து, கணக்கு balance-ஐப் பெறுவது எவ்வளவு எளிது என்பது இதோ:

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(f"Balance: {summary.account_balance}, Equity: {summary.account_equity}")
```

---

## 🗺️ ஆவண வாசிப்பு வரைபடம்

PyMT4-இலிருந்து அதிகபட்ச பயன் பெற, இந்தப் பரிந்துரைக்கப்பட்ட வாசிப்பு வரிசையைப் பின்பற்றுங்கள்:

1.  **[உங்கள் முதல் project](Your_First_Project.md)** - 10 நிமிடங்களில் செயல்படும் project-ஐ உருவாக்கி இயக்குங்கள்.
2.  **[திட்ட வரைபடம்](PROJECT_MAP.md)** - 3 கட்டமைப்பு அடுக்குகளையும் தொடர்பு ஓட்டத்தையும் புரிந்துகொள்ளுங்கள்.
3.  **[சொற்களஞ்சியம்](GLOSSARY.md)** - MetaTrader 4 மற்றும் algorithmic வர்த்தகத்தின் அத்தியாவசியச் சொற்கள்.
4.  **[தொடக்கநிலையினருக்கான MT4](MT4_For_Beginners.md)** - படிப்படியான terminal அமைப்பும் demo கணக்கு வழிகாட்டியும்.
5.  **[gRPC Streaming](GRPC_STREAM_MANAGEMENT.md)** - tick-கள், வர்த்தக நிகழ்வுகள், மற்றும் order ticket / profit புதுப்பிப்புகளுக்கு subscribe செய்யுங்கள்.
6.  **[Return code-கள்](RETURN_CODES_REFERENCE.md)** - broker மற்றும் gateway return code-களின் முழுமையான குறிப்பு.
