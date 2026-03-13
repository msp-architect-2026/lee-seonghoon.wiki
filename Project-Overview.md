# Project Overview

## 프로젝트 선정 이유

** 비싼 진단 가격 **  
오프라인 진단은 한 번 받는 데 일반적으로 10~20만원 정도의 비싼 가격을 받습니다. 전문가가 수없이 공부하고 습득하며 배운 지식을 통해 수십 장의 색깔 천을 직접 대보며 판단하는 구조이기 때문에 비쌀 수밖에 없어요. AI로 이 과정을 대체하면 물론 정확도는 떨어지겠지만 무료로 받을 수 있으며, 뿐만 아니라 접근성이 더욱 좋아져 나의 피부에 대해 궁금해하는 많은 사람들이 이용하기에 용이하다고 생각했읍니다.

**둘째, 피부톤은 매일 달라져요.**  
컨디션, 계절, 자외선 노출에 따라 같은 사람도 피부색이 달라집니다. 1년에 한 번 받은 진단을 계속 쓰는 건 한계가 있어요. 스마트폰으로 그날 바로 찍고 확인할 수 있으면 훨씬 실용적이라고 생각했읍니다.  
OpenCV 화이트밸런스 보정을 넣은 이유가 있읍니다. — 어떤 조명 환경에서 찍어도 일관된 결과를 내려고요.

---

## 기술 스택

### Frontend
| 기술 | 선택 이유 |
|------|----------|
| Next.js (App Router) | SSR로 모바일 첫 화면 로딩 속도 확보 |
| Zustand | Redux 대비 보일러플레이트 거의 없음. capturedImage → jobId → resultId → analysisResult 단방향 흐름 관리에 적합 |
| NextAuth.js | 자체 비밀번호 없이 소셜 로그인 구현 |
| Tailwind CSS | 일관된 Mobile-First 스타일링 |

### Backend
| 기술 | 선택 이유 |
|------|----------|
| FastAPI | Python 비동기 처리 + BackgroundTasks로 이미지 접수 즉시 202 반환 가능 |
| asyncpg | PostgreSQL 비동기 드라이버. 폴링 요청을 블로킹 없이 처리 |
| BackgroundTasks | AI 분석(1~2초)을 비동기로 위임해서 유저를 기다리게 하지 않는 구조 |

### AI Worker
| 기술 | 선택 이유 |
|------|----------|
| OpenCV | 조명 환경 정규화(화이트밸런스). 없으면 같은 사람도 조명마다 다른 결과가 나옴 |
| MediaPipe | 468개 얼굴 랜드마크로 피부/눈동자/머리카락 영역을 정확히 분리. ONNX 입력 품질 결정 |
| ONNX Runtime | PyTorch/TensorFlow 원본 대비 추론 속도 빠름. 별도 딥러닝 프레임워크 없이 경량 배포 가능 |

### Infrastructure
| 기술 | 선택 이유 |
|------|----------|
| Kubernetes | 컨테이너 오케스트레이션. HPA로 트래픽 자동 확장 |
| VM 역할 분리 (VM2/VM3) | AI 연산이 웹 응답 속도에 영향 주는 걸 인프라 레벨에서 차단 |
| MetalLB | 클라우드 없는 환경에서 외부 LoadBalancer IP 할당 |
| GitLab + ArgoCD | git push 한 번으로 전체 배포 자동화. 배포 상태가 Git으로 추적 가능 |
| 온프레미스 선택 | 클라우드가 추상화해서 숨기는 네트워크/인프라 문제를 직접 부딪히고 해결하기 위한 의도적 선택 |

---

## 전체 데이터 흐름

```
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

## 프로젝트 

**① 기획부터 배포까지 전 스택 직접 구현**  
Next.js → FastAPI → AI Worker → PostgreSQL → K8s → CI/CD → GitOps까지 전체 흐름을 한 사람이 설계하고 구축했어요.

**② 트러블슈팅 이력이 실력 증명**  
10개의 실제 장애를 원인 파악 → 해결까지 기록했어요. 표면 현상이 아닌 근본 원인을 파고드는 습관이 드러나요. → [[Troubleshooting]] 참고

**③ Privacy-First를 인프라 레벨까지 관철**  
코드(`del image_bytes`) 한 줄이 아니라 DB 설계(비식별 데이터만 저장), AI Worker 격리(VM3 분리), 정책 문서화까지 일관되게 적용했어요.

**④ UX 원칙이 기술 선택을 이끌었음**  
Zero-Boredom 원칙 → FastAPI BackgroundTasks + 폴링 구조 선택  
Impactful Curation 원칙 → 결과 화면 레이아웃 70% 팔레트 결정  
기술이 먼저가 아니라 목적이 먼저였어요.

**⑤ 한계를 솔직하게 문서화**  
ONNX 모델 미적용, 인증 미연동, 외부 도메인 미연결을 숨기지 않고 Phase 6 계획으로 명시했어요.

---


← [[Home]]
