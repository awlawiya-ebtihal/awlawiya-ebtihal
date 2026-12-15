# **Awlawiya**

An end-to-end ticket-priority prediction and triage service built with Python and FastAPI, developed and verified through structured software engineering stages, automated unit and API tests, and CI/CD workflows in Google Colab and GitHub Actions.

**Developer:** **Ebtihal Binsaeed**  
**Course:** **AI Software Engineering for AI Systems — SDAIA**  
**Repository:** **awlawiya-ebtihal/awlawiya-ebtihal**

---

## **Project Overview**

**Awlawiya** addresses ticket-priority prediction and triage using a modular Python and FastAPI service architecture. The workflow covers API contract definition, strict request validation, readiness and model-availability handling, threshold boundary testing, and automated CI/CD verification across pull requests, **main**, and release tagging.

### **Key Capabilities and Engineering Focus Areas**

* **API & Contract Layer (app/main.py):** Exposes service endpoints including **/health**, **/ready**, and **/v1/predict** with structured request and response models (**priority**, **score**, **model_version**).
* **Domain & Decision Logic (app/domain.py):** Evaluates ticket features and priority threshold boundaries (**score >= 0.5** for **high** vs. **normal** priority).
* **Model Adapter & Configuration (app/model_adapter.py, app/settings.py):** Manages model loading, path configuration (**MODEL_PATH**), model version reporting, and safe handling when the model is missing, corrupt, or unavailable (**503**).
* **Automated Testing & Quality Checks (tests/):** Verifies core boundary logic, valid/invalid HTTP requests (**200** and **422**), and degraded/ready behavior with **pytest**.

---

## **Key Results**

* Verified core domain priority evaluation and schema contracts across unit, API, and behavior test suites (**tests/test_core.py**, **tests/test_api.py**, **tests/test_behavior.py**).
* Confirmed valid prediction responses (**200**), strict payload validation rejections (**422**), and model/readiness degradation responses (**503**).
* Merged Pull Requests **#1** and **#2** into **main** and verified green workflow runs on **main** (including runs **#14** and **#18**), followed by tag/release **v1.0.0** verification on workflow run **#15** (**build-and-test**).

---

## **Independent Test-Set Evaluation**

* Evaluated request payloads and endpoint responses against expected status codes (**200**, **422**, and **503**) and output fields (**priority**, **score**, **model_version**).
* Tested edge cases including out-of-range or malformed inputs and missing/unavailable model states to verify deterministic error handling.

---

## **Threshold & Edge-Case Strategy**

* Enforced the priority threshold rule **score >= 0.5** for **high** priority and **score < 0.5** for **normal** priority in **app/domain.py**.
* Executed a controlled regression check by switching to **score > 0.5** to confirm test failure on the exact **0.5** boundary (**Red Run** workflow run **49505389369**), then restored **score >= 0.5** and confirmed passing checks (**Green Run** workflow run **49506648622**).

---

## **Architecture & Workflow Diagram**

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

---

## **Real-Time & Multi-Stage Workflow Progression**

* Tracked iterative development across engineering stages under **STAGE = 3** in **Copy_of_Awlawiya.ipynb** and GitHub branches/PRs (**#1** and **#2**).
* Linked notebook execution outputs (**Saved REVIEW.md**) with repository merges on **main** and automated GitHub Actions verification.

---

## **Additional Service Capabilities: Readiness, Health & Error Handling**

* **Health & Readiness Checks:** Separates basic service liveness from readiness/model availability so callers receive **503** when the model is not ready.
* **Configuration & Versioning:** Centralizes settings and **MODEL_PATH** handling in **app/settings.py** and **app/model_adapter.py** while returning **model_version** in prediction responses.

---

## **Deployment, Release & CI/CD**

* Automated CI checks run via GitHub Actions (**build-and-test**) on pull requests, **main**, and release tags.
* Published release/tag **v1.0.0** on **main** and verified workflow run **#15** (**49520343195**) alongside merged PRs **#1** and **#2**.

---

## **Key Links & Runs**

* **Repository:** https://github.com/awlawiya-ebtihal/awlawiya-ebtihal
* **Merged PR (#1):** https://github.com/awlawiya-ebtihal/awlawiya-ebtihal/pull/1
* **Merged PR (#2):** https://github.com/awlawiya-ebtihal/awlawiya-ebtihal/pull/2
* **Red Run (score > 0.5):** https://github.com/awlawiya-ebtihal/awlawiya-ebtihal/actions/runs/49505389369
* **Green Run (score >= 0.5):** https://github.com/awlawiya-ebtihal/awlawiya-ebtihal/actions/runs/49506648622
* **Release / Tag v1.0.0:** https://github.com/awlawiya-ebtihal/awlawiya-ebtihal/releases/tag/v1.0.0
* **v1.0.0 Workflow Run (#15):** https://github.com/awlawiya-ebtihal/awlawiya-ebtihal/actions/runs/49520343195

---

## **Technical Pipeline**

1. **Domain & API Implementation:** Build **app/domain.py**, **app/model_adapter.py**, **app/settings.py**, and **app/main.py** with clear separation of responsibilities.
2. **Validation & Error Contracts:** Enforce strict schema validation (**200** for valid requests, **422** for malformed/out-of-range/extra fields, and **503** when readiness or model loading fails).
3. **Unit & API Testing:** Run **pytest** across core, API, and behavior tests, including threshold boundary checks at **0.5** and regression verification (**score > 0.5** vs. **score >= 0.5**).
4. **Pull Requests & CI Checks:** Push changes to branches/PRs, confirm GitHub Actions checks pass, and merge PRs **#1** and **#2** into **main**.
5. **Notebook & Review Documentation:** Execute and save **REVIEW.md** inside **Copy_of_Awlawiya.ipynb**, merge updates into **main**, and document the project in **README.md**.
6. **Release & Tag Verification:** Create release/tag **v1.0.0** on **main** and confirm the corresponding GitHub Actions run (**#15**) succeeds.

---

## **Repository Structure**

* **app/** — FastAPI service (**__init__.py**, **domain.py**, **model_adapter.py**, **settings.py**, **main.py**)
* **tests/** — Test suites (**test_core.py**, **test_api.py**, **test_behavior.py**)
* **.github/workflows/** — GitHub Actions CI workflows
* **Copy_of_Awlawiya.ipynb** — Google Colab implementation, checks, and **REVIEW.md** generation
* **README.md** — Project documentation, architecture diagram, verification summary, and links

---

## **Quick Start**

### **Clone and Inspect the Repository**

* Run `git clone https://github.com/awlawiya-ebtihal/awlawiya-ebtihal.git` and `cd awlawiya-ebtihal` to access the source files, tests, and workflows.

### **Run the Executed Notebook**

* Open **Copy_of_Awlawiya.ipynb** in Google Colab, review the implemented modules and tests, and inspect the generated **REVIEW.md** output (**Saved REVIEW.md**).

### **Run Tests & Service Locally**

* Run `pytest -q` from the repository root to execute the unit, API, and behavior test suite.

---

## **Interpretation and Limitations**

* Workflow run **#15** on **v1.0.0** passed **build-and-test**; the current workflow configuration does not include an image digest step, **staging PASS** log output, or a GitHub Actions artifact.
* The notebook (**Copy_of_Awlawiya.ipynb**) includes the executed **REVIEW.md** generation cell (**Saved REVIEW.md**) and has been merged into **main**.
* Automated priority rules and thresholds support consistent triage and should be paired with domain policies and operational review before production deployment.

---

## **Training-Program Attribution**

This project was completed for the **AI Software Engineering for AI Systems** program, delivered by **SDAIA Academy** via **Learning Space**.

**Training-program reference:** **SDAIA Academy** on GitHub — https://github.com/SDAIAAcademy
