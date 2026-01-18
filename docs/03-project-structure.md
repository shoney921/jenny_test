# 프로젝트 폴더 구조

## 전체 구조

```
diary-app/
├── apps/
│   ├── mobile/                 # React Native (Expo) 모바일 앱
│   └── web/                    # React (Vite) WebView용 웹앱
│
├── packages/
│   ├── shared/                 # 공유 타입, 상수
│   └── ui/                     # 공유 UI 컴포넌트 (선택)
│
├── server/                     # NestJS Backend API
│
├── docker/                     # Docker 관련 설정
│
├── docs/                       # 프로젝트 문서
│
└── [설정 파일들]
```

## 상세 구조

### apps/mobile (React Native)

```
apps/mobile/
├── app/                        # Expo Router 앱 디렉토리
│   ├── _layout.tsx             # 루트 레이아웃
│   └── index.tsx               # 메인 화면 (WebView)
├── components/
│   └── WebViewContainer.tsx    # WebView 래퍼 컴포넌트
├── hooks/
│   └── useWebViewBridge.ts     # 웹-네이티브 통신 훅
├── app.json                    # Expo 설정
├── package.json
└── tsconfig.json
```

### apps/web (React + Vite)

```
apps/web/
├── src/
│   ├── components/             # UI 컴포넌트
│   │   ├── common/             # 공통 컴포넌트
│   │   ├── auth/               # 인증 관련
│   │   ├── diary/              # 일기 관련
│   │   ├── friend/             # 친구 관련
│   │   └── calendar/           # 캘린더 관련
│   │
│   ├── pages/                  # 페이지 컴포넌트
│   │   ├── auth/
│   │   │   ├── LoginPage.tsx
│   │   │   └── RegisterPage.tsx
│   │   ├── diary/
│   │   │   ├── HomePage.tsx
│   │   │   ├── WritePage.tsx
│   │   │   └── DetailPage.tsx
│   │   ├── friend/
│   │   │   ├── FriendListPage.tsx
│   │   │   └── FriendRequestPage.tsx
│   │   ├── calendar/
│   │   │   └── CalendarPage.tsx
│   │   └── settings/
│   │       └── SettingsPage.tsx
│   │
│   ├── hooks/                  # 커스텀 훅
│   │   ├── useAuth.ts
│   │   ├── useDiary.ts
│   │   └── useFriend.ts
│   │
│   ├── stores/                 # Zustand 스토어
│   │   ├── authStore.ts
│   │   └── uiStore.ts
│   │
│   ├── api/                    # API 클라이언트
│   │   ├── client.ts           # Axios 인스턴스
│   │   ├── auth.ts
│   │   ├── diary.ts
│   │   ├── friend.ts
│   │   └── notification.ts
│   │
│   ├── utils/                  # 유틸리티 함수
│   │   ├── date.ts
│   │   └── validation.ts
│   │
│   ├── types/                  # 타입 정의
│   │   └── index.ts
│   │
│   ├── App.tsx                 # 앱 진입점
│   ├── main.tsx                # Vite 진입점
│   └── index.css               # 글로벌 스타일
│
├── public/
├── index.html
├── package.json
├── tailwind.config.js
├── vite.config.ts
└── tsconfig.json
```

### packages/shared

```
packages/shared/
├── src/
│   ├── types/                  # 공유 타입
│   │   ├── user.ts
│   │   ├── diary.ts
│   │   ├── friend.ts
│   │   └── index.ts
│   │
│   └── constants/              # 공유 상수
│       ├── api.ts              # API 경로
│       └── index.ts
│
├── package.json
└── tsconfig.json
```

### server (NestJS)

```
server/
├── src/
│   ├── auth/                   # 인증 모듈
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   ├── auth.module.ts
│   │   ├── dto/
│   │   ├── guards/
│   │   └── strategies/
│   │
│   ├── user/                   # 사용자 모듈
│   │   ├── user.controller.ts
│   │   ├── user.service.ts
│   │   ├── user.module.ts
│   │   └── dto/
│   │
│   ├── diary/                  # 일기 모듈
│   │   ├── diary.controller.ts
│   │   ├── diary.service.ts
│   │   ├── diary.module.ts
│   │   └── dto/
│   │
│   ├── friendship/             # 친구 모듈
│   │   ├── friendship.controller.ts
│   │   ├── friendship.service.ts
│   │   ├── friendship.module.ts
│   │   └── dto/
│   │
│   ├── notification/           # 알림 모듈
│   │   ├── notification.controller.ts
│   │   ├── notification.service.ts
│   │   ├── notification.module.ts
│   │   └── dto/
│   │
│   ├── common/                 # 공통 모듈
│   │   ├── decorators/
│   │   ├── filters/
│   │   ├── interceptors/
│   │   └── pipes/
│   │
│   ├── prisma/                 # Prisma 서비스
│   │   ├── prisma.service.ts
│   │   └── prisma.module.ts
│   │
│   ├── app.module.ts
│   └── main.ts
│
├── prisma/
│   ├── schema.prisma           # 데이터베이스 스키마
│   └── migrations/             # 마이그레이션 파일
│
├── test/                       # E2E 테스트
├── package.json
├── nest-cli.json
└── tsconfig.json
```

### docker

```
docker/
├── docker-compose.yml          # 개발 환경 컴포즈
├── docker-compose.prod.yml     # 프로덕션 컴포즈 (선택)
├── Dockerfile.server           # 서버 이미지
└── init.sql                    # DB 초기화 스크립트
```

### 루트 설정 파일

```
diary-app/
├── .husky/
│   ├── pre-commit              # 커밋 전 린트
│   └── commit-msg              # 커밋 메시지 검증
├── .prettierrc                 # Prettier 설정
├── .prettierignore
├── .eslintrc.js                # ESLint 설정
├── .eslintignore
├── .gitignore
├── commitlint.config.js        # Commitlint 설정
├── turbo.json                  # Turborepo 설정
├── pnpm-workspace.yaml         # pnpm 워크스페이스
├── package.json                # 루트 패키지
└── tsconfig.base.json          # 기본 TypeScript 설정
```
