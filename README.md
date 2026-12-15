# Awlawiya
An end-to-end ticket-priority prediction and triage service built with Python and FastAPI, developed and verified through structured software engineering stages, automated unit and API tests, and CI/CD workflows in Google Colab and GitHub Actions.

**Developer:** Ebtihal Binsaeed  
**Course:** AI Software Engineering for AI Systems — SDAIA  
**Repository:** `awlawiya-ebtihal/awlawiya-ebtihal`

---

## Project Overview
Awlawiya addresses ticket-priority prediction and triage using a modular Python and FastAPI service architecture. The workflow covers API contract definition, strict request validation, readiness and model-availability handling, threshold boundary testing, and automated CI/CD verification across pull requests, `main`, and release tagging.

Key capabilities and engineering focus areas:
- **API & Contract Layer (`app/main.py`):** Exposes service endpoints including `/health`, `/ready`, and `/v1/predict` with structured request and response models (`priority`, `score`, `model_version`).
- **Domain & Decision Logic (`app/domain.py`):** Evaluates ticket features and priority threshold boundaries (`score >= 0.5` for `high` vs. `normal` priority).
- **Model Adapter & Configuration (`app/model_adapter.py`, `app/settings.py`):** Manages model loading, path configuration (`MODEL_PATH`), model version reporting, and safe handling when the model is missing, corrupt, or unavailable (`503`).
- **Automated Testing & Quality Checks (`tests/`):** Verifies core boundary logic, valid/invalid HTTP requests (`200` and `422`), and degraded/ready behavior with `pytest`.

---

## Architecture & Workflow Diagram

```mermaid
flowchart LR
    subgraph ClientSide["Client & API Layer"]
        Req["Client Request (/health, /ready, /v1/predict)"] --> API["FastAPI Service (app/main.py)"]
        API --> Val{"Input & Readiness Validation"}
        Val -- "Invalid Payload" --> E422["422 Unprocessable Entity"]
        Val -- "Model Missing / Unavailable" --> E503["503 Service Unavailable"]
        Val -- "Valid & Ready" --> Domain["Domain Priority Logic (app/domain.py)"]
    end

    subgraph ModelConfig["Model & Settings"]
        Settings["Configuration & MODEL_PATH (app/settings.py)"] --> Adapter["Model Adapter (app/model_adapter.py)"]
        Adapter --> Domain
        Domain --> Resp["200 OK Response (priority, score, model_version)"]
    end

    subgraph DevCI["Colab, GitHub & CI/CD"]
        NB["Google Colab (Copy_of_Awlawiya.ipynb + REVIEW.md)"] --> PR["Pull Requests (#1, #2)"]
        PR --> Main["main Branch (STAGE = 3)"]
        Main --> Actions["GitHub Actions (build-and-test)"]
        Actions --> Tag["Release / Tag v1.0.0"]
    end
Verification & CI/CD Summary
Verified the workflow progression under STAGE = 3 with boundary threshold logic (score >= 0.5).

Performed a controlled regression test using score > 0.5 to verify boundary test failure on the 0.5 edge case, then restored score >= 0.5 and re-verified passing checks.

Merged Pull Requests #1 and #2 into main and verified green workflow executions on main (including runs #14 and #18).

Published release/tag v1.0.0 targeting main and verified its workflow execution (#15, build-and-test passed).

Key Links & Runs
Repository: https://github.com/awlawiya-ebtihal/awlawiya-ebtihal

Merged PR (#1): https://github.com/awlawiya-ebtihal/awlawiya-ebtihal/pull/1

Merged PR (#2): https://github.com/awlawiya-ebtihal/awlawiya-ebtihal/pull/2

Red Run (score > 0.5): https://github.com/awlawiya-ebtihal/awlawiya-ebtihal/actions/runs/49505389369

Green Run (score >= 0.5): https://github.com/awlawiya-ebtihal/awlawiya-ebtihal/actions/runs/49506648622

Release / Tag v1.0.0: https://github.com/awlawiya-ebtihal/awlawiya-ebtihal/releases/tag/v1.0.0

v1.0.0 Workflow Run (#15): https://github.com/awlawiya-ebtihal/awlawiya-ebtihal/actions/runs/49520343195

Technical Pipeline
Domain & API Implementation: Build app/domain.py, app/model_adapter.py, app/settings.py, and app/main.py with clear separation of responsibilities.

Validation & Error Contracts: Enforce strict schema validation (200 for valid requests, 422 for malformed/out-of-range/extra fields, and 503 when readiness or model loading fails).

Unit & API Testing: Run pytest across core, API, and behavior tests, including threshold boundary checks at 0.5 and 0.5 regression verification (score > 0.5 vs. score >= 0.5).

Pull Requests & CI Checks: Push changes to branches/PRs, confirm GitHub Actions checks pass, and merge PRs #1 and #2 into main.

Notebook & Review Documentation: Execute and save REVIEW.md inside Copy_of_Awlawiya.ipynb, merge updates into main, and document the project in README.md.

Release & Tag Verification: Create release/tag v1.0.0 on main and confirm the corresponding GitHub Actions run (#15) succeeds.

Repository Structure
Plaintext
awlawiya-ebtihal/
├── app/
│   ├── __init__.py
│   ├── domain.py
│   ├── model_adapter.py
│   ├── settings.py
│   └── main.py
├── tests/
│   ├── test_core.py
│   ├── test_api.py
│   └── test_behavior.py
├── .github/
│   └── workflows/
├── Copy_of_Awlawiya.ipynb
└── README.md

Quick Start & Verification
Clone the repository

Bash
git clone [https://github.com/awlawiya-ebtihal/awlawiya-ebtihal.git](https://github.com/awlawiya-ebtihal/awlawiya-ebtihal.git)
cd awlawiya-ebtihal
Open & run in Google Colab
Open Copy_of_Awlawiya.ipynb in Google Colab, review the implemented modules and tests, and inspect the executed REVIEW.md output cell.

Run tests locally (if dependencies are installed)

Bash
pytest -q
Interpretation, Scope & Limitations
Workflow run #15 on v1.0.0 passed build-and-test; the current workflow configuration does not include an image digest step, staging PASS log output, or a GitHub Actions artifact.

The notebook (Copy_of_Awlawiya.ipynb) includes the executed REVIEW.md generation cell (Saved REVIEW.md) and has been merged into main.

Automated priority rules and thresholds support consistent triage and should be paired with domain policies and operational review before production deployment.

Training-Program Attribution
Completed as part of the AI Software Engineering for AI Systems course delivered by SDAIA by Ebtihal Binsaeed.
