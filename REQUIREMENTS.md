# ClinFocus AI — Requirements Document

> **AI assists. Humans decide.**

---

## 1. Executive Summary

ClinFocus AI is a workflow-first healthcare support application designed to improve efficiency, understanding, and operational support for healthcare professionals.

### Core Focus Areas

- Managing patient records and documents
- AI-assisted clinical handovers
- AI-assisted appointment communication
- Explicit human-in-the-loop decision control
- Auditability and traceability across workflows

### Important Disclaimers

| Disclaimer | Description |
|------------|-------------|
| **Decision Support Only** | ClinFocus AI does not provide diagnosis, treatment, or medical advice |
| **Synthetic Data** | All data used in this project is synthetic or publicly available |

---

## 2. Problem Statement

Healthcare workflows suffer from critical challenges that impact patient care and operational efficiency:

| Challenge | Impact |
|-----------|--------|
| Fragmented patient information | Context scattered across multiple documents and systems |
| High-risk shift handovers | Critical context lost during transitions |
| Manual appointment coordination | Time-consuming calls and message chains |
| Ineffective rule-based automation | Fails to handle natural language interactions |

### Why AI is Required

These problems share common characteristics that make them unsuitable for traditional rule-based solutions:

- **Unstructured** — Information exists in free-text, images, and varied formats
- **Contextual** — Meaning depends on patient history and clinical situation
- **Time-sensitive** — Delays directly impact patient outcomes
- **Judgment-dependent** — Requires nuanced understanding, not rigid logic

ClinFocus AI addresses these challenges using responsible AI while ensuring humans remain in control of all final actions.

---

## 3. Stakeholders

### Primary Users

| Role | Key Needs |
|------|-----------|
| Doctors | Quick access to patient context, reliable handover summaries |
| Nurses | Shift transition support, pending action visibility |
| Front-desk / Operations Staff | Appointment coordination, patient communication |

### Secondary Users

| Role | Key Needs |
|------|-----------|
| Clinic Administrators | Workflow oversight, operational metrics |
| Compliance & Audit Teams | Traceability, decision logs, accountability |

---

## 4. System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                     CLINICIAN DASHBOARD (React)                      │
└─────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        API GATEWAY (REST)                            │
└─────────────────────────────────────────────────────────────────────┘
                                   │
                 ┌─────────────────┼─────────────────┐
                 ▼                 ▼                 ▼
    ┌────────────────────┐ ┌─────────────┐ ┌──────────────────┐
    │ WORKFLOW           │ │ HUMAN       │ │ APPOINTMENT      │
    │ ORCHESTRATOR       │ │ REVIEW      │ │ AI AGENT         │
    │ (AWS Lambda)       │ │ (Lambda)    │ │ (SMS/Voice)      │
    └────────────────────┘ └─────────────┘ └──────────────────┘
           │                     │                 │
           ▼                     ▼                 ▼
    ┌─────────────────────────────────────────────────────────┐
    │                  AI SERVICES (Amazon Bedrock)            │
    └─────────────────────────────────────────────────────────┘
           │                     │
           ▼                     ▼
    ┌────────────────┐    ┌─────────────────────────────┐
    │ S3             │    │ DynamoDB                    │
    │ Patient Docs   │    │ Metadata & Audit Logs       │
    └────────────────┘    └─────────────────────────────┘
```

### Technology Stack

| Layer | Technology |
|-------|------------|
| Frontend | React (Clinician Dashboard) |
| API | REST API Gateway |
| Compute | AWS Lambda |
| AI/ML | Amazon Bedrock |
| Storage | Amazon S3 (documents), DynamoDB (metadata) |

---

## 5. Functional Requirements

### FR-1: Patient Record Management

| ID | Requirement |
|----|-------------|
| FR-1.1 | The system shall allow creation and lookup of patient records using a unique patient ID |
| FR-1.2 | The system shall allow uploading patient-related documents (PDF, images, text notes) |
| FR-1.3 | Documents shall be stored in Amazon S3 |
| FR-1.4 | Document metadata shall be stored in DynamoDB |

**Supported Document Types:**
- PDF files (lab reports, clinical summaries)
- Images (ECG, scans, diagnostic images)
- Text notes (clinical observations)

---

### FR-2: AI-Assisted Clinical Handover

| ID | Requirement |
|----|-------------|
| FR-2.1 | The system shall generate structured clinical handovers using AI |
| FR-2.2 | AI shall reason across multiple documents per patient |
| FR-2.3 | Each AI output shall include a confidence score |
| FR-2.4 | AI shall **not** generate diagnoses or treatment recommendations |

**Handover Output Structure:**

```
┌─────────────────────────────────────┐
│ 📋 CLINICAL HANDOVER                │
├─────────────────────────────────────┤
│ • Patient Summary                   │
│ • Changes Since Last Shift          │
│ • Pending Actions                   │
│ • Red Flags ⚠️                       │
│ • Confidence Score: [0-100%]        │
└─────────────────────────────────────┘
```

---

### FR-3: Human-in-the-Loop Review

| ID | Requirement |
|----|-------------|
| FR-3.1 | All AI-generated outputs shall require explicit human review |
| FR-3.2 | Clinicians shall be able to: **Approve**, **Edit**, or **Reject** outputs |
| FR-3.3 | AI output shall **never** be auto-finalized |
| FR-3.4 | Review decisions shall be stored as immutable audit records |

**Review Workflow:**

```
AI Generation → Human Review → [Approve/Edit/Reject] → Audit Log
       │                              │
       └── Never auto-finalized ──────┘
```

---

### FR-4: AI-Assisted Appointment Communication

| ID | Requirement |
|----|-------------|
| FR-4.1 | The system shall support AI-assisted appointment coordination |
| FR-4.2 | AI shall communicate with patients via SMS (MVP) and Voice (future) |
| FR-4.3 | AI shall understand natural language responses |
| FR-4.4 | AI shall propose appointment slots but **not confirm autonomously** |
| FR-4.5 | Human approval shall be required before confirmation |

---

### FR-5: Clinician Dashboard

| ID | Requirement |
|----|-------------|
| FR-5.1 | The system shall provide a web-based clinician dashboard |
| FR-5.2 | AI-generated content shall be clearly labeled |

**Dashboard Capabilities:**
- Patient lookup and search
- Document upload and viewing
- AI handover generation trigger
- Review and approval actions
- Appointment status and review

---

### FR-6: Audit and Traceability

| ID | Requirement |
|----|-------------|
| FR-6.1 | The system shall maintain audit logs for all AI generations |
| FR-6.2 | Human review decisions shall be logged with immutable records |
| FR-6.3 | Appointment workflows shall be fully traceable |
| FR-6.4 | Each AI output shall have a unique identifier |
| FR-6.5 | All records shall include timestamps and source references |

---

## 6. Non-Functional Requirements

### Responsible AI

| Requirement | Description |
|-------------|-------------|
| Decision Support Only | AI operates strictly as decision support, never autonomous |
| Transparency | Confidence and uncertainty explicitly visible to users |
| Human Override | Human override always possible at every step |

### Security and Privacy

| Requirement | Description |
|-------------|-------------|
| Synthetic Data | Only synthetic data used — no real patient data |
| No PHI | No Protected Health Information stored |
| Access Control | Backend services protected using IAM roles |

### Performance

| Requirement | Target |
|-------------|--------|
| AI Handover Generation | Complete within acceptable clinical waiting times |
| UI Responsiveness | Interactions remain responsive under load |

### Scalability

| Requirement | Description |
|-------------|-------------|
| Workflow Extensibility | Architecture supports new workflows without redesign |
| Model Flexibility | AI models replaceable without changing application logic |

---

## 7. Constraints

| Constraint | Details |
|------------|---------|
| Technology Stack | JavaScript-based |
| Cloud Platform | AWS-managed services preferred |
| Data | Synthetic data only |
| Scope | Hackathon-focused MVP with production-aligned design |

---

## 8. Success Criteria

### Hackathon Evaluation Alignment

| Criterion | How ClinFocus AI Addresses It |
|-----------|-------------------------------|
| **Meaningful AI Usage** | Multi-document reasoning, natural language understanding — not rule-based logic |
| **Clear AI Justification** | Unstructured, contextual, time-sensitive problems require AI capabilities |
| **Human-in-the-Loop** | Explicit review gates; AI never auto-finalizes |
| **Realistic Application** | Addresses real healthcare workflow pain points |
| **Responsibility & Trust** | Confidence scores, audit trails, no autonomous medical decisions |

---

## 9. Guiding Principle

<div align="center">

### 🏥 AI assists. Humans decide.

*Every design decision in ClinFocus AI reinforces this principle.*

</div>

---

## Appendix: Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025 | ClinFocus Team | Initial requirements for hackathon submission |
