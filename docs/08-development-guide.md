# 개발 가이드

## 사전 요구사항

| 도구    | 버전   | 설치 방법                          |
| ------- | ------ | ---------------------------------- |
| Node.js | 20+    | https://nodejs.org                 |
| pnpm    | 9+     | `npm install -g pnpm`              |
| Docker  | 24+    | https://www.docker.com             |
| Git     | 2.40+  | https://git-scm.com                |

## 프로젝트 클론 및 설치

```bash
# 저장소 클론
git clone <repository-url>
cd diary-app

# 의존성 설치
pnpm install

# Git hooks 설정
pnpm prepare
```

## 환경 변수 설정

```bash
# 루트에 .env 파일 생성
cp .env.example .env
```

### .env 파일 내용

```env
# Database
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/diary_db?schema=public"

# JWT
JWT_SECRET="your-super-secret-jwt-key-change-in-production"
JWT_EXPIRES_IN="7d"

# Server
PORT=3000
NODE_ENV=development

# Expo Push (선택, 푸시 알림 구현 시)
EXPO_ACCESS_TOKEN=""
```

## Docker로 데이터베이스 실행

```bash
# PostgreSQL 컨테이너 시작
docker-compose up -d

# 상태 확인
docker-compose ps

# 로그 확인
docker-compose logs -f postgres
```

### docker-compose.yml

```yaml
version: "3.8"

services:
  postgres:
    image: postgres:16-alpine
    container_name: diary-postgres
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: diary_db
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

## 개발 서버 실행

### 전체 실행 (Turborepo)

```bash
# 모든 앱 동시 실행
pnpm dev
```

### 개별 실행

```bash
# 백엔드 서버만
pnpm --filter server dev

# 웹앱만
pnpm --filter web dev

# 모바일 앱만
pnpm --filter mobile start
```

## 데이터베이스 마이그레이션

```bash
# server 디렉토리에서 실행
cd server

# 마이그레이션 생성
pnpm prisma migrate dev --name init

# Prisma Client 생성
pnpm prisma generate

# Prisma Studio (DB 시각화)
pnpm prisma studio
```

## 빌드

```bash
# 전체 빌드
pnpm build

# 개별 빌드
pnpm --filter server build
pnpm --filter web build
```

## 린트 및 포맷

```bash
# 린트 검사
pnpm lint

# 린트 자동 수정
pnpm lint:fix

# 포맷 검사
pnpm format:check

# 포맷 적용
pnpm format
```

## 커밋 규칙

Commitlint를 사용하여 커밋 메시지 형식을 강제합니다.

### 형식

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### 타입

| 타입     | 설명                           |
| -------- | ------------------------------ |
| feat     | 새로운 기능 추가               |
| fix      | 버그 수정                      |
| docs     | 문서 수정                      |
| style    | 코드 포맷팅 (기능 변경 없음)   |
| refactor | 코드 리팩토링                  |
| test     | 테스트 추가/수정               |
| chore    | 빌드, 설정 파일 변경           |

### 예시

```bash
git commit -m "feat(auth): 로그인 API 구현"
git commit -m "fix(diary): 날짜 포맷 오류 수정"
git commit -m "docs: README 업데이트"
```

## 프로젝트 스크립트

### 루트 (package.json)

| 스크립트       | 설명                      |
| -------------- | ------------------------- |
| `dev`          | 모든 앱 개발 서버 실행    |
| `build`        | 모든 앱 빌드              |
| `lint`         | 모든 앱 린트 검사         |
| `lint:fix`     | 모든 앱 린트 자동 수정    |
| `format`       | 코드 포맷 적용            |
| `format:check` | 코드 포맷 검사            |
| `prepare`      | Husky 설치                |

### 서버 (server/package.json)

| 스크립트          | 설명                    |
| ----------------- | ----------------------- |
| `dev`             | 개발 서버 실행          |
| `build`           | 프로덕션 빌드           |
| `start`           | 프로덕션 서버 실행      |
| `prisma:migrate`  | DB 마이그레이션         |
| `prisma:generate` | Prisma Client 생성      |
| `prisma:studio`   | Prisma Studio 실행      |

### 웹 (apps/web/package.json)

| 스크립트   | 설명               |
| ---------- | ------------------ |
| `dev`      | 개발 서버 실행     |
| `build`    | 프로덕션 빌드      |
| `preview`  | 빌드 미리보기      |

### 모바일 (apps/mobile/package.json)

| 스크립트   | 설명               |
| ---------- | ------------------ |
| `start`    | Expo 개발 서버     |
| `ios`      | iOS 시뮬레이터     |
| `android`  | Android 에뮬레이터 |

## 폴더별 포트

| 서비스     | 포트 | URL                     |
| ---------- | ---- | ----------------------- |
| API 서버   | 3000 | http://localhost:3000   |
| 웹앱       | 5173 | http://localhost:5173   |
| Expo       | 8081 | exp://localhost:8081    |
| PostgreSQL | 5432 | localhost:5432          |
| Prisma Studio | 5555 | http://localhost:5555 |

## 문제 해결

### pnpm install 오류

```bash
# 캐시 삭제 후 재설치
pnpm store prune
rm -rf node_modules
pnpm install
```

### Docker 포트 충돌

```bash
# 기존 컨테이너 확인 및 제거
docker ps -a
docker rm -f <container_id>
```

### Prisma 오류

```bash
# Prisma Client 재생성
cd server
pnpm prisma generate

# DB 초기화 (주의: 데이터 삭제됨)
pnpm prisma migrate reset
```

### TypeScript 오류

```bash
# 타입 체크
pnpm tsc --noEmit

# 캐시 삭제
rm -rf node_modules/.cache
```

## 추천 VSCode 확장

- ESLint
- Prettier - Code formatter
- Tailwind CSS IntelliSense
- Prisma
- GitLens
- Thunder Client (API 테스트)
