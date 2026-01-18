# 기술 스택

## Frontend

### 모바일 앱

| 기술            | 버전   | 용도                     |
| --------------- | ------ | ------------------------ |
| React Native    | 0.73+  | 크로스 플랫폼 모바일 앱  |
| Expo            | 50+    | 개발 환경 및 빌드        |
| WebView         | -      | 웹앱을 앱 내부에서 렌더링 |

### 웹앱 (WebView 내부)

| 기술            | 버전   | 용도                     |
| --------------- | ------ | ------------------------ |
| React           | 18+    | UI 라이브러리            |
| Vite            | 5+     | 빌드 도구                |
| TypeScript      | 5.3+   | 타입 안정성              |
| TailwindCSS     | 3.4+   | 스타일링                 |
| React Router    | 6+     | 클라이언트 라우팅        |
| React Query     | 5+     | 서버 상태 관리           |
| Zustand         | 4+     | 클라이언트 상태 관리     |
| Axios           | 1+     | HTTP 클라이언트          |

## Backend

| 기술            | 버전   | 용도                     |
| --------------- | ------ | ------------------------ |
| NestJS          | 10+    | 백엔드 프레임워크        |
| TypeScript      | 5.3+   | 타입 안정성              |
| PostgreSQL      | 16+    | 관계형 데이터베이스      |
| Prisma          | 5+     | ORM                      |
| Passport        | 0.7+   | 인증 미들웨어            |
| JWT             | -      | 토큰 기반 인증           |
| class-validator | 0.14+  | DTO 유효성 검증          |
| bcrypt          | 5+     | 비밀번호 해싱            |

## Infrastructure

### 로컬 개발 환경

| 기술            | 용도                     |
| --------------- | ------------------------ |
| Docker          | 컨테이너화               |
| Docker Compose  | 멀티 컨테이너 오케스트레이션 |
| PostgreSQL      | 데이터베이스 컨테이너    |
| Redis (선택)    | 세션/캐시 (필요시)       |

### 배포 (추후)

| 기술            | 용도                     |
| --------------- | ------------------------ |
| Railway / AWS   | 서버 호스팅              |
| Vercel          | 웹앱 호스팅              |
| App Store       | iOS 배포                 |
| Play Store      | Android 배포             |

## 개발 도구

| 기술            | 용도                     |
| --------------- | ------------------------ |
| pnpm            | 패키지 매니저            |
| Turborepo       | 모노레포 관리            |
| Prettier        | 코드 포맷팅              |
| ESLint          | 코드 린팅                |
| Husky           | Git hooks                |
| lint-staged     | 커밋 전 린트             |
| Commitlint      | 커밋 메시지 규칙         |

## 선택 이유

### NestJS

- 구조화된 아키텍처로 대규모 프로젝트에 적합
- TypeScript 완벽 지원
- 모듈 기반 설계로 코드 분리 용이
- Passport, class-validator 등 통합 쉬움

### Prisma

- TypeScript와 완벽한 타입 통합
- 직관적인 스키마 정의
- 마이그레이션 관리 용이
- Prisma Studio로 데이터 시각화

### Turborepo

- 빌드 캐싱으로 빠른 빌드
- 모노레포 의존성 관리 용이
- Vercel에서 관리하여 안정적

### WebView 방식

- 웹 개발자가 모바일 앱 개발 가능
- 코드 재사용성 극대화
- 웹/앱 동시 배포 가능
- 업데이트가 앱스토어 심사 없이 가능
