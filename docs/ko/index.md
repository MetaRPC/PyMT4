---
hide:
  - navigation
  - toc
---

PyMT4 SDK 문서

ℹ️ **Account ID / Session ID**: `Connect` / `ConnectEx`로 연결하면 MetaRPC가 터미널 세션 GUID를 자동으로 생성해 `terminalInstanceGuid`로 반환합니다. 연결 전에 `GetId`를 호출하거나 `id` 헤더를 지정할 필요가 없습니다. 이후 호출(구독 또는 주문 요청 등)에는 이 세션 ID가 자동으로 사용됩니다.

!!! info "MT4 SDK를 MetaRPC와 함께 사용"

    MetaRPC는 개발자에게 API와 호스팅된 터미널 인프라를 제공합니다. 클라이언트는 Windows, macOS, Linux에서 만들고, 브로커 계정과 매매 결정은 사용자에게 남습니다.

    API 설정 안내부터 시작하거나, 브라우저 플레이그라운드를 시험하거나, 거래 복제 흐름을 연결하세요.

    [API 설정과 요금](https://mrpc.pro/start/api?lang=ko&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [API 플레이그라운드 시험](https://mrpc.pro/api?lang=ko&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [거래 복제 살펴보기](https://mrpc.pro/start/copier?lang=ko&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[Python으로 MT4 계정 요약 읽기](https://mrpc.pro/sdks/python?lang=ko&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_ko&platform=mt4#request)에는 REST를 사용합니다. 이 별도 예제에는 연결된 데모 터미널이 필요합니다. API 키는 자신의 서버에 두세요.

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_ko">MT4 콘솔의 첫 번째 작업 흐름 (5:42)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_ko">WebSocket으로 MT4 시세 받기 (4:25)</a></p>

<details>
<summary>16개 언어의 읽기 전용 예제</summary>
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
  <p class="hx-sub">gRPC를 통해 MetaTrader 4 거래를 자동화하는 완전한 Python SDK입니다. 어떤 Python 앱에서든 연결하고 실시간 시세를 스트리밍하며 주문을 실행할 수 있습니다.</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">API 계층</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">프로토콜</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">클라우드 터미널</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">런타임</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">시작하기</div>
      <div class="hx-gcTitle">빠른 시작</div>
      <p class="hx-gcDesc">10분 만에 처음부터 첫 프로젝트를 만들어 보세요. 연결하고 잔액을 조회한 뒤 주문을 넣습니다.</p>
      <div class="hx-gcCount">10분 · 실습</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">배우기</div>
      <div class="hx-gcTitle">시작 안내</div>
      <p class="hx-gcDesc">처음이라면 설정과 구성, SDK 구조 개요부터 살펴보세요.</p>
      <div class="hx-gcCount">설정 · 개요</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">아키텍처</div>
      <div class="hx-gcTitle">프로젝트 구성도</div>
      <p class="hx-gcDesc">저수준, 중간 수준, Sugar 계층이 어떻게 함께 동작하는지 살펴봅니다.</p>
      <div class="hx-gcCount">구조 · 계층</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">참조</div>
      <div class="hx-gcTitle">용어집</div>
      <p class="hx-gcDesc">MT4 용어, 반환 코드, enum 및 개념을 개발 중에 참고할 수 있도록 정리했습니다.</p>
      <div class="hx-gcCount">용어 · 개념</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">참조 · 저수준</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">gRPC / protobuf를 직접 사용하는 계층입니다. 모든 요청과 응답을 세밀하게 제어할 수 있습니다.</p>
      <div class="hx-gcCount">raw gRPC · 완전한 제어</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">참조 · 중간 수준</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">MT4Account를 깔끔하게 감싸며 Python 기본 타입과 편의 메서드를 제공합니다.</p>
      <div class="hx-gcCount">코드 30–50% 감소</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">참조 · 고수준</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">한 줄 작업, 위험 기반 포지션 크기 계산, 합리적인 기본값으로 전략을 빠르게 작성할 수 있습니다.</p>
      <div class="hx-gcCount">한 줄 작업 · 위험 기반 크기 계산</div>
    </div>
  </a>

</div>

</div>
