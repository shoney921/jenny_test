# 데이터베이스 스키마

## ERD (Entity Relationship Diagram)

```
┌─────────────────┐       ┌─────────────────┐
│      User       │       │      Diary      │
├─────────────────┤       ├─────────────────┤
│ id (PK)         │───┬──▶│ id (PK)         │
│ email           │   │   │ userId (FK)     │
│ password        │   │   │ content         │
│ nickname        │   │   │ mood            │
│ profileImage    │   │   │ date            │
│ currentStreak   │   │   │ createdAt       │
│ longestStreak   │   │   │ updatedAt       │
│ lastDiaryDate   │   │   └─────────────────┘
│ createdAt       │   │
│ updatedAt       │   │   ┌─────────────────┐
└─────────────────┘   │   │   Friendship    │
         │            │   ├─────────────────┤
         │            ├──▶│ id (PK)         │
         │            │   │ requesterId(FK) │
         │            ├──▶│ addresseeId(FK) │
         │            │   │ status          │
         │            │   │ createdAt       │
         │            │   │ updatedAt       │
         │            │   └─────────────────┘
         │            │
         │            │   ┌─────────────────┐
         │            │   │  Notification   │
         │            │   ├─────────────────┤
         │            └──▶│ id (PK)         │
         │                │ userId (FK)     │
         │                │ type            │
         │                │ title           │
         │                │ body            │
         │                │ data            │
         │                │ isRead          │
         │                │ createdAt       │
         │                └─────────────────┘
         │
         │                ┌─────────────────┐
         │                │    PushToken    │
         │                ├─────────────────┤
         └───────────────▶│ id (PK)         │
                          │ userId (FK)     │
                          │ token           │
                          │ platform        │
                          │ createdAt       │
                          └─────────────────┘
```

## Prisma 스키마

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// 사용자
model User {
  id            String    @id @default(uuid())
  email         String    @unique
  password      String
  nickname      String
  profileImage  String?
  currentStreak Int       @default(0)
  longestStreak Int       @default(0)
  lastDiaryDate DateTime?
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  // Relations
  diaries          Diary[]
  sentRequests     Friendship[]   @relation("Requester")
  receivedRequests Friendship[]   @relation("Addressee")
  notifications    Notification[]
  pushTokens       PushToken[]

  @@map("users")
}

// 일기
model Diary {
  id        String   @id @default(uuid())
  userId    String
  content   String   @db.Text
  mood      String?
  date      DateTime @db.Date
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  // Relations
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  // 한 사용자가 하루에 하나의 일기만 작성 가능
  @@unique([userId, date])
  @@map("diaries")
}

// 친구 관계
model Friendship {
  id          String           @id @default(uuid())
  requesterId String
  addresseeId String
  status      FriendshipStatus @default(PENDING)
  createdAt   DateTime         @default(now())
  updatedAt   DateTime         @updatedAt

  // Relations
  requester User @relation("Requester", fields: [requesterId], references: [id], onDelete: Cascade)
  addressee User @relation("Addressee", fields: [addresseeId], references: [id], onDelete: Cascade)

  // 중복 친구 요청 방지
  @@unique([requesterId, addresseeId])
  @@map("friendships")
}

enum FriendshipStatus {
  PENDING
  ACCEPTED
  REJECTED
}

// 알림
model Notification {
  id        String   @id @default(uuid())
  userId    String
  type      String   // FRIEND_REQUEST, FRIEND_ACCEPTED, DIARY_REMINDER, FRIEND_WROTE
  title     String
  body      String
  data      Json?
  isRead    Boolean  @default(false)
  createdAt DateTime @default(now())

  // Relations
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@map("notifications")
}

// 푸시 토큰
model PushToken {
  id        String   @id @default(uuid())
  userId    String
  token     String   @unique
  platform  String   // ios, android
  createdAt DateTime @default(now())

  // Relations
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@map("push_tokens")
}
```

## 테이블 상세 설명

### User (사용자)

| 컬럼          | 타입     | 설명                         |
| ------------- | -------- | ---------------------------- |
| id            | UUID     | 기본키                       |
| email         | String   | 이메일 (고유)                |
| password      | String   | 해시된 비밀번호              |
| nickname      | String   | 닉네임                       |
| profileImage  | String?  | 프로필 이미지 URL            |
| currentStreak | Int      | 현재 연속 작성 일수          |
| longestStreak | Int      | 최장 연속 작성 일수          |
| lastDiaryDate | DateTime | 마지막 일기 작성 날짜        |
| createdAt     | DateTime | 생성일                       |
| updatedAt     | DateTime | 수정일                       |

### Diary (일기)

| 컬럼      | 타입     | 설명                         |
| --------- | -------- | ---------------------------- |
| id        | UUID     | 기본키                       |
| userId    | UUID     | 작성자 ID (FK)               |
| content   | Text     | 일기 내용                    |
| mood      | String?  | 기분 이모지 (선택)           |
| date      | Date     | 일기 날짜                    |
| createdAt | DateTime | 생성일                       |
| updatedAt | DateTime | 수정일                       |

**제약조건**: `(userId, date)` 조합이 유니크 - 하루에 하나의 일기만 가능

### Friendship (친구 관계)

| 컬럼        | 타입             | 설명                         |
| ----------- | ---------------- | ---------------------------- |
| id          | UUID             | 기본키                       |
| requesterId | UUID             | 요청자 ID (FK)               |
| addresseeId | UUID             | 수신자 ID (FK)               |
| status      | FriendshipStatus | 상태                         |
| createdAt   | DateTime         | 생성일                       |
| updatedAt   | DateTime         | 수정일                       |

**FriendshipStatus**:
- `PENDING`: 대기 중
- `ACCEPTED`: 수락됨
- `REJECTED`: 거절됨

### Notification (알림)

| 컬럼      | 타입     | 설명                         |
| --------- | -------- | ---------------------------- |
| id        | UUID     | 기본키                       |
| userId    | UUID     | 사용자 ID (FK)               |
| type      | String   | 알림 타입                    |
| title     | String   | 알림 제목                    |
| body      | String   | 알림 내용                    |
| data      | Json?    | 추가 데이터                  |
| isRead    | Boolean  | 읽음 여부                    |
| createdAt | DateTime | 생성일                       |

**알림 타입**:
- `FRIEND_REQUEST`: 친구 요청 받음
- `FRIEND_ACCEPTED`: 친구 요청 수락됨
- `DIARY_REMINDER`: 일기 작성 리마인더
- `FRIEND_WROTE`: 친구가 일기 작성함

### PushToken (푸시 토큰)

| 컬럼      | 타입     | 설명                         |
| --------- | -------- | ---------------------------- |
| id        | UUID     | 기본키                       |
| userId    | UUID     | 사용자 ID (FK)               |
| token     | String   | Expo 푸시 토큰 (고유)        |
| platform  | String   | 플랫폼 (ios/android)         |
| createdAt | DateTime | 생성일                       |

## 인덱스 권장사항

```sql
-- 자주 조회되는 컬럼에 인덱스 추가
CREATE INDEX idx_diaries_user_date ON diaries(user_id, date);
CREATE INDEX idx_friendships_status ON friendships(status);
CREATE INDEX idx_notifications_user_read ON notifications(user_id, is_read);
```
