# NEXTSTEP AI — Academic Project Planning & Mentorship Platform

**Product category:** AI-powered academic project planning, tracking, and mentorship.

**Every Step Builds Success.** NEXTSTEP AI helps students transform ideas into successful projects through AI-powered planning, dynamic milestones, intelligent progress tracking, risk analysis, and personalized mentorship. It guides students from initial planning to final implementation. **Plan Smart. Build Better. Achieve More.**

This repository contains the NEXTSTEP AI platform's React frontend, FastAPI backend, and AI subsystem. The backend in `backend/` owns authenticated APIs, authorization, and persistence; the frontend in `frontend/` consumes those APIs. See [backend/README.md](backend/README.md) for setup, migrations, and endpoint contracts.

## AI capabilities

1. **Multi-agent project blueprint**: feasibility, scope, technology recommendations, week-wise plan, risk assessment, and deterministic quality checks orchestrated with LangGraph.
2. **Skill-fit assessment**: project-specific required skills, gaps, and a learning sequence from self-reported skills.
3. **Conversational mentor**: project-aware chat, conversation history, next actions, evidence-aware responses, and optional retrieved knowledge snippets.
4. **Local knowledge retrieval (RAG foundation)**: chunk text/Markdown/CSV/JSON/Python/PDF/DOCX files, retrieve relevant passages locally, and pass them to the mentor. This is lexical retrieval, not a trained embedding model; a vector database can replace it later.
5. **Progress analysis**: deterministic task completion/overdue metrics plus LLM-generated priorities, blockers, and proposed schedule adjustments.
6. **Weekly check-in coach**: reflection, next-week priorities, support needs, and suggested plan adjustments.
7. **Plan revision proposals**: compares current plan with progress evidence and returns a proposed revision; it never applies it automatically.
8. **Academic document generation**: synopsis, methodology, progress report, TODOs for missing evidence, and factual claims to verify. The prompt prohibits invented results/citations.
9. **Faculty portfolio summaries**: deterministic project health indicators and an LLM-written summary of supplied project records.
10. **Reliability**: shared structured JSON parsing, Pydantic validation for agents, bounded retries for transient Gemini errors, tests that don't require a live API key.

## Setup — Windows PowerShell

Use Python 3.11 or 3.12 for broad dependency compatibility.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Edit `.env` with a new Gemini API key and a model ID available in your Google AI Studio account. If a key was exposed, revoke it first. Keep `.env` out of Git.

## Tests

From the project root (the directory containing `ai_engine`), run:

```powershell
python -m pytest -q
```

The unit tests use no live Gemini API. A deprecation warning from a third-party dependency does not necessarily indicate a project test failure.

## Run the live blueprint generator
# AI Academic Project Mentor — AI Engineer Module

This module implements the AI subsystem for the **AI-Guided Academic Project Progress Tracking Platform with Planning & Mentorship Assistance**.

It provides intelligent project planning, skill assessment, academic mentorship, progress analysis, and document generation. The AI module is designed to integrate with the existing backend while remaining independent of frontend, authentication, and database implementation.

The backend is responsible for API delivery, user authorization, database operations, file upload security, and data persistence.

## 1. AI Capabilities

The AI Engineer Module provides the following capabilities:

### 1. Multi-Agent Project Blueprint Generation
- Evaluates project feasibility and scope.
- Recommends suitable technologies and tools.
- Generates a week-wise implementation plan.
- Identifies potential risks and challenges.
- Performs structured quality checks using LangGraph.

### 2. Skill-Fit Assessment
- Identifies skills required for a specific project.
- Compares required skills with the student's existing skills.
- Highlights skill gaps.
- Suggests a structured learning sequence.

### 3. Conversational AI Mentor
- Provides project-specific guidance.
- Maintains conversation history.
- Suggests actionable next steps.
- Uses project context and retrieved knowledge to generate relevant responses.

### 4. Local Knowledge Retrieval
- Supports text, Markdown, CSV, JSON, Python, PDF, and DOCX files.
- Splits documents into smaller text chunks.
- Retrieves relevant passages based on user queries.
- Provides retrieved information to the AI mentor.

The current implementation uses local lexical retrieval rather than an embedding-based model. A vector database can be integrated in the future.

### 5. Project Progress Analysis
- Calculates task completion and overdue metrics.
- Identifies project blockers and delays.
- Generates priorities using an LLM.
- Suggests possible schedule adjustments.

### 6. Weekly Check-in Coach
- Reviews weekly student progress.
- Identifies achievements and challenges.
- Suggests priorities for the upcoming week.
- Provides recommendations based on reported confidence and support requirements.

### 7. Plan Revision Proposals
- Compares the existing project plan with actual progress.
- Identifies tasks that may require adjustments.
- Generates proposed plan revisions.

Plan changes are suggestions only and are never applied automatically.

### 8. Academic Document Generation
Supports generation of:
- Project Synopsis
- Methodology
- Progress Reports

It also identifies missing evidence and generates TODOs for information that needs verification. The system is instructed not to invent project results or citations.

### 9. Faculty Portfolio Summaries
- Calculates project health indicators from supplied project records.
- Summarizes project progress and status.
- Generates AI-based portfolio summaries for faculty members.

### 10. Reliability and Validation
- Uses structured JSON parsing.
- Applies Pydantic validation to agent outputs.
- Implements bounded retries for transient Gemini API errors.
- Includes unit tests that do not require a live Gemini API key.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core AI module |
| LangGraph | Multi-agent orchestration |
| Google Gemini | LLM-based processing |
| Pydantic | Structured output validation |
| Local Knowledge Base | Document retrieval |
| Pytest | Testing |

## 3. Prerequisites

Before setting up the module, ensure that you have:

- Python 3.11 or 3.12
- pip package manager
- Google AI Studio API key
- Git

## 4. Installation and Setup

### Step 1: Create a Virtual Environment

```powershell
python -m venv .venv
```

### Step 2: Activate the Environment

```powershell
.\.venv\Scripts\Activate.ps1
```

### Step 3: Install Dependencies

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a local environment file:

```powershell
Copy-Item .env.example .env
```

Add your Gemini API key and the model ID available in your Google AI Studio account to the `.env` file.

**Important:** Keep API keys and environment files private. Never commit `.env` to version control. If a key has been exposed, revoke it and generate a new one.

## 5. Running Tests

Run the test suite from the project root directory (the directory containing `ai_engine`):

```bash
python -m pytest -q
```

The unit tests are designed to run without a live Gemini API key.

A third-party dependency deprecation warning does not necessarily indicate a test failure.

## 6. Running the Blueprint Generator

To generate a sample project blueprint, run:

```powershell
$env:PYTHONPATH = (Get-Location).Path
python examples/generate_blueprint.py
```

The result is saved to `output/blueprint.json`. Each blueprint agent makes a model call, so temporary model overload or quota can still cause failure despite bounded retries.

## Integration example

```python
from ai_engine.service import (
    generate_blueprint, chat_with_mentor, analyse_progress,
    review_weekly_checkin, propose_plan_adjustment, generate_document,
    summarize_faculty_portfolio, assess_skill_fit, LocalKnowledgeBase,
)

blueprint = generate_blueprint(
    "Email spam detection", duration_weeks=8, team_size=3,
    skills=["Python", "basic machine learning"]
)

knowledge = LocalKnowledgeBase()
knowledge.add_text("project_notes.md", "Dataset notes and project requirements...")
retrieved = knowledge.search("email spam dataset", top_k=3)
reply = chat_with_mentor(
    "What should we implement first?",
    project_context={"blueprint": blueprint}, history=[],
    retrieved_context=retrieved,
)

progress = analyse_progress(
    plan=blueprint["planning"],
    progress={"tasks": [{"title": "Data cleaning", "status": "completed"}]},
)
checkin = review_weekly_checkin(
    {"blueprint": blueprint}, ["Created baseline dataset loader"],
    blockers=["Dataset labels need review"], confidence=3,
)
proposal = propose_plan_adjustment(blueprint["planning"], progress)
doc = generate_document("progress_report", {
    "blueprint": blueprint, "reported_progress": progress,
    "checkin": checkin,
})
portfolio = summarize_faculty_portfolio([
    {"id": 1, "name": "Email spam detection", "tasks": [
        {"status": "completed"}, {"status": "pending"}
    ]}
])
skill_fit = assess_skill_fit("Email spam detection", ["Python"], "beginner")
```

The functions are Python interfaces, not HTTP endpoints. The backend team should wrap them in its existing API routes, run blocking LLM calls in a threadpool for async FastAPI routes, validate the current user's access to every project, and persist results only after explicit application/approval.

## Recommended backend route mapping

| Route purpose | AI function |
|---|---|
| Generate blueprint | `generate_blueprint` |
| Mentor chat | `chat_with_mentor` |
| Analyse progress | `analyse_progress` |
| Weekly check-in | `review_weekly_checkin` |
| Suggest revised plan | `propose_plan_adjustment` |
| Generate synopsis/methodology/progress report | `generate_document` |
| Faculty portfolio | `summarize_faculty_portfolio` |
| Skill profile | `assess_skill_fit` |

## Integration boundaries and production checklist

- **Included here:** AI agents, orchestration, structured prompts/output parsing, local retrieval, deterministic metrics, generated document content, integration facade, tests and instructions.
- **Implemented in the repository's backend/frontend:** login/session security, database models, project ownership authorization, project and milestone APIs, project-aware mentor chat, and student workspace UI. Production document storage/download endpoints, background job processing, and hosting remain deployment-level work.
- Model output is probabilistic. The quality validator catches structural/timeline issues, not factual truth. Human review is required before submitting generated academic work.
- Plan changes are proposals only; do not auto-overwrite the student's plan.
- Faculty summaries depend on the correctness and completeness of supplied project records.
- The local knowledge base is in-memory and lexical. It is not persistent, uses lexical rather than semantic matching and may not extract text from scanned/image-only PDFs. Extract text securely in the backend before ingestion or replace with a vetted vector store.
- Before production: add authentication/authorization at API boundaries, request limits, secrets management, audit logs, monitoring, privacy controls, integration tests, and evaluation on representative project ideas.


## Milestone 3 — Risk, mentoring, progress, and documentation

The project includes the Risk Assessment Agent in the blueprint pipeline (`ai_engine/agents/risk_agent.py`).
The authenticated project API now also exposes the remaining Milestone 3 workflows:

| Endpoint | Purpose |
|---|---|
| `POST /api/projects/{project_id}/checkins` | Submit weekly completed work, blockers, and confidence (1–5); returns mentor reflection and next-week priorities |
| `POST /api/projects/{project_id}/progress` | Submit task status updates; returns deterministic progress metrics, AI analysis, and a proposed plan adjustment |
| `POST /api/projects/{project_id}/documents` | Generate a `synopsis`, `methodology`, or `progress_report` document in Markdown |

All three endpoints require the existing student authentication and verify that the project belongs to the signed-in student. Check-ins, progress analysis, plan proposals, and generated documents are stored in the blueprint's JSON planning metadata. Plan adjustments are proposals only: they are **not applied automatically**, preserving completed work and requiring student/mentor approval.

Frontend service helpers are available in `frontend/src/services/api.js`:
`submitWeeklyCheckin`, `submitProjectProgress`, and `generateProjectDocument`.
The existing mentor chat remains available at `POST /api/projects/{project_id}/chat`.

### Milestone 3 API examples

Weekly check-in:
```json
{
  "completed_this_week": ["Implemented login screen", "Created database schema"],
  "blockers": ["Waiting for sample dataset"],
  "confidence": 3
}
```

Progress update:
```json
{
  "tasks": [
    {"title": "Database schema", "status": "completed"},
    {"title": "Dataset integration", "status": "in_progress", "due_date": "2026-11-25"}
  ],
  "new_constraints": {"available_hours_per_week": 6}
}
```

Document generation:
```json
{"document_type": "progress_report"}
```

Generated academic content marks missing information as TODO and must be reviewed before submission. The APIs return structured results; a dedicated visual Milestone 3 workspace panel can be added without changing these backend contracts.
hiiiis
The generated blueprint is saved at:

```text
output/blueprint.json
```

Each blueprint agent makes a model call. Temporary model overload or API quota limitations may still cause failures despite the retry mechanism.

## 7. Integration Example

The AI module exposes reusable Python functions through `ai_engine.service`.

```python
from ai_engine.service import (
    generate_blueprint,
    chat_with_mentor,
    analyse_progress,
    review_weekly_checkin,
    propose_plan_adjustment,
    generate_document,
    summarize_faculty_portfolio,
    assess_skill_fit,
    LocalKnowledgeBase,
)

# Generate project blueprint
blueprint = generate_blueprint(
    "Email spam detection",
    duration_weeks=8,
    team_size=3,
    skills=["Python", "basic machine learning"]
)

# Add and retrieve project knowledge
knowledge = LocalKnowledgeBase()

knowledge.add_text(
    "project_notes.md",
    "Dataset notes and project requirements..."
)

retrieved = knowledge.search(
    "email spam dataset",
    top_k=3
)

# Chat with AI mentor
reply = chat_with_mentor(
    "What should we implement first?",
    project_context={"blueprint": blueprint},
    history=[],
    retrieved_context=retrieved
)

# Analyse project progress
progress = analyse_progress(
    plan=blueprint["planning"],
    progress={
        "tasks": [
            {"title": "Data cleaning", "status": "completed"}
        ]
    }
)

# Review weekly check-in
checkin = review_weekly_checkin(
    {"blueprint": blueprint},
    ["Created baseline dataset loader"],
    blockers=["Dataset labels need review"],
    confidence=3
)

# Suggest plan adjustments
proposal = propose_plan_adjustment(
    blueprint["planning"],
    progress
)

# Generate academic document
doc = generate_document(
    "progress_report",
    {
        "blueprint": blueprint,
        "reported_progress": progress,
        "checkin": checkin
    }
)

# Generate faculty portfolio summary
portfolio = summarize_faculty_portfolio([
    {
        "id": 1,
        "name": "Email spam detection",
        "tasks": [
            {"status": "completed"},
            {"status": "pending"}
        ]
    }
])

# Assess student skill fit
skill_fit = assess_skill_fit(
    "Email spam detection",
    ["Python"],
    "beginner"
)
```

**Note:** These are Python service functions, not direct HTTP endpoints. They must be called through the backend's existing API routes.

For asynchronous FastAPI routes, blocking LLM calls should be executed in a threadpool to avoid blocking the event loop.

## 8. Recommended Backend Route Mapping

The following mapping illustrates how the backend can connect its API routes with the AI service functions.

| Route Purpose | AI Service Function |
|---|---|
| Generate project blueprint | `generate_blueprint` |
| AI mentor conversation | `chat_with_mentor` |
| Analyse project progress | `analyse_progress` |
| Review weekly check-in | `review_weekly_checkin` |
| Suggest revised project plan | `propose_plan_adjustment` |
| Generate academic documents | `generate_document` |
| Faculty portfolio summary | `summarize_faculty_portfolio` |
| Assess student skills | `assess_skill_fit` |

The backend team is responsible for implementing these routes and handling authentication, authorization, request validation, and database operations.

## 9. Integration Boundaries

### Included in the AI Module
- Multi-agent AI workflows.
- LangGraph orchestration.
- Structured prompts and output parsing.
- Pydantic validation.
- Local knowledge retrieval.
- Deterministic progress metrics.
- Academic document content generation.
- Integration service functions.
- Unit tests and setup instructions.

### Managed by the Backend and Frontend
- Frontend user interface.
- Login and session management.
- Database models and persistence.
- Project ownership and authorization.
- Secure file uploads and document storage.
- API endpoints and response delivery.
- Background job processing.
- Hosting and deployment.

## 10. Production Considerations

Before production deployment, the following points should be addressed:

- **Authentication and Authorization:** Validate the current user's access to every project before processing requests.
- **Data Persistence:** Store generated outputs and progress information through the backend.
- **Human Approval:** Require user approval before applying proposed plan changes or submitting generated academic documents.
- **Output Verification:** AI-generated content is probabilistic. Structural validation does not guarantee factual accuracy.
- **Knowledge Retrieval:** The current knowledge base is in-memory and uses lexical matching rather than semantic vector search.
- **Document Extraction:** Scanned or image-only PDFs may not provide extractable text. Secure document extraction should be handled before ingestion.
- **Faculty Summaries:** Summary accuracy depends on the completeness and correctness of supplied project records.
- **Security:** Implement request limits, secrets management, audit logs, and privacy controls.
- **Monitoring and Testing:** Add integration tests, error monitoring, and evaluation using representative academic project ideas.

## 11. Future Enhancements

Potential improvements include:

- Embedding-based semantic search.
- Vector database integration.
- Persistent knowledge storage.
- Background processing for long-running AI tasks.
- Improved AI response evaluation.
- More academic document templates.
- Enhanced progress prediction and project risk analysis.

---

**The AI Engineer Module provides the intelligence layer of the Academic Project Mentor platform, supporting students throughout project planning, learning, implementation, and progress tracking while allowing the backend to retain control over application data and workflows.**
