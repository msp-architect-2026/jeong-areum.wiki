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

## 운영 시나리오

### 시나리오 1: 평시 운영
- 최소 리소스로 서비스 운영
- Prometheus + Grafana로 기본 모니터링 수행

### 시나리오 2: 이벤트 트래픽 폭증
- 선착순 이벤트 시 대량 동시 접속 발생
- HPA(Horizontal Pod Autoscaler)로 Pod 자동 확장
- 무중단 서비스 유지

### 시나리오 3: 장애 복구
- Pod/Node 강제 종료 시
- Kubernetes Self-healing으로 자동 복구
- Loki + Grafana로 장애 원인 분석