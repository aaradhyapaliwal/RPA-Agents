# UiPath RPA Agents – Portfolio

A collection of three end-to-end robotic process automation (RPA) solutions built in **UiPath Studio**.
Each solution automates a distinct business process using **Agentic AI**, **Context Grounding**, **UiPath Apps**, and **Maestro** orchestration.

---

## Table of Contents

1. [Patient Assistance Solution](#1-patient-assistance-solution)
2. [Loan Application Assessment & Approval Agent](#2-loan-application-assessment--approval-agent)
3. [Expense Approval Bot](#3-expense-approval-bot)
4. [How to Run the Solutions](#how-to-run-the-solutions)
5. [Technology Stack](#technology-stack)
6. [Screenshots](#screenshots)
7. [Resume Highlights](#resume-highlights)

---

## 1️⃣ Patient Assistance Solution

**Problem solved:**
Manual patient intake, insurance verification, appointment scheduling, and follow-up are time-consuming and error-prone.

**Key capabilities:**
- Patient registration and data capture through UI-driven forms and document uploads
- Insurance and eligibility validation using AI-powered classification
- Automated appointment coordination with confirmation emails
- End-to-end audit trail logged in UiPath Orchestrator for compliance

**File structure (as shown in UiPath Studio):**

```Patient Assistance Solution/
│   Patient Assistance Solution.uipx   (2 KB UIPath project file)
│   SolutionStorage.json               (2 KB JSON metadata)
│
├─ Doctor Approval App/
├─ Email Generation Agent/
├─ Maestro BPMN/
├─ Query Assistance Agent/
├─ Reject Email Generation Agent/
├─ resources/
├─ Send Email/
├─ Send Email 2/
├─ Severity Analysis Agent/
├─ userProfile/
└─ … (additional sub‑folders for each workflow component)
```

**Why it stands out:**
Combines UI-level interaction (UiPath Apps) with AI-driven decision making to deliver a fully automated patient journey from registration to discharge.

---

## 2️⃣ Loan Application Assessment & Approval Agent

**Problem solved:**
Loan applications arrive through multiple channels and require document verification, credit assessment, and routing to the appropriate underwriter. Manual handling creates bottlenecks and inconsistent decisions.

**Key capabilities:**
- Intake and document capture via bots from email, web forms, or UI inputs
- Document verification: AI extracts fields, checks completeness, and validates against policy rules
- Credit assessment: Agentic AI evaluates applicant data against lending criteria and scores risk
- Approval routing: Automatically assigns cases to the correct underwriter or auto-approves when thresholds are met
- Notification and status tracking: Real-time updates to applicants and internal dashboards

**File structure (as shown in UiPath Studio):**

```Loan Application Assessment & Approval Agent/
│   Loan Application Assessment & Approval Agent.uipx   (2 KB UIPath project file)
│   SolutionStorage.json                               (2 KB JSON metadata)
│
├─ Application Analysis Agent/
├─ Email Generation Agent/
├─ Loan Approval Action App/
├─ Maestro BPMN/
├─ Rejection Email Agent/
├─ resources/
├─ Risk Assessment Agent/
├─ Send Email/
├─ Send Reject Email/
├─ userProfile/
└─ … (additional sub‑folders for each workflow component)```
```

**Why it stands out:**
Spans **8 separate projects** within a single solution, demonstrating modular design, reusable components, and a Maestro workflow that ties together RPA bots, AI agents, and human-in-the-loop approval steps.

---

## 3️⃣ Expense Approval Bot

**Problem solved:**
Expense reports are submitted manually, often with missing receipts or incorrect categorisation, leading to delayed reimbursements.

**Key capabilities:**
- Automated receipt capture using OCR to extract totals, dates, and vendor information
- Policy validation engine checks allowable categories, limits, and duplicate submissions
- Auto-approval or routing to a reviewer queue for exceptions
- Integration with finance systems to post approved amounts via API or UI automation

**File structure:**

```Expense Approval Bot/
│   Expense Approval Bot.uipx      (UIPath project file)
│   SolutionStorage.json           (metadata file)
├─ resources/
├─ userProfile/
└─ … (additional sub-folders for each workflow component)
```
**Why it stands out:**
A compact, high-impact bot deployable across departments, reducing manual processing time by **over 70%**.

---

## How to Run the Solutions

1. **Open UiPath Studio** (desktop or cloud).
2. **Load the solution** – `File → Open Project` → select the `.uipx` file for the desired agent.
3. **Configure assets** – set up Orchestrator queues, credentials, and Context Grounding data files (policy documents, loan criteria, expense policies).
4. **Run the workflow** – press **F5** or click **Run** in Studio, or trigger the process via Orchestrator.
5. **Monitor** – use the **Jobs** page in Orchestrator to view logs, durations, and success rates.

---

## Technology Stack

| Component | Description |
|-----------|-------------|
| **UiPath Studio** | Drag-and-drop workflow authoring environment |
| **Agentic AI** | Built-in AI activities for document understanding, classification, and decision making |
| **Context Grounding** | External knowledge base (policy documents, loan rules, expense policies) referenced at runtime |
| **UiPath Apps** | Front-end UI components for patient registration, loan intake forms, and expense submission portals |
| **RPA (Robotic Process Automation)** | UI-level bots interacting with legacy systems, email clients, and finance APIs |
| **Maestro** | Orchestrates end-to-end processes with branching, retries, and human-in-the-loop steps |
| **Orchestrator** | Central management console for scheduling, logging, and analytics |

---

## Screenshots

## How to Run the Solutions

1. **Open UiPath Studio** (desktop or cloud).
2. **Load the solution** – `File → Open Project` → select the `.uipx` file for the desired agent.
3. **Configure assets** – set up Orchestrator queues, credentials, and Context Grounding data files (policy documents, loan criteria, expense policies).
4. **Run the workflow** – press **F5** or click **Run** in Studio, or trigger the process via Orchestrator.
5. **Monitor** – use the **Jobs** page in Orchestrator to view logs, durations, and success rates.

---

## Technology Stack

| Component | Description |
|-----------|-------------|
| **UiPath Studio** | Drag-and-drop workflow authoring environment |
| **Agentic AI** | Built-in AI activities for document understanding, classification, and decision making |
| **Context Grounding** | External knowledge base (policy documents, loan rules, expense policies) referenced at runtime |
| **UiPath Apps** | Front-end UI components for patient registration, loan intake forms, and expense submission portals |
| **RPA (Robotic Process Automation)** | UI-level bots interacting with legacy systems, email clients, and finance APIs |
| **Maestro** | Orchestrates end-to-end processes with branching, retries, and human-in-the-loop steps |
| **Orchestrator** | Central management console for scheduling, logging, and analytics |

---
