# Pagsisimula sa PyMT4

> **Mabilisang Setup at Pangkalahatang-ideya** - Simulan ang pag-automate ng trading gamit ang PyMT4 (Python para sa MetaTrader 4) sa loob ng ilang minuto.

---

## 🎯 Ano ang PyMT4?

Ang **PyMT4** ay isang Python client library na handa para sa production at type-safe, para makipag-ugnayan sa mga **MetaTrader 4** terminal sa pamamagitan ng high-performance na **gRPC**. Inaalis nito ang komplikadong C++ DLL wrapper at nagbibigay ng direkta at maaasahang programmatic na trading.

### 🌟 Pangunahing Bentahe
-  **Mataas na Throughput**: Native gRPC streaming para sa price tick na wala pang isang millisecond at sa trade execution.
-  **Arkitekturang Tatlong Layer**: Low-level gRPC (`MT4Account`), mga typed wrapper method (`MT4Service`), at high-level na convenience (`MT4Sugar`).
-  **Matatag na Koneksyon**: Auto-reconnect, exponential backoff, at transparent na pag-aayos ng channel.
-  **Handa para sa Production**: Ganap na na-verify sa mga institutional account, hedge fund system, at automated retail bot.

---

## 📦 Pag-install

I-install ang PyMT4 gamit ang karaniwang Python package manager:

```bash
pip install MetaRpcMT4
```

---

## 🔑 API Key at Authentication

Kailangan ng API key para kumonekta sa MetaRPC production endpoints (`mt4.mrpc.pro:443`):

1. **Magrehistro**: Gumawa ng account nang libre sa [https://mrpc.pro/signup](https://mrpc.pro/signup).
2. **Gumawa ng API Key**: Sa MetaRPC Portal dashboard sa [https://mrpc.pro/my](https://mrpc.pro/my), pumunta sa **API Keys** para gumawa at kopyahin ang personal mong API token.
3. **I-configure ang Koneksyon**: Ipasa ang API key / token kasama ang server address (`mt4.mrpc.pro:443`) sa connection settings.

---

## 🆔 Awtomatikong Account ID at Authentication

Kailangan ng MetaRPC endpoints ang authentication at session management:
1. **`APIKey`**: Ang personal mong authentication token mula sa [https://mrpc.pro/my](https://mrpc.pro/my) (makukuha sa pagrehistro sa [https://mrpc.pro/signup](https://mrpc.pro/signup)). Ipinapadala sa `APIKey` header.
2. **`id`**: Isang terminal session GUID na ibinabalik ng `Connect` / `ConnectEx` (`terminalInstanceGuid`).

> 💡 **Tuloy-tuloy na Automation**: Hindi mo kailangang tawagin ang `GetId` o magbigay ng `id` header kapag kumokonekta. Awtomatikong gumagawa ang server ng session GUID kapag nakakonekta at ibinabalik ito sa tumawag. Awtomatikong kinukuha ng SDK ang session ID na ito at ikinakabit ito kasama ng `APIKey` sa lahat ng susunod na request at streaming subscription.

## 🔌 Minimal na Halimbawa ng Koneksyon

Ganito kadali i-initialize ang `MT4Account`, kumonekta sa MetaTrader terminal, at kunin ang balance ng account:

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(f"Balance: {summary.account_balance}, Equity: {summary.account_equity}")
```

---

## 🗺️ Road Map ng Dokumentasyon

Para masulit ang PyMT4, sundin ang iminungkahing pagkakasunod-sunod ng pagbabasa:

1.  **[Ang Una Mong Proyekto](Your_First_Project.md)** - Buuin at patakbuhin ang gumaganang proyekto sa loob ng 10 minuto.
2.  **[Mapa ng Proyekto](PROJECT_MAP.md)** - Unawain ang 3 architectural layer at ang daloy ng interaksyon.
3.  **[Talasalitaan](GLOSSARY.md)** - Mahahalagang termino sa MetaTrader 4 at algorithmic trading.
4.  **[MT4 para sa mga Nagsisimula](MT4_For_Beginners.md)** - Gabay sa setup ng terminal at demo account, hakbang-hakbang.
5.  **[Pamamahala ng gRPC Stream](GRPC_STREAM_MANAGEMENT.md)** - Mag-subscribe sa ticks, trade events, at update ng order ticket / profit.
6.  **[Mga Return Code](RETURN_CODES_REFERENCE.md)** - Kumpletong sanggunian ng return code ng broker at gateway.
