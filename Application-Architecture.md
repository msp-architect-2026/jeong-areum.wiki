# 🏛️ Application Architecture (애플리케이션 구조)

## 1. 서비스 논리 구조 (Logical Layer)

| 레이어 | 기술 스택 | 설명 |
| :--- | :--- | :--- |
| **Presentation** | React / Next.js | 사용자 UI 렌더링 및 클라이언트 요청 전달 |
| **Controller** | Spring Boot REST Controller | API 엔드포인트 노출 및 요청 데이터 바인딩 |
| **Service** | Spring Service | 비즈니스 로직 처리 및 트랜잭션 관리 |
| **Repository** | Spring Data JPA | 데이터베이스 접근 로직 (Entity 관리) |
| **Database** | H2 Database | 인메모리 방식의 데이터 저장소 |

## 2. 데이터 흐름 (Data Flow)

1. **Request**: 사용자가 특정 여행 후기 조회 또는 이벤트 참여 요청
2. **Controller**: DTO를 통해 요청 수신 및 유효성 검사 수행
3. **Service**: 요구사항에 맞는 비즈니스 로직 처리 (ex: 이벤트 재고 차감, 후기 저장)
4. **Repository**: JPA를 통해 데이터베이스 객체(Entity) 조작
5. **Response**: 처리 결과를 DTO에 담아 컨트롤러를 통해 JSON 또는 HTML로 반환

## 3. 핵심 설계 원칙

- **계층 간 분리 (Layered Architecture)**: 각 레이어의 역할을 명확히 구분하여 유지보수성 향상
- **도메인 중심 설계**: `User`, `Review`, `Event` 등 핵심 도메인을 중심으로 로직 구성
- **DTO 사용**: 엔티티와 클라이언트 사이의 데이터 교환 시 DTO를 사용하여 보안 및 독립성 유지
- **에러 핸들링**: 공통 에러 응답 구조를 통해 일관된 예외 처리 제공

## 4. 컴포넌트 다이어그램
본 프로젝트의 컴포넌트 아키텍처는 가용성과 독립성을 극대화하기 위해 다음과 같이 구성되었습니다.
<img width="840" height="496" alt="image" src="https://github.com/user-attachments/assets/43af9483-d970-4e3a-b145-aa9aa2f49c42" />

---

| [ ⬅️ Previous ] | [ 🏠 List ] | [ ➡️ Next ] |
| :--- | :---: | ---: |
| [[Infra Architecture]] | [[Home]] | [[ERD]] |

---