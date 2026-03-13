# Operations

## 터미널 재시작 체크리스트 (VM1 접속 시 매번)

```bash
# 1. 클러스터 상태 확인
kubectl get nodes
kubectl get pods -A

# 2. 환경변수 재설정 (세션마다 소멸)
GITLAB_PAT="glpat-IOsw1AePR-n4faXI2Y0U_W86MQp1OjEH.01.0w0kofn14"
ARGOCD_PASSWORD="pjyQPIcGjmq9wlu-"

# 3. ArgoCD 로그인 (세션마다 소멸)
argocd login 192.168.10.246:30080 --username admin --password ${ARGOCD_PASSWORD} --insecure
argocd app list
```

---

## 배포 가이드

### 코드 변경 → 자동 배포

```bash
# 코드 수정 후 GitLab push
git add .
git commit -m "feat: 변경 내용"
git push

# 이후 자동으로
# GitLab CI → Docker 이미지 빌드 + Registry push
# ArgoCD → 변경 감지 → K8s Rolling Update
```

### ArgoCD 수동 Sync

```bash
argocd app sync color-ai-frontend
argocd app sync color-ai-backend
argocd app sync color-ai-ai-worker
```

### Pod 상태 확인

```bash
kubectl get pods -n default
kubectl logs -f deployment/color-ai-backend
kubectl logs -f deployment/color-ai-ai-worker
```

### AI 모델 업데이트 (Phase 6)

```bash
# ONNX 모델 파일을 /app/models/에 배치 후
kubectl rollout restart deployment/color-ai-ai-worker
kubectl rollout status deployment/color-ai-ai-worker
```

---

## 접속 정보

| 서비스 | 주소 |
|--------|------|
| 웹 서비스 | http://www.color-ai.com (내부망) |
| Nginx Ingress IP | http://192.168.10.136 |
| ArgoCD | http://192.168.10.246:30080 |
| GitLab | http://192.168.10.248 |
| GitLab Registry | http://192.168.10.248:5050 |

---

## HPA 모니터링

```bash
# HPA 상태 확인
kubectl get hpa

# 실시간 Pod 스케일 확인
kubectl get pods -w
```

---

## PostgreSQL 관리

```bash
# DB 접속
kubectl exec -it postgresql-0 -- psql -U colorai -d colorai_db

# 최근 분석 결과 확인
SELECT job_id, status, created_at FROM jobs ORDER BY created_at DESC LIMIT 10;

# 특정 결과 확인
SELECT result FROM jobs WHERE job_id = 'YOUR_JOB_ID';
```

---

## 데이터 보안 정책

| 항목 | 정책 |
|------|------|
| 안면 이미지 처리 | 서버 메모리(BytesIO)에서만 처리, 디스크 기록 없음 |
| 이미지 파기 시점 | AI 추론 함수 종료 즉시 (`del image_bytes`) |
| DB 저장 데이터 | 컬러 코드(Hex), 시즌 타입, 타임스탬프 등 비식별 결과값만 |
| 금지 항목 | 원본 이미지 디스크 저장, S3 등 오브젝트 스토리지 연동 일체 금지 |

---

← [[Home]]
