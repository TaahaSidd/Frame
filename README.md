# Frame

**Deterministic short-form video production pipeline for Instagram Reels.**

Frame automates the repetitive post-production workflow for short-form clipping—combining structured AI caption synthesis, template-locked FFmpeg rendering, automated quality control (QC), and a human-in-the-loop review queue into a single local production studio.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     React + TypeScript Dashboard                │
│         (Imports · Campaigns · Side-by-Side Review · Queue)     │
└───────────────────────────────┬─────────────────────────────────┘
                                │ REST API (OpenAPI / Swagger)
┌───────────────────────────────▼─────────────────────────────────┐
│                  Java 21 + Spring Boot Backend                  │
│      (State Machine · Async Job Worker · Validation · QC)       │
└───────┬───────────────────────┬───────────────────────┬─────────┘
        │                       │                       │
┌───────▼───────┐       ┌───────▼───────┐       ┌───────▼───────┐
│  Gemini API   │       │FFmpeg/FFprobe │       │  PostgreSQL   │
│(Caption & OCR)│       │(Render & QC)  │       │(Metadata/Jobs)│
└───────────────┘       └───────┬───────┘       └───────────────┘
                                │
                        ┌───────▼───────┐
                        │ Local Storage │
                        │(Assets/Videos)│
                        └───────────────┘

```

### Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | React, TypeScript, Tailwind CSS |
| **Backend** | Java 21, Spring Boot, Spring Data JPA |
| **Video Engine** | FFmpeg, FFprobe |
| **AI Engine** | Google Gemini API (Structured Outputs + Vision OCR) |
| **Database** | PostgreSQL |
| **API Docs** | OpenAPI / Swagger |
| **Build Tools** | Maven, npm |

---

## Core Features (v1.0 MVP)

* **Multi-Campaign Management:** Reusable campaign profiles with custom logos, prompt rules, required keywords, and active/inactive toggles built on a shared layout template.
* **Structured AI Caption Pipeline:** Extracts text from manual notes or caption screenshots and generates hooks, rewritten captions, hashtags, CTAs, and source attributions via strict JSON schemas with anti-hallucination guardrails.
* **Template-Locked Video Rendering:** Deterministic FFmpeg filtergraphs that composite source footage onto a `1080 × 1920` (9:16) canvas at 30 FPS without stretching or cropping out required credits.
* **Automated Quality Control Gate:** Pre-review `ffprobe` and `blackdetect` verification checking resolution, aspect ratio, H.264/AAC stream integrity, layout safe zones, and black-frame artifacts.
* **Human-in-the-Loop Review Studio:** Side-by-side original vs. rendered video playback, caption diff editor, campaign switching, re-rendering, and explicit approval state transitions.
* **Auditable File & Job Lifecycle:** Immutable source storage, UUID-tracked database entities, and full job execution logs.

---

## Content Lifecycle

```text
IMPORTED ──▶ PROCESSING ──▶ AI_READY ──▶ RENDERING ──▶ REVIEW_PENDING
                                                             │
                                              ┌──────────────┴──────────────┐
                                              ▼                             ▼
                                          APPROVED                      REJECTED
                                              │
                                              ▼
                                          PUBLISHED (v2.0)

```

---

## Video Production Standards

| Parameter | Default Specification |
| --- | --- |
| **Canvas** | `1080 × 1920 px` (9:16 Portrait) |
| **Container / Codec** | MP4 / H.264 (`yuv420p`, Progressive) |
| **Bitrate** | VBR, Target `8–12 Mbps` (Max `25 Mbps`) |
| **Frame Rate** | `30 FPS` |
| **Audio** | AAC, `48 kHz`, `128 kbps` |

---

## Project Structure

```text
frame/
├── backend/                  # Java 21 + Spring Boot API & FFmpeg worker
├── frontend/                 # React + TypeScript + Tailwind dashboard
├── storage/
│   ├── imports/              # Immutable raw source uploads
│   ├── processed/            # Rendered outputs awaiting review
│   ├── approved/             # QC-passed & operator-approved reels
│   ├── published/            # Archived post-publication reels
│   └── rejected/             # Rejected renders kept for audit
├── assets/
│   ├── logos/                # Campaign PNG/SVG logo assets
│   ├── fonts/                # Embedded .ttf / .otf typography
│   └── templates/            # Template reference overlays
├── config/
│   └── application.yml       # Render parameters, paths & limits
└── logs/                     # Application & FFmpeg execution logs

```

---

## Local Setup

### Prerequisites

* **Java 21+** & **Maven 3.9+**
* **Node.js 20+** & **npm**
* **PostgreSQL 15+**
* **FFmpeg & FFprobe** installed and available on system `PATH`
* **Google Gemini API Key**

### 1. Clone the Repository

```bash
git clone [https://github.com/](https://github.com/)<your-username>/frame.git
cd frame

```

### 2. Configure Environment Variables

Create a `.env` file in the root (or `backend/`) directory—never commit secrets to Git:

```env
DB_URL=jdbc:postgresql://localhost:5432/frame_db
DB_USERNAME=postgres
DB_PASSWORD=your_postgres_password

GEMINI_API_KEY=your_gemini_api_key
FRAME_STORAGE_ROOT=./storage
FRAME_ASSETS_ROOT=./assets

```

### 3. Run the Backend

```bash
cd backend
mvn clean spring-boot:run

```

API documentation will be available at `http://localhost:8080/swagger-ui.html`.

### 4. Run the Frontend

```bash
cd frontend
npm install
npm run dev

```

Open `http://localhost:5173` in your browser.

---

## Design Tokens

| Token | Hex | Usage |
| --- | --- | --- |
| **Canvas Base** | `#020402` | Primary dark studio background |
| **Soft Linen** | `#F1F2EB` | Primary foreground text & borders |
| **Pure Red** | `#EF2917` | Primary brand actions (`Approve`, `Render`, live status) |
| **Navy Electric** | `#390099` | AI processing badges & secondary accents |

---

## Roadmap

* [x] **v1.0 Architecture & PRD** — System design, database schema, QC rules, and UI tokens
* [ ] **v1.0 Core Pipeline** — Local ingestion, Gemini structured captions, FFmpeg template rendering, and Review UI
* [ ] **v2.0 Automation** — Batch queue processing, authorized URL ingestion, Instagram Graph API publishing, and scheduled posting (`Asia/Kolkata`)
