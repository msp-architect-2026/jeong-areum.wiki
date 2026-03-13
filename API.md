# 📡 API 명세 (API Specification)

> **Base URL:** `http://localhost:8080`
> **인증 방식:** 로그인 후 반환된 email을 클라이언트 보관, 요청 시 body에 포함

---

## 👤 회원 (Auth)

| Method | Endpoint | Description | Request Body | Response (Success) |
|--------|----------|-------------|--------------|-------------------|
| POST | `/api/signup` | 회원가입 | `{"email": "...", "password": "...", "name": "..."}` | `{"message": "회원가입이 완료되었습니다."}` |
| POST | `/api/login` | 로그인 | `{"email": "...", "password": "..."}` | `{"id": 1, "name": "...", "email": "..."}` |

---

## ⏰ 이벤트 (Event)

| Method | Endpoint | Description | Request Body | Response (Success) |
|--------|----------|-------------|--------------|-------------------|
| GET | `/api/events` | 이벤트 목록 조회 | - | `[{"id": 1, "title": "...", "discountRate": 50, "remainStock": 12, ...}]` |
| GET | `/api/events/{id}` | 이벤트 상세 조회 | - | `{"id": 1, "title": "...", "description": "...", ...}` |
| POST | `/api/events/{id}/download` | 할인권 다운로드 (선착순) | `{"userEmail": "..."}` | `{"message": "할인권 다운로드 완료", "status": "사용가능"}` |

---

## 📝 여행 후기 (Review)

| Method | Endpoint | Description | Request Body | Response (Success) |
|--------|----------|-------------|--------------|-------------------|
| GET | `/api/reviews` | 후기 목록 조회 | - | `[{"id": 1, "title": "...", "location": "...", "likes": 5, ...}]` |
| GET | `/api/reviews/{id}` | 후기 상세 조회 | - | `{"id": 1, "title": "...", "content": "...", ...}` |
| POST | `/api/reviews` | 후기 작성 | `{"title": "...", "content": "...", "location": "...", "category": "...", "authorEmail": "..."}` | `{"id": 1, "message": "후기가 등록되었습니다."}` |
| POST | `/api/reviews/{id}/like` | 좋아요 토글 | `{"userEmail": "..."}` | `{"liked": true, "likes": 6}` |
| POST | `/api/reviews/{id}/bookmark` | 저장 토글 | `{"userEmail": "..."}` | `{"bookmarked": true}` |

---

## 💬 댓글 (Comment)

| Method | Endpoint | Description | Request Body | Response (Success) |
|--------|----------|-------------|--------------|-------------------|
| GET | `/api/reviews/{reviewId}/comments` | 댓글 목록 조회 | - | `[{"id": 1, "content": "...", "authorName": "...", "createdAt": "..."}]` |
| POST | `/api/reviews/{reviewId}/comments` | 댓글 작성 | `{"content": "...", "authorEmail": "..."}` | `{"id": 1, "content": "...", "authorName": "..."}` |

---

## 👤 마이페이지 (MyPage)

| Method | Endpoint | Description | Request Body | Response (Success) |
|--------|----------|-------------|--------------|-------------------|
| GET | `/api/mypage/downloads?email={email}` | 다운로드한 할인권 목록 | - | `[{"eventId": 1, "title": "...", "status": "사용가능", ...}]` |
| GET | `/api/mypage/bookmarks?email={email}` | 저장한 후기 목록 | - | `[{"reviewId": 1, "title": "...", ...}]` |
| GET | `/api/mypage/likes?email={email}` | 좋아요한 후기 목록 | - | `[{"reviewId": 1, "title": "...", ...}]` |
| GET | `/api/mypage/reviews?email={email}` | 내 후기 목록 | - | `[{"id": 1, "title": "...", "likes": 3, ...}]` |

---

## ⚠️ 공통 에러 응답

| Status | 설명 |
|--------|------|
| 400 | 요청 파라미터 오류 |
| 401 | 로그인 필요 |
| 404 | 리소스 없음 |
| 409 | 중복 (이미 다운로드/좋아요 등) |
| 410 | 수량 소진 |
| 500 | 서버 오류 |

---

| [ ⬅️ Previous ] | [ 🏠 List ] | [ ➡️ Next ] |
| :--- | :---: | ---: |
| [[API]] | [[Home]] | [[Infra Architecture]] |

---