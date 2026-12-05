<a id="top"></a>

<p align="center">
  <img src="docs/assets/readme/project-cover.jpg" alt="Jobis 프로젝트 표지" width="100%">
</p>

<h1 align="center">공고의 문항과 내 경험을 연결하는 Jobis</h1>

<p align="center">지원할 공고를 고르고, 실제 문항에 맞춰 자기소개서를 작성한 뒤 입력할 내용을 검토합니다.<br>중앙 서버와 사용자 PC가 각각 어떤 자료를 다루고 어떤 동작에 승인이 필요한지 설계했습니다.</p>

<p align="center">
  <a href="#tech-stack">기술 구성</a> &nbsp;·&nbsp;
  <a href="#features">지원 흐름</a> &nbsp;·&nbsp;
  <a href="#gallery">화면 기획</a> &nbsp;·&nbsp;
  <a href="#architecture">시스템 구조</a> &nbsp;·&nbsp;
  <a href="#decisions">설계 결정</a> &nbsp;·&nbsp;
  <a href="#documentation">발표·문서</a>
</p>

---

<a id="tech-stack"></a>

## 01. 설계 문서에서 다루는 기술

<p><strong>경험 저장 · PC 연동</strong><br>
  <img alt="Spring" src="https://img.shields.io/badge/Spring-477936?style=flat-square&amp;logo=spring&amp;logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-356987?style=flat-square&amp;logo=mysql&amp;logoColor=white">
  <img alt="Playwright" src="https://img.shields.io/badge/Playwright-336C4D?style=flat-square">
</p>

<p><strong>공고 검색 제안</strong><br>
  <img alt="BM25" src="https://img.shields.io/badge/BM25-395F91?style=flat-square">
  <img alt="ONNX Runtime" src="https://img.shields.io/badge/ONNX%20Runtime-625480?style=flat-square">
  <img alt="문장 임베딩" src="https://img.shields.io/badge/%EB%AC%B8%EC%9E%A5%20%EC%9E%84%EB%B2%A0%EB%94%A9-3A6774?style=flat-square">
</p>

경험 등록 문서는 Spring API를 통한 개인 자료 저장 흐름을 설명합니다. 검색 기술은 2026년 10월의 하이브리드 검색 제안과 그 시점의 평가를 기준으로 합니다.

<a id="features"></a>

## 02. 사용자가 지원을 준비하는 흐름

<table>
  <tr><th width="33%">공고 탐색</th><th width="33%">자기소개서 작성</th><th width="33%">지원서 입력</th></tr>
  <tr><td valign="top">공고의 직무·요건·문항을 출처와 연결합니다. 저장한 이력과 조건은 추천 근거로 활용합니다.</td><td valign="top">문항을 확인하고 경험에서 근거를 골라 초안을 작성합니다. 답변은 해당 공고와 문항 버전에 연결합니다.</td><td valign="top">연결된 PC에서 입력 대상과 값을 확인합니다. 입력, 사이트 임시저장, 최종 제출에는 각각의 승인을 둡니다.</td></tr>
</table>

**경험 저장 예시** &nbsp; ‘내 경험’에서 제목과 본문을 기록하고 역할·행동·결과를 덧붙입니다. 다른 창에서 같은 기록을 바꿨다면, 입력한 내용을 유지한 상태에서 최신본과 비교합니다. [경험 등록·저장 흐름](docs/experience-storage.md)

<a id="gallery"></a>

## 03. 화면 기획과 발표 자료

초기 기획안의 네 화면입니다. 공고 탐색에서 경험 정리, 자기소개서 편집, 지원 실행 현황으로 이어지는 동선을 한 장에 담았습니다.

<a href="docs/planning/screen-plan.png"><img src="docs/planning/screen-plan.png" alt="공고 탐색, 경험·프로필, 자기소개서 편집기, 지원 실행·현황으로 구성한 초기 화면 기획안" width="100%"></a>

[초기 프로젝트 계획서](docs/planning/README.md) · [1차 발표 슬라이드 내려받기](docs/presentations/S15P31B103_1차_발표.pptx) · [발표용 이미지](docs/presentations/assets) · [로고와 아이콘](apps/web/public/brand)

<a id="architecture"></a>

## 04. 중앙 서버와 사용자 PC의 역할

```mermaid
flowchart LR
    U["지원자"] --> W["웹 · 공고와 초안 검토"]
    W --> C["중앙 API · 소유권과 승인 확인"]
    C --> D[("개인 자료 · 문항과 답변 버전")]
    P["연결된 PC 앱"] <-->|"작업 수신 · 결과 보고"| C
    P --> B["사용자 PC의 채용 사이트 브라우저"]
```

중앙 서버는 이력·문서의 버전과 승인 기록을 관리합니다. 채용 사이트의 로그인과 추가 인증은 사용자 PC에서 처리하고, 브라우저 세션도 PC에 보관하도록 설계했습니다. 저장 결과가 불확실하면 상태를 다시 확인합니다. [시스템 설계서](docs/system-design.md)

<a id="decisions"></a>

## 05. 무엇을 따로 결정했나

| 자료 | 살펴볼 내용 |
| --- | --- |
| [개인 자료 보관 위치](docs/adr/0007-central-storage-and-pc-execution.md) | PC 분실·교체 후 복구와 중앙 저장소의 운영 책임 비교 |
| [공고 검색 방식](docs/adr/0013-posting-hybrid-semantic-search.md) | 키워드 검색과 의미 검색을 조합한 제안, 질의 16개에 대한 당시 평가 |
| [AI 평가의 출발점](docs/adr/0025-evidence-grounded-extraction-first.md) | 원문과 대조할 수 있는 문항·입력 조건 추출을 먼저 평가한 배경 |
| [입력 승인과 임시저장 승인](docs/adr/0103-central-draft-approval.md) | 입력할 값과 저장할 초안의 버전을 재확인하고 승인 결과를 추적하는 설계 |

<a id="documentation"></a>

## 06. 발표와 상세 문서

| 자료 | 살펴볼 내용 |
| --- | --- |
| [1차 발표 슬라이드](docs/presentations/S15P31B103_1차_발표.pptx) | 문제 정의, 주요 기능, 기술 선택과 개발 계획 |
| [공고 수집부터 제출까지](docs/jobis-workflow-redesign.md) | 단계별 사용자 동작과 다음 단계로 넘기는 데이터 |
| [초기 아키텍처 기획도](docs/planning/architecture-plan.png) | 기획 당시 검토한 앱·서버·AI 서비스 구성 |
| [데이터 설계도 4종](docs/database) | 전체 모델과 개인 자료, 서버, 실행 관련 데이터 관계 |

<details>
<summary>원본 문서와 발췌 기준</summary>

GitLab 기본 브랜치 `master`의 문서에서 관련 절을 발췌하고 일부 문장을 정리했다. 문서에 적힌 제안, 측정 결과와 적용 범위는 원문 작성 시점을 기준으로 한다. [원본 문서 디렉터리](https://lab.ssafy.com/s15-final/S15P31B103/-/tree/778067e8daeb1c80d3448b26ae80dace7779f293/docs)

</details>

---

<p align="center"><strong>Jobis · 자비스</strong> &nbsp;·&nbsp; <a href="#top">맨 위로 돌아가기 ↑</a></p>
