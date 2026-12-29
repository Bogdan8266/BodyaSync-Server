<div align="center">

# BodyaSync-Server

![Status](https://img.shields.io/badge/STATUS-OPERATIONAL-green?style=for-the-badge&logo=server)
![Python](https://img.shields.io/badge/CORE-PYTHON_3.10+-yellow?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FRAMEWORK-FASTAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Telegram](https://img.shields.io/badge/MODULE-TELEGRAM_USERBOT-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)
![AI](https://img.shields.io/badge/AI-OLLAMA_%2B_HUGGINGFACE-purple?style=for-the-badge&logo=openai)

<p>
A lightweight, high-performance Python/FastAPI media processing backend designed for the BodyaSync self-hosted ecosystem.
</p>

</div>

---

## Overview & Ecosystem Architecture

**BodyaSync-Server** serves as the core backend for the BodyaSync media platform. It powers the Jetpack Compose Android client ([BodyaSync-Compose](https://github.com/Bogdan8266/BodyaSync-Compose)) and integrates directly with the custom Telegram Android fork ([BodyaGram](https://github.com/Bogdan8266/BodyaGram)), replacing the deprecated Flutter client ([BodyaSync-Gallery](https://github.com/Bogdan8266/BodyaSync-Gallery)).

Engineered for efficiency on low-end hardware (such as single-board computers or legacy home servers), the service offloads storage, media transcoding, and metadata indexing from mobile devices to a centralized host.

---

## Core Features

### 1. In-Memory Thumbnail Caching
To minimize hard drive wear, power consumption, and acoustic noise, the server loads generated thumbnails and `metadata.json` directly into system RAM. Gallery browsing remains instantaneous without spinning up mechanical drives; physical disk reads occur only when full-resolution originals are requested.

### 2. Aggressive Media Compression
* **Images:** Automatically converted to WebP format at 70–75% quality, reducing preview sizes to approximately 5–10 KB.
* **Videos:** FFmpeg extracts static preview frames on ingestion.
* **Low-Bandwidth Optimization:** Allows smooth scrolling through large libraries (10,000+ items) even over constrained mobile connections.

### 3. Local AI Memories & Collages
* **Image Captioning:** Uses Gradio/HuggingFace models to analyze and describe photo contents.
* **Narrative Generation:** Integrates with a local **Ollama** instance to generate contextual memory descriptions (configured for Ukrainian or custom languages).
* **Automated Collages:** Extracts dominant color palettes to generate matching backgrounds and composites photo sets.

### 4. Direct Telegram Userbot Integration
Built on **Telethon**, the server acts as a direct upload relay. When triggered from BodyaGram or BodyaSync-Compose, the backend reads the requested original file from local storage and uploads it straight to the target Telegram chat—eliminating mobile data usage and local device storage overhead.

### 5. Streaming Optimization ("Fast Start")
Automatically relocates the `moov` atom to the beginning of MP4 containers via FFmpeg, enabling immediate video playback during HTTP streaming without full-file buffering.

---

## Prerequisites

### System Dependencies (Debian/Ubuntu)
FFmpeg and standard image processing libraries are required for media transcoding and frame extraction:

```bash
sudo apt update
sudo apt install ffmpeg libsm6 libxext6 -y
```

### Python Dependencies
Python 3.10 or higher is required. Install the dependencies using `requirements.txt`:

```bash
pip install -r requirements.txt
```

*(If `requirements.txt` is not present, see the dependency list below).*

---

## Configuration

Create a `.env` file in the project root directory to configure your Telegram API credentials (obtained from [my.telegram.org](https://my.telegram.org/apps)):

```ini
API_ID=123456
API_HASH=abcdef1234567890

# Optional network overrides (defaults shown)
# HOST=0.0.0.0
# PORT=8000
```

> **Security Note:** Ensure `.env` and any generated `.session` files are listed in `.gitignore` and never committed to version control.

---

## Deployment

Start the ASGI server using `uvicorn`:

```bash
# Production / Standard Launch
uvicorn server:app --host 0.0.0.0 --port 8000

# Development (with auto-reload)
uvicorn server:app --host 0.0.0.0 --port 8000 --reload
```

### Initialization Sequence
Upon startup, the server executes the following steps:
1. Authenticates the Telethon Userbot session (interactive terminal confirmation is required on the first run).
2. Scans the target storage directory (`/mnt/storage`).
3. Populates the in-memory thumbnail and metadata cache.
4. Begins listening for incoming client API requests.

---

## Dependencies (`requirements.txt`)

```text
fastapi
uvicorn
python-multipart
python-dotenv
Pillow
telethon
ffmpeg-python
hachoir
requests
gradio_client
pydantic
```

---

## Directory Structure

The application expects the following layout and will initialize missing subdirectories automatically:

```text
/
├── server.py               # Main FastAPI application and background workers
├── .env                    # Environment variables and API credentials
├── assets/                 # Static resources (fonts, collage frames)
└── /mnt/storage/           # Persistent media mount point
    ├── originals/          # Full-resolution photos and videos
    ├── thumbnails/         # Generated WebP previews
    ├── memories/           # AI-generated stories and collages
    ├── music/              # Background audio tracks for memories
    └── metadata.json       # Persistent media index
```

---

<div align="center">

*Optimized for low-power self-hosted hardware. Provided as-is without warranty.*

</div>
