# WAN2.2

FastAPI service for wan2.2 text-to-video generation on Google Cloud Vertex AI.

**Current Release:** v1.0.0

## Key Features

- ✅ **Async job queueing** - Returns job_id immediately (~50ms response time)
- ✅ **Simple API** - Use `aspect_ratio` + `quality` instead of pixel dimensions
- ✅ **Job management** - Check status, cancel jobs, monitor queue
- ✅ **H100 GPU optimized** - Sequential processing for reliability
- ✅ **GCS integration** - Automatic video upload to Google Cloud Storage

---

## Architecture

* **Container**: Docker image with Wan2.2 + FastAPI
* **Model Weights**: Pulled from GCS at startup (size ~ XXX GB;  XXX min)
* **Deployment**: Vertex AI endpoint with **H100**
* **Storage**: Videos saved to **XXX** 

---
# 🔧 Developer Guide (before Vertex AI deployment)

This section is for developers building, testing, and deploying the API.

### Project Structure 

```
Wan2.2/
├── Wan/
│   ├── __init__.py
│   ├── animate.py              
│   ├── image2video.py            
│   ├── speech2video.py       
│   ├── text2video.py      
│   └── textimage2video.py          
├── app.py    
├── Dockerfile
├── generate.py
├── makefile
├── requirements.txt
└── README.md
```

### Docker Image build

```bash 

#set variables
PROJECT_ID="nannieai-website-stealth"
REGION="europe-west4"
REPO_NAME="wan2-t2v-repo"
IMAGE_NAME="wan2-t2v"
TAG="v1"

#create docker repository
    
gcloud artifacts repositories create $REPO_NAME \
  --repository-format=docker \
  --location=$REGION \
  --description="Wan2.2 Text-to-Video API container"

gcloud auth configure-docker ${REGION}-docker.pkg.dev
    
# Build
docker build -t ${REGION}-docker.pkg.dev/${PROJECT_ID}/${REPO_NAME}/${IMAGE_NAME}:${TAG} .
    
**Logs**

```bash
docker logs -f {{CONTAINER_NAME}}
```


## Deployment to Vertex AI

# Prerequisites

- GCP project with Vertex AI enabled
- Artifact Registry repository created
- Service account with required permissions (see below)
- Model weights uploaded to GCS bucket

### 1) Push image to Artifact Registry

```bash
docker build -t ${REGION}-docker.pkg.dev/${PROJECT_ID}/${REPO_NAME}/${IMAGE_NAME}:${TAG} .
```      
                                                                                 
### 2) Upload Model

```bash
gcloud ai models upload \
  --region=$REGION \
  --display-name={{MODEL_NAME}}-v{{VERSION}} \
  --container-image-uri=$IMAGE_URI \
  --container-predict-route=/predict \
  --container-health-route=/health \
  --container-ports=8080
```

### 3) Deploy to Endpoint

```bash
REGION="europe_west4"
ENDPOINT_ID="8273422577758633984"
MODEL_ID="7831586029160103936"
SERVICE_ACCOUNT="XXX"
    
gcloud ai endpoints create \
  --region=$REGION \
  --display-name="wan2-t2v-endpoint"
    
gcloud ai endpoints deploy-model $ENDPOINT_ID  \
  --region=$REGION   \
  --model=$MODEL_ID \
  --display-name="wan2-t2v-deployment" \
  --machine-type="a3-highgpu-1g" \
  --accelerator=type=nvidia-h100-80gb,count=1 \  
  --traffic-split=0=100
  --min-replica-count=1 \
  --max-replica-count=1 \
  --service-account=$SERVICE_ACCOUNT
```
#Testing endpoint
```bash

curl -i -X POST \
  "https://${REGION}-aiplatform.googleapis.com/v1/projects/${PROJECT_ID}/locations/${REGION}/endpoints/${ENDPOINT_ID}:predict" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  -d "@${INPUT_DATA_FILE}"
```

---
# 📘 API User Guide (after Vertex AI deployment)

Use this if you’re a consumer of the deployed endpoint.

### Quick Start

```bash
ENDPOINT_ID="mg-endpoint-e9ac0cb7-8c4c-4012-a4bc-da426c734aa0"
PROJECT_ID="nannieai-website-stealth"
REGION="europe-west4"

curl -i -X POST \
  "https://$REGION-aiplatform.googleapis.com/v1/projects/$PROJECT_ID/locations/$REGION/endpoints/${ENDPOINT_ID}:rawPredict" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "XXX",
    "aspect_ratio": "XXX",
    "quality": "XXX",
    "video_length": XXX,
    "seed": 1234,
    "output_bucket": "XXX",
    "output_prefix": "videos/"
  }'
```

**Response**

```json
{
  "job_id": "XXX",
  "status": "queued",
  "expected_video_uri": "XXX.mp4"
}
```

---

## Request Parameters

```json (NOT FINAL)
{
  "prompt": "string (required, 1–500 chars)",
  "aspect_ratio": "16:9 or 9:16 (default: 16:9)",
  "quality": "standard or high (default: standard)",
  "video_length": "65 or 129 frames (default: 65)",
  "seed": "integer (optional)",
  "output_bucket": "string (required, GCS bucket name)",
  "output_prefix": "string (optional, e.g. 'videos/')"
}
```

### Resolution & Quality Mapping (NOT FINAL)

| Aspect Ratio | Quality  | Resolution | Est. Gen Time*                |
| ------------ | -------- | ---------- | ----------------------------- |
| 16:9         | standard | 768×432    | ~2 min (65f) / ~6 min (129f)  |
| 16:9         | high     | 1024×576   | ~5 min (65f) / ~14 min (129f) |
| 9:16         | standard | 432×768    | ~2 min (65f) / ~6 min (129f)  |
| 9:16         | high     | 576×1024   | ~5 min (65f) / ~14 min (129f) |

### Video Length (NOT FINAL)

* **65 frames** ≈ 2.7s @ 24 fps
* **129 frames** ≈ 5.4s @ 24 fps

> Update these if your fps or frame counts differ.

---

## Getting Your Video

Your video lands here when complete:

```
gs://{output_bucket}/{output_prefix}{job_id}/{job_id}.mp4
```

Download with:

```bash
gsutil cp gs://{{OUTPUT_BUCKET}}/videos/{job_id}/{job_id}.mp4 ./
```

---

## Job Statuses (NOT FINAL)

* `queued` — waiting in queue
* `processing` — generating (see time table)
* `completed` — ready at `video_uri`
* `failed` — error; see `error`
* `cancelled` — cancelled by user

---





---

## Environment Variables (NOT FINAL)

| Variable                         | Default                           | Description                   |
| -------------------------------- | --------------------------------- | ----------------------------- |
| `WEIGHT_BUCKET`                  | `{{WEIGHT_BUCKET}}`               | GCS bucket with model weights |
| `WEIGHT_PREFIX`                  | `{{WEIGHT_PREFIX}}`               | Path prefix inside bucket     |
| `MODEL_PATH`                     | `/workspace/{{MODEL_NAME}}/ckpts` | Local path for weights        |
| `PORT`                           | `8080`                            | Server port                   |
| `GOOGLE_APPLICATION_CREDENTIALS` | —                                 | Path to SA key (local only)   |
| `DEFAULT_AR`                     | `16:9`                            | Default aspect ratio          |
| `DEFAULT_QUALITY`                | `standard`                        | Default quality               |
| `DEFAULT_FRAMES`                 | `65`                              | Default number of frames      |

> Add/remove envs to match your service.

---

## License

Wan2.2 model: XXX

---
