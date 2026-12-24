# Hi, I'm Mohamad Yamen Abdullah 👋

**Junior AI Automation Developer** (self-taught) based in **Stuttgart, Germany** (German citizen · `DE C2` · `EN B2` · `AR Native`).

Trained chef (IHK) turned AI automation developer. No university degree: I learn through courses, certifications and my own projects. I build **AI agents, RAG pipelines and automations** with **n8n**, **Python**, **local Ollama** and cloud LLMs, with a focus on DSGVO and Human-in-the-Loop.

🎯 **Looking for my first full-time junior role** in AI automation or workflow engineering (Stuttgart or remote).

---

### 🚀 Featured Projects

*Portfolio projects built and tested on my own machine (RTX 4070). None of them run in production yet.*

- **[🔎 Lead Enrichment: n8n + local LLM + Supabase](https://github.com/yamenabd54-droid/lead-enrichment)** *(newest)*  
  n8n pipeline that reads a company website, lets a local LLM (Ollama) score it as a lead with a fixed rubric, and saves the result in Supabase without duplicates:
  - Deterministic JSON output (`temperature 0`), upsert on conflict, separate error branch
  - Documents the 5 bugs I hit and how I fixed them

- **[🛡️ DSGVO Shield: PII-redacting proxy for n8n & local Ollama](https://github.com/yamenabd54-droid/dsgvo-ai-firewall)** *(largest project)*  
  Zero-dependency Python proxy (`POST /v1/guard/execute`) for `n8n` & AI Agents:
  - Auto-redacts German **IBAN, Email, Phone & Steuer-ID** and forces sensitive payloads onto **Local Ollama**
  - Risk-based **Human-in-the-Loop** approval gate (`Assigned Reviewer` vs. `Actual Actor` + `Delegated` flag)
  - Cryptographic **SHA-256 Audit Chain** with real-time tamper detection & 1-click JSON audit report export

- **[KORTEX Agent Studio](https://github.com/yamenabd54-droid/kortex-agent-studio)**  
  Local DSGVO-minded AI agent studio (`Build → Preview → Evaluate → Monitor`) in Python + Ollama featuring:
  - Bilingual **DE/EN** policy & workflow grounding (RAG with exact section/page citations)
  - **Human-in-the-Loop** `Yes/No` approval gates with `Assigned Reviewer` vs. `Actual Actor` (`Delegated=True/False`) tracking
  - Persistent JSONL/JSON **Audit Log** export & a small automated evaluation suite

- **[KORTEX AI Concierge (`n8n` + Gemini + Local Ollama)](https://github.com/yamenabd54-droid/kortex-ai-concierge)**  
  Multilingual (**DE / EN / AR**) AI booking & guest concierge agent built on self-hosted **n8n**:
  - Telegram & Website Chat webhooks, Google Sheets knowledge base & lead logging, Google Calendar availability/booking
  - Local **Ollama** (`qwen2.5:7b`) offline DSGVO companion workflow + reproducible Python workflow generator (`gen_concierge.py`) & automated `unittest` suite

- **[Booking engine without double bookings (`PostgreSQL` + `n8n` + `Gotenberg PDF`)](https://github.com/yamenabd54-droid/enterprise-booking-engine)**  
  Rental & hospitality booking blueprint:
  - Hard DB-level overlap lock via PostgreSQL `btree_gist` (`EXCLUDE USING gist`) + JSONB audit log
  - Docker Compose (`Postgres 16` + `Gotenberg 8` + `n8n`), XSS-safe HTML-to-PDF generator & unit tests

- **[KORTEX Media Studio (side project: `Python` + `FFmpeg` + ElevenLabs requests)](https://github.com/yamenabd54-droid/ai-media-pipeline-studio)**  
  Prepares scripts, subtitles and FFmpeg commands for 9:16 short videos:
  - Multilingual **DE / EN / AR** storyboard generator, ElevenLabs Multilingual v2 TTS payload, Whisper `.SRT` export, GPU `h264_nvenc` commands & live HTML5 Canvas preview

---

### 🛠 Core Stack

- **AI & Agents:** `Ollama (Local DSGVO)`, `OpenAI`, `Claude`, `Gemini`, `RAG`, `Tool Calling`, `Microsoft Copilot Studio`
- **Automation & Integration:** `n8n`, `Make`, `REST APIs`, `Webhooks`, `WhatsApp / Telegram Bots`, `Gotenberg PDF`
- **Backend & Data:** `Python`, `FastAPI`, `TypeScript / Node.js`, `PostgreSQL`, `Docker`, `Git`
- **Automated AI Media Pipelines:** `FFmpeg (NVENC)`, `Whisper`, `ElevenLabs`, `HTML5 Canvas 2D Animation`

---

### 📫 Links & Contact

- 🌐 **Portfolio:** https://kortex-labs.netlify.app/
- 💼 **LinkedIn:** https://www.linkedin.com/in/mohamad-yamen-abdullah
- 📧 **Email:** `yamenabd54@gmail.com`
- 📍 **Location:** `Stuttgart, Germany` (open to junior roles, Stuttgart or remote)
