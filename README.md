# **Awlawiya**

An end-to-end ticket-priority prediction and triage service built with Python and FastAPI, developed and verified through structured software engineering stages, automated unit and API tests, and CI/CD workflows in Google Colab and GitHub Actions.

**Developer:** **Ebtihal Binsaeed**  
**Course:** **AI Software Engineering for AI Systems — SDAIA**  
**Repository:** **awlawiya-ebtihal/awlawiya-ebtihal**

---

## **Project Overview**

**Awlawiya** addresses ticket-priority prediction and triage using a modular Python and FastAPI service architecture. The workflow covers API contract definition, strict request validation, readiness and model-availability handling, threshold boundary testing, and automated CI/CD verification across pull requests, **main**, and release tagging.

### **Key Capabilities and Engineering Focus Areas**

- **API & Contract Layer (app/main.py):** Exposes service endpoints including **/health**, **/ready**, and **/v1/predict** with structured request and response models (**priority**, **score**, **model_version**).
- **Domain & Decision Logic (app/domain.py):** Evaluates ticket features and priority threshold boundaries (**score >= 0.5** for **high** vs. **normal** priority).
- **Model Adapter & Configuration (app/model_adapter.py, app/settings.py):** Manages model loading, path configuration (**MODEL_PATH**), model version reporting, and safe handling when the model is missing, corrupt, or unavailable (**503**).
- **Automated Testing & Quality Checks (tests/):** Verifies core boundary logic, valid/invalid HTTP requests (**200** and **422**), and degraded/ready behavior with **pytest**.

---

## **Day 1 & Key Results**

- **Day 1 API Contracts & Validation:** Implemented and verified the Day 1 API contract across **app/main.py**, **app/domain.py**, **app/model_adapter.py**, and **app/settings.py**, enforcing strict payload validation including rejecting fractional invalid inputs such as **0.5** for **followups** with HTTP **422** and confirming **8 passed** in **tests/test_api.py**.
- **Unit, API & Behavior Suites:** Verified core domain priority evaluation and schema contracts across **tests/test_core.py**, **tests/test_api.py**, and **tests/test_behavior.py**, confirming **200** valid predictions, **422** validation rejections, and **503** degraded/unavailable model responses.
- **Day 2 CI & Workflow Runs:** Verified Day 2 workflow run **#23** (`Day 2: verify Docker Compose` — **49620760178**) on branch **workshop-ebtihal** (`f611700`) with **ruff**, formatting checks, **mypy**, and **pytest** (**13 passed**), alongside merged Pull Requests **#1** and **#2** into **main**, green runs on **main** (including **#14** and **#18**), and tag/release **v1.0.0** verification on workflow run **#15** (**build-and-test**).

---

## **Independent Test-Set Evaluation**

- Evaluated request payloads and endpoint responses against expected status codes (**200**, **422**, and **503**) and output fields (**priority**, **score**, **model_version**).
- Tested edge cases including fractional/out-of-range or malformed inputs (such as fractional **followups** returning **422**) and missing/unavailable model states to verify deterministic error handling.

---

## **Threshold & Edge-Case Strategy**

- Enforced the priority threshold rule **score >= 0.5** for **high** priority and **score < 0.5** for **normal** priority in **app/domain.py**.
- Executed a controlled regression check by switching to **score > 0.5** to confirm test failure on the exact **0.5** boundary (**Red Run** workflow run **49505389369**), then restored **score >= 0.5** and confirmed passing checks (**Green Run** workflow run **49506648622**).

---

## **Architecture & Workflow Diagram**

```text
Client Request (/health, /ready, /v1/predict)
       │
       ▼
FastAPI Service (app/main.py)
       ├── Invalid Payload ──────────────► 422 Unprocessable Entity
       ├── Model Missing / Unavailable ──► 503 Service Unavailable
       └── Valid & Ready ────────────────► Domain Priority Logic (app/domain.py)
                                               │
                                               ▼
                                    Model Adapter & Settings
                                (app/model_adapter.py, app/settings.py)
                                               │
                                               ▼
                                    200 OK Response (priority, score, model_version)

Notebook & CI/CD Flow:
notebooks/Awlawiya.ipynb (Copy_of_Awlawiya.ipynb + REVIEW.md)
       │
       ▼
Branches / PRs (#1, #2) ──► main Branch (STAGE = 3) ──► GitHub Actions (build-and-test) ──► Release v1.0.0
