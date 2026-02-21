1. 화면 구성 (UI/UX Screen Flow)
사용자의 주요 동선에 따른 화면 구성(View) 정의입니다.
<html>
<body>
<!--StartFragment--><html><head></head><body>
화면명 (Page) | 주요 UI 컴포넌트 | 상태 및 액션 (Actions)
-- | -- | --
Home (메인) | 서비스 로고 및 타이틀서비스 소개 텍스트[시작하기] 버튼 | onClick: 카메라/사진 업로드 화면으로 라우팅
Camera (촬영) | WebRTC 기반 웹캠 스트림 뷰어얼굴 위치 가이드라인 (타원형 오버레이)[촬영하기] 버튼 | onCapture: 현재 프레임 Canvas 캡처onError: 카메라 권한 거부 시 안내 토스트
Preview (미리보기) | 캡처된 정지 이미지 뷰어[다시 찍기] 버튼[분석 요청] 버튼 | onRetake: Camera 화면으로 복귀onSubmit: 백엔드 API로 이미지 전송 및 Loading 화면 전환
Loading (대기) | 로딩 스피너 (Lottie 애니메이션 등)"AI가 분석 중입니다..." 텍스트 | 백엔드 API 응답 대기 상태
Result (결과) | 원본/보정 이미지 (썸네일)판정된 퍼스널 컬러 (예: "여름 쿨톤")Best / Worst 컬러 칩 팔레트 (동적 렌더링)[다시 검사하기] 버튼 | 백엔드 응답 JSON 데이터를 상태로 받아 UI 렌더링onClick: 상태 초기화 후 Home으로 이동

</body></html><!--EndFragment-->
</body>
</html>
2. API 명세서 (API Specification)
프론트엔드와 백엔드 간의 통신 규약입니다.

[POST] /api/v1/analyze - 퍼스널 컬러 진단 요청
Description: 업로드된 이미지를 전처리하고 AI 모델을 통해 퍼스널 컬러를 분석합니다.

Content-Type: multipart/form-data

Request Body
| 파라미터명 | 타입 | 필수여부 | 설명 |
| :--- | :--- | :--- | :--- |
| file | File (Binary) | Y | 사용자가 촬영/업로드한 얼굴 이미지 (jpeg, png) |

Response (Success: 200 OK)
{
  "status": "success",
  "data": {
    "image_url": "https://s3.ap-northeast-2.amazonaws.com/.../uuid.jpg",
    "season": "Summer Cool",
    "description": "여름 쿨톤은 맑고 시원한 파스텔 톤이 잘 어울립니다.",
    "best_colors": ["#FFB6C1", "#87CEFA", "#E6E6FA", "#98FB98"],
    "worst_colors": ["#8B4513", "#D2691E", "#FF8C00"]
  }
}
Response (Error: 400 Bad Request)
{
  "status": "error",
  "message": "얼굴을 인식할 수 없습니다. 밝은 곳에서 다시 촬영해주세요."
}
3. ERD (Entity Relationship Diagram)
현재 RDBMS 대신 S3 스토리지 위주로 구성되어 있으나, 추후 분석 이력 저장용 데이터베이스(PostgreSQL 등) 도입을 고려한 논리적 스키마입니다.
<html>
<body>
<!--StartFragment--><html><head></head><body>
Users (사용자/세션) |   | AnalysisResults (진단 결과) |  
-- | -- | -- | --
id (PK) | UUID | id (PK) | UUID
session_id | VARCHAR | user_id (FK) | UUID
created_at | TIMESTAMP | original_image_url | VARCHAR (S3 Link)
  |   | detected_season | VARCHAR
  |   | best_colors | JSON
  |   | created_at | TIMESTAMP

</body></html><!--EndFragment-->
</body>
</html>
관계: Users (1) : (N) AnalysisResults

4. 인프라 아키텍처 (Infra Architecture)
GitOps 기반의 CI/CD 파이프라인 및 Kubernetes 배포 환경 구조입니다.

Source Control (GitLab): 애플리케이션 코드(FE/BE) 및 인프라 매니페스트(YAML) 관리.

CI Pipeline (GitLab CI):

코드 푸시 감지 -> Docker 이미지 빌드 (docker build) -> GitLab Container Registry에 푸시.

CD Pipeline (ArgoCD):

infra/ 레포지토리의 YAML 파일(Deployment, Service 등) 변경을 감지하여 Kubernetes 클러스터에 자동 동기화(Pull 방식).

Kubernetes Cluster:

Ingress: 외부 트래픽을 도메인/경로에 따라 FE/BE 파드로 라우팅.

FE Pods (Next.js): 클라이언트 정적 파일 서빙 및 SSR.

BE Pods (FastAPI): API 트래픽 처리. 내부에서 AI 모델 연산 수행.

Storage: S3 또는 K8s 내부에 배포된 MinIO 파드를 활용해 이미지 정적 파일 저장.

5. 애플리케이션 아키텍처 (Application Architecture)
시스템 내부의 모듈 간 통신 및 데이터 흐름입니다.

Client Layer (Next.js + WebRTC):

사용자 인터페이스 제공 및 디바이스(카메라) 제어.

수집된 이미지를 폼 데이터로 변환하여 API Gateway로 전송.

API Gateway & Controller (FastAPI):

프론트엔드의 RESTful API 요청 수신 및 응답 반환.

데이터 유효성 검증(Pydantic) 및 스토리지(S3)와 통신.

AI Analysis Engine (Core Logic):

Pre-processor: OpenCV (밝기/색상 보정), MediaPipe (Face Mesh 추출).

Inference: Kaggle에서 로드한 모델 가중치(Weights)를 기반으로 특징점 데이터를 입력받아 사계절 라벨링(Spring/Summer/Fall/Winter) 추론.

Data Source & Storage Layer:

Kaggle API: 서버 초기화 시 데이터셋 및 가중치 파일을 캐싱.

Object Storage (S3): 원본 이미지 보관 및 클라이언트에 이미지 URL 제공.