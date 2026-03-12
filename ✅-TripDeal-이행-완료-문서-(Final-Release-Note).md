<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=2E86C1&height=250&text=✈️%20TripDeal&fontSize=60&fontColor=ffffff&fontAlign=50&fontAlignY=45&desc=Travel%20Deal%20Platform&descAlign=50&descAlignY=62&descSize=20" />

<br>

**🎓 MSP 아키텍트 교육 과정 &nbsp;·&nbsp; 🗂️ 개인 프로젝트**

<br>

![](https://img.shields.io/badge/👤_Author-정아름-1A5276?style=for-the-badge&logoColor=white)
![](https://img.shields.io/badge/📆_Period-2026.02.26_~_2026.03.12-2E86C1?style=for-the-badge&logoColor=white)
![](https://img.shields.io/badge/🚀_Deploy-2026.03.12-5DADE2?style=for-the-badge&logoColor=white)

<br>

![](https://img.shields.io/badge/Status-Completed-85C1E9?style=flat-square&logoColor=white)
![](https://img.shields.io/badge/Course-MSP_Architect-1A5276?style=flat-square&logoColor=white)
![](https://img.shields.io/badge/Type-개인_프로젝트-2E86C1?style=flat-square&logoColor=white)

<br>

*🌏 여행을 더 스마트하게, 딜을 더 쉽게*

<br>

</div>

---

## 📋 목차

| # | 섹션 | 내용 |
|---|------|------|
| 1 | [📌 프로젝트 개요](#1-프로젝트-개요) | 기획 배경, 서비스 소개, 개발 환경 |
| 2 | [🛠️ 최종 기술 스택](#2-최종-기술-스택) | 기술 선정 근거 |
| 3 | [🏗️ 최종 인프라 아키텍처](#3-최종-인프라-아키텍처) | 클러스터 구성, CI/CD 파이프라인 |
| 4 | [🏛️ 애플리케이션 구조](#4-애플리케이션-구조) | 레이어 구성, DB 스키마 |
| 5 | [⚙️ 핵심 기술 구현](#5-핵심-기술-구현) | Redis 동시성 제어, HPA, PVC |
| 6 | [📊 부하테스트 결과](#6-부하테스트-결과) | k6 테스트 결과 및 분석 |
| 7 | [🚨 장애 복구 검증](#7-장애-복구-검증) | Pod Failure, Node Down |
| 8 | [📈 모니터링 스택](#8-모니터링-스택) | Prometheus, Grafana, Loki |
| 9 | [🔄 이행 과정 주요 변경사항](#9-이행-과정-주요-변경사항) | H2→MySQL, 버그 수정 |
| 10 | [💻 로컬 데모 실행 방법](#10-로컬-데모-실행-방법) | docker-compose 로컬 실행 |
| 11 | [✅ 최종 상태 요약](#11-최종-상태-요약) | 전체 체크리스트 |
| 12 | [🔮 향후 개선 계획](#12-향후-개선-계획) | 애플리케이션 · 인프라 · 운영 개선 방향 |

---

## 1. 프로젝트 개요

### 1.1 기획 배경

본 프로젝트는 MSP 아키텍트 교육 과정의 최종 실습 프로젝트로, 다음 핵심 역량 습득을 목표로 기획되었다.

| 교육 목표 | 내용 |
|-----------|------|
| 서버 운영 시스템 | Linux 기반 서버 구성 및 운영 |
| 네트워크 기초 | 가상 네트워크 구성 및 통신 |
| KVM / Docker | 가상화 및 컨테이너 기반 환경 구성 |
| Kubernetes | 컨테이너 오케스트레이션 실습 |
| ICT 인프라 | 전체 인프라 설계 및 운영 |

단순한 CRUD 애플리케이션이 아닌, **실제 서비스 운영 환경에서 발생할 수 있는 문제**(동시성, 장애 복구, 트래픽 급증 등)를 직접 경험하고 해결하기 위해 **여행 딜 플랫폼 TripDeal**을 주제로 선정하였다.

<br>

### 1.2 서비스 소개

**TripDeal**은 여행 상품 선착순 할인 쿠폰을 제공하는 플랫폼으로, 다음 기능을 제공한다.

- 선착순 쿠폰 오픈 이벤트 (시간 기반 오픈 + 선착순 발급)
- 여행 후기 작성 / 좋아요 / 댓글
- 회원가입 / 로그인 / 마이페이지
- 프로필 이미지 업로드

#### 🎫 선착순 쿠폰 오픈 이벤트
> 시간 기반 쿠폰 오픈 + 선착순 발급

| 시간 기반 쿠폰 전체 화면 | 시간 기반 쿠폰 상세 화면 | 선착순 쿠폰 발급 상세 화면 | 선착순 쿠폰 발급 완료 화면 |
|:---:|:---:|:---:|:---:|
| ![](https://github.com/user-attachments/assets/3313af46-f87e-4532-8ed9-695349615ffa) | ![](https://github.com/user-attachments/assets/c48fddc6-273c-4ff7-a5e8-04957b8169b3) | ![](https://github.com/user-attachments/assets/011486a3-7bd7-434a-828f-ed736db4e650) | ![](https://github.com/user-attachments/assets/0e17d78e-1fd7-4890-964c-058bf68c90ee) |

#### 📝 여행 후기 작성 / 좋아요 / 댓글

| 여행 후기 전체 화면 | 여행 후기 상세 화면 | 후기 작성 전체 화면 | 후기 작성 완료 화면 |
|:---:|:---:|:---:|:---:|
| ![](https://github.com/user-attachments/assets/2439093d-6fc8-422b-b819-c91e2ccc9dee) | ![](https://github.com/user-attachments/assets/e6c346d7-7544-4a25-a096-cb1129cceff5) | ![](https://github.com/user-attachments/assets/a4a98c7c-dc85-498a-80b8-5fd741a50f06) | ![](https://github.com/user-attachments/assets/f7ad49c7-d221-4859-bd19-bfa6e87f9ab0) |

#### 👤 회원가입 / 로그인 / 마이페이지

| 회원가입 화면 | 로그인 화면 | 마이페이지 전체 화면 1 | 마이페이지 전체 화면 2 |
|:---:|:---:|:---:|:---:|
| ![](https://github.com/user-attachments/assets/6c207761-3b58-443b-848a-85d98ea1fcc3) | ![](https://github.com/user-attachments/assets/281243e3-ff9c-4a53-bde0-f6318a0fd22b) | ![](https://github.com/user-attachments/assets/6491a4dc-bcfd-4d20-a37d-fec1e5067824) | ![](https://github.com/user-attachments/assets/d10be00f-1eac-4564-9178-73c86e1ce6f0) |

### 1.3 개발 환경

| 항목 | 내용 |
|------|------|
| 개발자 | 정아름 (개인 프로젝트) |
| 기간 | 2026.02.26 ~ 2026.03.12 (약 2주) |
| 형상 관리 | GitHub (소스) + GitLab (CI/CD) |
| 컨테이너 레지스트리 | Docker Hub (armddi) |

<br>

---

<br>

## 2. 최종 기술 스택

### 2.1 기술 선정 근거

> 💡 **선정 기준:** 단순 학습 목적이 아닌, 실제 운영 환경에서 발생하는 문제(동시성, 장애 복구, 트래픽 급증)를 해결할 수 있는 기술 스택을 기준으로 선정하였다.

---

#### 🌐 Frontend: <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />

| 항목 | 내용 |
|------|------|
| **선정 이유** | React 기반 SSR/CSR 하이브리드 렌더링으로 초기 로딩 속도 최적화. nginx 리버스 프록시와 결합하여 백엔드 API 호출 구조 단순화 |
| **대안 검토** | React SPA → 클라이언트 사이드 렌더링만 지원, SEO 불리, 초기 로딩 느림으로 제외 |
| **핵심 판단** | 쿠폰 이벤트 페이지처럼 빠른 초기 렌더링이 중요한 서비스에 SSR이 유리 |

---

#### ⚙️ Backend: <img src="https://img.shields.io/badge/Spring Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />

| 항목 | 내용 |
|------|------|
| **선정 이유** | 엔터프라이즈 환경 표준 프레임워크. JPA 기반 ORM으로 DB 추상화, Spring Security로 인증/인가 처리, 풍부한 생태계 |
| **대안 검토** | Node.js Express → 경량화 장점이 있으나 Java 기반 MSP 환경 적합성 부족, 타입 안정성 낮음으로 제외 |
| **핵심 판단** | MSP 아키텍트 교육 과정 특성상 엔터프라이즈 환경 경험이 목적 → Spring Boot가 최적 |

---

#### 🗄️ Database: <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />

| 항목 | 내용 |
|------|------|
| **선정 이유** | 프로덕션 환경 표준 RDBMS. 트랜잭션, 외래키, 인덱스 등 관계형 데이터 처리에 최적화 |
| **전환 배경** | 초기 H2 In-Memory DB → 파드 재시작 시 데이터 유실 문제 발생 → MySQL 8 + PVC 영구 저장으로 전환 |
| **대안 검토** | PostgreSQL → 기능적으로 유사하나 MySQL이 국내 운영 환경에서 더 보편적으로 사용됨 |
| **핵심 판단** | 운영 환경 데이터 영속성 보장을 위해 PVC(5Gi)와 결합한 MySQL이 필수적 |

---

#### ⚡ Cache: <img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white" />

| 항목 | 내용 |
|------|------|
| **선정 이유** | 선착순 쿠폰 발급 시 다수의 Pod가 동시에 재고를 차감하는 Race Condition 문제 → Redis DECR 원자적 연산으로 해결 |
| **대안 검토** | DB Lock(비관적 락) → 트랜잭션 경합 시 성능 저하 및 데드락 위험. Optimistic Lock → 충돌 시 재시도 로직 복잡도 증가 |
| **핵심 판단** | 단일 원자적 연산(DECR)으로 재고 차감과 검증을 동시 처리 → 초과 발급 0건 달성 |

---

#### ☸️ Infra: <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" />

| 항목 | 내용 |
|------|------|
| **선정 이유** | HPA 기반 자동 스케일링, Self-healing, 무중단 롤링 배포 등 운영 환경 필수 기능 제공. 컨테이너 오케스트레이션 업계 표준 |
| **구성** | KVM 기반 가상 머신 3대 (k8s-master + k8s-worker1 + k8s-worker2) |
| **대안 검토** | Docker Compose → 단일 호스트 한계, 자동 복구 없음. Docker Swarm → 기능 제한적, 생태계 축소 추세 |
| **핵심 판단** | 트래픽 폭증(선착순 이벤트) 상황에서 HPA 자동 확장, 노드 장애 시 Self-healing이 실제로 동작함을 검증 |

---

#### 🔄 GitOps: <img src="https://img.shields.io/badge/Argo CD-EF7B4D?style=flat-square&logo=argo&logoColor=white" /> + <img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white" />

| 항목 | 내용 |
|------|------|
| **선정 이유** | 선언적 배포 관리로 인프라 형상 일관성 유지. GitHub 변경 감지 → 자동 동기화로 수동 배포 개입 제거 |
| **대안 검토** | kubectl apply 수동 배포 → 형상 관리 불가, 휴먼 에러 위험. Jenkins → 설정 복잡도 높음 |
| **핵심 판단** | 코드 변경 → GitLab CI 빌드 → Docker Hub 푸시 → ArgoCD 자동 배포까지 완전 자동화 파이프라인 구성 |

---

#### 📊 모니터링: <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" /> + <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" /> + <img src="https://img.shields.io/badge/Loki-F0A830?style=flat-square&logo=grafana&logoColor=white" /> + Fluent Bit

| 항목 | 내용 |
|------|------|
| **선정 이유** | 메트릭(Prometheus/Grafana)과 로그(Loki/Fluent Bit)를 통합하여 Full-stack Observability 구현. kube-state-metrics로 HPA/Pod 상태까지 수집 |
| **대안 검토** | ELK Stack(Elasticsearch + Logstash + Kibana) → 리소스 사용량 과다, VM 스펙 한계로 제외 |
| **핵심 판단** | 부하테스트 및 장애 시나리오에서 CPU 급증, Pod Scale Out, 복구 과정을 실시간 시각화하여 운영 가시성 확보 |

---

### 2.2 최종 기술 스택 요약

| 분류 | 기술 | 버전 | 비고 |
|------|------|------|------|
| ![](https://img.shields.io/badge/Frontend-000000?style=flat-square&logo=nextdotjs&logoColor=white) | Next.js | 15 | nginx 리버스 프록시 |
| ![](https://img.shields.io/badge/Backend-6DB33F?style=flat-square&logo=springboot&logoColor=white) | Spring Boot | 3.5.10 (Java 17) | JPA, Spring Security |
| ![](https://img.shields.io/badge/Database-4479A1?style=flat-square&logo=mysql&logoColor=white) | MySQL | 8.0 | PVC 5Gi 영구 저장 |
| ![](https://img.shields.io/badge/Cache-FF4438?style=flat-square&logo=redis&logoColor=white) | Redis | Alpine | DECR 원자적 연산 |
| ![](https://img.shields.io/badge/Container-2496ED?style=flat-square&logo=docker&logoColor=white) | Docker | latest | Docker Hub 레지스트리 |
| ![](https://img.shields.io/badge/Orchestration-326CE5?style=flat-square&logo=kubernetes&logoColor=white) | Kubernetes | 1.29 | kubeadm, HPA |
| ![](https://img.shields.io/badge/GitOps-EF7B4D?style=flat-square&logo=argo&logoColor=white) | ArgoCD + Helm | latest | GitHub 자동 동기화 |
| ![](https://img.shields.io/badge/CI/CD-FC6D26?style=flat-square&logo=gitlab&logoColor=white) | GitLab CI | latest | 빌드 → 이미지 푸시 |
| ![](https://img.shields.io/badge/Monitoring-E6522C?style=flat-square&logo=prometheus&logoColor=white) | Prometheus + Grafana | latest | :30091, :30092 |
| ![](https://img.shields.io/badge/Logging-F0A830?style=flat-square&logo=grafana&logoColor=white) | Loki + Fluent Bit | latest | DaemonSet |

<br>

---

<br>

## 3. 최종 인프라 아키텍처

### 3.1 클러스터 구성

| 노드 | IP | 역할 | 주요 컴포넌트 |
|------|----|------|--------------|
| k8s-master | 192.168.56.10 | Control Plane | API Server, Scheduler, ArgoCD, Grafana(:30092), Prometheus(:30091), Loki |
| k8s-worker1 | 192.168.56.11 | Backend Workloads | tripdeal-backend, tripdeal-mysql, tripdeal-redis |
| k8s-worker2 | 192.168.56.12 | Frontend Workloads | tripdeal-frontend |

<br>

#### 🧩 Infrastructure Architecture
> Kubernetes 클러스터 기반 3-Node 구성 · GitOps CI/CD 파이프라인

![인프라 아키텍처](https://github.com/user-attachments/assets/46677644-5afb-418e-bcbd-d55ea5c6e198)

---

### 3.2 네트워크 구성

```
사용자 (Browser)
      │
      ▼
tripdeal-frontend NodePort :30090 (k8s-worker2)
      │  nginx proxy
      ▼
tripdeal-backend NodePort :30080 (k8s-worker1)
      │
      ├──── MySQL ClusterIP :3306 (PVC 5Gi)
      └──── Redis ClusterIP :6379
```

### 3.3 CI/CD 파이프라인

```
GitHub (소스코드)
      │ Push
      ▼
GitLab CI (빌드 + 테스트)
      │ docker build & push
      ▼
Docker Hub (armddi/tripdeal-backend:vN, armddi/tripdeal-frontend:vN)
      │ image pull
      ▼
ArgoCD (GitOps 자동 동기화)
      │ kubectl apply
      ▼
Kubernetes Cluster
```

### 3.4 최종 배포 이미지 버전

| 서비스 | 최종 이미지 | 비고 |
|--------|------------|------|
| Backend | armddi/tripdeal-backend:v12 | UTF-8 인코딩 설정 추가 |
| Frontend | armddi/tripdeal-frontend:v15 | nginx /images/ 경로 추가, 쿠폰 오픈 시간 설정 |

<br>

---

<br>

## 4. 애플리케이션 구조

#### 🧩 Application Architecture
> Frontend · Backend · Database 레이어 구성 · Redis 동시성 제어

![애플리케이션 아키텍처](https://github.com/user-attachments/assets/5d12a26c-3311-44a1-a0f0-41cd412110bd)


### 4.1 레이어 구성

```
Frontend (Next.js + nginx)
      │ HTTP/JSON
      ▼
REST Controller
      │
      ▼
Business Service
      │
      ├── Coupon Service ──── Redis DECR (원자적 연산)
      │
      ▼
Data Repository (JPA)
      │
      ▼
Entity (Domain): User / Review / Coupon / Comment / CouponEvent
      │ JPA/JDBC
      ▼
MySQL 8 (tripdealdb)
```
<br>

### 4.2 DB 스키마

| 테이블 | 주요 컬럼 | 설명 |
|--------|-----------|------|
| users | id, email, name, nickname, password, profile_image_url | 회원 정보 |
| coupon_event | id, title, description, discount_rate, total_count, open_at, expire_at | 쿠폰 이벤트 |
| coupon | id, user_id, coupon_event_id | 발급된 쿠폰 |
| reviews | id, title, content, author_email, author_name, category, location, image_url, likes | 여행 후기 |
| comments | id, review_id, author_email, author_name, content | 댓글 |
| review_likes | id, user_id, review_id | 후기 좋아요 |

<br>

---

<br>

## 5. 핵심 기술 구현

### 5.1 Redis 선착순 쿠폰 동시성 제어

#### 문제 정의
다수의 사용자가 동시에 쿠폰 발급 요청 시, DB 기반 재고 차감은 Race Condition으로 인한 초과 발급 위험이 있다.

#### 해결 방법
Redis의 `DECR` 원자적 연산을 활용하여 단일 연산으로 재고 차감 및 검증을 수행한다.

```java
// Redis 원자적 재고 차감
Long remaining = redisTemplate.opsForValue().decrement(stockKey);

if (remaining < 0) {
    // 재고 없음 처리
    redisTemplate.opsForSet().remove(participantKey, email);
    redisTemplate.opsForValue().increment(stockKey);
    return ResponseEntity.badRequest().body("선착순 마감되었습니다.");
}
```

#### 검증 결과

| 검증 항목 | 결과 |
|-----------|------|
| 재고 음수 방지 | ✅ |
| 발급 개수 정확성 (100개) | ✅ |
| 초과 발급 없음 | ✅ |
| 데이터 정합성 유지 | ✅ |

- 동시 사용자 100명, 쿠폰 재고 100개 테스트
- HTTP 200 (발급 성공): 정확히 100건
- Redis 최종 재고: 0 (초과 발급 없음 확인)

<br>

### 5.2 HPA 오토스케일링

```yaml
tripdeal-backend-hpa:
  minReplicas: 2
  maxReplicas: 5
  targetCPUUtilizationPercentage: 20
```

- CPU 사용률 20% 초과 시 자동 Scale Out
- 부하 감소 시 자동 Scale In
- metrics-server 기반 실시간 메트릭 수집

<br>

### 5.3 MySQL PVC 영구 저장

초기 구성에서 MySQL 파드 재시작 시 데이터 유실 문제 발견 → PVC 추가로 해결

```yaml
# PV 구성
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /data/mysql
```

<br>

---

<br>

## 6. 부하테스트 결과

### 6.1 테스트 환경

| 항목 | 내용 |
|------|------|
| 테스트 도구 | k6 |
| 대상 엔드포인트 | GET /api/reviews |
| 인프라 | Kubernetes (master + worker1 + worker2) |
| HPA 설정 | CPU 50% (기본) / 20% (임계치 조정 테스트) |

<br>

### 6.2 결과 요약

| 단계 | VUs | 성공률 | 평균 응답 | p(95) | TPS | Pod 수 |
|------|-----|--------|-----------|-------|-----|--------|
| Level 1 | 50명 | 100% | ~0.1초 | 1초 미만 | - | 2개 |
| Level 2 | 100명 | 100% | 0.507초 | 1.35초 | 62.42/s | 2개 |
| Level 3 | 1,000명 | 98.47% | 14.83초 | - | 59.01/s | 2개 |
| Level 4 | 1,500명 (HPA 50%) | 100% | 16.52초 | 25.6초 | 76.14/s | 2개 |
| Level 5 | 1,500명 (HPA 20%) | 100% | 20.78초 | - | 58.31/s | 5개 |

<br>

#### 📸 테스트 결과 캡처

| Level 1 (50명) | Level 2 (100명) |
|:---:|:---:|
| ![](https://github.com/user-attachments/assets/8899869e-de5c-46c6-b797-5916c79193ab) | ![](https://github.com/user-attachments/assets/3dcb1d04-8f44-4412-99d7-26fb46b16646) |

| Level 3 (1,000명) | Level 4 (1,500명 HPA 50%) | Level 5 (1,500명 HPA 20%) |
|:---:|:---:|:---:|
| ![](https://github.com/user-attachments/assets/9c430dd1-ac47-4f72-ad74-5aea53d0cf44) | ![](https://github.com/user-attachments/assets/a13cc8a4-437e-441e-9d9d-1da2ee196071) | ![](https://github.com/user-attachments/assets/8cacfb09-252b-4b13-9246-1df7f63ae359) |

<br>

### 6.3 핵심 분석

**정상 구간 (50명 ~ 100명)**
- 성공률 100%, 평균 응답 0.5초 이하
- CPU 사용률 상승 확인되나 HPA 동작 임계치(50%) 미달
- 실제 서비스 운영 가능한 구간

**임계점 도달 (1,000명)**
- 평균 응답 시간 14.83초 (100명 대비 약 30배 증가)
- `connection reset` 에러 60건 발생 (에러율 1.53%)
- HPA(50% 기준) 미동작 → 스케일 아웃 필요 시점 확인

**HPA 임계치 최적화 테스트 (1,500명)**
- HPA 임계치 50% → 20% 조정
- Pod 2개 → 5개 Scale Out 성공 ✅
- 단, 스케일 아웃 과정에서 노드 자원 경합 발생
- 응답 시간 소폭 증가 (16.52초 → 20.78초)

<br>

### 6.4 결론 및 인사이트

> 사용자가 15배 증가했을 때 응답 속도는 약 40배 느려짐. HPA를 통한 자동 확장이 동작하였으나, VM 스펙 한계로 인해 스케일 아웃 자체가 추가 부하를 유발하는 현상 확인.

**개선 방향:**
- HPA 임계치: 30~40% 수준이 최적으로 판단
- Pod 기동 시간 단축을 위한 이미지 경량화 필요
- 실제 클라우드 환경에서는 노드 자체 확장(CA)으로 해결 가능

<br>

---

<br>

## 7. 장애 복구 검증

### 7.1 시나리오 1: Pod Failure

| 항목 | 내용 |
|------|------|
| 테스트 방법 | kubectl delete pod --force |
| 결과 | Pod 삭제 즉시 자동 재생성 |
| 서비스 연속성 | 무중단 유지 ✅ |

```bash
kubectl delete pod tripdeal-backend-747d596dc9-ndkpl --force
kubectl get pods -w
# Pending → ContainerCreating → Running 자동 전환 확인
```

**분석:** Pod 삭제 즉시 Deployment Controller가 감지하여 새 Pod를 자동 스케줄링, 목표 Replicas 유지

<br>

### 7.2 시나리오 2: Node Down

| 항목 | 내용 |
|------|------|
| 테스트 방법 | VirtualBox에서 k8s-worker1 강제 전원 차단 |
| NotReady 감지 | ✅ |
| Pod 자동 재배치 | ✅ (worker1 → master/worker2 이주) |
| 복구 소요 시간 | 약 5분 내 재배치 시작 |
| 서비스 연속성 | 무중단 유지 ✅ |

**노드 상태 변화:**
```
NAME          STATUS
k8s-master    Ready
k8s-worker1   NotReady   ← 전원 차단
k8s-worker2   Ready
```

**📸 장애 복구 캡처:**

| 노드 상태 확인 | Pod 재배치 과정 |
|:---:|:---:|
| ![](https://github.com/user-attachments/assets/402bc584-9ab0-43b4-92ac-803696ad094c) | ![](https://github.com/user-attachments/assets/56035db6-1409-4f49-a99a-7e7a45d5274b) |
| `k8s-worker1 NotReady` 감지 | `CrashLoopBackOff → Running` 자동 재배치 |

<br>

### 7.3 모니터링 기반 장애 분석

#### 장애 타임라인 (트래픽 폭증 시나리오)

| 시각 | 이벤트 | 상태 |
|------|--------|------|
| 12:05 | k6 부하테스트 시작 (100 VUs) | 🟡 부하 시작 |
| 12:08 | CPU 사용률 50% 임계값 초과 | 🟠 경고 |
| 12:10 | HPA 감지 → Pod 2개 → 5개 Scale Out | 🔴 장애 인지 |
| 12:20 | CPU 최고조 (95%) | 🔴 최대 부하 |
| 12:25 | 부하 종료 → Pod 4개로 Scale In | 🟡 복구 중 |
| 12:30 | CPU 정상화 (5% 이하) | 🟢 복구 완료 |

#### 핵심 지표 비교

| 지표 | 평상시 | 이벤트 시 (Peak) |
|------|--------|----------------|
| CPU Usage | 5% 이하 | 95% |
| Pod 수 | 2개 | 5개 |
| Heap Used | 35% | 37% |
| Load Average | 1.6 | 10.7 |

<br>

### 7.4 종합 검증 결과

| 검증 항목 | 결과 |
|-----------|------|
| Pod 자동 복구 (Self-healing) | ✅ |
| Node 장애 시 Pod 재배치 | ✅ |
| 서비스 무중단 유지 | ✅ |
| Kubernetes HA 동작 확인 | ✅ |

<br>

---

<br>

## 8. 모니터링 스택

### 8.1 구성

```
k8s 클러스터 (monitoring 네임스페이스)
├── Prometheus       → 메트릭 수집 (CPU, Memory, HPA)
├── Grafana          → 대시보드 시각화 (:30092)
├── Loki             → 로그 저장
├── Fluent Bit       → 각 노드 로그 수집 (DaemonSet)
└── kube-state-metrics → HPA, Pod 상태 메트릭 수집
```

### 8.2 접속 정보

| 서비스 | URL | 계정 |
|--------|-----|------|
| Grafana | http://192.168.56.10:30092 | admin / admin123 |
| Prometheus | http://192.168.56.11:30091 | - |

<br>

---

<br>

## 9. 이행 과정 주요 변경사항

### 9.1 H2 → MySQL 전환

| 항목 | 변경 전 | 변경 후 |
|------|---------|---------|
| DB | H2 In-Memory | MySQL 8.0 |
| 데이터 영속성 | 파드 재시작 시 유실 | PVC 5Gi 영구 저장 |
| 접속 방식 | 내장 메모리 | ClusterIP :3306 |

### 9.2 nginx 설정 개선

| 항목 | 변경 전 | 변경 후 |
|------|---------|---------|
| /images/ 경로 | 미설정 (404) | alias /app/public/images/ 추가 |
| charset | 미설정 | UTF-8 강제 적용 |

### 9.3 API URL 수정

| 파일 | 변경 전 | 변경 후 |
|------|---------|---------|
| reviews/write/page.tsx | http://localhost:8080/api | /api |
| reviews/[id]/page.tsx | http://localhost:8080/api | /api |
| mypage/page.tsx | ${NEXT_PUBLIC_API_URL}/api | /api |

### 9.4 버그 수정 내역

| 항목 | 원인 | 해결 |
|------|------|------|
| 강릉 호텔 이미지 미표시 | gangneung.WEBP (대문자) 경로 오류 | gangneung.webp (소문자)로 수정 |
| 이름 인코딩 깨짐 | BCrypt 해시 + DB 인코딩 불일치 | UTF-8 강제 설정 + 평문 저장으로 수정 |
| 마이페이지 내 후기 미표시 | NEXT_PUBLIC_API_URL undefined | /api로 직접 경로 지정 |
| MySQL PVC 미설정 | 파드 재시작 시 데이터 유실 | hostPath PV + PVC 추가 |

<br>

---

<br>

## 10. 로컬 데모 실행 방법

Docker Desktop이 설치된 환경에서 k8s 클러스터 없이 바로 실행 가능하다.

```bash
# 1. 저장소 클론
git clone https://github.com/msp-architect-2026/jeong-areum.git
cd jeong-areum
git checkout backend

# 2. 실행
docker-compose -f docker-compose.local.yml up -d

# 3. 브라우저 접속
http://localhost:3001

# 4. 종료
docker-compose -f docker-compose.local.yml down
```

**포트 현황:**

| 서비스 | 포트 |
|--------|------|
| Frontend (Next.js + nginx) | 3001 |
| Backend (Spring Boot) | 8081 |
| MySQL | 3307 |
| Redis | 6379 |

<br>

**발표용 시연 계정:**

| 구분 | 이메일 | 비밀번호 |
|------|--------|---------|
| 데모 계정 | armddi@tripdeal.com | Tripdeal2026! |
| 테스트 유저 | user1@test.com ~ user100@test.com | 1234 |

<br>

---

<br>

## 11. 최종 상태 요약

| 항목 | 상태 |
|------|------|
| GitHub → GitLab CI → Docker Hub → k8s 배포 | ✅ |
| Helm Chart + ArgoCD GitOps | ✅ |
| H2 → MySQL 전환 + PVC 영구 저장 | ✅ |
| Spring Security + CORS 설정 | ✅ |
| Redis 선착순 쿠폰 동시성 제어 | ✅ |
| k6 부하테스트 (50/100/1000/1500명) | ✅ |
| HPA 오토스케일링 (CPU 20%, min2 max5) | ✅ |
| Prometheus + Grafana + Loki 모니터링 | ✅ |
| Pod Failure + Node Down 장애 복구 검증 | ✅ |
| docker-compose.local.yml 로컬 데모 환경 | ✅ |
| 이미지/인코딩 버그 수정 | ✅ |
| 위키 문서화 완료 | ✅ |

<br>

---

<br>

## 12. 향후 개선 계획

> 💡 한계점을 인식하고 실제 운영 환경 수준으로 개선하기 위한 계획을 수립하였다.

### 12.1 애플리케이션 개선

| 항목 | 현재 상태 | 개선 계획 |
|------|-----------|-----------|
| 마이페이지 좋아요 목록 | 좋아요 누른 게시물이 목록에 미표시 | API 연동 수정 및 프론트엔드 렌더링 로직 개선 |
| 프로필 이미지 업로드 | 이미지 등록 기능 미동작 | 파일 업로드 API 수정 및 스토리지 연동 |
| 인증 보안 강화 | 평문 비밀번호 비교 방식 | BCrypt 해싱 적용으로 보안 강화 |
| API 응답 표준화 | 일부 API 응답 형식 불일치 | 공통 Response DTO 적용 |

### 12.2 인프라 개선

| 항목 | 현재 상태 | 개선 계획 |
|------|-----------|-----------|
| 클라우드 배포 | 로컬 VM 환경 (VirtualBox) | AWS EKS 또는 GKE 클라우드 환경으로 전환 |
| 노드 자동 확장 | HPA (Pod 스케일링)만 적용 | Cluster Autoscaler(CA) 추가로 노드 자체 확장 |
| HPA 임계치 최적화 | CPU 20% (과민 반응) | 30~40% 수준으로 조정하여 안정적 스케일링 |
| 이미지 경량화 | 빌드 이미지 크기 최적화 미적용 | Multi-stage build 최적화로 Pod 기동 시간 단축 |
| Alert 설정 | 미설정 | CPU 80% 초과 시 Slack 알림 연동 |
| Ingress 도입 | NodePort 방식 사용 | Ingress Controller 도입으로 라우팅 일원화 |
| 메모리 Limit | 512Mi | 1Gi로 증가하여 OOM 방지 |

### 12.3 운영 개선

| 항목 | 현재 상태 | 개선 계획 |
|------|-----------|-----------|
| 무중단 배포 | 롤링 업데이트 기본 설정 | Blue/Green 또는 Canary 배포 전략 도입 |
| 백업 정책 | PVC 단순 저장 | MySQL 정기 백업 및 복구 절차 수립 |
| 보안 | 기본 설정 | Network Policy, RBAC 강화 |