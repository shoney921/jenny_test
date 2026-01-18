# API 명세서

## Base URL

```
개발: http://localhost:3000/api
프로덕션: https://api.diary-app.com/api
```

## 인증

모든 인증이 필요한 API는 `Authorization` 헤더에 JWT 토큰을 포함해야 합니다.

```
Authorization: Bearer <access_token>
```

## 공통 응답 형식

### 성공 응답

```json
{
  "success": true,
  "data": { ... }
}
```

### 에러 응답

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "에러 메시지"
  }
}
```

---

## Auth (인증)

### POST /auth/register

회원가입

**Request Body**

```json
{
  "email": "user@example.com",
  "password": "password123",
  "nickname": "닉네임"
}
```

**Response** `201 Created`

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "nickname": "닉네임"
    },
    "accessToken": "jwt_token"
  }
}
```

### POST /auth/login

로그인

**Request Body**

```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response** `200 OK`

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "nickname": "닉네임",
      "profileImage": null,
      "currentStreak": 5,
      "longestStreak": 10
    },
    "accessToken": "jwt_token"
  }
}
```

### POST /auth/logout

로그아웃

**Headers**: `Authorization: Bearer <token>`

**Response** `200 OK`

```json
{
  "success": true,
  "data": null
}
```

### GET /auth/me

현재 로그인된 사용자 정보

**Headers**: `Authorization: Bearer <token>`

**Response** `200 OK`

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "email": "user@example.com",
    "nickname": "닉네임",
    "profileImage": null,
    "currentStreak": 5,
    "longestStreak": 10
  }
}
```

---

## User (사용자)

### GET /users/:id

특정 사용자 정보 조회 (친구인 경우만)

**Headers**: `Authorization: Bearer <token>`

**Response** `200 OK`

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "nickname": "친구닉네임",
    "profileImage": "https://...",
    "currentStreak": 3
  }
}
```

### PATCH /users/me

내 정보 수정

**Headers**: `Authorization: Bearer <token>`

**Request Body**

```json
{
  "nickname": "새닉네임",
  "profileImage": "https://..."
}
```

**Response** `200 OK`

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "email": "user@example.com",
    "nickname": "새닉네임",
    "profileImage": "https://..."
  }
}
```

### GET /users/me/streak

내 스트릭 정보

**Headers**: `Authorization: Bearer <token>`

**Response** `200 OK`

```json
{
  "success": true,
  "data": {
    "currentStreak": 5,
    "longestStreak": 10,
    "lastDiaryDate": "2026-01-17"
  }
}
```

---

## Diary (일기)

### GET /diaries

내 일기 목록 (월별)

**Headers**: `Authorization: Bearer <token>`

**Query Parameters**
- `year`: 연도 (예: 2026)
- `month`: 월 (1-12)

**Response** `200 OK`

```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "date": "2026-01-15",
      "mood": "😊",
      "createdAt": "2026-01-15T20:30:00Z"
    },
    {
      "id": "uuid",
      "date": "2026-01-16",
      "mood": "😢",
      "createdAt": "2026-01-16T21:00:00Z"
    }
  ]
}
```

### GET /diaries/:date

특정 날짜 일기 조회

**Headers**: `Authorization: Bearer <token>`

**Path Parameters**
- `date`: 날짜 (YYYY-MM-DD)

**Response** `200 OK`

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "content": "오늘은 좋은 하루였다...",
    "mood": "😊",
    "date": "2026-01-18",
    "createdAt": "2026-01-18T20:30:00Z",
    "updatedAt": "2026-01-18T20:30:00Z"
  }
}
```

### POST /diaries

일기 작성

**Headers**: `Authorization: Bearer <token>`

**Request Body**

```json
{
  "content": "오늘의 일기 내용...",
  "mood": "😊",
  "date": "2026-01-18"
}
```

**Response** `201 Created`

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "content": "오늘의 일기 내용...",
    "mood": "😊",
    "date": "2026-01-18",
    "createdAt": "2026-01-18T20:30:00Z"
  }
}
```

### PATCH /diaries/:id

일기 수정

**Headers**: `Authorization: Bearer <token>`

**Request Body**

```json
{
  "content": "수정된 일기 내용...",
  "mood": "😄"
}
```

**Response** `200 OK`

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "content": "수정된 일기 내용...",
    "mood": "😄",
    "date": "2026-01-18",
    "updatedAt": "2026-01-18T21:00:00Z"
  }
}
```

### DELETE /diaries/:id

일기 삭제

**Headers**: `Authorization: Bearer <token>`

**Response** `200 OK`

```json
{
  "success": true,
  "data": null
}
```

### GET /diaries/calendar/:year/:month

캘린더용 작성 현황

**Headers**: `Authorization: Bearer <token>`

**Response** `200 OK`

```json
{
  "success": true,
  "data": {
    "year": 2026,
    "month": 1,
    "writtenDates": [1, 3, 5, 10, 15, 16, 17, 18]
  }
}
```

---

## Friendship (친구)

### GET /friends

친구 목록

**Headers**: `Authorization: Bearer <token>`

**Response** `200 OK`

```json
{
  "success": true,
  "data": [
    {
      "id": "friendship_uuid",
      "friend": {
        "id": "user_uuid",
        "nickname": "친구1",
        "profileImage": "https://..."
      },
      "createdAt": "2026-01-10T10:00:00Z"
    }
  ]
}
```

### GET /friends/requests

받은 친구 요청 목록

**Headers**: `Authorization: Bearer <token>`

**Response** `200 OK`

```json
{
  "success": true,
  "data": [
    {
      "id": "friendship_uuid",
      "requester": {
        "id": "user_uuid",
        "nickname": "요청자",
        "profileImage": "https://..."
      },
      "createdAt": "2026-01-17T15:00:00Z"
    }
  ]
}
```

### POST /friends/request

친구 요청 보내기

**Headers**: `Authorization: Bearer <token>`

**Request Body**

```json
{
  "email": "friend@example.com"
}
```
또는
```json
{
  "nickname": "친구닉네임"
}
```

**Response** `201 Created`

```json
{
  "success": true,
  "data": {
    "id": "friendship_uuid",
    "addressee": {
      "id": "user_uuid",
      "nickname": "친구닉네임"
    },
    "status": "PENDING"
  }
}
```

### PATCH /friends/request/:id/accept

친구 요청 수락

**Headers**: `Authorization: Bearer <token>`

**Response** `200 OK`

```json
{
  "success": true,
  "data": {
    "id": "friendship_uuid",
    "status": "ACCEPTED"
  }
}
```

### PATCH /friends/request/:id/reject

친구 요청 거절

**Headers**: `Authorization: Bearer <token>`

**Response** `200 OK`

```json
{
  "success": true,
  "data": {
    "id": "friendship_uuid",
    "status": "REJECTED"
  }
}
```

### DELETE /friends/:id

친구 삭제

**Headers**: `Authorization: Bearer <token>`

**Response** `200 OK`

```json
{
  "success": true,
  "data": null
}
```

### GET /friends/status

친구들 오늘 일기 작성 현황

**Headers**: `Authorization: Bearer <token>`

**Response** `200 OK`

```json
{
  "success": true,
  "data": [
    {
      "friendId": "user_uuid",
      "nickname": "친구1",
      "profileImage": "https://...",
      "wroteToday": true,
      "currentStreak": 5
    },
    {
      "friendId": "user_uuid",
      "nickname": "친구2",
      "profileImage": null,
      "wroteToday": false,
      "currentStreak": 0
    }
  ]
}
```

---

## Notification (알림)

### GET /notifications

알림 목록

**Headers**: `Authorization: Bearer <token>`

**Query Parameters**
- `limit`: 개수 제한 (기본 20)
- `offset`: 오프셋 (기본 0)

**Response** `200 OK`

```json
{
  "success": true,
  "data": {
    "notifications": [
      {
        "id": "uuid",
        "type": "FRIEND_REQUEST",
        "title": "친구 요청",
        "body": "홍길동님이 친구 요청을 보냈습니다.",
        "isRead": false,
        "createdAt": "2026-01-18T10:00:00Z"
      }
    ],
    "unreadCount": 3
  }
}
```

### PATCH /notifications/:id/read

알림 읽음 처리

**Headers**: `Authorization: Bearer <token>`

**Response** `200 OK`

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "isRead": true
  }
}
```

### POST /notifications/push-token

푸시 토큰 등록

**Headers**: `Authorization: Bearer <token>`

**Request Body**

```json
{
  "token": "ExponentPushToken[xxx]",
  "platform": "ios"
}
```

**Response** `201 Created`

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "token": "ExponentPushToken[xxx]",
    "platform": "ios"
  }
}
```

---

## 에러 코드

| 코드                    | HTTP Status | 설명                       |
| ----------------------- | ----------- | -------------------------- |
| UNAUTHORIZED            | 401         | 인증 필요                  |
| INVALID_CREDENTIALS     | 401         | 잘못된 로그인 정보         |
| FORBIDDEN               | 403         | 권한 없음                  |
| NOT_FOUND               | 404         | 리소스 없음                |
| EMAIL_ALREADY_EXISTS    | 409         | 이메일 중복                |
| DIARY_ALREADY_EXISTS    | 409         | 해당 날짜 일기 이미 존재   |
| FRIEND_REQUEST_EXISTS   | 409         | 이미 친구 요청 보냄        |
| ALREADY_FRIENDS         | 409         | 이미 친구 관계             |
| VALIDATION_ERROR        | 400         | 입력값 유효성 오류         |
| INTERNAL_SERVER_ERROR   | 500         | 서버 내부 오류             |
