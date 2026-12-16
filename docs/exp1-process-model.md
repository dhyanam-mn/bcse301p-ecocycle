# Experiment 1: Analysis and Identification of Suitable Process Models

| Field | Details |
| :--- | :--- |
| **Course** | BCSE301P Software Engineering Lab (SCOPE, VIT Vellore) |
| **Experiment** | 1 of 10 |
| **Date** | December 9, 2026 |
| **Faculty** | Dr. Anil Kumar Kakelli |
| **Student Name** | Dhyanam Mahajan |
| **Register No.** | 24BCE2531 |
| **Project Title** | EcoCycle — E-waste Pickup and Recycling Management System (Project #11) |
| **Repository Link** | `https://github.com/dhyanam-mn/bcse301p-ecocycle` (`docs/exp1-process-model.md`) |
| **Release Tag** | `exp1-final` |

---

## Aim
To analyse the characteristics of the **EcoCycle (E-waste Pickup and Recycling Management System)** project and select, with written justification and a weighted decision matrix, the most suitable software process model.

## Tools Used (with Versions)
* **Git** (`v2.53.0.windows.2`) & **GitHub** — Version control, branching, pull requests, and release tagging (`exp1-final`)
* **GitHub Projects** — Kanban/Scrum backlog board (`Backlog`, `Sprint`, `In Progress`, `Review`, `Done`)
* **Microsoft Excel / LibreOffice Calc** — Weighted decision matrix workbook ([exp1-decision-matrix.xlsx](exp1-decision-matrix.xlsx))
* **Markdown & Google Chrome / ReportLab** — Structured lab documentation and PDF report generation
* **Python / Matplotlib** (`Python 3.11.0`) — Decision matrix bar chart and workflow diagram generation

---

## Brief Theory
A software process model defines the structured sequence of activities, engineering artefacts, roles, and feedback loops used to build and evolve a software system. Choosing an appropriate process model is critical because no single lifecycle suits every project: classical plan-driven models such as **Waterfall** and the **V-Model** excel when requirements are frozen and regulatory traceability is paramount, but struggle when user workflows evolve mid-project. Evolutionary models such as **Incremental** delivery, **Prototyping**, and the risk-driven **Spiral** model reduce uncertainty by delivering functional slices or building targeted risk prototypes early. **Rational Unified Process (RUP)** pairs iterative phases with formal UML modelling, while **Scrum (Agile)** organizes work into fixed-length sprints guided by a prioritized Product Backlog, continuous stakeholder feedback, and regular retrospectives. Modern engineering teams evaluate project characteristics—requirement stability, technical risk, need for early delivery, user accessibility, team size, and documentation overhead—using a quantitative **Weighted Decision Matrix** and tailor the winning model to fit real-world constraints.

---

## Procedure Followed & Deviations
1. **Project Selection & Scope Definition:** Selected **Project #11 (E-waste Pickup and Recycling)** from the BCSE301P lab list, defining four core actors (Citizen, Collector, Recycler, and External Payment Gateway) and key design-depth features (locality pickup routing and credit-point payouts).
2. **Project Factor Rating:** Evaluated EcoCycle on a 1–5 scale across six core engineering factors.
3. **Model Shortlisting & Weighted Decision Matrix:** Shortlisted six candidate process models (Waterfall, V-Model, Incremental, Spiral, RUP, Scrum), assigned criterion weights summing to 100, scored each model from 1–5, and computed weighted scores in [exp1-decision-matrix.xlsx](exp1-decision-matrix.xlsx).
4. **Tailoring & Initial Product Backlog:** Adapted the winning **Scrum** model with a 1-week Spiral-inspired **Sprint 0** and authored 10 initial user stories (`US-01` through `US-10`).
5. **Deviation Note (Solo Submission):** In contrast to a 4-person team rotating roles every three experiments, this project is executed as an individual submission by **Dhyanam Mahajan (`24BCE2531`)**, who assumes all four roles (Product Owner, Architect, Quality Lead, and Scrum Master / Repository Owner) with structured self-audit checklists and AI-assisted diagram reviews before each release tag.

---

## 1. Project Title, Student Details and Roles

**Project Title:** EcoCycle — E-waste Pickup and Recycling Management System (Project #11 from Lab List • Individual Submission)

| Student Name | Register No. | Roles Assumed | Key Responsibilities |
| :--- | :--- | :--- | :--- |
| **Dhyanam Mahajan** | `24BCE2531` | Product Owner, Architect, Quality Lead & Scrum Master | Maintains backlog and scope consistency; creates UML, ERD, WBS, and DFD models; conducts cross-experiment quality audits; manages Git commits, tags, and Kanban/Scrum board. |

---

## 2. Project Description

**EcoCycle (E-waste Pickup and Recycling)** is a web and mobile-friendly platform designed to solve the problem of improper electronic waste disposal by connecting citizens directly with verified waste collectors and certified recyclers. Citizens can schedule doorstep pickups by listing their e-waste items (such as old phones, laptops, batteries, and appliances), track collector arrival, and earn redeemable credit points or direct payouts once the waste is weighed and verified. Collectors receive optimized pickup routes for assigned requests, recyclers log processed material batches, and an external **Payment Gateway** handles financial payouts and reward settlements.

---

## 3. Project Characteristics

The project is evaluated across six core engineering factors on a scale from **1 (Low)** to **5 (High)**:

| Project Factor | Rating (1–5) | One-Line Reason |
| :--- | :---: | :--- |
| **Requirement clarity** | 3 | Core pickup booking and credit-point workflows are clear, but e-waste pricing tiers and collector routing rules require refinement. |
| **Expected requirement change** | 4 | Credit conversion formulas, accepted e-waste categories, and pickup time-slot rules will evolve after user and collector feedback. |
| **Technical risk** | 4 | Integrating an external payment gateway, pickup route optimization, and accurate credit-point ledger accounting carries moderate-to-high technical risk. |
| **Need for early delivery** | 4 | Releasing a working pickup-request module early allows validating citizen and collector workflows before adding automated route optimization. |
| **Availability of users for feedback** | 4 | Peers, faculty, and local waste handlers are easily reachable to test the booking interface and pickup verification flow. |
| **Need for formal documentation or compliance** | 3 | Financial payouts, credit ledgers, and multi-actor handoffs require clear UML models and auditability, though not strict government certification. |

---

## 4. Models Considered

1. **Waterfall Model:** A sequential, plan-driven model where phases (Requirements, Design, Implementation, Testing, Deployment) run once in strict order without overlapping or backtracking.
2. **V-Model (Verification & Validation):** A disciplined extension of Waterfall that pairs every development phase directly with a corresponding testing phase (e.g., System Design ↔ System Testing) to ensure strict traceability.
3. **Incremental Model:** An evolutionary approach where the software is designed upfront and delivered in planned functional slices (increments), with each release adding complete, working features.
4. **Spiral Model:** A risk-driven iterative model that cycles repeatedly through four quadrants—Planning, Risk Analysis, Engineering, and Evaluation—to catch technical or operational failures early.
5. **Rational Unified Process (RUP):** A use-case-driven, object-oriented iterative framework divided into four structured phases (*Inception, Elaboration, Construction, Transition*) with strong UML documentation.
6. **Scrum (Agile):** An iterative, lightweight agile framework where work is delivered in fixed-length Sprints using a prioritized Product Backlog, sprint reviews, and retrospectives.

---

## 5. Weighted Decision Matrix

Six weighted selection criteria summing to **100** were defined. Each model is scored from **1 (Poor fit)** to **5 (Ideal fit)** using:

$$\text{Weighted Score} = \frac{\sum (\text{Weight} \times \text{Score})}{100}$$

| Selection Criterion | Weight | Waterfall | V-Model | Incremental | Spiral | RUP | Scrum |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Handles changing requirements** (e-waste rates & credit rules) | 25 | 1 | 1 | 3 | 4 | 3 | **5** |
| **Risk & complexity control** (pickup routing & payment gateway) | 20 | 2 | 3 | 3 | **5** | 4 | 4 |
| **Early working release** (basic booking before auto-routing) | 20 | 1 | 1 | 4 | 2 | 3 | **5** |
| **Frequent user feedback** (citizen & collector UI testing) | 15 | 1 | 1 | 3 | 3 | 3 | **5** |
| **Fits a solo student developer** (low process overhead) | 10 | 4 | 3 | 4 | 2 | 2 | **4** |
| **Documentation and traceability** (UML & payment audit logs) | 10 | **5** | **5** | 3 | 4 | **5** | 2 |
| **Weighted Score (out of 5.00)** | **100** | **1.90** | **2.00** | **3.30** | **3.45** | **3.30** | **4.40** |

**Calculation Verification:**
* **Waterfall:** `[(25×1) + (20×2) + (20×1) + (15×1) + (10×4) + (10×5)] ÷ 100 = 190 ÷ 100 = 1.90`
* **V-Model:** `[(25×1) + (20×3) + (20×1) + (15×1) + (10×3) + (10×5)] ÷ 100 = 200 ÷ 100 = 2.00`
* **Incremental:** `[(25×3) + (20×3) + (20×4) + (15×3) + (10×4) + (10×3)] ÷ 100 = 330 ÷ 100 = 3.30`
* **Spiral:** `[(25×4) + (20×5) + (20×2) + (15×3) + (10×2) + (10×4)] ÷ 100 = 345 ÷ 100 = 3.45`
* **RUP:** `[(25×3) + (20×4) + (20×3) + (15×3) + (10×2) + (10×5)] ÷ 100 = 330 ÷ 100 = 3.30`
* **Scrum:** `[(25×5) + (20×4) + (20×5) + (15×5) + (10×4) + (10×2)] ÷ 100 = 440 ÷ 100 = 4.40`

![Weighted Decision Matrix Comparison](images/exp1_weighted_decision_matrix.png)
*Figure 1: Weighted Decision Matrix scores comparing six candidate process models for EcoCycle (Scrum selected at 4.40 / 5.00).*

---

## 6. Selected Model and Justification

> **Decision:** Select **Scrum (Weighted Score: 4.40 / 5.00)**, tailored for a solo student developer with a **1-week Spiral-inspired Risk & Prototyping Sprint (Sprint 0)** to resolve technical risks upfront.

1. **Iterative Delivery of Multi-Actor Workflows:** EcoCycle spans four actors (Citizen, Collector, Recycler, Payment Gateway). Breaking work into sprints allows delivering one functional slice at a time—Citizen Pickup Booking (Sprint 1), Collector Route Assignment (Sprint 2), and Recycler Verification & Payouts (Sprint 3).
2. **Adaptability to Evolving Pricing & Credit Rules:** Valuation rates for e-waste categories and credit-point redemption rules will evolve after testing; Scrum's prioritized Product Backlog allows adjusting rules between sprints without reworking completed modules.
3. **Continuous User & Peer Feedback:** Sprint Reviews at the end of each lab iteration enable gathering rapid usability feedback from classmates and faculty on citizen and collector interfaces.
4. **Early Mitigation of Routing & Payment Risks (Hybrid Sprint 0):** Because **Spiral (3.45)** scored highest on risk control, adding a dedicated Sprint 0 spike mitigates third-party Payment Gateway sandbox API integration and locality-based pickup grouping risks before full build.

---

## 7. Tailoring for a Solo Developer

![EcoCycle Solo-Tailored Scrum + Sprint 0 Workflow](images/exp1_scrum_sprint0_workflow.png)
*Figure 2: Solo-tailored Scrum + Spiral Sprint 0 workflow, ceremonies, and Definition of Done across Experiments 1–10.*

* **Iteration Length:** A 1-week **Sprint 0** (UI wireframing, Payment Gateway sandbox spike, and pickup routing feasibility check), followed by **Sprints 1–9** aligned with Lab Experiments 2–10.
* **Ceremonies (Solo Adaptation):**
  * *Sprint Planning (20 mins at lab start):* Prioritize backlog cards on GitHub Projects.
  * *Personal Daily Check-in & Work Log (5 mins):* Track progress via Git commits and board movement (`Backlog → Sprint → In Progress → Review → Done`).
  * *Sprint Review & Quality Self-Audit (20 mins before tagging):* Demo diagrams/code to peers or faculty and run a cross-experiment consistency checklist.
  * *Sprint Retrospective (10 mins after submission):* Record evaluation feedback and refine the next sprint's workflow.
* **Artefacts & Tailored Definition of Done (DoD):** Product Backlog, Sprint Backlog, Working Increment, and formal Software Engineering artefacts (`WBS/Gantt` in Exp 2, `ERD/SQL` in Exp 3, `DFDs` in Exp 4, `State/Activity` in Exp 5, `Use Case & Class` in Exp 6, `Interaction` in Exp 7, `Architecture` in Exp 8, `Test Suites` in Exp 9, `UI Prototype` in Exp 10). No card moves to *Done* until its diagram is updated, cross-checked against prior experiments, and committed to GitHub.

---

## 8. Risks of the Chosen Model and Mitigation Strategies

| Risk in Solo Tailored Scrum | Impact on Project | Mitigation Strategy |
| :--- | :--- | :--- |
| **1. Weak or outdated design documentation** | Diagrams across Experiments 3–8 may drift out of sync as features evolve. | Enforce a strict Definition of Done requiring UML/ERD updates and a self-audit checklist before tagging any release. |
| **2. Scope creep during sprints** | Adding extras (live GPS map tracking or AI waste recognition) could overwhelm a solo developer. | Freeze the Sprint Backlog once Sprint Planning ends; keep extra ideas in `Backlog` as stretch goals. |
| **3. Integration failure with Payment Gateway / Routing** | Late discovery of API or routing bugs could block end-to-end payout testing. | Execute a dedicated Sprint 0 technical spike using mock/sandbox payment APIs and simple locality-based grouping first. |
| **4. Lack of peer code/diagram review** | Blind spots in UML notation or ERD normalization when working alone. | Use structured lab-manual checklists and AI-assisted diagram reviews (logged in the AI declaration) before finalizing each tag. |

---

## 9. Initial Product Backlog (10 User Stories for GitHub Projects)

Tracked on the GitHub Projects Scrum board with columns `Backlog`, `Sprint`, `In Progress`, `Review`, and `Done`:

| ID | Actor | User Story |
| :--- | :--- | :--- |
| **US-01** | Citizen | As a citizen, I want to register and log in using my email/phone so that I can manage my e-waste pickup requests and credit balance. |
| **US-02** | Citizen | As a citizen, I want to submit an e-waste pickup request by selecting item categories, estimated weight, and a preferred time slot so that my waste is collected from home. |
| **US-03** | Citizen | As a citizen, I want to view an estimated credit-point payout before confirming my pickup request so that I know the value of my e-waste. |
| **US-04** | System / Admin | As an administrator, I want to group pending pickup requests by locality and assign them to available collectors so that collection routes are efficient. |
| **US-05** | Collector | As a collector, I want to view my assigned daily pickup list in optimized route order with citizen addresses so that I can complete collections on time. |
| **US-06** | Collector | As a collector, I want to verify item categories, record actual weight at the doorstep, and generate a pickup receipt so that the handover is accurate. |
| **US-07** | Recycler | As a recycler, I want to log received e-waste batches from collectors and confirm recycling status so that credit points are unlocked for the citizen. |
| **US-08** | Citizen & Payment Gateway | As a citizen, I want to redeem my earned credit points for a direct bank/UPI payout via the payment gateway so that I receive monetary rewards. |
| **US-09** | Payment Gateway | As a system, I want to log transaction IDs and handle payment gateway success/failure callbacks so that wallet balances remain consistent and auditable. |
| **US-10** | Citizen | As a citizen, I want to track the live status of my request (`Requested → Assigned → Picked Up → Recycled → Paid`) so that I have full visibility. |

---

## 10. Consistency Check Against Earlier Experiments
*Baseline Experiment (Experiment 1 of 10):* Establishes the authoritative scope for **EcoCycle (Project #11)**—the four actors (`Citizen`, `Collector`, `Recycler`, `Payment Gateway`), the ten backlog user stories (`US-01` to `US-10`), the **Solo-Tailored Scrum + Sprint 0** lifecycle, and the repository structure (`docs/`, `src/`, `tests/`, `.github/workflows/`) and tagging convention (`exp1-final`) used by all subsequent experiments.

---

## 11. Result
Analysed the engineering characteristics of the **EcoCycle (E-waste Pickup and Recycling Management System)** project, evaluated six candidate software process models (Waterfall, V-Model, Incremental, Spiral, RUP, Scrum) using a weighted decision matrix in [exp1-decision-matrix.xlsx](exp1-decision-matrix.xlsx), and selected a solo-tailored **Scrum + Sprint 0** process model with a top weighted score of **4.40 / 5.00**, establishing a 10-story initial Product Backlog for Experiment 2 onward.

---

## 12. AI-Use Declaration
* **Prompted for:** Structuring the report against the BCSE301P Experiment 1 template, verifying weighted decision matrix arithmetic, formatting the 10 user stories, and generating visual comparison charts (`exp1_weighted_decision_matrix.png`, `exp1_scrum_sprint0_workflow.png`).
* **Accepted:** Report layout, formula verification (`Σ(Weight × Score) ÷ 100`), and concise viva summaries.
* **Corrected / Customized:** Adjusted team-role tailoring and Git ceremonies to reflect an individual submission (`24BCE2531`) rather than a 4-person team, added the missing Brief Theory, Procedure & Deviations, and Consistency Check baseline sections, and ensured all 4 actors from Lab List Project #11 are explicitly represented across `US-01`–`US-10`.

---

## Viva Questions and Answers

1. **Why is the waterfall model a poor fit for most web applications today?**
   * *Changing requirements:* Web apps evolve continuously based on user analytics and feedback, whereas Waterfall freezes requirements upfront.
   * *Delayed user feedback:* Users do not see a working product until final deployment, making late UI or workflow changes expensive.
2. **How does the V-Model link each development phase to a test level?**
   * Requirements Analysis ↔ Acceptance Testing; System Design ↔ System Testing; Architecture/HLD ↔ Integration Testing; Module/Detailed Design ↔ Unit Testing.
3. **What is the difference between incremental and iterative development?**
   * *Incremental* delivers complete functional slices piece-by-piece (e.g., Booking → Routing → Payments). *Iterative* builds a rough working version early and repeatedly refines it over cycles based on feedback.
4. **Why is risk analysis central to the spiral model?**
   * Spiral targets high-risk systems; evaluating technical, cost, and schedule risks at the start of every cycle enables targeted prototypes before major resource commitment.
5. **When should a prototype be thrown away rather than evolved?**
   * Throw away a prototype when built rapidly with hardcoded data or non-scalable shortcuts strictly to clarify UI or feasibility; evolving messy prototype code introduces severe technical debt.
6. **Name the three Scrum roles, the five events and the three artefacts.**
   * *Roles:* Product Owner, Scrum Master, Developers. *Events:* The Sprint, Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective. *Artefacts:* Product Backlog, Sprint Backlog, Increment.
7. **Which XP practices support quality, and how?**
   * Test-Driven Development (verifiable requirements & regression safety), Pair Programming (continuous review), Continuous Integration (early conflict detection), and Simple Design & Refactoring (maintainability).
8. **Can a team combine two process models? Give an example.**
   * Yes. For example, **Spiral/Prototyping + Scrum** runs a short risk-analysis and prototyping sprint (Sprint 0) to test external payment APIs and UI flows, followed by standard iterative sprints.
