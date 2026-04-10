# LensFSE — AI-Powered Lenovo Field Support Engineer App

> Real-time laptop component scanning · Gemini Vision AI · RAG-powered Hardware Manual search · Offline capable

---

## Architecture Overview

```
Android App (Kotlin + Jetpack Compose)
    ├── CameraX → frame capture
    ├── ML Kit → OCR (error codes, serial numbers, part numbers)
    ├── TFLite → component detection (battery, RAM, SSD, fan, etc.)
    └── QueryCoordinator
            ├── Online  → FastAPI backend → RAG (ChromaDB) + Gemini 1.5 Pro
            └── Offline → Local PDF search (SQLite) + cached responses

FastAPI Backend (Python)
    ├── /v1/query       → AI + PDF RAG (online)
    └── /v1/query/offline → PDF only (offline fallback)
```

---

## Quick Start

### 1. Backend setup

```bash
cd backend

# Copy and edit environment variables
cp .env.example .env
# Set GEMINI_API_KEY=your_key_here

# Build and run with Docker
docker-compose up --build

# OR run locally
pip install -r requirements.txt
python main.py
```

### 2. Ingest the Hardware Maintenance PDF

```bash
cd backend

# Place your Lenovo HMM PDF in backend/pdfs/
python ingest/ingest_pdf.py \
  --pdf pdfs/hardware_maintenance_manual.pdf \
  --verify

# Expect output like:
# Extracted 2,847 chunks from PDF
# Generating embeddings for 2,847 chunks...
# Ingestion complete — 2,847 chunks stored in ChromaDB
```

### 3. Android app setup

```bash
# Clone and open in Android Studio

# 1. Add your API base URL and Gemini key to local.properties:
echo "API_BASE_URL=http://YOUR_SERVER_IP:8000/v1/" >> local.properties
echo "GEMINI_API_KEY=your_key_here" >> local.properties

# 2. Place the PDF in the assets folder (for offline viewing):
cp pdfs/hardware_maintenance_manual.pdf \
   app/src/main/assets/hardware_maintenance_manual.pdf

# 3. Place the trained TFLite model in assets:
cp ml/models/lenovo_component_detector.tflite \
   app/src/main/assets/lenovo_component_detector.tflite

# 4. Build and deploy to device:
./gradlew assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

### 4. Train the component detection model (optional but recommended)

```bash
cd ml

# Prepare labeled image dataset (see ml/DATASET_GUIDE.md)
# Minimum: ~100 images per component class for acceptable accuracy
# Recommended: 500+ images per class for production use

pip install tflite-model-maker tensorflow

python train_detector.py \
  --dataset ./dataset \
  --epochs 50 \
  --output ./models

# Copy output to Android assets
cp models/lenovo_component_detector.tflite \
   ../app/src/main/assets/
```

---

## Project Structure

```
lensfse/
├── app/                          Android application
│   └── src/main/kotlin/com/lenovo/lensfse/
│       ├── camera/               CameraManager — CameraX pipeline
│       ├── ocr/                  OcrAnalyzer — ML Kit Text Recognition
│       ├── detection/            ComponentDetector — TFLite inference
│       ├── query/                QueryCoordinator — orchestration
│       ├── network/              GuidanceRepository — API + offline router
│       ├── data/                 Room DB — entities, DAOs
│       ├── ui/
│       │   ├── overlay/          CameraScreen — AR overlay UI
│       │   ├── guidance/         PDF viewer, history screen
│       │   └── theme/            Material 3 theme (Lenovo red)
│       ├── di/                   Hilt modules
│       ├── MainActivity.kt       Nav graph entry point
│       └── LensFSEApplication.kt Hilt application class
│
├── backend/                      Python FastAPI backend
│   ├── main.py                   FastAPI app + lifespan
│   ├── api/routes.py             /query and /query/offline endpoints
│   ├── rag/
│   │   ├── vector_store_manager.py  ChromaDB + PDF ingestion
│   │   └── ai_service.py            Gemini 1.5 Pro integration
│   ├── models/schemas.py         Pydantic request/response models
│   ├── ingest/ingest_pdf.py      One-time PDF indexing script
│   ├── tests/test_backend.py     pytest test suite
│   ├── requirements.txt
│   ├── Dockerfile
│   └── docker-compose.yml
│
└── ml/
    └── train_detector.py         TFLite model training (TF Model Maker)
```

---

## API Reference

### POST /v1/query
Full online query — camera image + OCR + AI + PDF RAG.

**Request:**
```json
{
  "image_base64": "<base64 JPEG>",
  "detected_component": "battery",
  "ocr_text": "FRU: 5B10W13886",
  "error_codes": [],
  "part_numbers": ["5B10W13886"],
  "user_question": "How do I safely remove this?",
  "device_model": "ThinkPad T14"
}
```

**Response:**
```json
{
  "summary": "ThinkPad T14 battery identified. Ready for replacement.",
  "steps": [
    { "number": 1, "instruction": "Power off and unplug AC adapter.", "tool_required": null, "is_warning": false },
    { "number": 2, "instruction": "Remove 5 base cover screws (T5 Torx).", "tool_required": "T5 Torx screwdriver", "is_warning": false },
    { "number": 3, "instruction": "CAUTION: Disconnect battery connector before removing.", "tool_required": null, "is_warning": true }
  ],
  "warnings": ["Observe ESD precautions. Use grounded wrist strap."],
  "pdf_references": [
    { "page_number": 64, "section_title": "Battery Removal", "chunk_text": "...", "relevance_score": 0.94 }
  ],
  "confidence": 0.91,
  "source": "HYBRID",
  "processing_time_ms": 1843
}
```

### POST /v1/query/offline
PDF-only offline mode — no AI call.

### GET /v1/health
Returns server status and indexed chunk count.

---

## Key Design Decisions

| Decision | Choice | Reason |
|---|---|---|
| AI provider | Gemini 1.5 Pro | Long context window (1M tokens) ideal for injecting PDF chunks |
| Vector DB | ChromaDB | Self-hosted, no cloud dependency, easy offline export |
| Embeddings | text-embedding-004 | Best semantic retrieval for technical repair text |
| Object detector | EfficientDet-Lite2 | Best accuracy/latency trade-off for mid-range Android |
| OCR | ML Kit v2 | On-device, no API key, fast, handles poor lighting |
| Local DB | Room + SQLite | Android-native, handles offline cache and history |
| UI framework | Jetpack Compose | Modern, declarative, handles complex overlay layouts |

---

## Performance Targets

| Stage | Target |
|---|---|
| OCR + object detection | < 200ms |
| Vector similarity search | < 300ms |
| Gemini API response | < 2,500ms |
| Total guidance time (online) | < 3,500ms |
| Total guidance time (offline) | < 800ms |

---

## Extending the App

**Adding a new Lenovo device family:**
1. Add device-specific PDF to `backend/pdfs/`
2. Re-run `ingest_pdf.py` (use `--clear` to rebuild from all PDFs)
3. Add device model to the dropdown in Settings screen

**Adding new component classes:**
1. Collect 200+ labeled images per new class
2. Add the class to `LenovoComponent` enum in `ComponentDetector.kt`
3. Re-train with `ml/train_detector.py`
4. Replace the `.tflite` file in assets

**Switching to OpenAI GPT-4o:**
Replace `rag/ai_service.py` GeminiService with:
```python
from openai import AsyncOpenAI
client = AsyncOpenAI(api_key=os.getenv("OPENAI_API_KEY"))
response = await client.chat.completions.create(
    model="gpt-4o",
    messages=[{
        "role": "user",
        "content": [
            {"type": "image_url", "image_url": {"url": f"data:image/jpeg;base64,{image_base64}"}},
            {"type": "text", "text": prompt}
        ]
    }],
    response_format={"type": "json_object"}
)
```

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `GEMINI_API_KEY` | Yes | Google AI Studio API key |
| `CHROMA_PERSIST_DIR` | No | ChromaDB storage path (default: `./vector_store/chroma_db`) |
| `REDIS_URL` | No | Redis for response caching (default: disabled) |

Get a Gemini API key free at: https://aistudio.google.com/app/apikey
