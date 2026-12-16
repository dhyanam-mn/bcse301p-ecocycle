# EcoCycle — E-waste Pickup and Recycling Management System

* **Course:** BCSE301P Software Engineering Lab (SCOPE, VIT Vellore)
* **Project:** #11 — EcoCycle: E-waste Pickup and Recycling Management System
* **Student:** Dhyanam Mahajan (`24BCE2531`)
* **Faculty:** Dr. Anil Kumar Kakelli
* **Repository:** [`dhyanam-mn/bcse301p-ecocycle`](https://github.com/dhyanam-mn/bcse301p-ecocycle)
* **Process Model:** Solo-Tailored Scrum + Spiral Risk Sprint 0 (Weighted Score: `4.40 / 5.00`)

---

## Project Overview

**EcoCycle** connects citizens directly with verified e-waste collectors and certified recyclers to solve improper electronic waste disposal. Citizens schedule doorstep pickups, track live request status (`Requested → Assigned → Picked Up → Recycled → Paid`), and redeem earned credit points via an external **Payment Gateway**, while collectors receive locality-grouped pickup routes and recyclers verify processed material batches.

---

## Repository Structure

```text
├── README.md                                  # Project summary, diagrams & roadmap
├── docs/
│   ├── exp1-process-model.md                  # Exp 1: Process model selection & 10 user stories (tag: exp1-final)
│   ├── exp1-decision-matrix.xlsx              # Exp 1: Formula-driven weighted decision matrix & backlog
│   ├── BCSE301P_Exp1_Process_Model_Report_24BCE2531.pdf
│   ├── images/                                # Exp 1 charts & workflow diagrams
│   ├── exp2-wbs/                              # Exp 2: WBS views, dictionary, COCOMO/PERT & schedule (tag: exp2-final)
│   │   ├── README.md                          # Exp 2 summary with embedded diagrams & tables
│   │   ├── WBS_Dictionary.md                  # WBS dictionary entries for key work packages
│   │   ├── 1_WBS_Product_Based.drawio         # + rendered PNG/SVG in images/
│   │   ├── 2_WBS_Process_Based.drawio         # + rendered PNG/SVG in images/
│   │   ├── 3_WBS_Geographic_Based.drawio      # + rendered PNG/SVG in images/
│   │   ├── 4_WBS_Role_Based.drawio            # + rendered PNG/SVG in images/
│   │   ├── EcoCycle_COCOMO_PERT_Estimation.xlsx
│   │   ├── EcoCycle_ProjectLibre_Plan.xml
│   │   ├── EcoCycle_Gantt_Chart.pdf
│   │   └── Experiment_2_WBS_and_Estimation_24BCE2531.pdf
│   ├── exp3-erd/                              # Upcoming: ERD (.mwb, schema.sql)
│   ├── exp4-dfd/                              # Upcoming: Data Flow Diagrams (.drawio, data dictionary)
│   ├── exp5-behaviour/                        # Upcoming: State & Activity diagrams
│   ├── exp6-usecase-class/                    # Upcoming: Use Case & Class diagrams
│   ├── exp7-interaction/                      # Upcoming: Sequence & Communication diagrams
│   ├── exp8-architecture/                     # Upcoming: Component & Deployment architecture
│   ├── exp9-testing/                          # Upcoming: Test plan & suites
│   └── exp10-ui/                              # Upcoming: UI prototype
├── src/                                       # Application source code (upcoming sprints)
├── tests/                                     # Automated test suites (upcoming sprints)
└── .github/workflows/ci.yml                   # Repository structure & artefact validation CI
```

---

## Completed Experiments & Direct Diagrams

### Experiment 1 — Process Model Selection (`exp1-final`)
* **Report:** [`docs/exp1-process-model.md`](docs/exp1-process-model.md) • [`docs/BCSE301P_Exp1_Process_Model_Report_24BCE2531.pdf`](docs/BCSE301P_Exp1_Process_Model_Report_24BCE2531.pdf)
* **Spreadsheet:** [`docs/exp1-decision-matrix.xlsx`](docs/exp1-decision-matrix.xlsx)

![Weighted Decision Matrix](docs/images/exp1_weighted_decision_matrix.png)
![Solo-Tailored Scrum + Sprint 0 Workflow](docs/images/exp1_scrum_sprint0_workflow.png)

---

### Experiment 2 — Work Breakdown Structure & Estimation (`exp2-final`)
* **Folder & Full Docs:** [`docs/exp2-wbs/README.md`](docs/exp2-wbs/README.md) • [`docs/exp2-wbs/WBS_Dictionary.md`](docs/exp2-wbs/WBS_Dictionary.md)
* **Estimation & Schedule:** [`EcoCycle_COCOMO_PERT_Estimation.xlsx`](docs/exp2-wbs/EcoCycle_COCOMO_PERT_Estimation.xlsx) • [`EcoCycle_ProjectLibre_Plan.xml`](docs/exp2-wbs/EcoCycle_ProjectLibre_Plan.xml) • [`EcoCycle_Gantt_Chart.pdf`](docs/exp2-wbs/EcoCycle_Gantt_Chart.pdf)

| Product-Based WBS | Process-Based WBS |
| :---: | :---: |
| ![Product-Based WBS](docs/exp2-wbs/images/1_WBS_Product_Based.png) | ![Process-Based WBS](docs/exp2-wbs/images/2_WBS_Process_Based.png) |

| Geographic-Based WBS | Role-Based WBS |
| :---: | :---: |
| ![Geographic-Based WBS](docs/exp2-wbs/images/3_WBS_Geographic_Based.png) | ![Role-Based WBS](docs/exp2-wbs/images/4_WBS_Role_Based.png) |

#### Gantt Chart & Critical Path (`35.1` Working Days)
![EcoCycle Gantt Chart](docs/exp2-wbs/images/EcoCycle_Gantt_Critical_Path.png)

---

## Git Workflow & Tagging Convention
* **Main Branch:** Protected; changes arrive via feature branches (`feature/expN-...`) and pull requests.
* **Commit Style:** Conventional prefixes such as `docs(exp1): ...`, `docs(exp2): ...`.
* **Evaluation Tags:**
  * `exp1-final` — Experiment 1 Process Model Selection & Initial Backlog
  * `exp2-final` — Experiment 2 Four WBS Views, COCOMO/PERT Workbook & Schedule
