---
hide:
  - navigation
  - toc
---

תיעוד PyMT4 SDK

ℹ️ **Account ID / Session ID**: בעת התחברות דרך `Connect` / `ConnectEx`, ‏MetaRPC יוצרת אוטומטית GUID של סשן הטרמינל ומחזירה אותו ב־`terminalInstanceGuid`. אין צורך לקרוא ל־`GetId` או לשלוח כותרת `id` לפני ההתחברות. קריאות המשך, כמו הרשמות או בקשות פקודה, משתמשות אוטומטית ב־Session ID הזה.

!!! info "השתמשו ב-SDK של MT4 יחד עם MetaRPC"

    MetaRPC מספקת למפתחים ממשקי API ותשתית מסופים מתארחת. את הלקוח בונים ב-Windows, ב-macOS או ב-Linux; חשבונות הברוקר והחלטות המסחר נשארים אצלכם.

    התחילו במדריך הגדרת ה-API, נסו את מגרש המשחקים בדפדפן, או חברו תהליך העתקת עסקאות.

    [הגדרת API ומחירים](https://mrpc.pro/start/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [נסו את מגרש ה-API](https://mrpc.pro/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [ראו העתקת עסקאות](https://mrpc.pro/start/copier?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[קריאת סיכום חשבון MT4 ב-Python](https://mrpc.pro/sdks/python?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_en&platform=mt4#request) דרך REST. הדוגמה הנפרדת הזו צריכה מסוף דמו מחובר. שמרו את מפתח ה-API בשרת שלכם.

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_en">Your first MT4 console workflow — English video (4:51)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_en">Live MT4 quotes with WebSockets — English video (3:55)</a></p>

<details>
<summary>דוגמה לקריאה בלבד ב-16 שפות</summary>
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
  <p class="hx-sub">ערכת Python SDK מלאה לאוטומציה של מסחר ב־MetaTrader 4 דרך gRPC—התחברות, קבלת ציטוטים בזמן אמת ושליחת פקודות מכל יישום Python.</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">שכבות API</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">פרוטוקול</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">טרמינל בענן</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">סביבת ריצה</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">מתחילים</div>
      <div class="hx-gcTitle">התחלה מהירה</div>
      <p class="hx-gcDesc">בנו פרויקט ראשון מאפס תוך 10 דקות: התחברו, קראו את היתרה ושלחו פקודה.</p>
      <div class="hx-gcCount">10 דקות · התנסות מעשית</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">לומדים</div>
      <div class="hx-gcTitle">צעדים ראשונים</div>
      <p class="hx-gcDesc">חדש כאן? התחילו בהתקנה, בהגדרות ובסקירה של מבנה ה־SDK.</p>
      <div class="hx-gcCount">התקנה · סקירה</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ארכיטקטורה</div>
      <div class="hx-gcTitle">מפת הפרויקט</div>
      <p class="hx-gcDesc">סקירת הארכיטקטורה והאופן שבו שכבות low-level, mid-level ו־Sugar פועלות יחד.</p>
      <div class="hx-gcCount">מבנה · שכבות</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">עיון</div>
      <div class="hx-gcTitle">מילון מונחים</div>
      <p class="hx-gcDesc">מונחי MT4, קודי החזרה, enum ומושגים לעיון במהלך הפיתוח.</p>
      <div class="hx-gcCount">מונחים · מושגים</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">עיון · רמה נמוכה</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">שכבת gRPC / protobuf ישירה עם שליטה מלאה בכל request ובכל response.</p>
      <div class="hx-gcCount">gRPC גולמי · שליטה מלאה</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">עיון · רמה בינונית</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">מעטפת נוחה ל־MT4Account עם טיפוסים מקוריים של Python ומתודות שימושיות.</p>
      <div class="hx-gcCount">30–50% פחות קוד</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">עיון · רמה גבוהה</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">פעולות בשורה אחת, חישוב גודל לפי סיכון וברירות מחדל חכמות לבנייה מהירה של אסטרטגיות.</p>
      <div class="hx-gcCount">פעולות בשורה אחת · גודל לפי סיכון</div>
    </div>
  </a>

</div>

</div>
