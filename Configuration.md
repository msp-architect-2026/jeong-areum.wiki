# 📝 Configuration (환경 설정 명세)

프로젝트의 안정적인 운영과 데이터 영속성을 위해 설정된 백엔드 및 인프라 핵심 설정값입니다.

---

## 1. Spring Boot 설정 (`application.yml`)
도커 컨테이너 환경 및 서비스 운영 가용성을 고려한 설정입니다.

* **Database (H2):** * `url: jdbc:h2:file:/data/tripdealdb`
    * **선정 이유:** 도커 볼륨 마운트(`-v`)를 통해 컨테이너가 재시작되어도 데이터가 유실되지 않도록 파일 기반 저장 방식을 채택했습니다.
* **JPA 설정:**
    * `ddl-auto: update`
    * **선정 이유:** 개발 단계에서 데이터 스키마의 잦은 변경에 신속하게 대응하기 위함입니다.
* **File Upload:**
    * `max-file-size: 10MB`
    * **선정 이유:** 여행 후기 작성 시 고화질 이미지 업로드를 수용하기 위해 기본값을 상향 조정했습니다.

---

## 2. Infrastructure 설정 (Kubernetes)
트래픽 폭증 및 서비스 무중단을 위한 인프라 핵심 설정입니다.

* **HPA (Horizontal Pod Autoscaler):**
    * `targetAverageUtilization: 50` (CPU 사용량 기준)
    * **선정 이유:** 트래픽 급증 시 신규 Pod가 생성되는 시간을 고려하여 여유 있게 50%를 임계치로 설정했습니다.
* **Resource Limits:**
    * 서비스 안정성을 위해 Pod당 최소(Requests) 및 최대(Limits) 자원을 할당하여 특정 Pod의 자원 독점을 방지했습니다.

---

| [ ⬅️ Previous ] | [ 🏠 List ] | [ ➡️ Next ] |
| :--- | :---: | ---: |
| [[Tech Stack Decision]] | [[Home]] | [[API Specification]] |

---