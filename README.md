# 🎓 UCA — University Course Assistant (Automated RAG System)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?style=for-the-badge&logo=vercel)](https://uca-two.vercel.app/)
[![n8n](https://img.shields.io/badge/Automation-n8n-EA4B71?style=for-the-badge&logo=n8n)](https://n8n.io/)
[![Supabase](https://img.shields.io/badge/Vector%20Store-Supabase-3ECF8E?style=for-the-badge&logo=supabase)](https://supabase.com/)
[![Google Gemini](https://img.shields.io/badge/AI%20Model-Google%20Gemini-4285F4?style=for-the-badge&logo=google)](https://ai.google.dev/)

**UCA (University Course Assistant)** is an end-to-end automated **Retrieval-Augmented Generation (RAG)** system designed to transform static academic course materials into an interactive, zero-hallucination AI teaching assistant. 

Students can ask questions directly about their lectures and receive accurate, syllabus-grounded answers with citations, while instructors receive automated weekly analytics reports highlighting knowledge gaps and frequently asked unanswered questions.

🔗 **Live Application:** [https://uca-two.vercel.app/](https://uca-two.vercel.app/)

---

## 🏗️ System Architecture

The system operates across four seamlessly integrated pipelines orchestrated via **n8n**:

```text
┌───────────────────┐     ┌───────────────────────┐     ┌─────────────────────────┐
│   Google Drive    │────▶│  n8n Ingestion Flow   │────▶│  Supabase Vector Store  │
│ (Created/Updated) │     │ (Deduplicate & Chunk) │     │  (text-embedding-001)   │
└───────────────────┘     └───────────────────────┘     └────────────┬────────────┘
                                                                     │
┌───────────────────┐     ┌───────────────────────┐                  ▼
│  Vercel Frontend  │◀───▶│  n8n RAG AI Agent     │◀─────────────────┘
│ (HTML/CSS/JS UI)  │     │ (Gemini Chat + Memory)│
└───────────────────┘     └───────────┬───────────┘
                                      │ (If Unanswered)
                                      ▼
┌───────────────────┐     ┌───────────────────────┐     ┌─────────────────────────┐
│  Lecturer Email   │◀────│ n8n Weekly Analytics  │◀────│  Unanswered Logs Table  │
│     (Gmail)       │     │ (Gemini Summarizer)   │     │       (Supabase)        │
└───────────────────┘     └───────────────────────┘     └─────────────────────────┘
```

### 1. Automated Data Ingestion Pipeline
* **Real-Time Monitoring:** Listens to `Created` and `Updated` events in a designated Google Drive course folder using conditional expressions (`.isExecuted`) to extract the exact `File ID`.
* **Smart Deduplication:** Automatically deletes outdated vector chunks matching `metadata->>file_id` in Supabase before ingesting updated lecture files to prevent data conflicts.
* **Chunking & Embedding:** Extracts text from PDFs via `Default Data Loader`, splits content using `Recursive Character Text Splitter`, generates vector embeddings with `Google Gemini (text-embedding-001)`, and stores them in **Supabase (`pgvector`)** alongside page and file metadata.

### 2. Conversational RAG Agent
* **Student Privacy:** Hashes/pseudonymizes student identifiers via a `Pseudonymize Student ID` node prior to processing.
* **Context-Aware Memory:** Utilizes `Window Buffer Memory` to maintain multi-turn conversational context within a session.
* **Strict Syllabus Guardrails:** Powered by **Google Gemini Chat Model** and restricted to retrieve answers *exclusively* from the uploaded course materials via the `Supabase Search Tool`.
* **Knowledge Gap Detection:** When a student asks a question outside the syllabus or no relevant context is found, the agent invokes the `log_unanswered_question` tool to record the query in Supabase.

### 3. Automated Weekly Analytics & Reporting
* **Scheduled Execution:** Runs automatically every 7 days via a `Weekly Schedule Trigger`.
* **AI Clustering & Summarization:** Fetches logged unanswered questions, aggregates them, and uses **Google Gemini** to categorize recurring student pain points.
* **Automated Delivery:** Dispatches a formatted weekly insights report directly to the lecturer's inbox via **Gmail**.

### 4. Frontend & Cloud Infrastructure
* **Web Interface:** Lightweight, responsive chat interface built with **HTML5, CSS3, and Vanilla JavaScript**, deployed continuously to **Vercel** via GitHub.
* **Secure Tunneling:** Connects the cloud-hosted frontend to the self-hosted **n8n** instance using **ngrok** HTTPS webhooks.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Workflow Orchestration** | n8n (Self-hosted) |
| **LLM & Embeddings** | Google Gemini Chat Model & `text-embedding-001` |
| **Vector Database & Logs** | Supabase (`pgvector` & PostgreSQL) |
| **Document Storage** | Google Drive API |
| **Frontend Hosting** | HTML5 / CSS3 / JS hosted on Vercel |
| **Secure Tunneling** | ngrok |
| **Notifications** | Gmail API |

---

## 🚀 Setup & Installation

### Prerequisites
* An active **n8n** instance (Self-hosted or Cloud).
* A **Supabase** project with the `pgvector` extension enabled.
* A **Google Cloud / AI Studio** API key for Gemini, Drive, and Gmail integrations.
* **ngrok** (if running n8n locally) to expose the Chat Webhook URL.

### Quick Start
1. **Clone the Repository:**
   ```bash
   git clone https://github.com/eng-oliver/uca.git
   cd uca
   ```
2. **Configure Supabase:**
   * Create the `documents` vector table (dimension matching `text-embedding-001`) and the `unanswered_questions` log table.
3. **Import n8n Workflows:**
   * Import the workflow JSON files into your n8n workspace and link your Google Drive, Gemini, Supabase, and Gmail credentials.
4. **Connect Frontend to Webhook:**
   * Update the webhook endpoint URL inside `index.html` with your active n8n/ngrok Chat Webhook URL.
5. **Deploy to Vercel:**
   * Push changes to GitHub; Vercel automatically builds and deploys the static frontend (`Framework Preset: Other`).

---

## 👨‍💻 Author & Credits

* **Developer:** **Abdullah Ahmed Hussien**
* **Program:** Graduation Project — **Digital Egypt Pioneers Initiative (DEPI)** *(مبادرة رواد مصر الرقمية)*
* **Executed By:** **AMIT**

---

## 📄 License

This project was developed for educational and academic graduation purposes under the Digital Egypt Pioneers Initiative (DEPI).
