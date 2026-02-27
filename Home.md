# ✈️ TripDeal (Architecture Wiki)

> **안정적인 여행 커뮤니티 및 타임세일 이벤트를 위한 고가용성 인프라 구축 프로젝트**

본 위키는 **TripDeal** 서비스가 특정 시즌의 트래픽 폭증과 예기치 못한 장애 상황에서도 중단 없이 운영될 수 있도록 설계된 인프라 및 애플리케이션 아키텍처를 상세히 기록합니다.

---

## 📌 1. 프로젝트 개요 (Overview)
- **핵심 목표:** 고가용성(High Availability), 비용 효율성, 신속한 장애 대응.
- **주요 시나리오:** 평시 운영, 타임세일 이벤트(Traffic Burst), 서버 장애 복구(Self-healing).

---

## 🏗️ 2. 시스템 아키텍처 요약 (Architecture Summary)
본 프로젝트는 **K8s 클러스터**를 기반으로 하며, 다음과 같은 기술적 특징을 가집니다.

* **인프라 구조:** Master/Worker Node 분리 및 ArgoCD를 이용한 GitOps 구현.
* **검증 방식:** nGrinder를 이용한 단계별 부하 테스트 및 HPA 확장성 검증.
* **관제 환경:** Prometheus, Grafana, Loki를 활용한 Full-Stack Observability 확보.

👉 [상세 인프라 아키텍처 확인하기](./Infra-Architecture)

---

## 💡 3. 핵심 기술 결정 (Tech Decisions)
왜 이 기술을 사용했는가에 대한 근거를 정리했습니다.
* **Kubernetes:** 무중단 배포 및 트래픽 폭증 시 자동 확장을 위해 도입.
* **Redis:** 선착순 할인 이벤트의 데이터 정합성 보장 및 속도 최적화를 위해 활용.
* **GitLab CI/CD:** 인프라 설정 변경 및 애플리케이션 배포의 자동화와 추적성 확보.

👉 [기술 선정 근거 상세 보기](./Tech-Stack-Decision)

---

## 📋 4. 프로젝트 관리 현황 (Project Management)
* **GitHub Project:** [마일스톤 및 일감 관리](../../projects)
* **최종 목표:** 트래픽 폭증 상황에서 Error Rate 0% 및 신속한 리소스 복구 증명.

---
| [🏗️ 아키텍처](./Infra-Architecture) | [📊 ERD](./ERD) | [📜 API](./API) | [💡 기술근거](./Tech-Stack-Decision) |
| :---: | :---: | :---: | :---: |