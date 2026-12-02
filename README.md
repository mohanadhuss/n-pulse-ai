# N-Pulse AI 🛰️

An AI-powered citizen-report intake and triage system — built with **n8n**, **OpenAI**, **Pinecone (RAG)**, **Supabase**, and **Google Workspace**.

Citizens report neighborhood issues (roads, water, electricity, waste, safety) through a simple web form. The system classifies each report with an AI agent grounded in a curated knowledge base, assigns a tracking ID, stores it, notifies the responsible employee, and lets staff update the report status through an authenticated portal.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📝 Report intake | Public n8n Form captures citizen details and an optional photo |
| 🧠 AI classification | AI Agent determines department, priority, and category using a RAG knowledge base |
| 🆔 Unique tracking ID | A `tracking_id` is generated for every report |
| ☁️ Storage | Supabase (rows + image storage) with a Google Sheets backup |
| 📧 Notifications | Confirmation email to the citizen + instant alert to the assigned employee |
| 👷 Employee portal | Secure JWT-authenticated webhook for updating report status |
| 📚 RAG knowledge base | 5 guidance documents + an ingestion workflow that indexes them into Pinecone |

---

## 🗂️ Project Structure

```
n-pulse-ai/
├── workflows/
│   ├── 01-citizen-report.json       # Intake + AI classification + storage + notification
│   ├── 02-scrm.json                 # SCRM: report updates from the employee portal
│   ├── 03-new-report-alert.json     # Employee alert for a new report
│   └── 04-knowledge-ingestion.json  # Indexes the knowledge base into Pinecone
├── knowledge-base/                  # RAG documents (Markdown)
│   ├── 01_roads_public_works.md
│   ├── 02_electricity_energy.md
│   ├── 03_water_wastewater.md
│   ├── 04_cleanliness_waste.md
│   └── 05_public_safety.md
└── docs/
    └── setup.md                     # Installation and configuration guide
```

---

## 🔄 End-to-End Flow

```
Citizen
  │  (web form)
  ▼
01 Citizen Report ──► AI Agent (RAG) ──► classification / priority
  │                                        │
  ├─► Supabase (reports + images)          │
  ├─► Google Sheets (backup)               │
  ├─► Confirmation email to citizen ◄──────┘
  └─► Webhook → 03 New Report Alert ──► employee notification
                                                │
                                                ▼
                                     Employee portal (JWT)
                                                │
                                                ▼
                                        02 SCRM (status update)
                                                │
                                                ├─► Supabase update
                                                ├─► Google Sheets update
                                                └─► Reply email to citizen
```

---

## ⚙️ Workflows

### 1️⃣ `01-citizen-report.json` — Report Intake
- **Trigger:** n8n Form (`N-Pulse AI – Neighborhood Issue Reporting Portal`)
- Validates input and generates a tracking ID
- AI Agent + OpenAI + Pinecone Vector Store + Embeddings
- Uploads the photo to Supabase Storage
- Saves to Supabase and Google Sheets, then sends a confirmation email

### 2️⃣ `02-scrm.json` — Report Updates (Employee Portal)
- **Endpoint:** `POST /webhook/employee-report-update`
- Authenticates with a Supabase JWT in the `Authorization` header
- Verifies department ownership and validates status/reply values
- Response codes: `200 / 400 / 401 / 403 / 404`
- Sends a reply email to the citizen and updates the Sheets backup

### 3️⃣ `03-new-report-alert.json` — Employee Notification
- **Endpoint:** `POST /webhook/new-report`
- Looks up the responsible employee in Supabase
- Sends a formatted RTL HTML email with the report details
- Calls a Launcher service protected by `X-Launcher-Token`

### 4️⃣ `04-knowledge-ingestion.json` — Knowledge Ingestion
- Reads files from Google Drive → extracts text → splits with a recursive splitter
- OpenAI Embeddings → upserts into Pinecone

---

## 🚀 Quick Start

1. Install n8n (locally or on a server).
2. Import a JSON file from `workflows/` via **Import from File**.
3. Create the required credentials (OpenAI, Pinecone, Supabase, Google, Gmail).
4. Replace the placeholders in each workflow with your own values.
5. Run `04` once to index the knowledge base, then activate `01`, `02`, and `03`.

Full details in [`docs/setup.md`](docs/setup.md).

---

## 🔐 Security Note

All sensitive values in this repository are **replaced with placeholders** (Supabase URLs, keys, tokens, Sheets/Drive IDs).
Never commit real credentials to Git — keep them in n8n Credentials or environment variables.

Placeholders used:

| Placeholder | Purpose |
|---|---|
| `YOUR-PROJECT.supabase.co` | Supabase project URL |
| `YOUR_SUPABASE_PUBLISHABLE_KEY` | Supabase publishable key |
| `YOUR_LAUNCHER_TOKEN` | Launcher service token |
| `YOUR-TUNNEL.trycloudflare.com` | Public tunnel URL for the local launcher |
| `YOUR_GOOGLE_SHEET_ID` | Google Sheet ID |
| `YOUR_DRIVE_FOLDER_ID` | Google Drive folder ID |
| `YOUR-PORTAL.github.io` | Employee portal origin (CORS) |

---

## 🧰 Tech Stack

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT-412991?logo=openai&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-vector%20DB-000000)
![Supabase](https://img.shields.io/badge/Supabase-database%20%26%20storage-3ECF8E?logo=supabase&logoColor=white)
![Google](https://img.shields.io/badge/Google-Sheets%20%7C%20Gmail%20%7C%20Drive-4285F4?logo=google&logoColor=white)

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
