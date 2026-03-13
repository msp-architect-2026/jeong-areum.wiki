# 🗄️ ERD (Entity Relationship Diagram)

## 테이블 구성

| 테이블 | 설명 |
|--------|------|
| `users` | 회원 정보 |
| `events` | 타임세일 이벤트 |
| `event_downloads` | 할인권 다운로드 이력 |
| `reviews` | 여행 후기 |
| `comments` | 후기 댓글 |
| `review_likes` | 후기 좋아요 |
| `review_bookmarks` | 후기 저장 |

## 테이블 관계

- `reviews.author_email` → `users.email` (후기 작성자)
- `comments.review_id` → `reviews.id` (댓글 → 후기)
- `review_likes.review_id` → `reviews.id` (좋아요 → 후기)
- `review_bookmarks.review_id` → `reviews.id` (저장 → 후기)
- `event_downloads.event_id` → `events.id` (다운로드 → 이벤트)
- `event_downloads.user_id` → `users.id` (다운로드 → 회원)

## ERD 다이어그램

> 아래 링크에서 전체 ERD를 확인할 수 있습니다.

🔗 [dbdiagram.io에서 보기](https://dbdiagram.io/d/699aacf5bd82f5fce2693421)

## DBML 코드
```
Table users {
  id          bigint    [pk, increment]
  email       varchar   [unique, not null]
  password    varchar   [not null]
  name        varchar   [not null]
  created_at  timestamp
}

Table events {
  id              bigint    [pk, increment]
  title           varchar   [not null]
  description     text
  location        varchar
  category        varchar   [not null]
  tag             varchar
  original_price  int
  discount_price  int
  discount_rate   int
  total_stock     int       [not null]
  remain_stock    int       [not null]
  start_at        timestamp [not null]
  end_at          timestamp [not null]
  status          varchar
  image_url       varchar
  created_at      timestamp
}

Table event_downloads {
  id             bigint    [pk, increment]
  event_id       bigint    [not null]
  user_id        bigint    [not null]
  status         varchar   [default: "사용가능"]
  downloaded_at  timestamp
}

Table reviews {
  id           bigint    [pk, increment]
  title        varchar   [not null]
  content      text      [not null]
  location     varchar   [not null]
  category     varchar   [not null]
  author_name  varchar   [not null]
  author_email varchar   [not null]
  image_url    varchar
  likes        int       [default: 0]
  created_at   timestamp
}

Table comments {
  id          bigint    [pk, increment]
  review_id   bigint    [not null]
  content     varchar   [not null]
  author_name varchar   [not null]
  created_at  timestamp
}

Table review_likes {
  id          bigint    [pk, increment]
  review_id   bigint    [not null]
  user_email  varchar   [not null]
  created_at  timestamp
}

Table review_bookmarks {
  id          bigint    [pk, increment]
  review_id   bigint    [not null]
  user_email  varchar   [not null]
  created_at  timestamp
}

Ref: reviews.author_email > users.email
Ref: comments.review_id > reviews.id
Ref: review_likes.review_id > reviews.id
Ref: review_bookmarks.review_id > reviews.id
Ref: event_downloads.event_id > events.id
Ref: event_downloads.user_id > users.id
```

---

| [ ⬅️ Previous ] | [ 🏠 List ] | [ ➡️ Next ] |
| :--- | :---: | ---: |
| [[Application Architecture]] | [[Home]] | [[Tech Stack Decision]] |

---