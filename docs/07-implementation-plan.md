# 구현 단계별 계획

## 개요

프로젝트는 4개의 Phase로 나누어 진행합니다.

| Phase | 내용                  | 의존성     |
| ----- | --------------------- | ---------- |
| 1     | 프로젝트 초기 설정    | -          |
| 2     | 백엔드 개발           | Phase 1    |
| 3     | 웹앱 개발             | Phase 2    |
| 4     | 모바일 앱             | Phase 3    |

---

## Phase 1: 프로젝트 초기 설정

### 1.1 모노레포 구조 생성

- [ ] pnpm 초기화
- [ ] Turborepo 설정 (turbo.json)
- [ ] pnpm-workspace.yaml 설정
- [ ] 루트 package.json 스크립트 설정

### 1.2 개발 도구 설정

- [ ] Prettier 설정 (.prettierrc)
- [ ] ESLint 설정 (.eslintrc.js)
- [ ] Husky 설정 (.husky/)
- [ ] lint-staged 설정
- [ ] Commitlint 설정 (commitlint.config.js)

### 1.3 TypeScript 설정

- [ ] 루트 tsconfig.base.json 생성
- [ ] 각 패키지별 tsconfig.json 설정

### 1.4 Docker 환경 설정

- [ ] docker-compose.yml 생성 (PostgreSQL)
- [ ] .env.example 생성
- [ ] .gitignore 설정

### 1.5 기본 폴더 구조 생성

- [ ] apps/mobile/ 폴더 생성
- [ ] apps/web/ 폴더 생성
- [ ] packages/shared/ 폴더 생성
- [ ] server/ 폴더 생성
- [ ] docker/ 폴더 생성

---

## Phase 2: 백엔드 개발

### 2.1 NestJS 프로젝트 생성

- [ ] NestJS CLI로 프로젝트 생성
- [ ] 기본 모듈 구조 설정
- [ ] 환경 변수 설정 (@nestjs/config)
- [ ] CORS 설정

### 2.2 Prisma 설정

- [ ] Prisma 설치 및 초기화
- [ ] schema.prisma 작성
- [ ] 마이그레이션 생성
- [ ] PrismaService 작성

### 2.3 Auth 모듈

- [ ] 회원가입 API (POST /auth/register)
- [ ] 로그인 API (POST /auth/login)
- [ ] JWT 전략 설정 (Passport)
- [ ] AuthGuard 작성
- [ ] 로그아웃 API (POST /auth/logout)
- [ ] 현재 사용자 API (GET /auth/me)

### 2.4 User 모듈

- [ ] 사용자 조회 API (GET /users/:id)
- [ ] 내 정보 수정 API (PATCH /users/me)
- [ ] 스트릭 조회 API (GET /users/me/streak)

### 2.5 Diary 모듈

- [ ] 일기 목록 API (GET /diaries)
- [ ] 일기 상세 API (GET /diaries/:date)
- [ ] 일기 작성 API (POST /diaries)
- [ ] 일기 수정 API (PATCH /diaries/:id)
- [ ] 일기 삭제 API (DELETE /diaries/:id)
- [ ] 캘린더 현황 API (GET /diaries/calendar/:year/:month)
- [ ] 스트릭 계산 로직 구현

### 2.6 Friendship 모듈

- [ ] 친구 목록 API (GET /friends)
- [ ] 친구 요청 목록 API (GET /friends/requests)
- [ ] 친구 요청 API (POST /friends/request)
- [ ] 요청 수락 API (PATCH /friends/request/:id/accept)
- [ ] 요청 거절 API (PATCH /friends/request/:id/reject)
- [ ] 친구 삭제 API (DELETE /friends/:id)
- [ ] 친구 현황 API (GET /friends/status)

### 2.7 Notification 모듈

- [ ] 알림 목록 API (GET /notifications)
- [ ] 알림 읽음 API (PATCH /notifications/:id/read)
- [ ] 푸시 토큰 등록 API (POST /notifications/push-token)
- [ ] Expo Push Notification 연동

---

## Phase 3: 웹앱 개발

### 3.1 프로젝트 설정

- [ ] Vite + React + TypeScript 프로젝트 생성
- [ ] TailwindCSS 설정
- [ ] React Router 설정
- [ ] Axios 인스턴스 설정
- [ ] React Query 설정
- [ ] Zustand 스토어 설정

### 3.2 인증 화면

- [ ] 로그인 페이지 (/login)
- [ ] 회원가입 페이지 (/register)
- [ ] 인증 상태 관리 (authStore)
- [ ] ProtectedRoute 컴포넌트

### 3.3 홈 화면

- [ ] 홈 페이지 (/)
- [ ] 스트릭 컴포넌트
- [ ] 오늘 일기 상태 표시
- [ ] 친구 현황 미리보기

### 3.4 일기 화면

- [ ] 일기 작성 페이지 (/diary/write)
- [ ] 일기 상세 페이지 (/diary/:date)
- [ ] 기분 선택 컴포넌트
- [ ] 일기 에디터 컴포넌트

### 3.5 캘린더 화면

- [ ] 캘린더 페이지 (/calendar)
- [ ] 캘린더 컴포넌트
- [ ] 월 네비게이션
- [ ] 작성 현황 표시

### 3.6 친구 화면

- [ ] 친구 목록 페이지 (/friends)
- [ ] 친구 추가 페이지 (/friends/add)
- [ ] 친구 요청 페이지 (/friends/requests)
- [ ] 친구 카드 컴포넌트

### 3.7 설정 화면

- [ ] 설정 페이지 (/settings)
- [ ] 프로필 수정
- [ ] 알림 설정
- [ ] 로그아웃

### 3.8 공통 컴포넌트

- [ ] 하단 네비게이션
- [ ] 헤더 컴포넌트
- [ ] 로딩 스피너
- [ ] 토스트 알림
- [ ] 모달 컴포넌트
- [ ] 버튼 컴포넌트
- [ ] 입력 컴포넌트

---

## Phase 4: 모바일 앱

### 4.1 Expo 프로젝트 설정

- [ ] Expo 프로젝트 생성 (Expo Router)
- [ ] app.json 설정
- [ ] 기본 레이아웃 설정

### 4.2 WebView 연동

- [ ] WebView 컴포넌트 설정
- [ ] 웹앱 URL 연결
- [ ] 네이티브 ↔ 웹 통신 브릿지 구현

### 4.3 푸시 알림

- [ ] Expo Notifications 설정
- [ ] 푸시 토큰 획득 및 서버 전송
- [ ] 알림 수신 핸들러

### 4.4 앱 꾸미기

- [ ] 앱 아이콘 설정
- [ ] 스플래시 화면 설정
- [ ] 상태바 설정

### 4.5 빌드 및 테스트

- [ ] Expo Go에서 테스트
- [ ] iOS 시뮬레이터 테스트
- [ ] Android 에뮬레이터 테스트
- [ ] EAS Build 설정 (선택)

---

## 마일스톤

| 마일스톤     | 완료 조건                                      |
| ------------ | ---------------------------------------------- |
| M1: 설정완료 | Phase 1 완료, 빈 프로젝트 실행 가능            |
| M2: API완료  | Phase 2 완료, Postman으로 모든 API 테스트 통과 |
| M3: 웹완료   | Phase 3 완료, 브라우저에서 전체 플로우 동작    |
| M4: 앱완료   | Phase 4 완료, Expo Go에서 앱 동작              |

---

## 주의사항

1. **각 Phase 완료 후 테스트**
   - Phase 2 후: Postman/Insomnia로 API 테스트
   - Phase 3 후: 브라우저에서 전체 플로우 테스트
   - Phase 4 후: Expo Go 앱에서 테스트

2. **Git 커밋 규칙**
   - feat: 새로운 기능
   - fix: 버그 수정
   - docs: 문서 수정
   - style: 코드 포맷팅
   - refactor: 코드 리팩토링
   - test: 테스트 추가
   - chore: 빌드, 설정 변경

3. **코드 리뷰**
   - PR 생성 시 최소 1명 리뷰 필수
   - 린트/포맷 통과 필수
