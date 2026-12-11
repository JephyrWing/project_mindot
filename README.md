<div align="center">

<img src=".github/readme/images/readme-banner.svg" alt="Mindot - 감정이 정리되지 않았어도, 한 문장으로 기록을 시작합니다" width="100%">

짧게 남긴 말과 글을 <b>AI가 상황·감정·생각으로 정리</b>하고, 사용자가 그 해석을 확인한 뒤<br>
<b>인지행동치료(CBT) 질문 방식</b>을 참고한 성찰과 반복 패턴 탐색으로 이어지는 감정 기록 PWA

[![시연 영상](https://img.shields.io/badge/시연_영상-Google_Drive-1c5ed0?style=for-the-badge)](https://drive.google.com/file/d/1ys8IQEg-66td__35yMLpXfY3RyBIxcIU/view)
[![로컬 실행](https://img.shields.io/badge/로컬_실행-docs-555555?style=for-the-badge)](.github/readme/local-setup.md)

[🏆 핵심 성과](#results) · [🧩 핵심 기능](#features) · [🛠 기술 스택](#stack) · [👥 팀 구성](#team) · [📅 일정](#schedule) · [🚀 CI/CD](#cicd) · [📚 설계 문서](#docs)

</div>

<br>

<a name="results"></a>
<h2 align="center">🏆 핵심 성과</h2>

<p align="center">
  <img src=".github/readme/images/readme-results.png" alt="핵심 성과: 요구사항 87개 묶음 통과, 테스트 실행 사례 536개, CBT 대화 로직 Q2→Q14 개선, 서비스별 테스트 게이트 3개" width="100%">
</p>

<details>
<summary><b>측정 조건과 설명 보기</b></summary>

<br>

> 테스트 수치는 2026-09-27 테스트 보고서에서, 기능·구성은 `develop` 커밋 `11d659f`의 코드에서 가져왔다. 보고서 수치는 그 시점의 실행 결과이며 현재 배포본을 다시 실행한 결과가 아니다.

- **요구사항 87개 묶음이 모두 통과했다.** 실행 사례는 536개로, Playwright 259 · JUnit 152 · Pytest 114 · 인증 단위 테스트 11개다. 모의 응답(Mock)과 테스트용 컨테이너(Testcontainers)를 쓴 범위는 보고서에서 따로 구분했다.
- **원문을 먼저 지킨다.** AI 분석 중 오류가 나도 사용자가 쓴 문장이 사라지지 않도록, 외부 AI를 부르기 전에 원문을 따로 저장한다.
- **최종 해석은 사용자가 정한다.** 입력 원문 · AI 제안 · 사용자가 확인한 내용을 구분하고, 제안을 고치거나 거절할 수 있게 했다. AI 분석은 사용 동의를 받은 뒤에만 한다.
- **CBT 대화 로직을 Q2부터 Q14까지 고쳤다.** Q14에서 기존 기능의 회귀 평가 점수는 높아졌지만, 긴 대화와 상태 전환을 보는 별도 평가에서는 점수가 낮아져 남은 과제로 기록했다.
- **테스트를 통과해야만 배포된다.** `main` 대상 PR과 push마다 프론트엔드·백엔드·AI 테스트가 병렬로 돌고, 셋 다 통과해야 이미지 빌드와 EC2 배포로 넘어간다.
- **한계:** 운영 환경에서 화면·서버·외부 AI를 처음부터 끝까지 연결해 실행한 기록이 더 필요하다. 사용자 인터뷰 원문과 운영 중 행동 데이터가 없어, 제품 효과를 비교할 기준선은 아직 없다.

</details>

<br>

<a name="features"></a>
<h2 align="center">🧩 핵심 기능</h2>

<p align="center">
  <img src=".github/readme/images/readme-features.png" alt="핵심 기능 6가지: 감정 기록, AI 해석 검수, CBT 성찰 대화, 패턴·인사이트, 주간·월간 리포트, 안전·일상 케어" width="100%">
</p>

<details>
<summary><b>기능별 상세 설명 보기</b></summary>

<br>

> 감정이 격한 순간에는 상황·감정·생각을 나눠 적기 어렵다. 그래서 지금 남길 수 있는 한 문장을 먼저 기록하고, 정리는 AI가 초안으로 제안하며, 그 의미는 여유가 생겼을 때 사용자가 다시 살펴보도록 했다.

#### 1. 감정 기록
- 한 문장 글이나 음성(Google Cloud Speech-to-Text)으로 기록을 시작한다.
- AI(`gpt-4o-mini`)가 기록을 상황·감정·생각으로 정리하고, 빠진 내용은 추가 질문으로 보완한다.

#### 2. AI 해석 검수
- AI의 제안을 사용자가 확인한 뒤 확정한다. 제안을 고치거나 거절할 수 있고, 필요하면 다시 분석한다.
- 기록은 상세 화면에서 수정·삭제하고, AI 사용 동의는 설정에서 관리한다.

#### 3. CBT 성찰 대화
- 남긴 기록을 바탕으로 LangGraph 기반 세션 에이전트와 성찰 대화를 연다. 질문은 인지 왜곡 12종 정의를 참고한다.
- 대화 중 변화의 신호가 보이면 생각이 어떻게 달라졌는지 정해진 질문으로 사용자에게 직접 묻는다. 진행 중인 성찰과 완료한 성찰은 따로 모아 본다.

#### 4. 패턴·인사이트
- 기록을 `text-embedding-3-small`로 벡터화해 pgvector에서 비슷한 과거 기록을 찾고, 반복되는 패턴을 AI가 설명한다.
- 감정 추이와 인사이트 화면을 제공하고, 반복 패턴이 보이면 알림으로 안내한다.

#### 5. 주간·월간 리포트
- 주간·월간 감정 리포트를 감정 필터와 산점도 차트로 보여 주고, PDF로 내려받는다(PDFBox).
- 알림 설정에 맞춰 알림함에 새 소식을 모은다.

#### 6. 안전·일상 케어
- 기록이나 대화에서 위험 신호가 보이면 대화보다 안전 안내를 먼저 띄우고, 필요하면 CBT 세션을 멈춘다. 진단이 아니라는 고지와 공식 연락 수단을 함께 보여 준다.
- 카카오 로컬 API로 주변 상담 센터를 찾고, 호흡·명상 도구와 데일리 케어 추천을 제공한다.
- PWA로 설치할 수 있고, 네트워크가 끊기면 오프라인 안내 화면을 보여 준다.

</details>

<br>

<a name="stack"></a>
<h2 align="center">🛠 기술 스택</h2>

<p align="center">
  <img src=".github/readme/images/readme-stack.png" alt="기술 스택: React PWA, Spring Boot 4.1, Spring AI, FastAPI, LangChain, LangGraph, OpenAI, PostgreSQL+pgvector, Redis, Docker, GitHub Actions, AWS EC2 및 요청 흐름" width="100%">
</p>
<br>

<a name="team"></a>
<h2 align="center">👥 팀 구성</h2>

<p align="center">
  <img src=".github/readme/images/readme-team.png" alt="팀 구성: 최진우(AI·아키텍처·인프라), 김수현(백엔드·보안·DB), 백가연(프론트엔드·기획·UX)" width="100%">
</p>
<br>

<a name="schedule"></a>
<h2 align="center">📅 일정</h2>

<p align="center">
  <img src=".github/readme/images/readme-schedule.png" alt="원본 WBS 기준 일정: Sprint 0부터 Sprint 4까지 (2026-08-04 ~ 09-29)" width="100%">
</p>

<p align="center">2026-09-27 테스트 보고 → 09-28 최종 검토 커밋 → <b>09-29 최종 발표·시연</b></p>

<br>

<a name="cicd"></a>
<h2 align="center">🚀 CI/CD 파이프라인</h2>

<p align="center"><code>main</code>으로 가는 PR과 push마다 세 서비스의 테스트가 돌고, <code>main</code>에 머지되면 테스트를 통과한 경우에만 EC2에 배포됩니다.</p>

<p align="center">
  <img src=".github/readme/images/readme-cicd.png" alt="CI/CD 파이프라인: 병렬 테스트, 이미지 빌드, EC2 배포 단계와 이벤트별 테스트·배포 규칙" width="100%">
</p>

<details>
<summary><b>테스트 구성 · 배포 규칙 보기</b></summary>

<br>

| 작업 | 내용 |
|---|---|
| `frontend-e2e` | Playwright로 화면 요구사항 시나리오를 실행하고, 세션 저장·갱신 인증 테스트를 따로 돌림 |
| `backend-tests` | 테스트 보고서의 백엔드 시트(BE-FUNC-001~037)에 맞춘 JUnit 40개 클래스. Testcontainers로 PostgreSQL/pgvector·Redis를 띄움 |
| `fastapi-tests` | `pytest.ini`에 지정한 8개 파일. 외부 요청을 막은 fixture와 오프라인 토크나이저 캐시로 실행 |
| `build-and-push` | push일 때만 back · front · fastapi 이미지를 빌드해 Docker Hub에 올림 |
| `deploy` | SSH로 EC2에 접속해 `infra/docker-compose.prod.yml`로 다시 띄우고 이전 이미지 정리 |

- **실패하면 배포하지 않는다.** 세 테스트 작업 중 하나라도 실패하면 이미지 빌드 단계로 넘어가지 않는다.
- **테스트 리포트는 14일간 보관한다.** Playwright HTML 리포트, JUnit 결과, pytest HTML·JUnit XML을 아티팩트로 올린다.
- **운영 구성:** Nginx가 화면을 제공하고 `/api`를 Spring Boot로 넘긴다. Spring Boot는 내부망의 FastAPI(`/internal/ai/*`)를 호출하고, 데이터는 `pgvector/pgvector:pg16`과 Redis 7.4 컨테이너에 둔다.

</details>

<br>

<a name="docs"></a>
<h2 align="center">📚 설계 문서</h2>

<div align="center">

| 폴더 | 내용 |
|---|---|
| [`docs/cbt-redesign/`](docs/cbt-redesign/) | CBT 대화 로직 재설계, 계약(contract), 인지 왜곡 정의, 프롬프트 |
| [`docs/cbt-evaluation/`](docs/cbt-evaluation/) | 오프라인 평가 시나리오와 카나리 계획 |
| [`docs/cbt-review-fixes-b7cc7cb/`](docs/cbt-review-fixes-b7cc7cb/) · [`docs/full-flow-fixes-085fe58/`](docs/full-flow-fixes-085fe58/) | 리뷰 반영·전체 흐름 수정 요청과 결과 보고 |
| [`infra/seed/`](infra/seed/) | 시연용 합성 데이터와 자동 적용 방식 |

</div>
