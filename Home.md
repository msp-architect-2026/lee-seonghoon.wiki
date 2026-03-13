# 🎨 Personal Color AI Analysis — Wiki

> 사용자의 안면 이미지를 분석하여 4계절 퍼스널 컬러를 진단하고,  
> 맞춤형 컬러 팔레트 · 메이크업 · 헤어 · 패션 추천을 제공하는 AI 기반 Mobile-First 웹 애플리케이션

---

## 핵심 3원칙

| 원칙 | 설명 |
|------|------|
| 🔒 **Privacy-First** | 원본 안면 이미지는 메모리에서만 처리 후 즉시 파기. 결과값(컬러 코드)만 DB 저장 |
| ⚡ **Zero-Boredom UX** | AI 대기 1~2초를 레이저 스캔 애니메이션으로 대체. 단순 스피너 전면 금지 |
| 🎨 **Impactful Curation** | 결과 화면 70% 이상을 컬러 팔레트로 채워 시각적 카타르시스 제공 |

---

## 진행 현황

| Phase | 내용 | 상태 |
|-------|------|------|
| Phase 1 | 인프라 셋업 (VM, K8s, Network) | ✅ 완료 |
| Phase 2 | 코어 API & AI 파이프라인 | ✅ 완료 |
| Phase 3 | 프론트엔드 (Next.js, Zustand) | ✅ 완료 |
| Phase 4 | CI/CD & GitOps (GitLab CI, ArgoCD) | ✅ 완료 |
| Phase 5 | DB & E2E 테스트 (PostgreSQL, HPA) | ✅ 완료 |
| Phase 6 | 도메인 연결 & ONNX 모델 적용 | ⏳ 진행 예정 |

---

## 시스템 아키텍처 한눈에 보기

```
사용자 (모바일 브라우저)
  │
  ▼
MetalLB (192.168.10.136)        ← 베어메탈 외부 IP
  │
  ▼
Nginx Ingress (VM2)             ← 경로 분기
  ├── /       → Next.js :3000   (VM2)
  └── /api    → FastAPI :8000   (VM2)
                    │
                    ├── AI Worker :8001  (VM3)  ← OpenCV → MediaPipe → ONNX
                    └── PostgreSQL :5432 (VM2)  ← 비식별 결과값만 저장
```

---

## Wiki 페이지 목록

### 📐 설계 & 기획
| 페이지 | 내용 |
|--------|------|
| [[Project-Overview]] | 주제 선정 이유, 설계 철학, 기술 선택 근거 |
| [User-Flow](https://github.com/msp-architect-2026/lee-seonghoon/blob/sub/USER_FLOW.md) | 유저가 앱을 여는 순간부터 결과 확인까지 |
| [ERD](https://github.com/msp-architect-2026/lee-seonghoon/blob/sub/ERD.md) | 데이터베이스 구조 및 설계 결정 |

### 🏗️ 인프라
| 페이지 | 내용 |
|--------|------|
| [[Infra-Overview]] | VM 구성, 네트워크 설계, 역할 분담 |
| [[Infra-Setup]] | VM 최초 셋업 절차서 (Netplan, K8s 설치 등) |

### ⚙️ 개발
| 페이지 | 내용 |
|--------|------|
| [API-Spec](https://github.com/msp-architect-2026/lee-seonghoon/blob/sub/API_SPEC.md) | 전체 API 엔드포인트 명세 |
| [CI-CD-GitOps](https://github.com/msp-architect-2026/lee-seonghoon/blob/sub/CI_CD_GitOps.md) | GitLab CI + ArgoCD 파이프라인 구성 |
| [UI-Guide](https://github.com/msp-architect-2026/lee-seonghoon/blob/sub/UI_GUIDE.md) | 화면 구조, 컴포넌트, UX Writing 가이드 |
| [System-Spec](https://github.com/msp-architect-2026/lee-seonghoon/blob/sub/System-SPEC.md) | 기술 스택 선택 이유, 서비스별 구현 상세 |

### 🔍 운영 & 트러블슈팅
| 페이지 | 내용 |
|--------|------|
| [[Troubleshooting]] | 실제 겪은 장애 10개 원인 분석 및 해결 |
| [[Operations]] | 터미널 재시작 체크리스트, 배포 가이드 |

---

## 현재 Pod 상태

| Pod | 상태 | 비고 |
|-----|------|------|
| color-ai-frontend | ✅ Running | MOCK 데이터 사용 중 → Phase 6에서 실제 API 연동 예정 |
| color-ai-backend | ✅ Running | PostgreSQL 연동 완료 |
| color-ai-ai-worker | ✅ Running | OpenCV fallback 동작 중, ONNX 미적용 |
| postgresql-0 | ✅ Running | StatefulSet, VM2 고정 |
