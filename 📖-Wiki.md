Markdown
 AI 퍼스널 컬러 진단 앱

## 1. 화면 구성 (UI/UX Screen Flow)

| 화면명 (Page) | 주요 UI 컴포넌트 | 상태 및 액션 (Actions) |
| :--- | :--- | :--- |
| **Home (메인)** | 서비스 로고, 소개 텍스트, [시작하기] 버튼 | `onClick`: 카메라/업로드 화면으로 라우팅 |
| **Camera (촬영)** | 웹캠 스트림 뷰어, 타원형 가이드라인, [촬영] 버튼 | `onCapture`: 현재 프레임 Canvas 캡처<br>`onError`: 카메라 권한 거부 시 안내 토스트 |
| **Preview (미리보기)**| 캡처된 정지 이미지, [다시 찍기], [분석 요청] 버튼 | `onRetake`: Camera 화면으로 복귀<br>`onSubmit`: API 전송 및 Loading 전환 |
| **Loading (대기)** | 로딩 스피너, "AI가 분석 중입니다..." 텍스트 | 백엔드 API 응답 대기 상태 |
| **Result (결과)** | 원본 썸네일, 퍼스널 컬러 결과, 베스트/워스트 컬러 칩 | 백엔드 응답 JSON 데이터로 동적 렌더링<br>`onClick`: 상태 초기화 후 Home 이동 |

---

## 2. API 명세서 (API Specification)

### [POST] `/api/v1/analyze` - 퍼스널 컬러 진단 요청
* **Description:** 업로드된 이미지를 전처리하고 AI 모델을 통해 퍼스널 컬러를 분석합니다.
* **Content-Type:** `multipart/form-data`

**Request Body**
| 파라미터명 | 타입 | 필수여부 | 설명 |
| :--- | :--- | :--- | :--- |
| `file` | File (Binary) | Y | 사용자가 촬영/업로드한 얼굴 이미지 (jpeg, png) |

**Response (Success: 200 OK)**
```json
{
  "status": "success",
  "data": {
    "image_url": "[https://s3.ap-northeast-2.amazonaws.com/.../uuid.jpg](https://s3.ap-northeast-2.amazonaws.com/.../uuid.jpg)",
    "season": "Summer Cool",
    "description": "여름 쿨톤은 맑고 시원한 파스텔 톤이 잘 어울립니다.",
    "best_colors": ["#FFB6C1", "#87CEFA", "#E6E6FA", "#98FB98"],
    "worst_colors": ["#8B4513", "#D2691E", "#FF8C00"]
  }
}
```

Response (Error: 400 Bad Request)
```JSON
{
  "status": "error",
  "message": "얼굴을 인식할 수 없습니다. 밝은 곳에서 다시 촬영해주세요."
}
```
---

## 3. ERD (Entity Relationship Diagram)
```코드 스니펫
erDiagram
    Users ||--o{ AnalysisResults : "generates"
    Users {
        uuid id PK
        string session_id
        timestamp created_at
    }
    AnalysisResults {
        uuid id PK
        uuid user_id FK
        string original_image_url "S3 Link"
        string detected_season
        json best_colors
        timestamp created_at
    }
```
---

## 4. 인프라 아키텍처 (Infra Architecture)
```코드 스니펫
graph TD
    Dev[Developer] -->|Push Code/Manifest| Repo[GitLab Repository]
    Repo -->|Trigger CI| Pipeline[GitLab CI - Build & Push]
    Pipeline --> Registry[Container Registry]
    
    Argo[ArgoCD] -->|Watch & Pull| Repo
    Argo -->|Sync/Deploy| K8s[Kubernetes Cluster]
    
    subgraph Kubernetes
        Ingress[Ingress Controller]
        Ingress --> FE[FE Pods: Next.js]
        Ingress --> BE[BE Pods: FastAPI]
    end
    
    BE --> S3[(AWS S3 / MinIO Storage)]
```
---

## 5. 애플리케이션 아키텍처 (Application Architecture)
```코드 스니펫
flowchart LR
    subgraph Client [1. Client Layer]
        UI[Next.js UI]
        Cam[WebRTC Camera]
    end
    
    subgraph Gateway [2. API Gateway]
        API[FastAPI App]
    end
    
    subgraph Engine [3. AI Engine]
        Pre[OpenCV & MediaPipe]
        Model[Kaggle Fine-Tuned Model]
    end
    
    subgraph External [4. Data & Storage]
        S3[(Storage)]
        Kaggle[(Kaggle API)]
    end

    Cam -- "1. Upload Image (FormData)" --> API
    API -- "2. Save Image" --> S3
    API -- "3. Pass Image" --> Pre
    Pre -- "4. Extract Landmarks" --> Model
    Kaggle -. "Init Weights" .-> Model
    Model -- "5. Return Colors" --> API
    API -- "6. Return JSON" --> UI
```