<a id="top"></a>

<p align="center">
  <img src="docs/assets/readme/project-cover.jpg" alt="Jobis 프로젝트 표지" width="100%">
</p>

<h1 align="center">공고의 문항과 내 경험을 연결하는 Jobis</h1>

<p align="center">지원할 공고를 고르고, 실제 문항에 맞춰 자기소개서를 작성한 뒤 입력할 내용을 검토합니다.<br>중앙 서버와 사용자 PC가 각각 어떤 자료를 다루고 어떤 동작에 승인이 필요한지 설계했습니다.</p>

> [!NOTE]
> 이 프로젝트는 삼성 청년 SW·AI 아카데미(SSAFY)에서 진행한 팀 프로젝트입니다. 프로젝트 소스 코드는 외부 반출이 금지되어 있어 이 저장소에 포함하지 않았습니다.
> 직접 맡은 기능과 검증 결과는 아래에 정리했으며, [실행 화면](#screenshots)에서 기능별 시연을, [기술 아키텍처](#architecture)에서 설계 구조를 확인할 수 있습니다.

### 내가 맡은 일과 검증 결과

공고에서 지원을 시작해 7단계 진행 기록을 확인하는 화면과, 실제 입력을 맡길 PC를 선택하는 기능을 구현했습니다. 같은 계정으로 PC 두 대를 연결한 상황을 기준으로 선택 규칙을 수정했습니다. 수정 전 실패한 테스트 3건이 모두 통과했고, 관련 웹·앱 회귀 테스트 43건도 통과했습니다. [집과 사무실의 PC가 모두 켜져 있다면](#case-study)

<p align="center">
  <a href="#tech-stack">기술 구성</a> &nbsp;·&nbsp;
  <a href="#features">지원 흐름</a> &nbsp;·&nbsp;
  <a href="#screenshots">실행 화면</a> &nbsp;·&nbsp;
  <a href="#architecture">기술 아키텍처</a> &nbsp;·&nbsp;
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

<a id="screenshots"></a>

## 03. 실행 화면

### 공고 선택부터 자동 입력과 제출 전 검토까지 · 22초

공고에서 ‘자동 지원 시작’을 누르고 두 대 중 시연용 노트북을 선택합니다. 7단계 진행 화면에서 입력 승인 대기를 확인하고, 연결할 자료 네 개를 승인합니다. PC 입력 모듈이 이름, 직무, 보유 기술, 자기소개서 답변을 채우고 다시 읽어 원래 자료와 대조합니다. 마지막 화면은 네 값이 모두 일치한 상태의 지원서입니다. **‘최종 제출’은 누르지 않았습니다.**

공고 선택과 진행 기록은 Jobis 웹에서, 양식 탐색과 입력 검증은 Jobis 데스크톱 모듈에서 실행했습니다. 공고와 지원자, 기기 목록, 작업 전달, 승인 창, 기업 지원서는 로컬 시연용으로 구성했습니다. 자기소개서는 미리 작성한 예시이며 외부 채용 사이트로 보낸 데이터는 없습니다.

![공고와 PC 선택, 입력 승인, 네 항목 자동 입력, 진행 기록 확인 후 최종 제출 버튼 앞에서 멈추는 과정](docs/assets/readme/application-before-submit.gif)

### 공고를 검색하고 자기소개서 문항 확인하기 · 11초

로컬 앱에서 예시 공고 6건을 ‘백엔드’로 검색하면 2건이 남습니다. ‘백엔드 서비스 개발자’를 선택해 상세 요강을 열고, 직무별 자기소개서 문항과 700자 제한을 확인합니다.

![백엔드 공고 두 건 중 하나를 선택하고 자기소개서 문항을 펼치는 과정](docs/assets/readme/job-search.gif)

---

예시 기업의 공고를 사용한 포트폴리오 시연입니다. 홈에서 직무를 검색하고 공고를 선택하면, 해당 지원 건의 PC 연결 상태와 진행 기록을 볼 수 있습니다.

### 공고 검색

<a href="docs/assets/readme/demo-home.jpg"><img src="docs/assets/readme/demo-home.jpg" alt="검색창 아래에 지원 준비 메뉴와 최근 채용공고가 표시된 Jobis 홈" width="100%"></a>

<table>
  <tr>
    <td width="50%" valign="top"><strong>공고 선택</strong><br><a href="docs/assets/readme/demo-posting.jpg"><img src="docs/assets/readme/demo-posting.jpg" alt="공고 목록에서 플랫폼 개발 직무를 선택한 뒤 마감일과 지원 버튼을 확인하는 화면" width="100%"></a></td>
    <td width="50%" valign="top"><strong>지원 진행</strong><br><a href="docs/assets/readme/demo-progress.jpg"><img src="docs/assets/readme/demo-progress.jpg" alt="선택한 공고의 PC 연결 상태와 지원 단계별 진행 기록" width="100%"></a></td>
  </tr>
</table>

<a id="gallery"></a>

<details>
<summary>초기 화면 기획과 발표 자료 보기</summary>

초기 기획안의 네 화면입니다. 공고 탐색에서 경험 정리, 자기소개서 편집, 지원 실행 현황으로 이어지는 동선을 한 장에 담았습니다.

<a href="docs/planning/screen-plan.png"><img src="docs/planning/screen-plan.png" alt="공고 탐색, 경험·프로필, 자기소개서 편집기, 지원 실행·현황으로 구성한 초기 화면 기획안" width="100%"></a>

[초기 프로젝트 계획서](docs/planning/README.md) · [1차 발표 슬라이드 내려받기](docs/presentations/S15P31B103_1차_발표.pptx) · [발표용 이미지](docs/presentations/assets) · [로고와 아이콘](apps/web/public/brand)

</details>

<a id="architecture"></a>

## 04. 기술 아키텍처

<a href="docs/assets/readme/architecture.png"><img src="docs/assets/readme/architecture.png" alt="Next.js가 Spring Boot와 MySQL로 지원 건을 관리하고, 사용자 PC의 Electron이 승인된 작업을 받아 Playwright로 입력하는 Jobis 아키텍처" width="100%"></a>

<details>
<summary>요청 흐름을 Mermaid로 보기</summary>

```mermaid
flowchart LR
    U["지원자"] --> W["웹 · 공고와 초안 검토"]
    W --> C["중앙 API · 소유권과 승인 확인"]
    C --> D[("개인 자료 · 문항과 답변 버전")]
    P["연결된 PC 앱"] <-->|"작업 수신 · 결과 보고"| C
    P --> B["사용자 PC의 채용 사이트 브라우저"]
```

도식에 사용한 아이콘 · [Devicon](https://github.com/devicons/devicon/tree/v2.17.0) · [Simple Icons](https://github.com/simple-icons/simple-icons/tree/13.21.0)

</details>

중앙 서버는 이력·문서의 버전과 승인 기록을 관리합니다. 채용 사이트의 로그인과 추가 인증은 사용자 PC에서 처리하고, 브라우저 세션도 PC에 보관하도록 설계했습니다. 저장 결과가 불확실하면 상태를 다시 확인합니다. [시스템 설계서](docs/system-design.md)

<a id="case-study"></a>

### 집과 사무실의 PC가 모두 켜져 있다면

집과 사무실에서 같은 계정으로 앱을 켜두면 두 PC 모두 온라인으로 표시됩니다. 목록 첫 번째 PC를 기본값으로 삼으면 지원자가 보고 있는 화면과 실제 입력이 진행되는 PC가 달라질 수 있습니다.

| 상황 | 선택 규칙 |
| --- | --- |
| 앱에서 처음 지원 건을 열었을 때 | Electron이 알려준 기기 ID를 계정의 연결 목록과 대조해 현재 PC를 선택합니다. |
| 사용자가 다른 PC를 직접 선택했을 때 | 목록이 갱신돼도 사용자의 선택을 유지합니다. |
| 선택한 기기의 연결을 확인할 수 없을 때 | 자동 전환을 멈추고 연결 상태를 확인하도록 합니다. |

개발 당시 세 가지 핵심 회귀 사례는 수정 전 모두 실패했고 수정 후 모두 통과했습니다. 관련 웹·앱 회귀 테스트 43건을 통과한 뒤 로컬 Windows 앱이 반환한 기기 ID와 개발 서버의 목록도 대조했습니다. 검증 범위는 **기기 식별과 선택 상태 유지**입니다. [지원 진행 화면](docs/assets/readme/demo-progress.jpg) · [중앙 서버와 PC의 역할](docs/system-design.md)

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
