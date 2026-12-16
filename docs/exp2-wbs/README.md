# Experiment 2: Work Breakdown Structure (WBS) and Estimation

| Field | Details |
| :--- | :--- |
| **Course** | BCSE301P Software Engineering Lab (SCOPE, VIT Vellore) |
| **Experiment** | 2 of 10 (Lab Sessions 2 & 3) |
| **Date** | December 16, 2026 |
| **Faculty** | Dr. Anil Kumar Kakelli |
| **Student Name** | Dhyanam Mahajan (`24BCE2531`) |
| **Project** | EcoCycle — E-waste Pickup and Recycling Management System (Project #11) |
| **Repository Link** | `https://github.com/dhyanam-mn/bcse301p-ecocycle` (`docs/exp2-wbs/`) |
| **Release Tag** | `exp2-final` |

---

## Repository Contents (`docs/exp2-wbs/`)

| File | Purpose |
| :--- | :--- |
| [`Experiment_2_WBS_and_Estimation_24BCE2531.pdf`](Experiment_2_WBS_and_Estimation_24BCE2531.pdf) | Complete Experiment 2 lab record (WBS views, WBS dictionary, COCOMO/PERT calculations, Gantt chart, consistency check, viva Q&As). |
| [`WBS_Dictionary.md`](WBS_Dictionary.md) | Dedicated WBS Dictionary covering 6 key work packages (`1.2, 2.1, 2.2, 3.2, 4.2, 6.1`) with deliverables, owners, and acceptance criteria. |
| [`1_WBS_Product_Based.drawio`](1_WBS_Product_Based.drawio) / [PNG](images/1_WBS_Product_Based.png) | Primary 3-level Product-Based WBS (6 Level-1 deliverables, 14 Level-2 work packages, 100% rule). |
| [`2_WBS_Process_Based.drawio`](2_WBS_Process_Based.drawio) / [PNG](images/2_WBS_Process_Based.png) | Process-Based WBS reorganizing all 14 work packages across 4 lifecycle phases. |
| [`3_WBS_Geographic_Based.drawio`](3_WBS_Geographic_Based.drawio) / [PNG](images/3_WBS_Geographic_Based.png) | Geographic-Based WBS organizing work packages across Vellore Hub, Chennai Hub, and Cloud/DevOps. |
| [`4_WBS_Role_Based.drawio`](4_WBS_Role_Based.drawio) / [PNG](images/4_WBS_Role_Based.png) | Role-Based WBS mapping all 14 work packages across PO/Scrum Master, System Architect, Full-Stack Developer, and Quality Lead. |
| [`EcoCycle_COCOMO_PERT_Estimation.xlsx`](EcoCycle_COCOMO_PERT_Estimation.xlsx) | Formula-driven Excel workbook for Basic COCOMO (Organic Mode, 5.5 KLOC) and Three-Point PERT (`O`, `M`, `P`, `Te`, `σ`, `σ²`, 8–80 hr check). |
| [`EcoCycle_ProjectLibre_Plan.xml`](EcoCycle_ProjectLibre_Plan.xml) | ProjectLibre / MS Project XML schedule with all 14 work packages, Finish-to-Start links, milestones (`M0`–`M4`), and resource assignments. |
| [`EcoCycle_Gantt_Chart.pdf`](EcoCycle_Gantt_Chart.pdf) / [PNG](images/EcoCycle_Gantt_Critical_Path.png) | Standalone Gantt chart showing Finish-to-Start dependencies, milestones (`M0`–`M4`), and the `35.1`-day critical path. |

---

## 1. Four WBS Views (100% Scope Coverage — 14 Work Packages)

All four perspectives decompose **100%** of EcoCycle's scope (`US-01` through `US-10`) into the exact same **14 Level-2 work packages**, each obeying the **8–80 hour rule** (`12.0 hrs` to `34.2 hrs`).

### 1.1 Product-Based WBS (Primary View — 6 Deliverables, 14 Work Packages)
![Product-Based WBS](images/1_WBS_Product_Based.png)

### 1.2 Process-Based WBS (4 Lifecycle Phases, 14 Work Packages)
![Process-Based WBS](images/2_WBS_Process_Based.png)

### 1.3 Geographic-Based WBS (3 Delivery Hubs, 14 Work Packages)
*Deviation Note:* Because EcoCycle is an individual submission, the Geographic view models two simulated delivery hubs—**Vellore Hub** (backend, DB, payment API) and **Chennai Hub** (citizen/collector/recycler UI)—plus **Cloud & DevOps**.

![Geographic-Based WBS](images/3_WBS_Geographic_Based.png)

### 1.4 Role-Based WBS (4 Solo-Assumed Roles, 14 Work Packages)
![Role-Based WBS](images/4_WBS_Role_Based.png)

| WBS View | Level-1 Organizational Breakdown | Mapped Work Packages (100% Total) |
| :--- | :--- | :--- |
| **1. Product-Based** | `1.0` Citizen Portal & Booking • `2.0` Collector Routing & Handover • `3.0` Recycler Batch Processing • `4.0` Credit Ledger & Payment Gateway • `5.0` Admin & Pricing Config • `6.0` Project Mgmt & QA | `1.1–1.4` (4), `2.1–2.3` (3), `3.1–3.2` (2), `4.1–4.2` (2), `5.1` (1), `6.1–6.2` (2) = **14 WPs** |
| **2. Process-Based** | `1.0` Project Mgmt & Sprint 0 Spike • `2.0` Core Backend & UI Build • `3.0` Routing & API Integration • `4.0` Verification, Audits & QA | `6.1` (1), `1.1–1.4, 2.2–2.3, 3.1–3.2, 4.1, 5.1` (10), `2.1, 4.2` (2), `6.2` (1) = **14 WPs** |
| **3. Geographic-Based** | `1.0` Vellore Hub • `2.0` Chennai Hub • `3.0` Cloud & DevOps | Vellore: `1.1, 2.1, 3.2, 4.1, 4.2, 5.1` (6), Chennai: `1.2–1.4, 2.2–2.3, 3.1` (6), Cloud: `6.1–6.2` (2) = **14 WPs** |
| **4. Role-Based** | `1.0` PO & Scrum Master • `2.0` System Architect • `3.0` Full-Stack Developer • `4.0` Quality Lead | PO/SM: `5.1, 6.1` (2), Architect: `2.1, 4.2` (2), Dev: `1.1–1.4, 2.2–2.3, 3.1–3.2, 4.1` (9), QA: `6.2` (1) = **14 WPs** |

---

## 2. Macro-Level Estimation: Basic COCOMO (Organic Mode)

* **Size Estimate:** `5.5 KLOC` (5,500 lines of code across 14 work packages)
* **Effort ($E$):** $E = 2.4 \times (5.5)^{1.05} = 2.4 \times 5.9866 = \mathbf{14.37\text{ person-months}}$
* **Duration ($D$):** $D = 2.5 \times (14.3745)^{0.38} = 2.5 \times 2.7535 = \mathbf{6.88\text{ months}}$
* **Average Staffing:** $\text{Staff} = 14.3745 \div 6.8837 = \mathbf{2.09\text{ full-time persons}}$
* **Estimated Cost (at ₹60,000 / person-month):** $\text{Cost} = 14.3745 \times 60{,}000 = \mathbf{₹8{,}62{,}468.65}$ (~₹8.62 Lakh)

---

## 3. Micro-Level Estimation: Three-Point PERT & Critical Path

Using $T_e = (O + 4M + P)/6$ and $\sigma = (P - O)/6$, converted at **6 productive hours/day** (all WPs lie between `12.0 hrs` and `34.2 hrs`, satisfying the **8–80 hour rule**):

| ID | Work Package | US Ref | O | M | P | $T_e$ (d) | $\sigma$ (d) | Effort (hrs) | Critical? |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1** | Citizen Registration & Auth | `US-01` | 2 | 3 | 5 | 3.2 | 0.50 | 19.2 | **Yes** |
| **1.2** | E-Waste Pickup Request Form | `US-02` | 2 | 4 | 7 | 4.2 | 0.83 | 25.2 | **Yes** |
| **1.3** | Credit Valuation Estimator | `US-03` | 1 | 2 | 4 | 2.2 | 0.50 | 13.2 | No |
| **1.4** | Live Pickup Status Tracker | `US-10` | 2 | 3 | 5 | 3.2 | 0.50 | 19.2 | No |
| **2.1** | Locality Clustering & Route Assignment | `US-04, US-05` | 3 | 5 | 9 | 5.3 | 1.00 | 31.8 | **Yes** |
| **2.2** | Doorstep Verification & Weighing | `US-06` | 2 | 3 | 6 | 3.3 | 0.67 | 19.8 | **Yes** |
| **2.3** | Digital Pickup Receipt Generator | `US-06` | 1 | 2 | 3 | 2.0 | 0.33 | 12.0 | No |
| **3.1** | Recycler Batch Intake Log | `US-07` | 2 | 3 | 5 | 3.2 | 0.50 | 19.2 | **Yes** |
| **3.2** | Recycling Confirmation & Credit Unlock | `US-07` | 2 | 3 | 4 | 3.0 | 0.33 | 18.0 | **Yes** |
| **4.1** | Citizen Credit Wallet & Redemption | `US-08` | 2 | 4 | 6 | 4.0 | 0.67 | 24.0 | No |
| **4.2** | Payment Gateway API & Callback Handler | `US-08, US-09` | 3 | 5 | 11 | 5.7 | 1.33 | 34.2 | **Yes** |
| **5.1** | E-Waste Category & Rate Rules Engine | `US-04` | 2 | 3 | 5 | 3.2 | 0.50 | 19.2 | No |
| **6.1** | Sprint 0 Risk Spike & Architecture Setup | All US | 2 | 3 | 5 | 3.2 | 0.50 | 19.2 | **Yes** |
| **6.2** | Sprint Reviews, UML Audits & QA Testing | All US | 2 | 4 | 6 | 4.0 | 0.67 | 24.0 | **Yes** |
| **Total** | **14 Work Packages / Critical Path Span** | `US-01`–`US-10` | **28** | **47** | **81** | **49.7 d** | — | **298.2 hrs** | **35.1 d CP** |

### Gantt Chart & Critical Path (`35.1` Working Days)
![EcoCycle Gantt Chart and Critical Path](images/EcoCycle_Gantt_Critical_Path.png)

**Critical Path Sequence:**
`6.1 (3.2d) → M0 → 1.1 (3.2d) → 1.2 (4.2d) → M1 → 2.1 (5.3d) → 2.2 (3.3d) → M2 → 3.1 (3.2d) → 3.2 (3.0d) → 4.2 (5.7d) → M3 → 6.2 (4.0d) → M4` (**35.1 Days**)

---

## 4. Generating the Binary `.pod` File in ProjectLibre
ProjectLibre saves `.pod` files in a proprietary binary format using its desktop application:
1. Open **ProjectLibre** (`File → Open`) and load [`EcoCycle_ProjectLibre_Plan.xml`](EcoCycle_ProjectLibre_Plan.xml).
2. Verify the Gantt chart, Finish-to-Start links, resource assignments, and `35.1`-day critical path.
3. Click **File → Save Baseline** (Baseline 0), then **File → Save As** to save `EcoCycle_ProjectLibre_Plan.pod` in `docs/exp2-wbs/`.
