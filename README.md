# Loan Compliance

> Enterprise-grade GenAI compliance platform for loan disbursement teams. Combines OCR, document intelligence, face verification, RAG-powered policy retrieval, and LLM-based compliance reasoning — with a human reviewer in the loop.

GenAI features (chatbot, natural-language search, OCR/identity/compliance summaries, policy semantic search, executive summary, PDF report generation) are powered exclusively by **OpenAI GPT-4o**.

---

## What it does

When a Loan Disbursement Officer is about to disburse a loan, this platform:

1. Ingests the loan application + uploaded customer documents (PAN, Aadhaar, selfie, income proof, bank statement, sanction letter, …).
2. **OCRs** every document and extracts structured fields (name, DOB, PAN, address, income, expiry…).
3. **Cross-verifies** loan-form data against OCR data using fuzzy matching, flagging High/Medium/Low severity mismatches.
4. **Face-matches** the customer's selfie against the photo in the ID document.
5. **Retrieves** relevant policy clauses (KYC, AML, Credit, Disbursement, Document, Identity) from the FAISS vector store via RAG.
6. **Reasons** about compliance using a provider-agnostic GenAI engine (mock | OpenAI | Claude | Bedrock) that cites every retrieved clause.
7. **Returns** a structured JSON verdict — Compliant / Non-Compliant / Needs Review with risk level and recommended action.
8. **Routes** the case to a human reviewer who can approve, reject, escalate, or override the GenAI recommendation (override reason mandatory).
9. **Persists** every step in an immutable audit trail and exports a downloadable HTML / JSON compliance report.

---

## Architecture

┌─────────────────────────────────────────────────────────────────────┐
│                        React + Vite Frontend                         │
│   Login · Dashboard · Loans · NewLoan · LoanDetail (5 tabs)          │
│   Reviewer Queue · Policies · Audit Logs · Reports · Settings        │
└─────────────────────────────────────────────────────────────────────┘
                                  │ JWT Bearer
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       FastAPI Backend (REST)                         │
│  /auth  /loans  /documents  /compliance  /policies  /audit  /reports │
└──┬──────────┬──────────┬──────────┬──────────┬──────────┬──────────┘
   │          │          │          │          │          │
┌──▼──┐  ┌────▼────┐ ┌───▼───┐ ┌────▼────┐ ┌───▼────┐ ┌───▼─────┐
│ OCR │  │ Face    │ │ Valid │ │ RAG     │ │ Compl. │ │ Audit   │
│ Svc │  │ Match   │ │ -ation│ │ Engine  │ │ Engine │ │ Service │
│     │  │ Service │ │ (fuzz)│ │ (FAISS) │ │ (LLM)  │ │         │
└──┬──┘  └────┬────┘ └───┬───┘ └────┬────┘ └───┬────┘ └───┬─────┘
   │          │          │          │          │          │
┌──▼──────────▼──────────▼──────────▼──────────▼──────────▼─────┐
│      SQLite (demo) / PostgreSQL · FAISS Vector DB · Local FS  │
└───────────────────────────────────────────────────────────────┘
```

### Modules

| Module | Backend file | Notes |
|---|---|---|
| Auth + RBAC | `backend/app/services/auth_service.py`, `backend/app/dependencies.py` | JWT, bcrypt, 4 roles (Officer / Reviewer / Admin / Auditor) |
| Loan Intake | `backend/app/routes/loans.py` | Manual + JSON bulk import, full loan schema |
| Document Upload | `backend/app/routes/documents.py` | PAN, Aadhaar, Passport, DL, Voter ID, Selfie, Income, Bank, Sanction, Agreement, Mandate, Collateral |
| OCR | `backend/app/services/ocr_service.py` | OpenAI GPT-4o Vision only (`openai`) or offline demo data (`mock`). PDFs rasterised via PyMuPDF. Returns confidence, missing fields, low-confidence fields, readability score |
| Validation | `backend/app/services/validation_service.py` | Fuzzy name/address match (`fuzzywuzzy`), PAN, Aadhaar last-4, DOB, expiry, income consistency. Severity tiers |
| Face Match | `backend/app/services/face_match_service.py` | Pluggable: `mock` / `deepface` / `rekognition`. Deterministic mock for demo |
| RAG | `backend/app/services/rag_engine.py` | Sentence-Transformers + FAISS IndexFlatIP, cosine via L2 normalize |
| Compliance Reasoning | `backend/app/services/compliance_engine.py` | Pluggable LLM (`mock` / `openai` / `claude` / `bedrock`). Returns structured JSON verdict citing clauses |
| Audit Trail | `backend/app/services/audit_service.py`, `models/audit.py` | Immutable log of every action |
| Reports | `backend/app/routes/reports.py` | HTML + JSON exports |

---

## Setup

### Prerequisites

- **Python 3.10+** (3.11 recommended)
- **Node.js 18+**

### Backend

```bash
cd backend
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

-r requirements.txt
cp .env.example .env   # optional — defaults work for demo

python run.py
```

Backend runs at **http://localhost:8000**. Interactive docs: http://localhost:8000/api/docs

On first launch it auto-creates the SQLite DB, seeds 4 users, 5 loan applications, 5 policy documents (with text indexed into FAISS), sample documents for the first loan, and 5 compliance results.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at **http://localhost:5173** with `/api/*` proxied to the backend.

### Demo accounts (password: `demo@1234`)

| Role | Username | Permissions |
|---|---|---|
| Officer | `officer1` | Create loans, upload docs, run OCR, run compliance |
| Reviewer | `reviewer1` | All Officer perms + approve / reject / escalate / override |
| Admin | `admin1` | All Reviewer perms + manage policies |
| Auditor | `auditor1` | Read-only across the platform |

---

## Demo flow (5 minutes)

1. Login as **officer1**.
2. Open **Dashboard** — see KPIs and seeded compliance trends.
3. Open **Loan Applications** → click any loan → explore the 5 tabs:
   - **Overview** – customer / loan / compliance summary
   - **Documents & OCR** – uploaded docs with extracted fields, confidence bars
   - **Identity Verification** – face match score, status, reasoning
   - **Compliance Analysis** – grouped GenAI-cited checks by category, retrieved RAG clauses
   - **Audit Trail** – every action recorded
4. Click **+ New Compliance Check** → fill in the form → upload documents → **Run OCR on All** → **Generate Compliance Analysis**.
5. Logout, login as **reviewer1**, open **Reviewer Queue** → click any loan → **Review & Decide** (approve / reject / escalate, with override reason if needed).
6. **Reports** → download HTML / JSON compliance report.
7. **Audit Logs** → filter by action / loan; everything is logged.

---

## How it works

### OCR

`backend/app/services/ocr_service.py` is a single-backend OCR service powered by **OpenAI GPT-4o Vision**. There are no binary dependencies — no Tesseract, no Poppler, no EasyOCR, no AWS Textract.

How it works:
- **PDFs** are rasterised with **PyMuPDF (fitz)** — each page becomes a PNG.
- **Images** (JPG / PNG / WebP / TIFF / BMP) are read directly.
- Each page is base64-encoded and sent in a single multimodal `chat.completions` call to `gpt-4o`.
- The prompt is **document-type-specific** and instructs the model to return strict JSON matching a fixed schema. `response_format={"type":"json_object"}` enforces valid JSON.
- The JSON is validated against the per-document field list. Missing fields are reported; extra fields the model returns are kept under `_extra_*` keys.
- Confidence is derived from how many expected fields were populated.

Per-document schemas (defined in `DOCUMENT_PROMPTS`):

| Document type | Extracted fields |
|---|---|
| PAN Card | `name`, `father_name`, `date_of_birth`, `pan_number` |
| Aadhaar Card | `name`, `date_of_birth`, `gender`, `address`, `aadhaar_last4` |
| Passport | `name`, `passport_number`, `date_of_birth`, `expiry_date`, `nationality` |
| Voter ID | `name`, `voter_id_number`, `address`, `date_of_birth` |
| Driving Licence | `name`, `licence_number`, `date_of_birth`, `expiry_date`, `address` |
| Bank Statement | `account_holder_name`, `bank_name`, `account_number_masked`, `ifsc_code`, `statement_period`, `opening_balance`, `closing_balance`, `total_credits`, `total_debits`, `average_monthly_balance` |
| Income Proof / Salary Slip | `employee_name`, `employer_name`, `monthly_income`, `annual_income`, `designation`, `document_date` |
| Loan Agreement | `borrower_name`, `loan_amount`, `interest_rate`, `tenure_months`, `emi_amount`, `agreement_date`, `disbursement_date` |
| Sanction Letter | `borrower_name`, `loan_amount`, `sanction_date`, `sanction_valid_till`, `interest_rate` |

Configuration in `backend/.env`:
```ini
OCR_PROVIDER=openai          # or "mock" for offline demos
OPENAI_API_KEY=sk-...
OPENAI_VISION_MODEL=gpt-4o
```

Privacy/PII handling baked into prompts:
- Aadhaar prompt only asks for the **last 4 digits** of the 12-digit number.
- Bank Statement prompt instructs the model to mask the account number to last 4 digits.

### Face matching

`backend/app/services/face_match_service.py` defines `FaceMatchResult` (status, similarity_score, confidence, reason, recommended_action). The mock derives a deterministic score from the hash of the file paths so demos are reproducible.

To swap in a real model:
```python
# config.py
FACE_MATCH_PROVIDER = "rekognition"   # or "deepface"
```

A real `AWSRekognitionService` would call `compare_faces`, threshold at the thresholds defined in your KYC policy (default: ≥85% Match, 70–85% Needs Review, <70% No Match), and add a separate liveness check to defeat photo-of-photo attacks.

**Privacy note** (also surfaced in the UI): biometric data must be encrypted at rest (AES-256 / KMS), consent-bound, and retention-limited per DPDP Act 2023 + RBI KYC Master Direction.

### RAG

`backend/app/services/rag_engine.py`:
1. Splits each policy doc into ~500-word chunks.
2. Embeds with `sentence-transformers/all-MiniLM-L6-v2` (configurable).
3. L2-normalises and indexes into a FAISS `IndexFlatIP` (cosine similarity).
4. At query time, `get_policy_context(loan_data, categories)` issues 6 category-specific queries (KYC / AML / Credit / Disbursement / Document / Identity) and de-duplicates the top-k results.
5. Falls back to embedded canonical demo clauses if the FAISS index is empty.

### GenAI compliance reasoning

`backend/app/services/compliance_engine.py` accepts:
- the loan application
- OCR results
- data mismatches
- face match result
- retrieved policy clauses

…and returns the structured JSON verdict described in the task spec. It enforces:

- **No hallucination** — every check cites a retrieved clause.
- **Missing evidence → Needs Review.**
- **Ambiguous policy → Escalate.**
- **Final approval = human.** The LLM's `final_recommendation` is advisory only; the reviewer's decision is what mutates `LoanApplication.status`.

The mock engine is rule-based but produces the exact same JSON structure as the LLM path, so frontend rendering is identical regardless of provider.

To switch to a real LLM:
```bash
# backend/.env
LLM_PROVIDER=claude          # or openai / bedrock
LLM_API_KEY=...
LLM_MODEL=claude-opus-4-7    # or gpt-4-turbo / anthropic.claude-3-...
```

Then `pip install anthropic` (or `openai` or `boto3`) and the existing `_llm_analyze` path takes over.

### Audit workflow

Every meaningful action calls `log_event(...)`:
`LOAN_CREATED, LOAN_UPDATED, DOCUMENT_UPLOADED, DOCUMENT_DELETED, OCR_COMPLETED, OCR_FAILED, OCR_ALL_COMPLETED, COMPLIANCE_GENERATED, POLICY_UPLOADED, LOAN_APPROVED, LOAN_REJECTED, LOAN_ESCALATED, REPORT_DOWNLOADED`.

Logs are read-only from the UI (no edit / delete API). For tamper-evidence in production, append a hash chain or stream to a write-once log store (CloudWatch + S3 with object-lock).

---

## Replacing mock services with production services

| Mock | Production replacement | Where to change |
|---|---|---|
| `MockOCRService` | OpenAI GPT-4o Vision (`OpenAIVisionOCRService`, default) | Already wired. Set `OPENAI_API_KEY` in `backend/.env`; defaults to `OCR_PROVIDER=openai` |
| `MockFaceMatchService` | `AWSRekognitionService` (compare_faces + detect_faces for liveness hint) | `services/face_match_service.py` + `FACE_MATCH_PROVIDER=rekognition` |
| Mock LLM | Anthropic Claude / OpenAI / Bedrock Anthropic | `services/compliance_engine.py` already wired; just set `LLM_PROVIDER` + `LLM_API_KEY` |
| FAISS local index | OpenSearch Serverless (k-NN) or Aurora pgvector | Add a new RAGEngine subclass; same `retrieve()` interface |
| SQLite | Amazon RDS PostgreSQL | Set `DATABASE_URL` to `postgresql+psycopg2://...` |
| Local file storage | S3 with KMS encryption | Replace `open(file_path, "wb")` with `boto3.client('s3').put_object(...)`, store the S3 key in `Document.file_path` |
| Local JWT | AWS Cognito or Auth0 | Replace `auth_service.create_access_token` and `decode_token` with verifying issuer JWKS |

The point of the pluggable interfaces is that **the route handlers, the compliance engine, and the UI never change** when you swap a mock for a real service.

---

## Production AWS architecture

```
            ┌─────────────────────────────┐
            │  CloudFront + Route53       │
            │  (TLS, WAF, CDN)            │
            └──────────────┬──────────────┘
                           │
              ┌────────────┴────────────┐
              │                         │
        ┌─────▼─────┐              ┌────▼──────┐
        │   S3      │              │  ALB      │
        │ (frontend │              │           │
        │  static)  │              └────┬──────┘
        └───────────┘                   │
                                  ┌─────▼──────┐
                                  │  ECS       │
                                  │  Fargate   │  ← FastAPI backend
                                  │  (private) │     (auto-scale)
                                  └─────┬──────┘
                                        │
       ┌──────────┬──────────┬──────────┼──────────┬──────────┬──────────┐
       │          │          │          │          │          │          │
   ┌───▼────┐ ┌───▼────┐ ┌───▼────┐ ┌───▼────┐ ┌───▼────┐ ┌───▼────┐ ┌──▼────┐
   │ S3     │ │Textract│ │Rekogn- │ │Bedrock │ │Aurora  │ │Open-   │ │Secrets│
   │ docs+  │ │ (OCR)  │ │ition   │ │ Claude │ │ Postgres│ │Search  │ │Manager│
   │reports │ │        │ │ (face) │ │ (LLM)  │ │ (app)  │ │(vector)│ │       │
   │ +KMS   │ │        │ │        │ │        │ │ +KMS   │ │ k-NN   │ │       │
   └────────┘ └────────┘ └────────┘ └────────┘ └────────┘ └────────┘ └───────┘
                                        │
                                  ┌─────▼──────┐
                                  │ CloudWatch │ ← logs, metrics, alarms
                                  │ + X-Ray    │
                                  └────────────┘
                                        │
                                  ┌─────▼──────┐
                                  │ QuickSight │ ← compliance dashboards
                                  └────────────┘
```

| Concern | AWS service |
|---|---|
| Document & report storage | **S3** with KMS-managed encryption, versioning, object-lock for retention |
| OCR | **Amazon Textract** (`AnalyzeID` for KYC docs, `AnalyzeDocument` for forms/tables) |
| Face verification | **Amazon Rekognition** `CompareFaces` + `DetectFaces` (liveness hint via attribute set), or AWS Marketplace approved face-verification service |
| LLM reasoning | **Amazon Bedrock** — Anthropic Claude family for compliance reasoning |
| Vector search (RAG) | **OpenSearch Serverless** (k-NN) or **Aurora Postgres + pgvector** (transactional consistency with primary DB) |
| App database | **Amazon RDS PostgreSQL** (Multi-AZ), or **Aurora Postgres** |
| Backend compute | **ECS Fargate** (private subnets, ALB-fronted) or **AWS Lambda** for low-volume bursty workloads |
| Auth | **Amazon Cognito** (user pools + MFA) |
| Secrets | **AWS Secrets Manager** for LLM API keys, DB credentials |
| Encryption keys | **AWS KMS** — separate CMKs per data class (PII, biometric, audit) |
| Access control | **IAM** least-privilege roles for ECS task, Lambda; SCPs at the org level |
| Observability | **CloudWatch Logs** (JSON-structured), **X-Ray** for distributed traces |
| BI / Reporting | **QuickSight** dashboards backed by Aurora read replica |
| Compliance dashboards | **QuickSight** + **Athena** over S3-archived audit logs |
| Tamper-evidence | S3 Object Lock (compliance mode) on audit log archive bucket |

### Data classification

| Class | Examples | Storage | Encryption | Retention |
|---|---|---|---|---|
| PII / KYC | Name, address, PAN, Aadhaar | RDS + S3 | KMS-CMK-PII | Per RBI / DPDP |
| Biometric | Selfie, face embedding | S3 (sensitive bucket) | KMS-CMK-BIOMETRIC, customer-consent-bound | Verification + appeal window only |
| Loan ops | Loan application, OCR results | RDS + S3 | KMS-CMK-OPS | 10 yrs (regulatory) |
| Audit logs | Every action | CloudWatch → S3 (Object Lock) | KMS-CMK-AUDIT | 10 yrs minimum, write-once |
| Policy docs | Internal SOPs, RBI circulars | S3 + OpenSearch | KMS-CMK-POLICY | Indefinite, versioned |

### Hardening checklist before go-live

- [ ] Enable MFA for all reviewer + admin accounts (Cognito).
- [ ] Capture explicit customer consent for biometric verification, store consent record in audit trail.
- [ ] Add liveness detection (Rekognition Face Liveness or equivalent) before face match.
- [ ] Append-hash audit log entries (hash chain) for tamper-evidence; archive to S3 Object Lock.
- [ ] Versioning + retention policies on S3 buckets.
- [ ] Private VPC for backend; only ALB public.
- [ ] WAF rules in front of ALB.
- [ ] Penetration test + threat model review.
- [ ] DPIA (Data Protection Impact Assessment) for biometric + KYC processing.
- [ ] Replace synthetic policy clauses with the latest RBI circulars + internal policies; track version effective dates.
- [ ] Set LLM `temperature=0` (or near zero) and add a JSON-schema validator on the LLM output before persistence.
- [ ] Rate limit + abuse prevention on `/api/auth/login`.
- [ ] Backup + DR runbook for RDS, S3, OpenSearch.

---

## Project structure

```
nbfc 2/
├── backend/
│   ├── app/
│   │   ├── main.py                    FastAPI app, CORS, router mount, startup seed
│   │   ├── config.py                  Pluggable provider settings
│   │   ├── database.py                SQLAlchemy engine + session
│   │   ├── dependencies.py            JWT auth + role guards
│   │   ├── seed_data.py               Demo seed (users, loans, docs, policies, results)
│   │   ├── models/
│   │   │   ├── user.py                4-role User
│   │   │   ├── loan.py                LoanApplication, LoanStatus, ProductType
│   │   │   ├── document.py            Document, OCRStatus, VerificationStatus
│   │   │   ├── compliance.py          ComplianceResult + ComplianceCheck
│   │   │   ├── policy.py              PolicyDocument
│   │   │   └── audit.py               Immutable AuditLog
│   │   ├── routes/
│   │   │   ├── auth.py                Login, /me
│   │   │   ├── loans.py               CRUD, dashboard stats, review
│   │   │   ├── documents.py           Upload, OCR, file serve, delete
│   │   │   ├── compliance.py          Generate + retrieve
│   │   │   ├── policies.py            Upload, reprocess, list, delete
│   │   │   ├── audit.py               Read-only queries
│   │   │   └── reports.py             HTML + JSON reports
│   │   └── services/
│   │       ├── auth_service.py        bcrypt + JWT
│   │       ├── ocr_service.py         Pluggable OCR
│   │       ├── face_match_service.py  Pluggable face match
│   │       ├── validation_service.py  Fuzzy data consistency checks
│   │       ├── rag_engine.py          FAISS + sentence-transformers
│   │       ├── compliance_engine.py   GenAI reasoning (mock + LLM)
│   │       └── audit_service.py       log_event(...)
│   ├── requirements.txt
│   ├── run.py
│   └── .env.example
└── frontend/
    ├── package.json
    ├── vite.config.js                 /api proxy to :8000
    ├── index.html
    └── src/
        ├── main.jsx
        ├── App.jsx                    React Router with role-based ProtectedRoute
        ├── api/client.js              Axios + JWT interceptor
        ├── auth/AuthContext.jsx
        ├── components/
        │   ├── Layout.jsx             Sidebar + Topbar shell
        │   ├── Sidebar.jsx
        │   ├── Topbar.jsx
        │   ├── Badge.jsx              Status / risk badges
        │   ├── Modal.jsx
        │   └── ProtectedRoute.jsx
        ├── pages/
        │   ├── Login.jsx              Demo creds switcher
        │   ├── Dashboard.jsx          KPIs + Recharts visualizations
        │   ├── Loans.jsx              List + filters
        │   ├── NewLoan.jsx            Manual + JSON bulk import
        │   ├── LoanDetail.jsx         5-tab page (overview/docs/identity/compliance/audit)
        │   ├── ReviewerQueue.jsx
        │   ├── Policies.jsx           Upload to RAG
        │   ├── AuditLogs.jsx
        │   ├── Reports.jsx
        │   └── Settings.jsx
        └── styles/global.css
```

---

## License & disclaimer

Demo / educational build. Not for regulatory use. Synthetic data only. Replace mock services + synthetic policy clauses with actual production services and authoritative regulatory documents before any real-world deployment.
