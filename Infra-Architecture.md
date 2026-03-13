# 🏗️ Infra Architecture (인프라 아키텍처)

## 전체 구성도
본 인프라 아키텍처는 시나리오 기반의 안정성 검증을 위해 마스터 노드와 역할별 워커 노드를 분리하여 설계되었습니다.
<img width="958" height="1141" alt="아키텍처 drawio" src="https://github.com/user-attachments/assets/14d2a480-0328-471d-a927-f9ad667a9709" />

### 설계 특징
- **Control Plane**: Master Node 내 API Server와 Argo CD를 통한 GitOps 배포 자동화 구현.
- **Worker Node 1/2**: Frontend 및 Backend Pod를 ReplicaSet으로 구성하여 고가용성 보장.
- **Worker Node 3**: 서비스 부하와 격리된 독립적 모니터링(Prometheus/Loki) 환경 구축.
- **HPA**: 이벤트 트래픽 폭증 시 실시간 Pod 확장이 가능한 구조 설계.

## 구성 요소

| 구성 요소 | 기술 | 역할 |
|----------|------|------|
| OS | Linux (Ubuntu) | 서버 운영 표준 |
| 가상화 | KVM | VM 기반 인프라 구성 |
| 컨테이너 | Docker | 환경 표준화 및 이미지 빌드 |
| 오케스트레이션 | Kubernetes | Pod 자동 확장 및 장애 복구 |
| 인그레스 | Nginx Ingress Controller | 외부 트래픽 라우팅 |
| CI/CD | GitLab CI/CD | 자동 빌드 및 배포 파이프라인 |
| 모니터링 | Prometheus + Grafana | 메트릭 수집 및 시각화 |
| 로깅 | Loki + Fluent Bit | 중앙 집중형 로그 관리 |


## 🚀 운영 및 검증 시나리오 (Verification Scenarios)

단순 운영을 넘어, 실제 발생 가능한 트래픽 상황과 장애 시나리오를 통해 인프라의 고가용성(High Availability)을 검증합니다.

### 📊 1. 단계별 임계점 및 성능 테스트 (Step-by-Step Load Test)
트래픽 점증적 증가에 따른 인프라의 반응성과 한계치를 측정하여 시스템의 안정성을 확인합니다.

* **테스트 도구:** k6
* **테스트 절차:**
    * **Level 1 (Baseline):** 동시 접속자 50명 수준의 평시 트래픽 반응 속도 측정
    * **Level 2 (Target):** 동시 접속자 1,000명 수용 시 대기열 발생 여부 및 응답 지연 확인
    * **Level 3 (Stress):** 동시 접속자 3,000명 이상 투입 시 **HPA 확장 속도** 및 시스템 임계점 도달 확인
* **핵심 지표:** TPS(초당 처리량), Error Rate(5xx 에러 발생률), Resource Usage(CPU/MEM 부하)

### 👤 2. 사용자 시나리오 기반 부하 테스트 (User Flow Simulation)
실제 유저의 서비스 이용 패턴을 스크립트화하여 리소스 병목 구간을 정밀하게 분석합니다.

* **테스트 시나리오:** `접속/로그인` → `이벤트 조회` → `선착순 쿠폰 다운로드`
* **분석 포인트:** * **인증 병목:** 대량 로그인 요청 시 Redis 세션 저장소 및 인증 서버 부하 확인
    * **DB 부하:** 이벤트 조회/다운로드 시 발생하는 트랜잭션 처리량 및 동시성 제어 이슈 검증
    * **최적화:** 병목 지점 발견 시 Pod 복제(Replica) 수 및 리소스 할당량 최적화 수치 도출

### 🛠️ 3. 고가용성 및 장애 복구 검증 (HA & Disaster Recovery)
의도적인 장애 상황을 유도하여 Kubernetes의 자가 치유(Self-healing) 및 모니터링 대응력을 확인합니다.

| 시나리오 | 장애 유도 내용 | 기대 결과 (Expected Outcome) | 분석 도구 |
| :--- | :--- | :--- | :--- |
| **Pod Failure** | 특정 서비스 Pod 강제 종료 | K8s가 즉시 신규 Pod를 스케줄링하여 무중단 서비스 유지 | Prometheus |
| **Node Down** | 특정 워커 노드 전원 차단 | 타 노드로 Pod 재배치 및 인그레스 경로 자동 수정 확인 | Grafana |
| **Traffic Burst** | 타임세일 이벤트 오픈 | **HPA**가 부하 감지 후 10초 내 Pod를 3개에서 10개로 자동 확장 | Loki |

### 🔍 4. 장애 분석 및 해결 사례 (Issue Tracking)
검증 과정에서 발견된 병목 현상을 인프라 관점에서 해결한 실제 사례입니다.

* **현상 발견:** 로그인 처리 시 DB Connection Pool 부족으로 인한 응답 지연 발생
* **인프라적 대응:** * Kubernetes **HPA 임계치 하향 조정** (CPU 70% → 50%)을 통해 선제적 확장 유도
    * DB Connection Pool 설정 최적화 및 Read-Replica 도입을 통한 부하 분산 설계
* **최종 결과:** 해결 방안 적용 후 동일 트래픽 조건에서 **Error Rate 0%** 달성 확인

---

| [ ⬅️ Previous ] | [ 🏠 List ] | [ ➡️ Next ] |
| :--- | :---: | ---: |
| [[Home]] | [[Home]] | [[Application Architecture]] |

---