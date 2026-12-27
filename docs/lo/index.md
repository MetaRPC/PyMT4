---
hide:
  - navigation
  - toc
---

ເອກະສານ PyMT4 SDK

ℹ️ **Account ID / Session ID**: ເມື່ອເຊື່ອມຕໍ່ຜ່ານ `Connect` / `ConnectEx`, MetaRPC ຈະສ້າງ GUID ຂອງ terminal session ໃຫ້ອັດຕະໂນມັດ ແລະສົ່ງກັບຜ່ານ `terminalInstanceGuid`. ບໍ່ຈຳເປັນຕ້ອງເອີ້ນ `GetId` ຫຼືສົ່ງ header `id` ກ່ອນເຊື່ອມຕໍ່. ການເອີ້ນຄັ້ງຕໍ່ໄປ (ເຊັ່ນ subscription ຫຼື order request) ຈະໃຊ້ Session ID ນີ້ໃຫ້ອັດຕະໂນມັດ.

!!! info "ໃຊ້ SDK ຂອງ MT4 ຮ່ວມກັບ MetaRPC"

    MetaRPC ໃຫ້ API ແລະໂຄງສ້າງເທີມິນອນທີ່ໂຮສໃຫ້ນັກພັດທະນາ. ທ່ານສ້າງໂປຣແກຣມລູກຂ່າຍຢູ່ Windows, macOS ຫຼື Linux; ບັນຊີໂບຣກເກີ ແລະການຕັດສິນໃຈເທຣດຍັງເປັນຂອງທ່ານ.

    ເລີ່ມຈາກຄູ່ມືຕັ້ງຄ່າ API, ລອງພື້ນທີ່ທົດລອງໃນບຣາວເຊີ, ຫຼືເຊື່ອມຂະບວນການສຳເນົາຄຳສັ່ງ.

    [ການຕັ້ງຄ່າ API ແລະລາຄາ](https://mrpc.pro/start/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [ລອງພື້ນທີ່ທົດລອງຂອງ API](https://mrpc.pro/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [ເບິ່ງການສຳເນົາຄຳສັ່ງ](https://mrpc.pro/start/copier?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[ອ່ານສະຫຼຸບບັນຊີ MT4 ດ້ວຍ Python](https://mrpc.pro/sdks/python?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_en&platform=mt4#request) ຜ່ານ REST. ຕົວຢ່າງແຍກນີ້ຕ້ອງການເທີມິນອນດີໂມທີ່ເຊື່ອມຕໍ່ແລ້ວ. ເກັບຄີ API ໄວ້ໃນເຊີບເວີຂອງທ່ານ.

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_en">Your first MT4 console workflow — English video (4:51)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_en">Live MT4 quotes with WebSockets — English video (3:55)</a></p>

<details>
<summary>ຕົວຢ່າງອ່ານຢ່າງດຽວ 16 ພາສາ</summary>
<p>
<a lang="en" dir="auto" href="https://mrpc.pro/sdks/python?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_en&amp;platform=mt4#request">English</a> ·
<a lang="es" dir="auto" href="https://mrpc.pro/sdks/python?lang=es&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_es&amp;platform=mt4#request">Español</a> ·
<a lang="pt" dir="auto" href="https://mrpc.pro/sdks/python?lang=pt&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_pt&amp;platform=mt4#request">Português</a> ·
<a lang="fr" dir="auto" href="https://mrpc.pro/sdks/python?lang=fr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_fr&amp;platform=mt4#request">Français</a> ·
<a lang="ru" dir="auto" href="https://mrpc.pro/sdks/python?lang=ru&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_ru&amp;platform=mt4#request">Русский</a> ·
<a lang="zh" dir="auto" href="https://mrpc.pro/sdks/python?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_zh&amp;platform=mt4#request">中文</a> ·
<a lang="ja" dir="auto" href="https://mrpc.pro/sdks/python?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_ja&amp;platform=mt4#request">日本語</a> ·
<a lang="ko" dir="auto" href="https://mrpc.pro/sdks/python?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_ko&amp;platform=mt4#request">한국어</a> ·
<a lang="vi" dir="auto" href="https://mrpc.pro/sdks/python?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_vi&amp;platform=mt4#request">Tiếng Việt</a> ·
<a lang="id" dir="auto" href="https://mrpc.pro/sdks/python?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_id&amp;platform=mt4#request">Bahasa Indonesia</a> ·
<a lang="th" dir="auto" href="https://mrpc.pro/sdks/python?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_th&amp;platform=mt4#request">ไทย</a> ·
<a lang="tr" dir="auto" href="https://mrpc.pro/sdks/python?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_tr&amp;platform=mt4#request">Türkçe</a> ·
<a lang="ar" dir="auto" href="https://mrpc.pro/sdks/python?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_ar&amp;platform=mt4#request">العربية</a> ·
<a lang="hi" dir="auto" href="https://mrpc.pro/sdks/python?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_hi&amp;platform=mt4#request">हिन्दी</a> ·
<a lang="bn" dir="auto" href="https://mrpc.pro/sdks/python?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_bn&amp;platform=mt4#request">বাংলা</a> ·
<a lang="ur" dir="auto" href="https://mrpc.pro/sdks/python?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_ur&amp;platform=mt4#request">اردو</a>
</p>
</details>

<div class="hx-wrap" markdown="0">

<div class="hx-hero">
  <p class="hx-sub">Python SDK ຄົບຊຸດສຳລັບອັດຕະໂນມັດການເທຣດ MetaTrader 4 ຜ່ານ gRPC—ເຊື່ອມຕໍ່, ຮັບລາຄາສົດ ແລະສົ່ງ order ຈາກ Python application ໃດກໍໄດ້.</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">ຊັ້ນ API</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">ໂປຣໂຕຄອນ</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">Cloud Terminal</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">Runtime</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ເລີ່ມຕົ້ນ</div>
      <div class="hx-gcTitle">ເລີ່ມໄວ</div>
      <p class="hx-gcDesc">ສ້າງ project ທຳອິດຈາກສູນໃຫ້ແລ້ວໃນ 10 ນາທີ: ເຊື່ອມຕໍ່, ເບິ່ງຍອດເງິນ ແລະສົ່ງ order.</p>
      <div class="hx-gcCount">10 ນາທີ · ລົງມືເຮັດ</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ຮຽນຮູ້</div>
      <div class="hx-gcTitle">ຄູ່ມືເລີ່ມຕົ້ນ</div>
      <p class="hx-gcDesc">ເພິ່ງເລີ່ມໃຊ້ບໍ? ເລີ່ມຈາກການຕິດຕັ້ງ, ການຕັ້ງຄ່າ ແລະພາບລວມຂອງ SDK.</p>
      <div class="hx-gcCount">ຕັ້ງຄ່າ · ພາບລວມ</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ສະຖາປັດຕະຍະກຳ</div>
      <div class="hx-gcTitle">ແຜນຜັງ project</div>
      <p class="hx-gcDesc">ພາບລວມສະຖາປັດຕະຍະກຳ ແລະວິທີທີ່ຊັ້ນ low-level, mid-level ແລະ Sugar ເຮັດວຽກຮ່ວມກັນ.</p>
      <div class="hx-gcCount">ໂຄງສ້າງ · ຊັ້ນ</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ເອກະສານອ້າງອີງ</div>
      <div class="hx-gcTitle">ຄຳສັບສະເພາະ</div>
      <p class="hx-gcDesc">ຄຳສັບ MT4, return code, enum ແລະແນວຄິດຕ່າງໆ ສຳລັບເປີດເບິ່ງລະຫວ່າງພັດທະນາ.</p>
      <div class="hx-gcCount">ຄຳສັບ · ແນວຄິດ</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ອ້າງອີງ · ລະດັບຕ່ຳ</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">ຊັ້ນ gRPC / protobuf ໂດຍກົງ ຄວບຄຸມ request ແລະ response ແຕ່ລະລາຍການໄດ້ເຕັມທີ່.</p>
      <div class="hx-gcCount">raw gRPC · ຄວບຄຸມເຕັມທີ່</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ອ້າງອີງ · ລະດັບກາງ</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">wrapper ທີ່ໃຊ້ງ່າຍສຳລັບ MT4Account ພ້ອມ native type ຂອງ Python ແລະ method ອຳນວຍຄວາມສະດວກ.</p>
      <div class="hx-gcCount">ຫຼຸດ code 30–50%</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ອ້າງອີງ · ລະດັບສູງ</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">ຄຳສັ່ງແບບແຖວດຽວ, ຄຳນວນຂະໜາດຕາມຄວາມສ່ຽງ ແລະຄ່າ default ທີ່ເໝາະສົມ ເພື່ອສ້າງ strategy ໄດ້ໄວ.</p>
      <div class="hx-gcCount">ຄຳສັ່ງແຖວດຽວ · ຂະໜາດຕາມຄວາມສ່ຽງ</div>
    </div>
  </a>

</div>

</div>
