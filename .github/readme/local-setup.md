# Mindot 로컬 실행

[← README로 돌아가기](../../README.md)

## 구성

| 폴더 | 내용 |
|---|---|
| `mindot_front/` | React 19 + Vite PWA. Playwright 테스트는 `tests/` |
| `mindot_back/` | Spring Boot 4.1 (Java 17) API 서버. 인증·기록·성찰·리포트·안전·알림 |
| `mindot_ai/` | FastAPI AI 서비스(`/internal/ai/*`). 기록 정리, CBT 세션 에이전트, 패턴 설명 |
| `infra/` | 로컬·운영 Docker Compose, 시연용 seed |
| `docs/` | CBT 재설계·평가 문서 |
| `.github/readme/` | README 이미지와 이 문서 |

## 1. DB와 Redis 띄우기

`infra/docker-compose.local.yml`은 PostgreSQL 16(pgvector)과 Redis 7.4를 띄웁니다. Redis 비밀번호 등은 `infra/.env.local`에 적습니다.

```sh
cd infra
docker compose -f docker-compose.local.yml up -d
```

| 포트 | 서비스 |
|---|---|
| `5432` | PostgreSQL (`pgvector/pgvector:pg16`, DB `mindot_db`) |
| `6379` | Redis |

## 2. 서비스 실행

```sh
# AI 서비스 (포트 8000)
cd mindot_ai
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000

# 백엔드 (포트 8080)
cd mindot_back
./gradlew bootRun

# 프론트엔드 (포트 3000)
cd mindot_front
npm install
npm run dev
```

## 환경변수

값은 저장소에 올리지 않습니다. 이름만 정리했습니다.

| 구분 | 변수 |
|---|---|
| DB·Redis | `DB_URL`, `DB_USER`, `DB_PW`, `REDIS_ENDPOINT`, `REDIS_PORT`, `REDIS_PW` |
| 인증 | `JWT_SECRET`, `AUTH_ALLOWED_ORIGINS`, `REFRESH_COOKIE_SECURE`, `KAKAO_REST_API_KEY`, `KAKAO_CLIENT_SECRET`, `KAKAO_REDIRECT_URI`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI` |
| AI | `OPENAI_API_KEY`, `FAST_API_BASE_URL`, `OPENAI_RECORDS_MODEL`(선택, 기본 `gpt-4o-mini`) |
| 음성 입력 | `GOOGLE_CLOUD_PROJECT_ID` |
| 시연 데이터 | `MINDOT_DEMO_SEED_ENABLED` (기본 `true`) |

시연용 합성 데이터의 자동 적용 방식은 [`infra/seed/DEMO_STARTUP.md`](../../infra/seed/DEMO_STARTUP.md)에 있습니다.

## 테스트

```sh
# 프론트엔드: Playwright 시나리오 + 인증 단위 테스트
cd mindot_front
npx playwright install --with-deps chromium
npx playwright test
npm run test:auth

# 백엔드: JUnit (Docker가 필요한 Testcontainers 사용)
cd mindot_back
./gradlew test

# AI 서비스: pytest (실행 중인 서버·DB·실제 API 키 불필요)
cd mindot_ai/tests
pip install -r requirements-test.txt
python -m pytest -v
```

GitHub Actions에서 돌리는 테스트 목록과 순서는 `.github/workflows/deploy.yml`을 따릅니다. AI 테스트의 자세한 절차는 [`mindot_ai/tests/README.md`](../../mindot_ai/tests/README.md)에 있습니다.

## 브랜치 규칙

`feature/*` 브랜치에서 작업해 `develop`으로 PR을 보내고, 운영 반영은 `develop` → `main` PR로 합니다. `main` 대상 PR과 push에서 세 테스트가 돌고, push일 때 모두 통과하면 이미지 빌드와 EC2 배포가 이어집니다.
