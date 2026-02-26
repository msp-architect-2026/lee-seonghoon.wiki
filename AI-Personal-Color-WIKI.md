## 🧪 품질 보증 및 테스트 시나리오 (QA & Test Scenarios)



[Image of software testing methodology]


### 기능 테스트 시나리오 (Functional Testing)
시스템의 핵심 비즈니스 로직과 데이터 파이프라인이 의도대로 작동하는지 검증합니다.

#### A. 단위 테스트 (Unit Testing)

| 테스트 대상 | 검증 목적 | 테스트 도구 | 주요 시나리오 |
| :--- | :--- | :--- | :--- |
| **Frontend<br>(Next.js)** | UI 상태 및 컴포넌트 | `Jest`, `React Testing Library` | - **조명 평가 로직:** 픽셀 명도(Brightness) 계산 함수가 특정 임계값 이하일 때 `False`를 반환하는가?<br><br>- **Zustand 상태:** 이미지 업로드 시 로딩 상태(`isLoading`)가 `true`로 즉시 변경되는가? |
| **Backend<br>(FastAPI)** | API 로직 및 모듈 | `PyTest`, `TestClient` | - **OpenCV 전처리:** 어두운 이미지를 입력했을 때 정규화 함수가 에러 없이 텐서(Tensor)를 반환하는가?<br><br>- **MediaPipe:** 얼굴 랜드마크 추출 함수가 정확히 3개(눈, 피부, 헤어)의 좌표 배열을 반환하는가? |

#### B. 통합 테스트 (Integration Testing)

| 테스트 대상 | 검증 목적 | 주요 시나리오 |
| :--- | :--- | :--- |
| **FE ↔ BE 연동** | API 통신 규격 검증 | - 프론트엔드에서 멀티파트(Image) 전송 시 FastAPI가 `202 Accepted`를 즉시 반환하는가?<br><br>- 폴링(Polling) 요청 시 분석 완료 후 정확한 컬러 코드 JSON을 반환하는가? |
| **BE ↔ DB 연동** | 프라이버시 처리 검증 | - 분석 완료 후 PostgreSQL에 사용자 메타데이터와 결과값만 `INSERT` 되는가?<br><br>- **[중요]** 테스트 종료 후 메모리 및 DB를 스캔하여 **원본 이미지 바이트가 전혀 남아있지 않은지(파기 여부)** 검증. |

---

### 성능 테스트 시나리오 (Performance Testing)
AI 추론 서버의 특성상 병목 현상과 메모리 누수를 사전에 차단하기 위해 극한의 환경을 시뮬레이션합니다. (주요 도구: `JMeter`, `nGrinder`)

| 테스트 유형 | 목적 및 조건 | 진행 방식 및 기대 결과 |
| :--- | :--- | :--- |
| **부하 테스트<br>(Load Test)** | 평상시 트래픽 처리 능력 | - **방식:** nGrinder를 사용하여 가상 유저(VUser) 100명이 10분간 지속적으로 이미지를 업로드.<br><br>- **기대 결과:** ONNX 추론 병목 없이 평균 응답 시간(Latency) 1.5초 이내 유지. 에러율 0%. |
| **스파이크 테스트<br>(Spike Test)** | 급격한 트래픽 인입 대응 | - **방식:** JMeter를 사용하여 단 1분 만에 접속자를 10명에서 1,000명으로 폭증시킴.<br><br>- **기대 결과:** K8s HPA(Horizontal Pod Autoscaler)가 CPU 임계값(예: 70%)을 감지하고 즉각적으로 FastAPI Pod를 스케일아웃(Scale-out)하여 503/504 에러를 방어하는지 검증. |
| **내구성 테스트<br>(Soak Test)** | 메모리 누수(Leak) 탐지 | - **방식:** 적절한 부하(VUser 30명)를 12시간 이상 장기 유지.<br><br>- **기대 결과:** 앱이 이미지를 메모리에 로드했다가 파기하는 과정을 수만 번 반복해도 FastAPI Pod의 메모리 사용량이 우상향하지 않고 일정 수준(GC 작동)을 유지하는지 모니터링. |

---

### 취약점 점검 및 보안 시나리오 (Security & Vulnerability)
클라우드 네이티브 환경과 프라이버시 중심 설계의 빈틈을 점검합니다.

| 테스트 영역 | 점검 도구 | 점검 시나리오 및 조치 방안 |
| :--- | :--- | :--- |
| **정적 분석<br>(SAST)** | `SonarQube` | - **시나리오:** GitLab CI 파이프라인에서 소스 코드 내 하드코딩된 Secret(DB 비밀번호, OAuth 키)이 있는지, SQL Injection 취약점이 있는지 스캔.<br><br>- **조치:** 발견 시 파이프라인 빌드 Fail 처리. |
| **컨테이너 보안** | `Trivy` | - **시나리오:** Docker 빌드 완료 후 이미지 내 OS 패키지, Python 의존성 라이브러리(특히 OpenCV, ONNX Runtime 등)의 알려진 취약점(CVE) 스캔.<br><br>- **조치:** High/Critical 등급 발견 시 배포 차단. |
| **동적 분석<br>(DAST)** | `OWASP ZAP` | - **시나리오 1 (Rate Limiting):** 악의적인 사용자가 초당 수백 장의 사진을 업로드하는 DoS 공격 시도. Nginx Ingress Controller에서 Rate Limit 설정이 작동하여 `429 Too Many Requests`를 반환하는지 확인.<br><br>- **시나리오 2 (문서 보안):** 운영(Prod) 환경에서 FastAPI의 `/docs` (Swagger UI) 엔드포인트가 외부로 노출되지 않고 차단되었는지 확인. |
| **프라이버시<br>(Privacy)** | 수동/포렌식 검증 | - **시나리오:** 비정상 종료(OOM Kill 등) 발생 시 메모리 덤프 파일이나 컨테이너 임시 폴더(`.tmp`)에 사용자의 안면 이미지가 잔존하는지 강제 크래시를 발생시켜 확인.<br><br>- **조치:** 파드 재시작 시 임시 파일이 완벽히 휘발됨을 검증. |

---

## 🧪 품질 보증 및 테스트 시나리오 (QA & Test Scenarios)



[Image of software testing methodology]


### 기능 테스트 시나리오 (Functional Testing)
시스템의 핵심 비즈니스 로직과 데이터 파이프라인이 의도대로 작동하는지 검증합니다.

#### A. 단위 테스트 (Unit Testing)

| 테스트 대상 | 검증 목적 | 테스트 도구 | 주요 시나리오 |
| :--- | :--- | :--- | :--- |
| **Frontend<br>(Next.js)** | UI 상태 및 컴포넌트 | `Jest`, `React Testing Library` | - **조명 평가 로직:** 픽셀 명도(Brightness) 계산 함수가 특정 임계값 이하일 때 `False`를 반환하는가?<br><br>- **Zustand 상태:** 이미지 업로드 시 로딩 상태(`isLoading`)가 `true`로 즉시 변경되는가? |
| **Backend<br>(FastAPI)** | API 로직 및 모듈 | `PyTest`, `TestClient` | - **OpenCV 전처리:** 어두운 이미지를 입력했을 때 정규화 함수가 에러 없이 텐서(Tensor)를 반환하는가?<br><br>- **MediaPipe:** 얼굴 랜드마크 추출 함수가 정확히 3개(눈, 피부, 헤어)의 좌표 배열을 반환하는가? |

#### B. 통합 테스트 (Integration Testing)

| 테스트 대상 | 검증 목적 | 주요 시나리오 |
| :--- | :--- | :--- |
| **FE ↔ BE 연동** | API 통신 규격 검증 | - 프론트엔드에서 멀티파트(Image) 전송 시 FastAPI가 `202 Accepted`를 즉시 반환하는가?<br><br>- 폴링(Polling) 요청 시 분석 완료 후 정확한 컬러 코드 JSON을 반환하는가? |
| **BE ↔ DB 연동** | 프라이버시 처리 검증 | - 분석 완료 후 PostgreSQL에 사용자 메타데이터와 결과값만 `INSERT` 되는가?<br><br>- **[중요]** 테스트 종료 후 메모리 및 DB를 스캔하여 **원본 이미지 바이트가 전혀 남아있지 않은지(파기 여부)** 검증. |

---

### 성능 테스트 시나리오 (Performance Testing)
AI 추론 서버의 특성상 병목 현상과 메모리 누수를 사전에 차단하기 위해 극한의 환경을 시뮬레이션합니다. (주요 도구: `JMeter`, `nGrinder`)

| 테스트 유형 | 목적 및 조건 | 진행 방식 및 기대 결과 |
| :--- | :--- | :--- |
| **부하 테스트<br>(Load Test)** | 평상시 트래픽 처리 능력 | - **방식:** nGrinder를 사용하여 가상 유저(VUser) 100명이 10분간 지속적으로 이미지를 업로드.<br><br>- **기대 결과:** ONNX 추론 병목 없이 평균 응답 시간(Latency) 1.5초 이내 유지. 에러율 0%. |
| **스파이크 테스트<br>(Spike Test)** | 급격한 트래픽 인입 대응 | - **방식:** JMeter를 사용하여 단 1분 만에 접속자를 10명에서 1,000명으로 폭증시킴.<br><br>- **기대 결과:** K8s HPA(Horizontal Pod Autoscaler)가 CPU 임계값(예: 70%)을 감지하고 즉각적으로 FastAPI Pod를 스케일아웃(Scale-out)하여 503/504 에러를 방어하는지 검증. |
| **내구성 테스트<br>(Soak Test)** | 메모리 누수(Leak) 탐지 | - **방식:** 적절한 부하(VUser 30명)를 12시간 이상 장기 유지.<br><br>- **기대 결과:** 앱이 이미지를 메모리에 로드했다가 파기하는 과정을 수만 번 반복해도 FastAPI Pod의 메모리 사용량이 우상향하지 않고 일정 수준(GC 작동)을 유지하는지 모니터링. |

---

### 취약점 점검 및 보안 시나리오 (Security & Vulnerability)
클라우드 네이티브 환경과 프라이버시 중심 설계의 빈틈을 점검합니다.

| 테스트 영역 | 점검 도구 | 점검 시나리오 및 조치 방안 |
| :--- | :--- | :--- |
| **정적 분석<br>(SAST)** | `SonarQube` | - **시나리오:** GitLab CI 파이프라인에서 소스 코드 내 하드코딩된 Secret(DB 비밀번호, OAuth 키)이 있는지, SQL Injection 취약점이 있는지 스캔.<br><br>- **조치:** 발견 시 파이프라인 빌드 Fail 처리. |
| **컨테이너 보안** | `Trivy` | - **시나리오:** Docker 빌드 완료 후 이미지 내 OS 패키지, Python 의존성 라이브러리(특히 OpenCV, ONNX Runtime 등)의 알려진 취약점(CVE) 스캔.<br><br>- **조치:** High/Critical 등급 발견 시 배포 차단. |
| **동적 분석<br>(DAST)** | `OWASP ZAP` | - **시나리오 1 (Rate Limiting):** 악의적인 사용자가 초당 수백 장의 사진을 업로드하는 DoS 공격 시도. Nginx Ingress Controller에서 Rate Limit 설정이 작동하여 `429 Too Many Requests`를 반환하는지 확인.<br><br>- **시나리오 2 (문서 보안):** 운영(Prod) 환경에서 FastAPI의 `/docs` (Swagger UI) 엔드포인트가 외부로 노출되지 않고 차단되었는지 확인. |
| **프라이버시<br>(Privacy)** | 수동/포렌식 검증 | - **시나리오:** 비정상 종료(OOM Kill 등) 발생 시 메모리 덤프 파일이나 컨테이너 임시 폴더(`.tmp`)에 사용자의 안면 이미지가 잔존하는지 강제 크래시를 발생시켜 확인.<br><br>- **조치:** 파드 재시작 시 임시 파일이 완벽히 휘발됨을 검증. |

---

| **관련문서** |
| :--- |
| [API](https://github.com/msp-architect-2026/lee-seonghoon/blob/main/API.md) |
|[ERD](https://github.com/msp-architect-2026/lee-seonghoon/blob/main/ERD.md) |
| [USERFLOW](https://github.com/msp-architect-2026/lee-seonghoon/blob/main/USER_FLOW.md) |
| [UI](https://github.com/msp-architect-2026/lee-seonghoon/blob/main/UI_GUIDE.md) |
| [SYSTEM](https://github.com/msp-architect-2026/lee-seonghoon/blob/main/System-SPEC.md) |
| [ARCHITECTURE](https://github.com/msp-architect-2026/lee-seonghoon/blob/main/ARCHITECTURE.png)|
| [CI/CD](https://github.com/msp-architect-2026/lee-seonghoon/blob/main/CI_CD_GitOps.md) |