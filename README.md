# Hi, I'm Mohamad Yamen Abdullah 👋

**Junior AI Automation Developer** (self-taught) based in **Stuttgart, Germany** (German citizen · `DE C2` · `EN B2` · `AR Native`).

Trained chef (IHK) turned AI automation developer. No university degree: I learn through courses, certifications and my own projects. I build **AI agents, RAG pipelines and automations** with **n8n**, **Python**, **local Ollama** and cloud LLMs, with a focus on DSGVO and Human-in-the-Loop.

🎯 **Looking for my first full-time junior role** in AI automation or workflow engineering (Stuttgart or remote).

---

### 🚀 Featured Projects

*Portfolio projects built and tested on my own machine (RTX 4070).*

- **[🛡️ DSGVO Shield — Enterprise AI Firewall & EU AI Act Governance](https://github.com/yamenabd54-droid/dsgvo-ai-firewall)** *(Flagship)*  
  Zero-dependency Python Firewall Proxy (`POST /v1/guard/execute`) for `n8n` & AI Agents:
  - Auto-redacts German **IBAN, Email, Phone & Steuer-ID** and forces sensitive payloads onto **Local Ollama**
  - Risk-based **Human-in-the-Loop** approval gate (`Assigned Reviewer` vs. `Actual Actor` + `Delegated` flag)
  - Cryptographic **SHA-256 Audit Chain** with real-time tamper detection & 1-click **EU AI Act Compliance Report** export

- **[ULTRON Enterprise Agent Studio](https://github.com/yamenabd54-droid/ultron-enterprise-agent-studio)**  
  Local DSGVO-first Enterprise AI Agent Studio (`Build → Preview → Evaluate → Monitor`) in Python + Ollama featuring:
  - Bilingual **DE/EN** policy & workflow grounding (RAG with exact section/page citations)
  - **Human-in-the-Loop** `Yes/No` approval gates with `Assigned Reviewer` vs. `Actual Actor` (`Delegated=True/False`) tracking
  - Persistent JSONL/JSON **Audit Log** export & isolated `6/6` automated evaluation suite

- **[ULTRON AI Concierge Pro (`n8n` + Gemini + Local Ollama)](https://github.com/yamenabd54-droid/ultron-ai-concierge)**  
  Multilingual (**DE / EN / AR**) AI booking & guest concierge agent built on self-hosted **n8n**:
  - Telegram & Website Chat webhooks, Google Sheets knowledge base & lead logging, Google Calendar availability/booking
  - Local **Ollama** (`qwen2.5:7b`) offline DSGVO companion workflow + reproducible Python workflow generator (`gen_concierge.py`) & automated `unittest` suite

- **[Enterprise Zero-Double-Booking Engine (`PostgreSQL` + `n8n` + `Gotenberg PDF`)](https://github.com/yamenabd54-droid/enterprise-booking-engine)**  
  DSGVO-ready rental & property-management booking blueprint:
  - Hard DB-level overlap lock via PostgreSQL `btree_gist` (`EXCLUDE USING gist`) + JSONB audit log
  - Docker Compose (`Postgres 16` + `Gotenberg 8` + `n8n`), XSS-safe HTML-to-PDF generator & unit tests

- **[ULTRON AI Media & Voice Studio (`Python` + `ElevenLabs` + `Whisper` + `FFmpeg NVENC`)](https://github.com/yamenabd54-droid/ai-media-pipeline-studio)**  
  Automated 9:16 short-form video & voiceover pipeline studio (100% faceless, zero external dependencies):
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
