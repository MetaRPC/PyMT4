---
hide:
  - navigation
  - toc
---

เอกสาร PyMT4 SDK

ℹ️ **Account ID / Session ID**: เมื่อเชื่อมต่อผ่าน `Connect` / `ConnectEx` MetaRPC จะสร้าง GUID ของเซสชันเทอร์มินัลให้อัตโนมัติและส่งกลับใน `terminalInstanceGuid` ไม่จำเป็นต้องเรียก `GetId` หรือระบุเฮดเดอร์ `id` ก่อนเชื่อมต่อ การเรียกครั้งถัดไป เช่น การสมัครรับข้อมูลหรือส่งคำขอคำสั่ง จะใช้ Session ID นี้ให้อัตโนมัติ

!!! info "ใช้ SDK ของ MT4 ร่วมกับ MetaRPC"

    MetaRPC มี API และโครงสร้างเทอร์มินัลที่โฮสต์ให้สำหรับนักพัฒนา คุณสร้างไคลเอนต์บน Windows, macOS หรือ Linux ส่วนบัญชีโบรกเกอร์และการตัดสินใจเทรดยังเป็นของคุณ

    เริ่มจากคู่มือตั้งค่า API ลองพื้นที่ทดลองในเบราว์เซอร์ หรือเชื่อมขั้นตอนคัดลอกคำสั่ง

    [ตั้งค่า API และราคา](https://mrpc.pro/start/api?lang=th&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [ลองพื้นที่ทดลองของ API](https://mrpc.pro/api?lang=th&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [ดูการคัดลอกคำสั่ง](https://mrpc.pro/start/copier?lang=th&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[อ่านสรุปบัญชี MT4 ด้วย Python](https://mrpc.pro/sdks/python?lang=th&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_th&platform=mt4#request) ผ่าน REST ตัวอย่างแยกนี้ต้องมีเทอร์มินัลเดโมที่เชื่อมต่อแล้ว เก็บคีย์ API ไว้บนเซิร์ฟเวอร์ของคุณ

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_th">เริ่มใช้งานคอนโซล MT4 ครั้งแรก (5:03)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_th">ราคา MT4 แบบสดผ่าน WebSocket (4:14)</a></p>

<details>
<summary>ตัวอย่างแบบอ่านอย่างเดียว 16 ภาษา</summary>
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
  <p class="hx-sub">Python SDK สำหรับทำระบบเทรด MetaTrader 4 อัตโนมัติผ่าน gRPC อย่างครบถ้วน เชื่อมต่อ รับราคาแบบเรียลไทม์ และส่งคำสั่งจากแอป Python ใดก็ได้</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">ชั้น API</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">โปรโตคอล</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">เทอร์มินัลบนคลาวด์</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">สภาพแวดล้อมรันไทม์</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">เริ่มต้น</div>
      <div class="hx-gcTitle">เริ่มใช้อย่างรวดเร็ว</div>
      <p class="hx-gcDesc">ทำโปรเจกต์แรกตั้งแต่ต้นให้เสร็จใน 10 นาที ตั้งแต่เชื่อมต่อ อ่านยอดเงิน ไปจนถึงส่งคำสั่ง</p>
      <div class="hx-gcCount">10 นาที · ลงมือทำ</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">เรียนรู้</div>
      <div class="hx-gcTitle">เริ่มต้นใช้งาน</div>
      <p class="hx-gcDesc">เพิ่งเริ่มใช่ไหม เริ่มจากการติดตั้ง การตั้งค่า และภาพรวมโครงสร้าง SDK</p>
      <div class="hx-gcCount">ติดตั้ง · ภาพรวม</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">สถาปัตยกรรม</div>
      <div class="hx-gcTitle">แผนผังโปรเจกต์</div>
      <p class="hx-gcDesc">ภาพรวมสถาปัตยกรรมและการทำงานร่วมกันของชั้น low-level, mid-level และ Sugar</p>
      <div class="hx-gcCount">โครงสร้าง · ชั้นการทำงาน</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">อ้างอิง</div>
      <div class="hx-gcTitle">อภิธานศัพท์</div>
      <p class="hx-gcDesc">คำศัพท์ MT4, รหัสผลลัพธ์, enum และแนวคิดต่าง ๆ สำหรับเปิดดูระหว่างพัฒนา</p>
      <div class="hx-gcCount">คำศัพท์ · แนวคิด</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">อ้างอิง · ระดับล่าง</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">ชั้น gRPC / protobuf โดยตรง ควบคุมทุก request และ response ได้อย่างละเอียด</p>
      <div class="hx-gcCount">gRPC โดยตรง · ควบคุมได้เต็มที่</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">อ้างอิง · ระดับกลาง</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">ตัวห่อที่ใช้งานสะดวกสำหรับ MT4Account พร้อมชนิดข้อมูล Python มาตรฐานและเมธอดช่วยใช้งาน</p>
      <div class="hx-gcCount">โค้ดน้อยลง 30–50%</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">อ้างอิง · ระดับสูง</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">คำสั่งแบบบรรทัดเดียว การคำนวณขนาดตามความเสี่ยง และค่าเริ่มต้นที่เหมาะสม ช่วยสร้างกลยุทธ์ได้รวดเร็ว</p>
      <div class="hx-gcCount">คำสั่งบรรทัดเดียว · คำนวณตามความเสี่ยง</div>
    </div>
  </a>

</div>

</div>
