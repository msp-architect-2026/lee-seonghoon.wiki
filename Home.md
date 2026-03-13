# 🎨 Personal Color AI Analysis — Wiki

> 사용자의 안면 이미지를 분석하여 4계절 퍼스널 컬러를 진단하고,
> 
> 
> 맞춤형 컬러 팔레트 · 메이크업 · 헤어 · 패션 추천을 제공하는 AI 기반 Mobile-First 웹 애플리케이션
>

---

## 핵심 3원칙
```
| 원칙 | 설명 |
| --- | --- |
| 🔒 **Privacy-First** | 원본 안면 이미지는 메모리에서만 처리 후 즉시 파기. 결과값(컬러 코드)만 DB 저장 |
| ⚡ **Zero-Boredom UX** | AI 대기 1~2초를 레이저 스캔 애니메이션으로 대체. 단순 스피너 전면 금지 |
| 🎨 **Impactful Curation** | 결과 화면 70% 이상을 컬러 팔레트로 채워 시각적 카타르시스 제공 |

```

---

```
전체 데이터 흐름
촬영
  │  조명 불량 시 재촬영 유도 (프론트엔드 명도/대비 실시간 체크)
  ▼
POST /api/analyze
  │  202 즉시 반환 + job_id 발급
  │  BackgroundTask로 AI Worker(VM3)에 분석 위임
  ▼
AI Worker 파이프라인 (VM3)
  │  OpenCV 화이트밸런스 보정
  │  MediaPipe 얼굴 랜드마크 추출 → 피부/눈동자/머리카락 ROI 분리
  │  ONNX Runtime 4계절 분류 추론
  │  del image_bytes  ← 원본 이미지 즉시 파기
  ▼
PostgreSQL 저장 (status=done, result=JSONB)
  ▼
GET /api/status/{job_id} 폴링 → done 감지
  ▼
GET /api/result/{result_id}
  │  season, palette, makeup, hair, fashion
  ▼
결과 화면 렌더링
  │  컬러 팔레트 70% + Bottom Sheet 큐레이션 30%
```

---

## 기술 스택

### Frontend

| 기술 | 선택 이유 |
| --- | --- |
| Next.js (App Router) | SSR로 모바일 첫 화면 로딩 속도 확보 |
| Zustand | Redux 대비 보일러플레이트 거의 없음. capturedImage → jobId → resultId → analysisResult 단방향 흐름 관리에 적합 |
| NextAuth.js | 자체 비밀번호 없이 소셜 로그인 구현 |
| Tailwind CSS | 일관된 Mobile-First 스타일링 |

### Backend

| 기술 | 선택 이유 |
| --- | --- |
| FastAPI | Python 비동기 처리 + BackgroundTasks로 이미지 접수 즉시 202 반환 가능 |
| asyncpg | PostgreSQL 비동기 드라이버. 폴링 요청을 블로킹 없이 처리 |
| BackgroundTasks | AI 분석(1~2초)을 비동기로 위임해서 유저를 기다리게 하지 않는 구조 |

### AI Worker

| 기술 | 선택 이유 |
| --- | --- |
| OpenCV | 조명 환경 정규화(화이트밸런스). 없으면 같은 사람도 조명마다 다른 결과가 나옴 |
| MediaPipe | 468개 얼굴 랜드마크로 피부/눈동자/머리카락 영역을 정확히 분리. ONNX 입력 품질 결정 |
| ONNX Runtime | PyTorch/TensorFlow 원본 대비 추론 속도 빠름. 별도 딥러닝 프레임워크 없이 경량 배포 가능 |

### Infrastructure

| 기술 | 선택 이유 |
| --- | --- |
| Kubernetes | 컨테이너 오케스트레이션. HPA로 트래픽 자동 확장 |
| VM 역할 분리 (VM2/VM3) | AI 연산이 웹 응답 속도에 영향 주는 걸 인프라 레벨에서 차단 |
| MetalLB | 클라우드 없는 환경에서 외부 LoadBalancer IP 할당 |
| GitLab + ArgoCD | git push 한 번으로 전체 배포 자동화. 배포 상태가 Git으로 추적 가능 |
| 온프레미스 선택 | 클라우드가 추상화해서 숨기는 네트워크/인프라 문제를 직접 부딪히고 해결하기 위한 의도적 선택 |

---

## 물리 인프라

| 항목 | 값 |
| --- | --- |
| 물리 PC | 2대 (PC-A, PC-B) |
| 공유기 게이트웨이 | 192.168.10.1 |
| PC-A 호스트 IP | 192.168.10.75 |
| PC-B 호스트 IP | 192.168.10.39 |
| VM 어댑터1 | NAT (enp0s3) — 외부 인터넷 |
| VM 어댑터2 | 브리지 (enp0s8) — 클러스터 내부 통신 |

---

## 네트워크 설계

| 구분 | 값 |
| --- | --- |
| K8s Pod 대역 | 10.244.0.0/16 (Flannel) |
| K8s Service 대역 | 10.96.0.0/12 |
| MetalLB IP 풀 | 192.168.10.136 ~ 192.168.10.152 |
| Nginx Ingress External IP | 192.168.10.136 |
| ArgoCD NodePort | 192.168.10.246:30080 |

---

## VM별 역할 상세

### VM1 — K8s Master

K8s 클러스터 전체의 두뇌이자 GitOps 배포의 종착점이에요.

- `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager` 전담
- ArgoCD: GitLab Helm Chart 감시 → 변경 감지 시 VM2/VM3 Rolling Update 자동 실행
- kubeadm init 실행 노드 (`-apiserver-advertise-address=192.168.10.245`)

### VM2 — Web/API Pool

사용자가 체감하는 모든 응답 속도를 책임져요. AI 연산은 배제하고 I/O 중심 작업만 담당해요.

- Nginx Ingress: 외부 트래픽 단일 진입점, 경로 기반 라우팅
- Next.js: 5개 화면 SSR 렌더링 (`/login`, `/capture`, `/analyzing`, `/result/[id]`, `/mypage/history`)
- FastAPI: 이미지 접수 → BackgroundTask로 AI Worker 위임 → 결과 DB 저장
- PostgreSQL StatefulSet: 비식별 결과값 영구 저장 (`/data/postgresql`)

### VM3 — AI Inference Pool

퍼스널 컬러 진단 품질을 결정짓는 핵심 연산 노드이자 Privacy-First가 물리적으로 강제되는 공간이에요.

- AI 전용 Taint로 일반 웹 파드 배치 차단 (`dedicated=ai:NoSchedule`)
- OpenCV → MediaPipe → ONNX 파이프라인 실행
- 분석 완료 즉시 `del image_bytes`로 원본 이미지 파기
- VM3 RAM이 12GB로 가장 높은 이유: 이미지를 메모리(BytesIO)에서만 처리 + ONNX 모델 로딩

### VM4 — GitLab CE

모든 자동화의 출발점이에요. 개발자가 코드를 push하면 이 VM에서 빌드가 시작돼요.

- GitLab CE: 소스코드 저장소 (frontend, backend, ai-worker, Helm Chart)
- Container Registry: 빌드된 Docker 이미지 저장 (`192.168.10.248:5050`)
- CI Runner: Docker 이미지 빌드 + Registry push 자동 실행
- VM4 디스크 100GB: CI 빌드 반복 시 Docker 레이어 누적 대비

## HPA 설정

트래픽 급증 시 수동 개입 없이 Pod를 자동으로 늘려요.
| 서비스 | CPU 타겟 | Min | Max | 배포 노드 |
| --- | --- | --- | --- | --- |
| color-ai-frontend | 60% | 1 | 4 | VM2 |
| color-ai-backend | 60% | 1 | 4 | VM2 |
| color-ai-ai-worker | 70% | 1 | 3 | VM3 |

## Wiki 페이지 목록

### 📐 설계 & 기획

| 페이지 | 내용 |
| --- | --- |
| [[Project-Overview]] | 주제 선정 이유, 설계 철학, 기술 선택 근거 |
| [[User-Flow]] | 유저가 앱을 여는 순간부터 결과 확인까지 |
| [[ERD]] | 데이터베이스 구조 및 설계 결정 |

### 🏗️ 인프라

| 페이지 | 내용 |
| --- | --- |
| [[Infra-Overview]] | VM 구성, 네트워크 설계, 역할 분담 |
| [[Infra-Setup]] | VM 최초 셋업 절차서 (Netplan, K8s 설치 등) |

### ⚙️ 개발

| 페이지 | 내용 |
| --- | --- |
| [[API-Spec]] | 전체 API 엔드포인트 명세 |
| [[CI-CD-GitOps]] | GitLab CI + ArgoCD 파이프라인 구성 |
| [[UI-Guide]] | 화면 구조, 컴포넌트, UX Writing 가이드 |
| [[System-Spec]] | 기술 스택 선택 이유, 서비스별 구현 상세 |

### 🔍 운영 & 트러블슈팅

| 페이지 | 내용 |
| --- | --- |
| [[Troubleshooting]] | 실제 겪은 장애 10개 원인 분석 및 해결 |
| [[Operations]] | 터미널 재시작 체크리스트, 배포 가이드 |
