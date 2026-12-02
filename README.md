<div align="center">

<h1>김민서&nbsp;<sub>Minseo Kim</sub></h1>

<p><strong>공공데이터를 서비스로 배포하는 백엔드 · 풀스택 개발자</strong></p>

<p>동양미래대학교 컴퓨터정보공학과 · 2027.02 졸업예정</p>

<p>
  <a href="mailto:kim6323b@naver.com"><img src="https://img.shields.io/badge/kim6323b@naver.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://github.com/Minseo033"><img src="https://img.shields.io/badge/GitHub-Minseo033-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"/></a>
</p>

</div>

---

## 👋 소개

기획한 것을 화면과 API로 만들고, 배포한 뒤 운영이 굴러가게 하는 데까지 책임지는 편입니다.
졸업작품 **얼마고?** 에서는 4인 팀의 **PM 겸 프론트엔드**로 Flutter 웹·앱 26개 화면과 공공데이터 파이프라인을 맡았고,
기업 홈페이지 리뉴얼에서는 **React 정적 SPA**와 콘텐츠 관리자 도구를, 개인 프로젝트에서는 **React Flow 기반 AI 워크플로 편집기**를 만들었습니다.

화면이 *무엇을 언제 보여 줄지* 설계하는 일과, 그 설계가 깨지지 않도록 테스트로 고정하는 일을 좋아합니다.

## 🚀 주요 프로젝트

### 1. 얼마고? (HowMuch) — 공공데이터 기반 동네 가성비 지도

> 2026.07 – 2026.10 · 4인 팀 · **PM · 프론트엔드 · 데이터 파이프라인**

행정안전부 착한가격업소 공공데이터에 사용자 제보와 방문 인증을 얹어, 동네 매장의 가격과 절약 금액을 한 지도에서 보여 주는 서비스입니다. Flutter 한 코드베이스로 iOS·Android·웹을 배포하고, Spring Boot API와 Firestore를 Render·Vercel에 올려 운영했습니다.

- **운영 중인 데이터** — 착한가격업소 **11,207곳** 스냅샷을 매주 월요일 03:00 GitHub Actions가 운영 API에서 받아 검증 후 PR로 갱신
- **데이터 검증 게이트** — 최소 건수·필수 필드·국내 좌표·5% 초과 급감을 막는 규칙을 두어, 현재 **잘못된 행 0건** (좌표 없는 186곳은 지도에서 제외)
- **자동 테스트** — Flutter **989** · Spring Boot **490** · Node **69** (Quality gates 2026-11-30 통과)
- **성능** — 지도용 카탈로그에서 영업시간 필드를 분리 조회해 응답 JSON **44.7% 감소**
- **스택** — `Flutter` `Dart` `Riverpod` · `Spring Boot` `Firestore` · `GitHub Actions` `Vercel` `Render`

[저장소](https://github.com/Minseo033/howmuch) · [웹 데모](https://howmuch-zeta.vercel.app)

### 2. 태일씨앤티 홈페이지 리뉴얼 (TL_Renewal) — 백엔드 없는 기업 사이트

> 2026.04 – 2026.06 · 3인 팀 · **프론트엔드 · 콘텐츠 관리 도구** · *AI 활용 홈페이지 리뉴얼 개발 경진대회 장려상*

회사소개·사업실적·홍보센터·채용을 **19개 페이지** React SPA로 다시 만든 프로젝트입니다. DB와 별도 서버 없이도 콘텐츠 담당자가 사이트를 갱신할 수 있게 하는 구조를 고민했습니다.

- 뉴스·실적·채용공고를 `src/data` 데이터 파일로 분리해 **화면 코드 수정 없이 콘텐츠 교체**
- 관리자 화면에서 **입력 → 필수 항목·중복 ID 검증 → 미리보기 → JS 코드 생성**까지 처리
- `HashRouter`로 정적 호스팅의 새로고침 404 제거, GitHub Actions 빌드로 GitHub Pages 배포
- 3인 팀 **105커밋 중 65커밋** 담당 (2026.05–06)
- **스택** — `React` `JavaScript` `Vite` `React Router` · `GitHub Actions` `GitHub Pages`

[저장소](https://github.com/Minseo033/TL_Renewal) · [리뉴얼 데모](https://minseo033.github.io/TL_Renewal/) · [관리자 도구 데모](https://minseo033.github.io/TL_Renewal/#/admin)

### 3. agent.flow — AI 워크플로를 캔버스에서 조립하는 오픈소스 빌더

> 2026.08 · 개인 프로젝트 · MIT License

프롬프트·분기·모델 선택이 스크립트 곳곳에 흩어지면 결과를 믿기 어렵다는 문제에서 시작한 도구입니다. 노드를 끌어 놓아 워크플로를 만들고, **실행 과정이 노드마다 눈에 보이게** 하는 데 집중했습니다.

- 입력 · LLM · 변환 · 조건 · 출력 **5종 커스텀 노드**의 React Flow 캔버스 (줌·미니맵·드래그 배치)
- 실행 상태를 **SSE로 받아** 인스펙터에 로그 타임라인으로 표시, 노드별 **출력 언어 8종** 지정
- **tRPC**로 클라이언트–서버 계약을 고정하고 워크플로를 MySQL/TiDB에 저장, LLM 호출은 서버에서만 실행해 키 비노출
- Vitest 단위 테스트 · Playwright E2E로 회귀 방지
- **스택** — `TypeScript` `React 19` `React Flow` `tRPC` `Vite` · `Vitest` `Playwright`

[저장소](https://github.com/Minseo033/agent-flow)

<details>
<summary><b>그 외</b></summary>

- **WakeUp!** — 수학 문제 풀이·흔들기 같은 미션을 수행해야 꺼지는 Android 알람 앱. Kotlin · Room. *2025 DMU 주문식 교육 스마트앱 프로젝트 경진대회 장려상* — [저장소](https://github.com/Minseo033/WakeUp-)
- **Bakjun-java-** — 백준 단계별 문제 풀이를 Java로 정리한 저장소 — [저장소](https://github.com/Minseo033/Bakjun-java-)

</details>

## 🛠 기술 스택

**Language**  
<img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/> <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>

**Backend & Data**  
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"/> <img src="https://img.shields.io/badge/Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firestore"/> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>

**Frontend & App**  
<img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter"/> <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite"/> <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android"/>

**Infra & Tools**  
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/> <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel"/> <img src="https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black" alt="Render"/> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"/>

## 🏆 수상

| 수상일 | 내용 | 프로젝트 |
| :--- | :--- | :--- |
| 2026.12.02 | 동양미래대학교 웹응용소프트웨어공학과 2026 취업포트폴리오 경진대회 **장려상** | 취업 포트폴리오 |
| 2026.11.13 | 동양미래대학교 2026학년도 스마트ICT프로젝트(졸업작품) 경진대회 **장려상** | 얼마고? (HowMuch) |
| 2026.06.29 | AI 활용 태일씨앤티 홈페이지 리뉴얼 개발 경진대회 **장려상** | TL_Renewal |
| 2025.12.19 | 2025 DMU 주문식 교육 스마트앱 프로젝트 경진대회 **장려상** | WakeUp! |

## 📬 Contact

<a href="mailto:kim6323b@naver.com"><img src="https://img.shields.io/badge/kim6323b@naver.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>

경기 평택 · 수도권 출퇴근 가능

<div align="center"><sub>화면과 데이터가 어긋나지 않게, 배포한 뒤에도 확인하는 개발자가 되겠습니다.</sub></div>
