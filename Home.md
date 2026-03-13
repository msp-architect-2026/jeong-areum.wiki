# ✈️ TripDeal Wiki
> **안정적인 여행 커뮤니티 및 타임세일 이벤트를 위한 고가용성 인프라 구축 프로젝트**

> **Project Goal**: 특정 시즌의 트래픽 폭증 및 서버 장애 상황에서도 서비스가 안정적으로 유지될 수 있도록 설계된 인프라 중심의 기술 명세서입니다.

본 프로젝트는 단순한 기능 구현을 넘어, 특정 시즌의 트래픽 폭증과 서버 장애 상황에서도 서비스가 안정적으로 유지될 수 있도록 설계된 **인프라 중심의 기술 명세서**입니다.

---

### 📑 문서 바로가기 (Quick Links)
| 구분 | 주요 내용 | 바로가기 |
| :--- | :--- | :---: |
| 🌐 **Infra Arch** | K8s 클러스터 구성, HPA, 인프라 토폴로지 | [바로가기](./Infra-Architecture) |
| 📐 **App Arch** | 서비스 레이어 설계 및 시스템 구조도 | [바로가기](./Application-Architecture) |
| 📊 **ERD** | 데이터 모델 모델링 및 관계도 | [바로가기](./ERD) |
| 💡 **Decisions** | 기술 선정 근거 및 비교 분석 | [바로가기](./Tech-Stack-Decision) |
| 📝 **Config** | 환경 설정 및 배포 명세 | [바로가기](./Configuration) |

---

### 📌 1. 프로젝트 개요 (Overview)
- **배경:** 여행 서비스 특성상 특정 시간대(성수기, 이벤트) 트래픽 집중 시 발생하는 서비스 지연 해결
- **핵심 목표:**
    - 🔒 **고가용성:** 트래픽 폭증 시에도 중단 없는 서비스 제공 (HPA)
    - ⚡ **신속한 대응:** Observability(모니터링) 기반의 장애 원인 분석
    - 💰 **비용 효율성:** 평시 최소 리소스로 최적의 성능 유지

---

### 💡 2. 핵심 기술 결정 (Core Tech Decisions)
모든 기술은 **왜 이 상황에서 이 기술이 필요한가**를 기준으로 선정되었습니다.

| 영역 | 선택 기술 | 핵심 선정 이유 |
| :--- | :--- | :--- |
| **OS** | ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) | 서버 운영 표준 및 스크립트 기반 자동화 용이성 |
| **가상화** | ![KVM](https://img.shields.io/badge/KVM-FF0000?style=flat-square&logo=kvm&logoColor=white) | 실무와 유사한 VM 기반 인프라 분리 및 K8s 클러스터 구축 |
| **K8s** | ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) | **HPA**를 통한 자동 확장 및 **Self-healing** 장애 복구 |
| **백엔드** | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) | 구조적 안정성 확보 및 인프라 연계 운영 최적화 |
| **프론트엔드** | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) | 인프라 부하 검증을 위한 신속한 UI 구성 및 SSR 활용 |
| **배포** | ![GitLab](https://img.shields.io/badge/GitLab_CI/CD-FC6D26?style=flat-square&logo=gitlab&logoColor=white) | Git 저장소 통합 자동 빌드/배포 파이프라인(GitOps) 구축 |
| **모니터링** | ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) | Prometheus 메트릭 시각화 및 Loki 기반 중앙 로그 관리 |

👉 [기술 선정 근거 상세 보기 (비교 분석표)](./Tech-Stack-Decision)

---

### 🛠 3. 기술 스택 요약 (Tech Stack Snapshot)

#### 🏗️ Infrastructure & Container
<p>
  <img src="https://img.shields.io/badge/KVM-FF0000?style=for-the-badge&logo=kvm&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
</p>

#### 💻 Application Stack
<p>
  <img src="https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/H2_Database-004B8D?style=for-the-badge&logo=databricks&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
</p>

#### 📊 Observability & CI/CD
<p>
  <img src="https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" />
  <img src="https://img.shields.io/badge/Loki-FFFFFF?style=for-the-badge&logo=grafana&logoColor=orange" />
</p>

---

### 🚀 4. 운영 시나리오 및 검증
1. **평시 운영:** 최소 리소스로 비용 효율적인 서비스 유지 및 모니터링
2. **이벤트 트래픽:** **HPA** 작동을 통해 Pod를 동적으로 확장하여 부하 분산
3. **장애 복구:** 노드 강제 종료 시 **Self-healing** 성능 측정 및 로그 추적

---
💡 **Notice:** 상세 일감 및 진척도는 [GitHub Project Board](../../projects)에서 확인하실 수 있습니다.

---

| [ ⬅️ Previous ] | [ 🏠 List ] | [ ➡️ Next ] |
| :--- | :---: | ---: |
| | **Home** | [[Infra Architecture]] |

---