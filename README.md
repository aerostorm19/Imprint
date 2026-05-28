<div align="center">

# Imprint

**Brand memory for AI-generated content.**

Imprint remembers your brand so AI never forgets it.

[Overview](#overview) · [Architecture](#architecture) · [Tech Stack](#tech-stack) · [Getting Started](#getting-started) · [API Reference](#api-reference) · [ML Pipeline](#ml-pipeline) · [Contributing](#contributing)

</div>

---

## Overview

Every time a brand uses AI to create content, the model starts from zero. No memory of your colors, tone, style, or voice. The result is content that slowly stops looking and sounding like you.

**Imprint fixes this.**

Upload your brand assets once. Imprint builds a persistent memory of your brand across visual and linguistic dimensions. Every time you create new content, Imprint scores it against that memory and tells you exactly where it drifts and how to fix it.

```
Not a content generator.
Not a social media scheduler.
A brand memory and consistency scoring system.
```

### What It Does

- **Ingests** logos, ads, copy, and brand guidelines into a multi-modal embedding store
- **Builds** a persistent Brand Profile — visual centroid, color palette, tone profile, explicit rules
- **Scores** any new content against that memory across three dimensions: visual, linguistic, rules
- **Explains** exactly what drifted and provides concrete fix suggestions via Claude

### What It Does Not Do

- Does not generate content
- Does not fine-tune any models
- Does not replace Canva, Adobe, or any design tool
- Does not require any ML expertise to use

---

## Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        IMPRINT                              │
│                                                             │
│  ┌──────────┐    ┌──────────────┐    ┌──────────────────┐  │
│  │ Next.js  │───▶│   FastAPI    │───▶│  Ingestion       │  │
│  │ Frontend │    │   Backend    │    │  Pipeline        │  │
│  └──────────┘    └──────────────┘    └────────┬─────────┘  │
│                         │                     │            │
│                         │            ┌────────▼─────────┐  │
│                         │            │  CLIP (Visual)   │  │
│                  ┌──────▼──────┐     │  OAI (Text)      │  │
│                  │  Celery     │     │  Claude (Tone)    │  │
│                  │  Workers    │     │  KMeans (Color)   │  │
│                  └──────┬──────┘     └────────┬─────────┘  │
│                         │                     │            │
│              ┌──────────┴──────────┐          │            │
│              │                     │          │            │
│       ┌──────▼──────┐    ┌─────────▼───┐      │            │
│       │ PostgreSQL  │    │   Qdrant    │◀─────┘            │
│       │ (Metadata)  │    │ (Vectors)   │                   │
│       └─────────────┘    └─────────────┘                   │
└─────────────────────────────────────────────────────────────┘
```

### Brand Setup Flow

```
User Uploads Assets
        │
        ▼
┌───────────────────┐
│  Asset Ingestion  │
│  Pipeline         │
└─────────┬─────────┘
          │
    ┌─────┴──────┬──────────────┐
    ▼            ▼              ▼
┌────────┐  ┌─────────┐  ┌───────────┐
│ Image  │  │  Text   │  │Guidelines │
│  CLIP  │  │OAI Emb. │  │  Claude   │
└────┬───┘  └────┬────┘  └─────┬─────┘
     │            │             │
     └─────────────┴─────────────┘
                  │
                  ▼
     ┌────────────────────────┐
     │  Qdrant Vector Store   │
     └────────────┬───────────┘
                  │
                  ▼
     ┌────────────────────────┐
     │  Brand Profile Builder │
     │  Visual + Text Centroid│
     │  Color Palette         │
     │  Tone Profile          │
     │  Explicit Rules        │
     └────────────┬───────────┘
                  │
                  ▼
     ┌────────────────────────┐
     │  PostgreSQL            │
     │  Brand Profile Stored  │
     └────────────────────────┘
```

### Scoring Flow

```
New Content Uploaded
        │
        ▼
┌────────────────────┐
│  Same Ingestion    │
│  Pipeline Runs     │
└──────────┬─────────┘
           │
     ┌─────┴─────┐
     ▼           ▼
┌─────────┐ ┌──────────┐
│ Visual  │ │   Text   │
│Embedding│ │Embedding │
└────┬────┘ └────┬─────┘
     │            │
     └─────┬──────┘
           ▼
┌──────────────────────────┐
│  Consistency Scoring     │
│  Engine                  │
│  ├─ Cosine similarity    │
│  ├─ Color palette diff   │
│  └─ Rules compliance     │
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────────┐
│  Claude Reasoning Layer  │
│  Explanations + Fixes    │
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────────┐
│  Score Output            │
│  Overall:  71%           │
│  Visual:   84%  ✓        │
│  Tone:     58%  ✗        │
│  Rules:    90%  ✓        │
└──────────────────────────┘
```

---

## Tech Stack

### Frontend

| Technology | Purpose |
|---|---|
| Next.js 14 (App Router) | Framework |
| TypeScript | Language |
| Tailwind CSS | Styling |
| shadcn/ui | Component library |
| Framer Motion | Animations |
| Recharts | Radar chart, trend lines |
| react-dropzone | File upload |
| TanStack Query | Server state management |
| Zustand | Client state management |
| Clerk | Authentication |
| Lucide React | Icons |
| Geist | Typography |

### Backend

| Technology | Purpose |
|---|---|
| FastAPI (Python 3.11) | API framework |
| Celery + Redis | Async task queue |
| SQLAlchemy + Alembic | ORM + migrations |
| Pydantic v2 | Schema validation |
| python-jose | JWT auth middleware |
| Uvicorn | ASGI server |

### Databases

| Database | Purpose |
|---|---|
| PostgreSQL 15 | Structured data, brand profiles, scores |
| Qdrant | Vector embeddings (visual + text) |
| Redis 7 | Task queue, caching |
| Supabase Storage | File storage (S3-compatible) |

### AI / ML

| Model / Library | Purpose |
|---|---|
| CLIP ViT-B/32 (HuggingFace) | Visual embeddings (512-dim) |
| OpenAI `text-embedding-3-small` | Text embeddings (1536-dim) |
| Claude `claude-sonnet-4-20250514` | Tone analysis + explanation generation |
| scikit-learn KMeans | Color palette extraction |
| Pillow + OpenCV | Image preprocessing |
| spaCy + NLTK | Text preprocessing |
| NumPy | Cosine similarity computation |

### Infrastructure

| Service | Purpose |
|---|---|
| Vercel | Frontend hosting |
| Railway | Backend + workers + Redis |
| Qdrant Cloud | Vector database (free tier) |
| Docker + docker-compose | Local development |
| GitHub Actions | CI/CD |

---

## Getting Started

### Prerequisites

- Node.js 18+
- Python 3.11+
- Docker + Docker Compose
- Git

### API Keys Required

- Anthropic API key — [console.anthropic.com](https://console.anthropic.com)
- OpenAI API key — [platform.openai.com](https://platform.openai.com) (embeddings only)
- Clerk account — [clerk.com](https://clerk.com)
- Supabase project — [supabase.com](https://supabase.com)
- Qdrant Cloud cluster — [cloud.qdrant.io](https://cloud.qdrant.io)

### 1. Clone the Repository

```bash
git clone https://github.com/yourname/imprint.git
cd imprint
```

### 2. Start Infrastructure (Docker)

```bash
docker-compose up -d
```

This starts PostgreSQL, Redis, and Qdrant locally.

Verify services are running:
```bash
docker-compose ps
```

Ports:
- PostgreSQL: `5432`
- Redis: `6379`
- Qdrant: `6333` (HTTP), `6334` (gRPC)
- Qdrant Dashboard: `http://localhost:6333/dashboard`

### 3. Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy environment file
cp ../.env.example .env
# Fill in all values in .env

# Run database migrations
alembic upgrade head

# Start FastAPI server
uvicorn app.main:app --reload --port 8000

# In a separate terminal — start Celery worker
celery -A app.workers.celery_app worker --loglevel=info
```

Backend available at: `http://localhost:8000`

API docs (auto-generated): `http://localhost:8000/docs`

### 4. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Copy environment file
cp .env.example .env.local
# Fill in all values in .env.local

# Start development server
npm run dev
```

Frontend available at: `http://localhost:3000`

### 5. Environment Variables

**Backend** (`.env`):
```env
DATABASE_URL=postgresql://postgres:password@localhost:5432/imprint
REDIS_URL=redis://localhost:6379
QDRANT_URL=http://localhost:6333
QDRANT_API_KEY=                        # leave empty for local
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_SERVICE_KEY=eyJ...
CLERK_SECRET_KEY=sk_test_...
SECRET_KEY=your-random-secret-string
ENVIRONMENT=development
```

**Frontend** (`.env.local`):
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
```

---

## Project Structure

```
imprint/
├── frontend/                     Next.js application
│   ├── app/
│   │   ├── (auth)/               Sign in / sign up pages
│   │   ├── (dashboard)/          All authenticated pages
│   │   │   ├── page.tsx          Brand workspaces list
│   │   │   └── brands/
│   │   │       ├── new/          Create brand workspace
│   │   │       └── [brandId]/    Brand dashboard + scoring
│   │   └── api/upload/           Presigned URL generation
│   ├── components/
│   │   ├── brand/                Brand profile components
│   │   ├── scoring/              Score result components
│   │   └── layout/               Shell components
│   ├── hooks/                    useBrand, useScore, usePolling
│   ├── store/                    Zustand stores
│   └── types/                    TypeScript type definitions
│
├── backend/                      FastAPI application
│   └── app/
│       ├── api/v1/               REST endpoints
│       ├── models/               SQLAlchemy models
│       ├── schemas/              Pydantic schemas
│       ├── services/             Business logic layer
│       ├── ml/
│       │   ├── pipeline/         Ingestion orchestration
│       │   ├── embeddings/       CLIP + OAI encoders
│       │   ├── scoring/          Similarity engines
│       │   └── intelligence/     Claude prompt wrappers
│       └── workers/              Celery async workers
│
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## API Reference

**Base URL:** `https://api.useimprint.ai/v1`

**Authentication:** `Authorization: Bearer <clerk_jwt>`

All scoring and ingestion operations are async. The API returns a `job_id` immediately. Poll `GET /jobs/:jobId` for status.

### Brands

```
POST   /brands                      Create brand workspace
GET    /brands                      List all brands
GET    /brands/:id                  Get brand with profile
DELETE /brands/:id                  Delete brand
```

### Assets

```
POST   /brands/:id/assets           Upload brand asset
GET    /brands/:id/assets           List assets
DELETE /brands/:id/assets/:assetId  Delete asset
```

### Profile

```
GET    /brands/:id/profile          Get generated brand profile
```

### Scoring

```
POST   /brands/:id/score            Score new content (returns job_id)
GET    /jobs/:jobId                 Poll job status
GET    /brands/:id/scores           Score history
GET    /brands/:id/scores/:scoreId  Full score with explanations
```

### Feedback

```
POST   /brands/:id/scores/:scoreId/feedback   Submit score feedback
```

### Job Status

```
queued → processing → complete
                   ↘ failed
```

Poll every 2 seconds. `complete` response includes full score object.

### Example Score Response

```json
{
  "id": "uuid",
  "brand_id": "uuid",
  "overall_score": 71.4,
  "visual_score": 84.2,
  "linguistic_score": 58.1,
  "rules_score": 90.0,
  "explanation": {
    "overall_assessment": "This ad is visually strong but the copy tone drifts significantly from your brand voice.",
    "issues": [
      {
        "dimension": "linguistic",
        "issue": "Copy uses formal language — 'Discover our solutions' — while your brand voice is consistently direct and informal.",
        "fix": "Replace with 'Try it free' or 'Get started today' — your typical CTA pattern.",
        "severity": "high"
      }
    ],
    "priority_fixes": [
      "Rewrite CTA to match brand voice",
      "Reduce copy length — your ads average 12 words, this has 34"
    ]
  }
}
```

---

## ML Pipeline

### Visual Embedding (CLIP ViT-B/32)

```python
# Input: PIL Image
# Output: 512-dimensional float vector

image = preprocess(image).unsqueeze(0)
with torch.no_grad():
    embedding = clip_model.encode_image(image)
embedding = embedding / embedding.norm(dim=-1, keepdim=True)  # L2 normalize
```

### Text Embedding (OpenAI)

```python
# Input: string
# Output: 1536-dimensional float vector

response = openai_client.embeddings.create(
    model="text-embedding-3-small",
    input=text
)
embedding = response.data[0].embedding
```

### Color Extraction (KMeans in LAB)

```python
# Convert image to LAB colorspace, cluster pixels
pixels_lab = rgb2lab(image_array.reshape(-1, 3))
kmeans = KMeans(n_clusters=5, n_init=10)
kmeans.fit(pixels_lab)

# Cluster centroids = dominant colors
# Cluster sizes / total = weights
```

### Cosine Similarity (Scoring)

```python
def cosine_similarity(a: np.ndarray, b: np.ndarray) -> float:
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

# Range: -1 to 1 (normalize to 0-100 for display)
```

### Composite Score

```python
def composite_score(visual, linguistic, rules, weights):
    alpha = weights.get("alpha", 0.4)
    beta  = weights.get("beta",  0.4)
    gamma = weights.get("gamma", 0.2)
    return alpha * visual + beta * linguistic + gamma * rules
```

---

## Algorithms Reference

| Algorithm | Used For | Why |
|---|---|---|
| Cosine Similarity | Embedding comparison | Measures semantic direction, not magnitude |
| KMeans Clustering | Color extraction | Fast, unsupervised, works on pixel arrays |
| Centroid Computation | Brand memory aggregation | Simple valid representation of embedding space |
| Delta-E (CIELAB) | Color palette comparison | Perceptually uniform color distance |
| CLIP Zero-Shot | Style tag classification | No training data required |
| Jaccard Similarity | Style tag overlap | Simple set similarity for categorical data |

---

## Key Research

| Paper | Relevance |
|---|---|
| [CLIP — Radford et al. 2021](https://arxiv.org/abs/2103.00020) | Visual embedding model used in the pipeline |
| [Attention Is All You Need — Vaswani et al. 2017](https://arxiv.org/abs/1706.03762) | Transformer foundation for all models in stack |
| [Sentence-BERT — Reimers & Gurevych 2019](https://arxiv.org/abs/1908.10084) | Why dedicated embedding models beat raw LLM outputs |
| [FAISS — Johnson et al. 2017](https://arxiv.org/abs/1702.08734) | Vector similarity search at scale |
| [DINOv2 — Caron et al. 2021](https://arxiv.org/abs/2104.14294) | Potential upgrade path for visual encoder |
| [RAG — Lewis et al. 2020](https://arxiv.org/abs/2005.11401) | Architecture pattern behind brand profile retrieval |
| [Constitutional AI — Bai et al. 2022](https://arxiv.org/abs/2212.08073) | Claude behavior and prompting reliability |

---

## Development

### Running Tests

```bash
cd backend

# All tests
pytest

# Specific module
pytest tests/test_ingestion.py -v
pytest tests/test_scoring.py -v
pytest tests/test_api.py -v
```

### Database Migrations

```bash
cd backend

# Create new migration
alembic revision --autogenerate -m "description"

# Apply migrations
alembic upgrade head

# Rollback one step
alembic downgrade -1
```

### Resetting Local State

```bash
# Stop all containers and remove volumes
docker-compose down -v

# Restart fresh
docker-compose up -d

# Re-run migrations
cd backend && alembic upgrade head
```

### Code Quality

```bash
# Backend
cd backend
black app/           # formatting
ruff app/            # linting
mypy app/            # type checking

# Frontend
cd frontend
npm run lint
npm run type-check
```

---

## Deployment

### Frontend (Vercel)

```bash
# Install Vercel CLI
npm i -g vercel

cd frontend
vercel --prod
```

Set environment variables in Vercel dashboard under Project Settings.

### Backend (Railway)

1. Create a new Railway project
2. Add a service from GitHub repo (point to `/backend`)
3. Add PostgreSQL and Redis plugins
4. Set all environment variables
5. Railway auto-detects the `Dockerfile` and deploys

For the Celery worker, add a second service from the same repo with start command:
```
celery -A app.workers.celery_app worker --loglevel=info
```

### Vector Database (Qdrant Cloud)

1. Create a free cluster at [cloud.qdrant.io](https://cloud.qdrant.io)
2. Copy the cluster URL and API key
3. Set `QDRANT_URL` and `QDRANT_API_KEY` in backend env

---

## Contributing

### Branch Structure

```
main          production-ready code
dev           active development
feature/*     individual features
fix/*         bug fixes
```

### Commit Convention

```
feat: add visual scoring module
fix: correct cosine similarity normalization
docs: update API reference
refactor: extract Claude prompts to constants
test: add ingestion pipeline tests
```

### Pull Request Checklist

- Tests pass (`pytest`)
- Types pass (`mypy`, `tsc`)
- Linting passes (`ruff`, `eslint`)
- New features have tests
- API changes documented

---

## Roadmap

### V1 — Brand Memory Core (current)
- [x] Asset ingestion pipeline (CLIP + text embeddings)
- [x] Brand profile construction
- [x] Consistency scoring engine
- [x] Claude explanation generation
- [x] Score history

### V2 — Intelligence Layer
- [ ] Campaign performance weighting
- [ ] Consistency trend over time
- [ ] Multi-user brand workspaces
- [ ] Website URL scraping for auto-ingestion

### V3 — Platform Integrations
- [ ] Figma plugin (score designs in-context)
- [ ] Meta Ads integration
- [ ] Canva integration
- [ ] Slack notifications for low-scoring content

---

## License

MIT

---

<div align="center">

Built with the Anthropic API, OpenAI Embeddings, and CLIP.

*Imprint — Your brand. Every time.*

</div>
