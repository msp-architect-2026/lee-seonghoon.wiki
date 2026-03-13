# Infra Overview

## 물리 인프라

| 항목 | 값 |
|------|-----|
| 물리 PC | 2대 (PC-A, PC-B) |
| 공유기 게이트웨이 | 192.168.10.1 |
| PC-A 호스트 IP | 192.168.10.75 |
| PC-B 호스트 IP | 192.168.10.39 |
| VM 어댑터1 | NAT (enp0s3) — 외부 인터넷 |
| VM 어댑터2 | 브리지 (enp0s8) — 클러스터 내부 통신 |

---

## VM 구성

| VM | 호스트명 | IP | RAM | CPU | 디스크 | 물리 PC | 역할 |
|----|----------|----|-----|-----|--------|---------|------|
| VM1 | ubuntu-k8s-master | 192.168.10.245 | 6GB | 3 vCPU | 50GB | PC-A | K8s Master, ArgoCD, Helm |
| VM2 | ubuntu-k8s-web | 192.168.10.246 | 8GB | 4 vCPU | 80GB | PC-B | Nginx Ingress, Next.js, FastAPI, PostgreSQL |
| VM3 | ubuntu-k8s-ai | 192.168.10.247 | 12GB | 4 vCPU | 60GB | PC-B | AI Worker (OpenCV, MediaPipe, ONNX) |
| VM4 | ubuntu-k8s-gitlab | 192.168.10.248 | 8GB | 4 vCPU | 100GB | PC-A | GitLab CE, CI Runner, Container Registry |

> ⚠️ 권장 사양: 호스트 PC RAM 32GB 이상, 12코어 이상 CPU, SSD 여유공간 200GB 이상

---

## 네트워크 설계

| 구분 | 값 |
|------|-----|
| K8s Pod 대역 | 10.244.0.0/16 (Flannel) |
| K8s Service 대역 | 10.96.0.0/12 |
| MetalLB IP 풀 | 192.168.10.136 ~ 192.168.10.152 |
| Nginx Ingress External IP | 192.168.10.136 |
| ArgoCD NodePort | 192.168.10.246:30080 |

### 트래픽 흐름

```
사용자
  │
  ▼
MetalLB (192.168.10.136)
  │
  ▼
Nginx Ingress (VM2)
  ├── /       → Next.js (VM2 :3000)
  └── /api    → FastAPI (VM2 :8000)
                    │
                    ├── AI Worker (VM3 :8001)  ← ClusterIP
                    └── PostgreSQL (VM2 :5432) ← ClusterIP
```

### Pod 외부 인터넷 연결

> ⚠️ Pod 트래픽이 enp0s8(브리지)로 나가면 공유기에서 차단됨 → iptables MASQUERADE 필수

```bash
# VM1, VM2, VM3 전부 실행
sudo iptables -t nat -A POSTROUTING -s 10.244.0.0/16 ! -d 10.244.0.0/16 -o enp0s3 -j MASQUERADE
sudo apt-get install -y iptables-persistent
sudo netfilter-persistent save
```

---

## VM별 역할 상세

### VM1 — K8s Master

K8s 클러스터 전체의 두뇌이자 GitOps 배포의 종착점이에요.

- `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager` 전담
- ArgoCD: GitLab Helm Chart 감시 → 변경 감지 시 VM2/VM3 Rolling Update 자동 실행
- kubeadm init 실행 노드 (`--apiserver-advertise-address=192.168.10.245`)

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

---

## HPA 설정

트래픽 급증 시 수동 개입 없이 Pod를 자동으로 늘려요.

| 서비스 | CPU 타겟 | Min | Max | 배포 노드 |
|--------|---------|-----|-----|----------|
| color-ai-frontend | 60% | 1 | 4 | VM2 |
| color-ai-backend | 60% | 1 | 4 | VM2 |
| color-ai-ai-worker | 70% | 1 | 3 | VM3 |

> ⚠️ VirtualBox 환경은 kubelet TLS 자체서명 → metrics-server 설치 시 `--kubelet-insecure-tls` 옵션 필수

---

## 영구 유지 항목 (재시작 후에도 유지)

| 항목 | 비고 |
|------|------|
| K8s 클러스터 상태 | etcd (VM1) |
| ArgoCD 설치 및 설정 | K8s 리소스 |
| GitLab + Registry | VM4 Docker 컨테이너 |
| Helm Chart 파일 | GitLab 저장소 |
| containerd insecure registry | 각 VM 파일시스템 |
| gitlab-registry-secret | K8s Secret |
| PostgreSQL 데이터 | VM2 `/data/postgresql` (PV Retain) |
| iptables MASQUERADE 규칙 | netfilter-persistent 저장 완료 |

## 세션마다 재설정 필요

| 항목 | 비고 |
|------|------|
| 환경변수 (PAT, PASSWORD) | 터미널 종료 시 소멸 |
| ArgoCD 로그인 세션 | 터미널 종료 시 소멸 |

→ 초기 셋업 절차는 [[Infra-Setup]] 참고

---

← [[Home]]
