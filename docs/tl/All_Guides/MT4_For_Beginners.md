# MT4 para sa mga Nagsisimula: Ang Unang mga Hakbang Mo sa Trading

Maligayang pagdating! Ang gabay na ito ay para sa mga ganap na nagsisimula na hindi pa nakagamit ng MetaTrader 4 o ng trading. Sasamahan ka namin sa lahat ng kailangan mong malaman para makapagsimula.

---

## Ano ang MetaTrader 4 (MT4)?

**MetaTrader 4** ay isang malakas na trading platform na ginagamit ng milyun-milyong trader sa buong mundo. Pinapayagan ka nitong:

- Mag-trade ng forex, stocks, commodities, at cryptocurrencies
- Suriin ang mga market gamit ang charts at indicators
- Magpatakbo ng automated trading strategies
- Subaybayan ang mga posisyon mo nang real-time

Isipin ang MT4 bilang control room mo para ma-access ang financial markets. Pinapayagan ka ng PyMT4 na kontrolin ang control room na ito sa pamamagitan ng Python.

---

## Demo vs Live Account: Magsimula nang Ligtas

### Bakit magsimula sa demo account?

Ang **demo account** ay practice account na walang panganib at gumagamit ng virtual money. **Lubos naming inirerekomenda** na magsimula sa demo dahil sa ilang dahilan:

- ✅ **Walang panganib** - mag-practice gamit ang virtual funds (karaniwang $10,000 - $100,000)
- ✅ **Tunay na kondisyon ng market** - live prices at kilos ng market
- ✅ **Matutunan ang platform** - unawain kung paano gumagana ang MT4 bago mag-risk ng totoong pera
- ✅ **I-test ang code mo** - perpekto para sa pagbuo at pag-test ng mga PyMT4 application

### Live Account

Gumagamit ang **live account** ng totoong pera mo. Lumipat lamang sa live trading kapag:

- Naiintindihan mo na kung paano gumagana ang MT4
- Lubusan mo nang na-test ang mga strategy sa demo
- Alam mo na ang mga kaakibat na panganib

---

## Mabilisang Simula: Paglikha ng Demo Account

Ang pinakamabilis na paraan para makapagsimula ay gumawa ng demo account nang direkta sa MT4 terminal application.

### Hakbang 1️⃣: I-download at I-install ang MT4 Terminal

1. Bisitahin ang opisyal na website ng MetaTrader 4: [https://www.metatrader4.com/en/download](https://www.metatrader4.com/en/download)

2. I-download ang bersyon para sa operating system mo (Windows/Mac/Linux)

3. I-install ang application

---

### Hakbang 2️⃣: Buksan ang MT4 at Hanapin ang Navigator Panel

Kapag binuksan mo ang MetaTrader 4 application, karaniwang makikita mo ang popup window na nag-aalok na:

- Magrehistro sa MQL community

- Magbukas ng bagong account o mag-log in sa umiiral na

Kung hindi awtomatikong lumabas ang popup na ito, kailangan mong hanapin ang **Navigator** panel.

![Lokasyon ng Navigator Panel](../Guide_Images/1.%20NAV.png)


**Paghahanap ng Navigator Panel:**

Karaniwang nasa **kaliwang bahagi** ng screen ang **Navigator** panel, sa ibaba ng **Market Watch** panel.

**Sa loob ng Navigator panel** makikita mo ang ilang seksyon:
- Accounts
- Subscriptions
- Indicators
- Expert Advisors
- At iba pa

---

### Hakbang 3️⃣: Pagbubukas ng Bagong Demo Account

1. Sa **Navigator** panel, hanapin ang seksyong **Accounts**
2. **I-right-click** ang "Accounts"
3. Piliin ang **"Open an account"** mula sa context menu

Bubuksan nito ang broker server search panel.

---

### Hakbang 4️⃣: Piliin ang MetaQuotes Demo Server

Sa broker search window, makikita mo ang listahan ng available na MT4 servers.

**Para sa unang demo account mo, gagamitin natin ang pinakasimpleng opsyon:**

- Hanapin ang **"MetaQuotes-Demo"** o **"MetaQuotes Ltd"** sa listahan
- Ito ang standard demo server na ibinibigay ng mga developer ng MetaTrader
- Kung hindi mo ito agad makita, gamitin ang search field sa itaas para hanapin ito

**Piliin ang MetaQuotes server** at i-click ang **Next**.

![Pagpili ng MetaQuotes Server](../Guide_Images/2.%20META.png)

---

### Hakbang 5️⃣: Pagpili ng Uri ng Account

Sa susunod na screen, magkakaroon ka ng mga opsyon:

- **Open a new demo account** (opsyon sa itaas)
- Mag-log in sa umiiral na account (demo o live)

**Piliin ang "Open a new demo account"** at i-click ang **Next**.

![Buksan ang Bagong Demo Account](../Guide_Images/3.%20OPEN.png)


---

### Hakbang 6️⃣: Punan ang Personal Mong Impormasyon

Makikita mo ngayon ang form na humihingi ng mga detalye mo:

- **Name**: Ang first name mo
- **Last Name**: Ang last name mo
- **Email**: Ang email address mo
- **Phone**: Opsyonal (puwedeng laktawan para sa demo)
- **Account Type**: Piliin ang gusto mong account settings
- **Deposit**: Virtual na halaga (hal., $10,000)
- **Leverage**: Magandang panimula ang 1:100
- **Currency**: USD, EUR, atbp.

**Lagyan ng check ang box** para sumang-ayon sa terms and conditions, pagkatapos ay i-click ang **Next**.

![Form ng Personal na Impormasyon](../Guide_Images/4.%20creator.png)

---

### Hakbang 7️⃣: I-save ang Account Credentials Mo

Gagawin na ngayon ng MT4 ang demo account mo at ipapakita ang credentials:

**Mahahalagang credentials na ipinapakita:**

- **Login**: Ang account number mo (hal., 591129415)
- **Password**: Ang master password mo para sa trading
- **Investor Password**: Read-only password (para sa pagsubaybay)
- **Server**: Pangalan ng server (hal., "MetaQuotes-Demo")

**⚠️ NAPAKAHALAGA**: **I-save agad ang mga credentials na ito!** Kakailanganin mo ang mga ito para sa:
- Pag-log in ulit sa MT4
- Pag-configure ng PyMT4 sa `examples/0_common/settings.json`

I-click ang **Finish** para tapusin ang paglikha ng account.

![Account Credentials](../Guide_Images/5.%20OKK.png)

---

### Hakbang 8️⃣: I-configure ang PyMT4 gamit ang Credentials Mo

Ngayong may MT4 demo account ka na, kailangan mong i-configure ang PyMT4 para kumonekta rito.

1. Buksan ang PyMT4 project mo
2. Pumunta sa **`examples/0_common/settings.json`**
3. Ilagay ang credentials na kasisave mo lang:


```json
{
  "user": 591129415,
  "password": "YourPasswordHere",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

**Mahahalagang tala:**

- **user**: Palitan ng login number mo
- **password**: Palitan ng password mo
- **mt_cluster**: Gamitin ang eksaktong pangalan ng server mula sa MT4 (hal., "MetaQuotes-Demo")
- **grpc_server**: Address ng MetaRPC gateway — iwanang ganito para sa demo
- **api_key**: Gumagana agad ang `"TRIAL"` pagkatapos i-install (1 terminal bawat IP); gamitin ang key mo mula sa [mrpc.pro/my](https://mrpc.pro/my) para alisin ang limit

---

### Hakbang 9️⃣: I-verify ang Koneksyon ng MT4

Bumalik sa MT4 terminal:

1. Dapat awtomatikong i-log in ka ng MT4 sa bagong demo account mo
2. Tingnan ang **ibabang kanang sulok** ng terminal window - dapat makita mo:
   - **Berdeng connection indicator** (ibig sabihin nakakonekta sa server)
   - **Balance ng account mo** (hal., $10,000)

**Handa ka nang mag-test!**

---

### Hakbang 🔟: Simulan ang Pag-test ng PyMT4

Kapag nagawa na ang MT4 demo account mo at na-configure na ang `settings.json`, puwede ka nang magpatakbo ng mga example:

```bash
# Pumunta sa examples folder
cd examples

# Patakbuhin ang unang example
python main.py 1

# O patakbuhin nang interactive
python main.py
```

Kapag may naganap na trading operations, tataas o bababa ang balance ng demo account mo nang naaayon. **Mag-eksperimento nang malaya** - virtual money ito, kaya walang panganib!

Lalabas nang real-time sa MT4 terminal mo ang lahat ng trade na pinatakbo ng PyMT4.

---

## 🧩 Pag-unawa sa mga Uri ng Password sa MT4

Gumagamit ang MT4 ng **dalawang uri ng password** para sa seguridad at flexibility:

### Master Password (Pangunahing Password)

- **Buong access** sa trading account mo
- Puwedeng magbukas/magsara ng trades, mag-deposit/mag-withdraw ng funds, magpalit ng settings
- **Ito ang password na ginawa mo** noong pagrehistro ng account
- Gamitin ang password na ito para sa:
  - Trading (kasama ang mga PyMT4 application)
  - Pagpapalit ng account settings
  - Pag-withdraw ng funds (live accounts)

### Investor Password (Read-Only Password)

- **View-only access** sa account mo
- Makikita ang trades, balance, history - **pero hindi makakapag-trade**
- Kapaki-pakinabang para sa:
  - Pagbabahagi ng trading performance sa iba (investors, kaibigan)
  - Pagsubaybay sa account nang walang panganib
  - Audit at analytics tools

**Paano kunin ang investor password:**

1. Sa MT4, pumunta sa **Tools → Options**
2. Piliin ang tab na **Server**
3. I-click ang **Change** sa tabi ng "Investor Password"
4. Magtakda ng bagong investor password

---

## Pagpili ng Broker (Opsyonal)

Bagama't puwede mong gamitin ang MetaQuotes demo server para mag-practice, maaaring gusto mong pumili ng partikular na broker para sa:

- Live trading sa hinaharap
- Mas magandang demo conditions (spreads, instruments)
- Partikular na regional support

### Mga Sikat na MT4 Broker:

**Tala**: Hindi ito financial advice. Laging magsaliksik nang sarili bago pumili ng broker.

- **IC Markets** - Sikat para sa forex at mababang spreads
- **Pepperstone** - Maayos ang regulasyon, friendly sa nagsisimula
- **OANDA** - Matibay ang reputasyon, tumatanggap ng US clients
- **XM** - Madaling magbukas ng account, maraming uri ng account
- **RoboForex** - Maganda para sa automated trading
- **FxPro** - Napakahusay na demo trading conditions

### Ano ang dapat hanapin:

- ✅ **Regulasyon** - Tingnan kung regulated ng FCA, ASIC, CySEC, atbp.

- ✅ **Suporta sa MT4** - Siguraduhing nag-aalok sila ng MetaTrader 4 (hindi MT5 lang).

- ✅ **Demo Account** - Libreng demo na walang expiration (bagama't karaniwang tumatagal ang demo accounts nang 30 araw, pagkatapos ay nagiging inactive).

- ✅ **Magagandang Spreads** - Mas mababang spreads = mas mababang trading costs.

- ✅ **Customer Support** - Tumutugong support sa wika mo.

---


---

## Ano ang Susunod?

Ngayong may demo account ka na at naiintindihan mo na ang mga batayan, handa ka na para sa:

### 1. Pag-setup ng PyMT4

Sundin ang pangunahing gabay sa pagsisimula para ikonekta ang PyMT4 sa MT4 account mo:

👉 **[Pagsisimula sa PyMT4](GETTING_STARTED.md)**

### 2. Pag-unawa sa Arkitektura ng API

Binuo ang PyMT4 sa **tatlong antas**, mula low-level hanggang high-level. Puwede mong piliin kung saan magsisimula depende sa pangangailangan mo:

#### Antas 1: MT4Account (Low-Level gRPC Foundation)
👉 **[Pangkalahatang-ideya ng MT4Account](../MT4Account/MT4Account.Master.Overview.md)**

- **Direktang gRPC calls** sa MT4 terminal
- **Pundasyon ng lahat** - ginagamit ito nang internal ng lahat ng iba pang antas
- Pinakamataas na kontrol at flexibility
- Pinakamainam para sa: Mga advanced user na kailangan ng fine-grained control

#### Antas 2: MT4Service (Maginhawang Wrappers)
👉 **[Pangkalahatang-ideya ng MT4Service](../MT4Service/MT4Service.Overview.md)**

- **Wrapper methods** sa ibabaw ng MT4Account gRPC calls
- Pinasimpleng error handling at response parsing
- Mas madaling gamitin ito kumpara sa raw gRPC
- Pinakamainam para sa: Karamihan ng karaniwang trading scenarios

#### Antas 3: MT4Sugar (High-Level Helpers)
👉 **[Pangkalahatang-ideya ng MT4Sugar API](../MT4Sugar/MT4Sugar.Master.Overview.md)**

- **Syntactic sugar** at convenience methods
- Chainable operations, smart defaults
- Pinaka-intuitive at friendly sa nagsisimula
- Pinakamainam para sa: Mabilisang prototyping at simpleng strategies

---

## Mahahalagang Paalala

### 🛡️ Seguridad

- **Huwag kailanman ibahagi ang master password mo** sa kahit sino
- Gamitin ang investor password para sa monitoring/analytics tools
- Ingatan ang credentials mo (gumamit ng password managers)

### 📊 Risk Management

- Walang panganib ang demo accounts, pero bumuo ng magagandang habit:
  - Laging gumamit ng Stop Loss
  - Huwag mag-risk nang higit sa 1-2% bawat trade
  - Unawain ang mga kalkulasyon ng position sizing

### 🧪 Pag-test

- I-test muna ang lahat ng PyMT4 code mo **sa demo**
- I-verify ang mga strategy sa loob ng mga linggo/buwan, hindi araw
- Hindi ginagarantiya ng paper trading (demo) ang live results

### 📚 Edukasyon

- Kailangan ng panahon para matutunan ang trading
- Magtuon sa pag-aaral, hindi sa pagkita
- Isaalang-alang ang mga kurso, libro, at komunidad

---

## Kapaki-pakinabang na Python Commands

### Pag-install

```bash
# I-install ang PyMT4 package kasama ang lahat ng dependencies
pip install MetaRpcMT4
```

### Pagpapatakbo ng mga Example

```bash
# Pumunta muna sa examples folder
cd examples

# Opsyon 1: Patakbuhin ang partikular na example ayon sa numero
python main.py 1

# Opsyon 2: Interactive menu
python main.py

# Opsyon 3: Direktang patakbuhin ang example file
python 1_lowlevel/01_general_operations.py
python 3_sugar/06_sugar_basics.py
```

### Pagsusuri ng Environment

```bash
# I-verify ang bersyon ng Python (kailangan ang 3.8+)
python --version
```

---

**Handa ka nang mag-code?** Pumunta sa [Pagsisimula](GETTING_STARTED.md) para ikonekta ang PyMT4 sa MT4 account mo!

**Nawa'y maging maayos ang simula mo sa trading! 🚀**
