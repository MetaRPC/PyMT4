# MT4 初心者向けガイド：取引を始めよう

MetaTrader 4 や取引が初めての方に向けて、取引を始めるまでの手順を順番に説明します。

---

## MetaTrader 4（MT4）とは？

**MetaTrader 4** は、世界中の多くのトレーダーが利用している取引プラットフォームです。次のことができます。

- 外国為替、株式、商品、暗号資産の取引
- チャートやインジケーターを使った市場分析
- 自動売買strategyの実行
- ポジションのリアルタイム監視

MT4 は、金融市場を操作するための「操縦席」のようなものです。PyMT4 を使えば、Python program から MT4 を操作できます。

---

## デモ口座とリアル口座：安全に始める

### デモ口座から始める理由

**デモ口座**では仮想資金を使って練習できます。まずはデモ口座から始めることをおすすめします。

- ✅ **実資金を失う心配がない** — 仮想資金（通常 $10,000〜$100,000）で練習できます。
- ✅ **実際の市場環境を体験できる** — live価格や市場の動きを確認できます。
- ✅ **操作方法を学べる** — 実資金を使う前に MT4 の使い方を理解できます。
- ✅ **コードを試せる** — PyMT4 application の開発とテストに最適です。

### リアル口座

**リアル口座**では実際の資金を使います。次の点を確認してからリアル取引を始めてください。

- MT4 の仕組みを理解している
- demo 口座で strategy を十分にテストしている
- 取引に伴うリスクを把握している

---

## クイックスタート：demo 口座を作成する

最も簡単なのは、MT4 terminal からデモ口座を直接開設する方法です。

### 手順 1️⃣：MT4 terminal をダウンロードしてインストール

1. MetaTrader 4 の公式サイトにアクセスします：[https://www.metatrader4.com/en/download](https://www.metatrader4.com/en/download)
2. お使いの OS（Windows / Mac / Linux）に対応する version をダウンロードします。
3. applicationをインストールします。

---

### 手順 2️⃣：MT4 を起動して Navigator panel を開く

MetaTrader 4を起動すると、通常は次の操作を案内するpopup windowが表示されます。

- MQL community への登録
- 新しい口座の開設、または既存口座への login

popupが自動で表示されない場合は、**Navigator** panelを探してください。

![Navigator Panel Location](../Guide_Images/1.%20NAV.png)

**Navigator panelの場所：**

通常、**Navigator** panelは画面の**左側**、**Market Watch** panelの下にあります。

**Navigator panel**には、次の項目が表示されます。
- 口座
- subscription
- indicator
- Expert Advisor
- その他

---

### 手順 3️⃣：新しいデモ口座を開設

1. **Navigator** panel で **Accounts** section を探します。
2. **Accounts** を右 click します。
3. context menu から **Open an account** を選択します。

broker server の検索 panel が開きます。

---

### 手順 4️⃣：MetaQuotes demo server を選択

broker検索windowに、利用できるMT4 serverの一覧が表示されます。

**最初のdemo口座には、次の手順が簡単です。**

- 一覧から **MetaQuotes-Demo** または **MetaQuotes Ltd** を探します。
- これは MetaTrader の開発元が提供する標準 demo server です。
- すぐに見つからない場合は、上部の検索欄に入力してください。

MetaQuotes server を選択して **Next** をクリックします。

![MetaQuotes Server Selection](../Guide_Images/2.%20META.png)

---

### 手順 5️⃣：口座種別を選択

次の画面に、以下の選択肢が表示されます。

- **Open a new demo account**（一番上の選択肢）
- 既存の口座（demo または live）に login

**Open a new demo account** を選択して **Next** をクリックします。

![Open New Demo Account](../Guide_Images/3.%20OPEN.png)

---

### 手順 6️⃣：個人情報を入力

formに必要事項を入力します。

- **Name**：名
- **Last Name**：姓
- **Email**：メールアドレス
- **Phone**：任意（demo 口座では省略できます）
- **Account Type**：希望する口座設定
- **Deposit**：仮想の入金額（例：$10,000）
- **Leverage**：最初は 1:100 が目安です。
- **Currency**：USD、EUR など

利用規約への同意 checkbox を選択し、**Next** をクリックします。

![Personal Information Form](../Guide_Images/4.%20creator.png)

---

### 手順 7️⃣：口座の認証情報を保存

MT4がdemo口座を作成し、認証情報を表示します。

**表示される重要な情報：**

- **Login**：口座番号（例：591129415）
- **Password**：取引に使う master password
- **Investor Password**：監視用の read-only password
- **Server**：server 名（例：`MetaQuotes-Demo`）

**⚠️ 非常に重要：表示された認証情報をすぐに保存してください。** 次の用途で必要になります。
- MT4 へ再度 login する
- `examples/0_common/settings.json` で PyMT4 を設定する

**Finish** をクリックして口座作成を完了します。

![Account Credentials](../Guide_Images/5.%20OKK.png)

---

### 手順 8️⃣：PyMT4 に認証情報を設定

MT4 demo 口座を作成したら、PyMT4 から接続できるように設定します。

1. PyMT4 project を開きます。
2. **`examples/0_common/settings.json`** に移動します。
3. 保存した認証情報を入力します。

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

**設定時の注意：**

- **user**：自分の login 番号に置き換えます。
- **password**：自分の password に置き換えます。
- **mt_cluster**：MT4 に表示された server 名をそのまま指定します（例：`MetaQuotes-Demo`）。
- **grpc_server**：MetaRPC gateway の address です。demo では変更しません。
- **api_key**：`"TRIAL"` はそのまま利用できます（IP ごとに terminal 1台まで）。制限を解除するには [mrpc.pro/my](https://mrpc.pro/my) から取得した key を使います。

---

### 手順 9️⃣：MT4 の接続を確認

MT4 terminal に戻ります。

1. MT4 が新しい demo 口座に自動 login していることを確認します。
2. terminal window の右下を確認します。次の表示があれば接続されています。
   - **緑色の接続 indicator**（server に接続中）
   - **口座残高**（例：$10,000）

これでテストを始める準備ができました。

---

### 手順 🔟：PyMT4 を試す

demo 口座を作成して `settings.json` を設定したら、example を実行できます。

```bash
# examples folderへ移動
cd examples

# 最初の example を実行
python main.py 1

# 対話式で実行
python main.py
```

取引すると、デモ口座の残高が損益に応じて増減します。仮想資金なので、いろいろな操作を試せます。PyMT4 による取引は MT4 terminal にリアルタイムで表示されます。

---

## 🧩 MT4 のパスワードの種類

MT4 では、用途に応じて**2種類のパスワード**を使い分けます。

### マスターパスワード（取引パスワード）

- 口座に対する**すべての操作**が可能です。
- 取引の開始 / 決済、資金の入出金、設定変更ができます。
- 口座登録時に設定した password です。
- 次の操作に使用します。
  - 取引（PyMT4 application を含む）
  - 口座設定の変更
  - 資金の出金（live 口座）

### 投資家パスワード（閲覧専用パスワード）

- 口座の**閲覧のみ**ができます。
- 取引、残高、履歴を確認できますが、取引操作はできません。
- 次のような用途に便利です。
  - 投資家や友人と取引実績を共有する
  - リスクを伴う操作をせずに口座を監視する
  - audit や分析 tool から参照する

**investor password の設定方法：**

1. MT4 で **Tools → Options** を開きます。
2. **Server** tab を選択します。
3. **Investor Password** の横にある **Change** をクリックします。
4. 新しい investor password を設定します。

---

## broker を選ぶ（任意）

練習には MetaQuotes demo server を使えますが、次の目的があれば broker を選ぶこともできます。

- 将来的に live 取引を行う
- より希望に合う demo 環境（spread、instrument）を使う
- 特定地域向けの support が必要

### MT4 broker の例

**注意**：これは金融 advice ではありません。broker を選ぶ前に必ず自分で調べてください。

- **IC Markets** — forex と低い spread で知られています。
- **Pepperstone** — 規制に準拠し、初心者にも使いやすい broker です。
- **OANDA** — 信頼性が高く、米国の顧客も利用できます。
- **XM** — 口座開設が簡単で、口座種別も豊富です。
- **RoboForex** — 自動取引に適しています。
- **FxPro** — demo 取引環境が充実しています。

### broker 選びで確認する点

- ✅ **規制** — FCA、ASIC、CySEC などの規制を受けているか確認します。
- ✅ **MT4 対応** — MetaTrader 4 を提供していることを確認します（MT5 のみではないこと）。
- ✅ **demo 口座** — 期限なしで使える無料 demo があるか確認します（多くの demo 口座は通常30日で inactive になります）。
- ✅ **spread** — spread が狭いほど取引 cost を抑えられます。
- ✅ **customer support** — 自分の言語で迅速に対応してもらえるか確認します。

---

## 次に読む内容

demo 口座を作成し、基本を理解したら、次に進みましょう。

### 1. PyMT4 を設定する

メインの導入 guide に従って、PyMT4 を MT4 口座へ接続します。

👉 **[PyMT4 を始める](GETTING_STARTED.md)**

### 2. API architecture を理解する

PyMT4 は low-level から high-level までの **3つの level** で構成されています。目的に合わせて使う場所を選べます。

#### Level 1：MT4Account（low-level gRPC 基盤）
👉 **[MT4Account overview](../MT4Account/MT4Account.Master.Overview.md)**

- MT4 terminal への **直接 gRPC call**
- すべての基盤 — 他の level は内部でこの layer を利用します。
- 高い制御性と柔軟性
- 向いている用途：細かな制御が必要な上級者

#### Level 2：MT4Service（便利な wrapper）
👉 **[MT4Service overview](../MT4Service/MT4Service.Overview.md)**

- MT4Account gRPC call を使う **wrapper method**
- error handling と response parsing を簡単にします。
- raw gRPC より扱いやすい interface です。
- 向いている用途：一般的な取引処理

#### Level 3：MT4Sugar（高レベル helper）
👉 **[MT4Sugar API overview](../MT4Sugar/MT4Sugar.Master.Overview.md)**

- **syntactic sugar** と便利な method
- method をつないだ操作と、適切な default 値
- 最も直感的で初心者にも使いやすい layer
- 向いている用途：素早い試作とシンプルな strategy

---

## 大切な確認事項

### 🛡️ security

- master password を他人に共有しないでください。
- 監視 / 分析 tool には investor password を使います。
- 認証情報は安全に保管してください（password manager の利用をおすすめします）。

### 📊 risk management

- demo 口座では実資金を失いませんが、適切な習慣を身につけましょう。
  - 常に Stop Loss を設定します。
  - 1回の取引で資金の1〜2%を超える risk を取らないようにします。
  - position sizing の計算方法を理解します。

### 🧪 動作確認

- PyMT4 の code は、まず demo 口座でテストします。
- strategy は数日ではなく、数週間 / 数か月かけて検証します。
- demo 取引で良い結果が出ても、live で同じ結果になるとは限りません。

### 📚 学習を続ける

- 取引の習得には時間がかかります。
- 利益を急ぐより、まず学ぶことに集中しましょう。
- course、書籍、community も活用してください。

---

## 便利な Python command

### インストール

```bash
# 依存 package を含めて PyMT4 をインストール
pip install MetaRpcMT4
```

### example の実行

```bash
# 先に examples folder へ移動
cd examples

# 方法1：番号を指定して example を実行
python main.py 1

# 方法2：対話式 menu を開く
python main.py

# 方法3：example file を直接実行
python 1_lowlevel/01_general_operations.py
python 3_sugar/06_sugar_basics.py
```

### 環境の確認

```bash
# Python version を確認（3.8 以上が必要）
python --version
```

---

code を書き始める準備はできましたか？ [PyMT4 を始める](GETTING_STARTED.md) に進み、PyMT4 を MT4 口座に接続しましょう。

取引の学習が実りあるものになりますように。🚀
