# ✈️ TripDeal Architecture Wiki
> **안정적인 여행 커뮤니티 및 타임세일 이벤트를 위한 고가용성 인프라 구축 프로젝트**

단순한 기능 구현을 넘어, 특정 시즌의 트래픽 폭증과 서버 장애 상황에서도 서비스가 안정적으로 유지될 수 있도록 설계된 **TripDeal**의 상세 기술 명세서입니다.

---

### 📑 문서 바로가기 (Quick Links)
프로젝트의 각 영역별 상세 설계 문서는 아래의 메뉴를 통해 확인하실 수 있습니다.

| 구분 | 주요 내용 | 바로가기 |
| :--- | :--- | :---: |
| 🏗️ **Infra Arch** | K8s 클러스터 구성, HPA, 인프라 토폴로지 | [클릭](./Infra-Architecture) |
| 📐 **App Arch** | 서비스 레이어 설계 및 Next.js + Spring 구조 | [클릭](./Application-Architecture) |
| 📊 **ERD** | 정규화된 데이터 모델링 및 관계도 | [클릭](./ERD) |
| 🔌 **API Spec** | RESTful API Endpoints 및 데이터 명세 | [클릭](./API) |

---

### 🎯 핵심 설계 목표
우리 프로젝트는 다음 세 가지 가치를 증명하는 데 집중합니다.

* 💰 **비용 효율성:** 평시 최소 리소스로 최적의 성능 유지
* 🔒 **고가용성:** 트래픽 폭증(Traffic Burst) 및 장애 상황 시 무중단 서비스
* ⚡ **신속한 대응:** 로그(Loki) 및 메트릭(Prometheus) 기반의 장애 추적

---

### 🛠 Tech Stack Snapshot
전체 기술 스택의 유기적인 연결 구조는 [Architecture](./Infra-Architecture) 문서에서 자세히 다룹니다.

- **Infrastructure:** `KVM`, `Docker`, `Kubernetes`
- **Backend:** `Java 17`, `Spring Boot`, `MySQL`, `Redis`
- **Frontend:** `Next.js`
- **CI/CD & Obs:** `GitLab CI`, `Prometheus`, `Grafana`, `Loki`

---

### 🚀 운영 시나리오 검증 결과
> Wiki의 각 페이지는 아래 시나리오를 바탕으로 작성되었습니다.

1.  **Baseline:** 평시 운영 상태 모니터링
2.  **Traffic Burst:** 오전 10시 선착순 이벤트 시 HPA 작동 검증
3.  **Failure Recovery:** 노드 장애 발생 시 자동 복구 및 로그 추적

---
💡 **Tip:** 우측의 사이드바를 이용하면 어느 페이지에서든 빠르게 다른 문서로 이동할 수 있습니다.