# Troubleshooting

실제 개발 중 겪은 장애 이력

---

## CI/CD 관련

### 1. docker:24-dind pull 타임아웃

| 항목 | 내용 |
|------|------|
| 증상 | GitLab CI 파이프라인이 시작하자마자 타임아웃 |
| 원인 | Runner `pull_policy` 기본값이 `always` → 매번 Docker Hub에서 이미지를 새로 받으려다 타임아웃 |
| 해결 | VM4 `/etc/gitlab-runner/config.toml`에 `pull_policy = ["if-not-present"]` 추가 |

```toml
[runners.docker]
  pull_policy = ["if-not-present"]   # ← 이게 없으면 매번 Docker Hub 접근
```

---

### 2. apt-get install 실패 (exit code 100)

| 항목 | 내용 |
|------|------|
| 증상 | Dockerfile 빌드 중 apt-get install 단계에서 계속 실패 |
| 원인 | VirtualBox 브리지 + Docker 중첩 환경에서 MTU가 맞지 않아 큰 패킷이 유실됨 |
| 해결 | 카카오 미러 적용 + MTU 1400 설정 + `docker build --network=host` |

```yaml
# .gitlab-ci.yml
before_script:
  - ip link set dev eth0 mtu 1400 || true   # 빌드 컨테이너 내부 MTU 설정

script:
  - docker build --network=host ...         # 중첩 NAT 제거
```

---

### 3. debian-security NOSPLIT 에러

| 항목 | 내용 |
|------|------|
| 증상 | 카카오 미러 적용 후 `debian-security` 관련 에러 발생 |
| 원인 | 카카오 미러가 `debian-security`는 미러링하지 않음 |
| 해결 | sed 명령어에 `/debian-security/!` 조건 추가해서 debian-security는 원본 유지 |

```dockerfile
RUN sed -i \
    -e '/debian-security/!s/deb.debian.org/mirror.kakao.com/g' \
    /etc/apt/sources.list.d/debian.sources
```

---

### 4. base64 개행으로 인한 Registry 인증 실패

| 항목 | 내용 |
|------|------|
| 증상 | `docker push` 시 인증 오류 |
| 원인 | base64 기본 동작이 76자마다 개행을 삽입 → `config.json` 파싱 실패 |
| 해결 | `base64 -w 0` 옵션으로 개행 없이 인코딩 |

```bash
# 틀린 방법
echo -n "user:pass" | base64

# 올바른 방법
echo -n "user:pass" | base64 -w 0
```

---

## AI Worker 관련

### 5. CrashLoopBackOff (cv2 import 실패)

| 항목 | 내용 |
|------|------|
| 증상 | AI Worker Pod가 계속 재시작 반복 |
| 원인 | `libGL.so.1` 누락 — `opencv-python-headless`가 런타임에 libgl1을 필요로 함 |
| 해결 | Dockerfile apt 설치 목록에 `libgl1` 추가 |

```dockerfile
RUN apt-get install -y \
    libglib2.0-0 \
    libsm6 \
    libxext6 \
    libxrender1 \
    libgomp1 \
    libgl1        # ← 이게 없으면 CrashLoopBackOff
```

---

### 6. libxrender-dev 패키지 오류

| 항목 | 내용 |
|------|------|
| 증상 | Dockerfile 빌드 중 패키지 오류 |
| 원인 | `libxrender-dev`는 개발용 헤더 패키지라 런타임에 불필요하고 충돌 발생 |
| 해결 | `libxrender-dev` → `libxrender1`으로 교체 |

---

### 7. mediapipe 버전 충돌

| 항목 | 내용 |
|------|------|
| 증상 | pip install 중 의존성 충돌 오류 |
| 원인 | mediapipe 0.10.14가 `numpy>=2.0` 요구 → 현재 환경의 numpy 1.26.4와 충돌 |
| 해결 | `mediapipe==0.10.9`로 버전 고정 |

> ⚠️ requirements.txt에 버전 고정 필수. `mediapipe` 최신 버전 사용 금지.

---

## K8s / 환경변수 관련

### 8. env 환경변수 Pod에 미주입

| 항목 | 내용 |
|------|------|
| 증상 | `values.yaml`에 환경변수를 설정했는데 Pod에서 인식 못 함 |
| 원인 | `templates/deployment.yaml`에 env 블록이 없어서 values.yaml의 env가 전달 안 됨 |
| 해결 | deployment.yaml containers 섹션에 range 루프 env 블록 추가 |

```yaml
{{- with .Values.env }}
env:
  {{- range $key, $value := . }}
  - name: {{ $key }}
    value: {{ $value | quote }}
  {{- end }}
{{- end }}
```

---

### 9. AI_WORKER_URL DNS 실패 → 분석 요청 전부 failed

| 항목 | 내용 |
|------|------|
| 증상 | 분석 요청을 보낼 때마다 DNS 오류로 전부 failed 처리 |
| 원인 | `values.yaml`에 AI_WORKER_URL을 `ai-worker-svc`로 잘못 설정. 실제 Service 이름은 `color-ai-ai-worker` |
| 해결 | values.yaml 수정 후 push → ArgoCD 자동 반영 |

```yaml
# 틀린 값
AI_WORKER_URL: "http://ai-worker-svc:8001"

# 올바른 값
AI_WORKER_URL: "http://color-ai-ai-worker:8001"
```

---

### 10. Pod 외부 인터넷 불가

| 항목 | 내용 |
|------|------|
| 증상 | Pod 안에서 curl, pip install 등 외부 인터넷 연결 전혀 안 됨 |
| 원인 | Pod 트래픽이 enp0s8(브리지)로 나가는데, 공유기가 사설 IP에서 오는 패킷을 차단 |
| 해결 | iptables MASQUERADE 규칙으로 Pod 트래픽을 enp0s3(NAT)으로 우회 |

```bash
sudo iptables -t nat -A POSTROUTING -s 10.244.0.0/16 ! -d 10.244.0.0/16 -o enp0s3 -j MASQUERADE
sudo netfilter-persistent save   # 재부팅 후에도 유지
```

---

## 트러블슈팅 요약표

| # | 문제 | 원인 | 해결 |
|---|------|------|------|
| 1 | docker:24-dind 타임아웃 | pull_policy always | if-not-present 설정 |
| 2 | apt-get exit 100 | MTU 불일치 | MTU 1400 + --network=host |
| 3 | debian-security NOSPLIT | 카카오 미러 미지원 | sed 조건 분기 |
| 4 | base64 인증 실패 | 76자 개행 삽입 | base64 -w 0 |
| 5 | CrashLoopBackOff | libGL.so.1 누락 | libgl1 추가 |
| 6 | libxrender-dev 오류 | 개발용 헤더 패키지 | libxrender1으로 교체 |
| 7 | mediapipe 충돌 | numpy 버전 불일치 | 0.10.9 고정 |
| 8 | env 환경변수 미주입 | deployment.yaml env 블록 누락 | range 루프 추가 |
| 9 | AI_WORKER_URL DNS 실패 | Service명 오설정 | values.yaml 수정 |
| 10 | Pod 외부 인터넷 불가 | 브리지 트래픽 차단 | iptables MASQUERADE |

---

← [[Home]]
