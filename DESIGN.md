# ClinFocus AI — System Design Document

> **AI assists. Humans decide.**

---

## Table of Contents

1. [Design Philosophy](#1-design-philosophy)
2. [System Architecture](#2-system-architecture)
3. [Component Design](#3-component-design)
4. [Data Architecture](#4-data-architecture)
5. [Workflow Designs](#5-workflow-designs)
6. [AI Integration Design](#6-ai-integration-design)
7. [Security Architecture](#7-security-architecture)
8. [API Design](#8-api-design)
9. [UI/UX Design](#9-uiux-design)
10. [Deployment Architecture](#10-deployment-architecture)

---

## 1. Design Philosophy

### Core Principles

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        DESIGN PRINCIPLES                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐                │
│   │   HUMAN      │   │  TRANSPARENT │   │   AUDITABLE  │                │
│   │   FIRST      │   │      AI      │   │   ACTIONS    │                │
│   │              │   │              │   │              │                │
│   │  AI assists  │   │  Confidence  │   │  Every step  │                │
│   │  never       │   │  scores &    │   │  logged &    │                │
│   │  decides     │   │  uncertainty │   │  traceable   │                │
│   └──────────────┘   └──────────────┘   └──────────────┘                │
│                                                                          │
│   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐                │
│   │   WORKFLOW   │   │   SECURE     │   │   SCALABLE   │                │
│   │   ORIENTED   │   │   BY DESIGN  │   │   PATTERNS   │                │
│   │              │   │              │   │              │                │
│   │  Real tasks  │   │  Synthetic   │   │  Extensible  │                │
│   │  not tech    │   │  data only   │   │  architecture│                │
│   │  demos       │   │  IAM roles   │   │              │                │
│   └──────────────┘   └──────────────┘   └──────────────┘                │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Decision Framework

Every design decision passes through this filter:

```mermaid
flowchart TD
    Q1{Does AI make<br/>the final decision?}
    Q2{Is the action<br/>auditable?}
    Q3{Can humans<br/>override?}
    Q4{Is uncertainty<br/>visible?}
    
    PASS[✅ Design Approved]
    FAIL[❌ Redesign Required]
    
    Q1 -->|No| Q2
    Q1 -->|Yes| FAIL
    Q2 -->|Yes| Q3
    Q2 -->|No| FAIL
    Q3 -->|Yes| Q4
    Q3 -->|No| FAIL
    Q4 -->|Yes| PASS
    Q4 -->|No| FAIL
```

---

## 2. System Architecture

### High-Level Architecture

```mermaid
flowchart TB
    subgraph CLIENT["👤 Client Layer"]
        UI[Clinician Dashboard<br/>React SPA]
    end
    
    subgraph API_LAYER["🔌 API Layer"]
        APIGW[API Gateway<br/>REST + Auth]
    end
    
    subgraph COMPUTE["⚡ Compute Layer"]
        ORCH[Workflow Orchestrator<br/>Lambda]
        REVIEW[Human Review<br/>Lambda]
        APPT[Appointment Agent<br/>Lambda]
    end
    
    subgraph AI_LAYER["🧠 AI Layer"]
        BEDROCK[Amazon Bedrock<br/>Claude / Titan]
    end
    
    subgraph DATA["💾 Data Layer"]
        S3[(S3<br/>Documents)]
        DDB[(DynamoDB<br/>Metadata)]
    end
    
    UI --> APIGW
    APIGW --> ORCH
    APIGW --> REVIEW
    APIGW --> APPT
    
    ORCH <--> BEDROCK
    APPT <--> BEDROCK
    
    ORCH --> S3
    ORCH --> DDB
    REVIEW --> DDB
    APPT --> DDB
```

### Detailed Component Interaction

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLINFOCUS AI ARCHITECTURE                       │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │   Clinician │
    │   Browser   │
    └──────┬──────┘
           │ HTTPS
           ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │                        REACT CLINICIAN DASHBOARD                        │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐  │ │
│  │  │ Patient  │ │ Document │ │ Handover │ │ Review   │ │ Appointment  │  │ │
│  │  │ Lookup   │ │ Upload   │ │ View     │ │ Actions  │ │ Management   │  │ │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────────┘  │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────┘
           │
           │ REST API Calls
           ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                            AWS API GATEWAY                                   │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐│
│  │ /patients   │ │ /documents  │ │ /handovers  │ │ /appointments           ││
│  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────────────────┘│
└──────────────────────────────────────────────────────────────────────────────┘
           │
           ├──────────────────────┬──────────────────────┐
           ▼                      ▼                      ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│    WORKFLOW      │  │   HUMAN REVIEW   │  │   APPOINTMENT    │
│   ORCHESTRATOR   │  │     SERVICE      │  │      AGENT       │
│                  │  │                  │  │                  │
│  • Route tasks   │  │  • Present AI    │  │  • SMS/Voice     │
│  • Invoke AI     │  │    outputs       │  │  • NL parsing    │
│  • Aggregate     │  │  • Capture       │  │  • Slot proposal │
│    documents     │  │    decisions     │  │  • Human confirm │
│  • Return        │  │  • Log audits    │  │                  │
│    results       │  │                  │  │                  │
└────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘
         │                     │                     │
         │    ┌────────────────┴─────────────────────┤
         │    │                                      │
         ▼    ▼                                      ▼
┌──────────────────────────────────────┐  ┌──────────────────┐
│         AMAZON BEDROCK               │  │   EXTERNAL       │
│  ┌─────────────┐ ┌─────────────┐    │  │   SERVICES       │
│  │   Claude    │ │   Titan     │    │  │  ┌────────────┐  │
│  │  (Handover) │ │ (Embedding) │    │  │  │ SMS Gateway│  │
│  └─────────────┘ └─────────────┘    │  │  │ (Twilio)   │  │
└──────────────────────────────────────┘  │  └────────────┘  │
                                          └──────────────────┘
         │
         ├──────────────────────┐
         ▼                      ▼
┌──────────────────┐  ┌──────────────────┐
│    AMAZON S3     │  │   DYNAMODB       │
│                  │  │                  │
│  /patients/      │  │  • Patients      │
│    {id}/         │  │  • Documents     │
│      docs/       │  │  • Handovers     │
│        *.pdf     │  │  • Reviews       │
│        *.png     │  │  • Appointments  │
│        *.txt     │  │  • AuditLogs     │
└──────────────────┘  └──────────────────┘
```

---

## 3. Component Design

### 3.1 Clinician Dashboard (Frontend)

```mermaid
flowchart LR
    subgraph DASHBOARD["React Application"]
        direction TB
        
        subgraph PAGES["Pages"]
            P1[Patient Search]
            P2[Patient Detail]
            P3[Document Viewer]
            P4[Handover Generator]
            P5[Review Queue]
            P6[Appointments]
        end
        
        subgraph COMPONENTS["Shared Components"]
            C1[AI Output Card]
            C2[Confidence Badge]
            C3[Review Actions]
            C4[Audit Trail]
            C5[Document Upload]
        end
        
        subgraph STATE["State Management"]
            S1[React Context]
            S2[API Hooks]
            S3[Cache Layer]
        end
    end
    
    PAGES --> COMPONENTS
    COMPONENTS --> STATE
```

#### Component Hierarchy

```
src/
├── components/
│   ├── common/
│   │   ├── AIOutputCard.jsx         # Displays AI content with confidence
│   │   ├── ConfidenceBadge.jsx      # Visual confidence indicator
│   │   ├── ReviewActions.jsx        # Approve/Edit/Reject buttons
│   │   └── AuditTrail.jsx           # Timeline of actions
│   │
│   ├── patient/
│   │   ├── PatientSearch.jsx
│   │   ├── PatientCard.jsx
│   │   └── PatientTimeline.jsx
│   │
│   ├── documents/
│   │   ├── DocumentUpload.jsx
│   │   ├── DocumentViewer.jsx
│   │   └── DocumentList.jsx
│   │
│   ├── handover/
│   │   ├── HandoverGenerator.jsx
│   │   ├── HandoverOutput.jsx
│   │   └── HandoverSection.jsx
│   │
│   └── appointments/
│       ├── AppointmentQueue.jsx
│       ├── AppointmentReview.jsx
│       └── ConversationView.jsx
│
├── hooks/
│   ├── usePatients.js
│   ├── useDocuments.js
│   ├── useHandover.js
│   └── useAppointments.js
│
├── context/
│   ├── AuthContext.js
│   └── NotificationContext.js
│
└── services/
    └── api.js
```

### 3.2 Workflow Orchestrator (Lambda)

```mermaid
flowchart TD
    START([Request Received])
    
    subgraph ORCHESTRATOR["Workflow Orchestrator"]
        PARSE[Parse Request]
        VALIDATE[Validate Input]
        
        subgraph WORKFLOW_SELECT["Workflow Router"]
            W1[Handover Workflow]
            W2[Document Workflow]
            W3[Appointment Workflow]
        end
        
        EXECUTE[Execute Workflow]
        AGGREGATE[Aggregate Results]
        LOG[Log to Audit]
    end
    
    RESPONSE([Return Response])
    
    START --> PARSE
    PARSE --> VALIDATE
    VALIDATE --> WORKFLOW_SELECT
    W1 & W2 & W3 --> EXECUTE
    EXECUTE --> AGGREGATE
    AGGREGATE --> LOG
    LOG --> RESPONSE
```

### 3.3 Human Review Service

```
┌─────────────────────────────────────────────────────────────────┐
│                    HUMAN REVIEW SERVICE                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    REVIEW QUEUE                          │    │
│  │                                                          │    │
│  │   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐   │    │
│  │   │Pending  │  │Pending  │  │Pending  │  │Pending  │   │    │
│  │   │Handover │  │Handover │  │Appt     │  │Appt     │   │    │
│  │   │ID: H001 │  │ID: H002 │  │ID: A001 │  │ID: A002 │   │    │
│  │   └─────────┘  └─────────┘  └─────────┘  └─────────┘   │    │
│  └─────────────────────────────────────────────────────────┘    │
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                  REVIEW PROCESSOR                        │    │
│  │                                                          │    │
│  │   Input: { itemId, action, edits?, clinicianId }        │    │
│  │                                                          │    │
│  │   Actions:                                               │    │
│  │   ┌──────────┐  ┌──────────┐  ┌──────────┐             │    │
│  │   │ APPROVE  │  │   EDIT   │  │  REJECT  │             │    │
│  │   │          │  │          │  │          │             │    │
│  │   │ Finalize │  │ Update + │  │ Discard  │             │    │
│  │   │ as-is    │  │ Finalize │  │ output   │             │    │
│  │   └──────────┘  └──────────┘  └──────────┘             │    │
│  └─────────────────────────────────────────────────────────┘    │
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    AUDIT LOGGER                          │    │
│  │                                                          │    │
│  │   {                                                      │    │
│  │     "auditId": "AUD-xxxxx",                             │    │
│  │     "itemId": "H001",                                   │    │
│  │     "itemType": "handover",                             │    │
│  │     "action": "APPROVED",                               │    │
│  │     "clinicianId": "DR-001",                            │    │
│  │     "timestamp": "2025-01-15T10:30:00Z",                │    │
│  │     "originalContent": { ... },                         │    │
│  │     "finalContent": { ... }                             │    │
│  │   }                                                      │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 3.4 Appointment Agent

```mermaid
sequenceDiagram
    participant P as Patient
    participant A as Appointment Agent
    participant AI as Amazon Bedrock
    participant R as Review Service
    participant C as Clinician
    
    Note over A: Patient needs appointment
    
    A->>P: SMS: "Hi [Name], time for checkup.<br/>Reply with preferred day/time"
    P->>A: "How about Thursday afternoon?"
    
    A->>AI: Parse intent + extract preferences
    AI->>A: { intent: "schedule", day: "Thursday", time: "afternoon" }
    
    A->>A: Check available slots
    A->>P: SMS: "Thursday 2pm or 4pm work?"
    P->>A: "4pm please"
    
    A->>AI: Confirm selection
    AI->>A: { slot: "Thursday 4pm", confirmed: true }
    
    A->>R: Submit for human review
    Note over R: ⏸️ WAITING FOR HUMAN
    
    R->>C: Review appointment request
    C->>R: ✅ APPROVE
    
    R->>A: Approval received
    A->>P: SMS: "Confirmed! Thursday 4pm.<br/>See you then!"
```

---

## 4. Data Architecture

### 4.1 Data Models

```mermaid
erDiagram
    PATIENT ||--o{ DOCUMENT : has
    PATIENT ||--o{ HANDOVER : has
    PATIENT ||--o{ APPOINTMENT : has
    HANDOVER ||--|| REVIEW : requires
    APPOINTMENT ||--|| REVIEW : requires
    REVIEW ||--o{ AUDIT_LOG : generates
    HANDOVER ||--o{ AUDIT_LOG : generates
    APPOINTMENT ||--o{ AUDIT_LOG : generates
    
    PATIENT {
        string patientId PK
        string name
        string dateOfBirth
        string contactInfo
        timestamp createdAt
        timestamp updatedAt
    }
    
    DOCUMENT {
        string documentId PK
        string patientId FK
        string type
        string s3Key
        string fileName
        object metadata
        timestamp uploadedAt
        string uploadedBy
    }
    
    HANDOVER {
        string handoverId PK
        string patientId FK
        string status
        object aiOutput
        number confidenceScore
        string generatedBy
        timestamp generatedAt
        string reviewedBy
        timestamp reviewedAt
    }
    
    APPOINTMENT {
        string appointmentId PK
        string patientId FK
        string status
        object conversation
        object proposedSlot
        object confirmedSlot
        timestamp createdAt
        string reviewedBy
        timestamp confirmedAt
    }
    
    REVIEW {
        string reviewId PK
        string itemId FK
        string itemType
        string action
        object edits
        string clinicianId
        timestamp reviewedAt
    }
    
    AUDIT_LOG {
        string auditId PK
        string entityType
        string entityId FK
        string action
        object before
        object after
        string performedBy
        timestamp timestamp
    }
```

### 4.2 DynamoDB Table Design

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         DYNAMODB TABLE DESIGN                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  TABLE: ClinFocus-Main (Single Table Design)                                │
│  ═══════════════════════════════════════════                                │
│                                                                              │
│  ┌────────────────┬────────────────┬──────────────────────────────────────┐ │
│  │ PK             │ SK             │ Attributes                           │ │
│  ├────────────────┼────────────────┼──────────────────────────────────────┤ │
│  │ PAT#<id>       │ PROFILE        │ name, dob, contact, created...       │ │
│  │ PAT#<id>       │ DOC#<id>       │ type, s3Key, fileName, uploaded...   │ │
│  │ PAT#<id>       │ HND#<id>       │ status, aiOutput, confidence...      │ │
│  │ PAT#<id>       │ APT#<id>       │ status, conversation, slot...        │ │
│  │ REV#<id>       │ REVIEW         │ itemId, action, edits, clinician...  │ │
│  │ AUD#<id>       │ AUDIT          │ entityType, action, before, after... │ │
│  └────────────────┴────────────────┴──────────────────────────────────────┘ │
│                                                                              │
│  GSI1: Status-Based Queries                                                 │
│  ───────────────────────────                                                │
│  ┌────────────────┬────────────────┬──────────────────────────────────────┐ │
│  │ GSI1PK         │ GSI1SK         │ Use Case                             │ │
│  ├────────────────┼────────────────┼──────────────────────────────────────┤ │
│  │ STATUS#PENDING │ <timestamp>    │ Get all pending reviews              │ │
│  │ STATUS#APPROVED│ <timestamp>    │ Get approved items by time           │ │
│  │ TYPE#HANDOVER  │ <timestamp>    │ Get all handovers                    │ │
│  │ TYPE#APPT      │ <timestamp>    │ Get all appointments                 │ │
│  └────────────────┴────────────────┴──────────────────────────────────────┘ │
│                                                                              │
│  GSI2: Clinician-Based Queries                                              │
│  ─────────────────────────────                                              │
│  ┌────────────────┬────────────────┬──────────────────────────────────────┐ │
│  │ GSI2PK         │ GSI2SK         │ Use Case                             │ │
│  ├────────────────┼────────────────┼──────────────────────────────────────┤ │
│  │ CLIN#<id>      │ <timestamp>    │ Get all actions by clinician         │ │
│  └────────────────┴────────────────┴──────────────────────────────────────┘ │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.3 S3 Bucket Structure

```
clinfocus-documents-bucket/
│
├── patients/
│   ├── PAT-001/
│   │   ├── documents/
│   │   │   ├── DOC-001-lab-report.pdf
│   │   │   ├── DOC-002-ecg-scan.png
│   │   │   └── DOC-003-clinical-notes.txt
│   │   └── handovers/
│   │       ├── HND-001-output.json
│   │       └── HND-002-output.json
│   │
│   └── PAT-002/
│       ├── documents/
│       └── handovers/
│
└── audit/
    └── exports/
        └── 2025-01/
            └── audit-export.json
```

---

## 5. Workflow Designs

### 5.1 Clinical Handover Workflow

```mermaid
flowchart TD
    START([Clinician requests handover])
    
    FETCH[Fetch patient documents<br/>from S3]
    
    subgraph AI_PROCESSING["🧠 AI Processing"]
        CONTEXT[Build context from<br/>multiple documents]
        GENERATE[Generate structured<br/>handover via Bedrock]
        CONFIDENCE[Calculate confidence<br/>score]
    end
    
    OUTPUT[Create handover output]
    
    subgraph REVIEW_GATE["👤 Human Review Gate"]
        PRESENT[Present to clinician<br/>with AI label]
        DECISION{Clinician<br/>Decision}
        APPROVE[Approve as-is]
        EDIT[Edit and approve]
        REJECT[Reject output]
    end
    
    FINALIZE[Finalize handover]
    AUDIT[Write audit log]
    COMPLETE([Handover complete])
    DISCARD([Discarded])
    
    START --> FETCH
    FETCH --> AI_PROCESSING
    CONTEXT --> GENERATE
    GENERATE --> CONFIDENCE
    AI_PROCESSING --> OUTPUT
    OUTPUT --> REVIEW_GATE
    PRESENT --> DECISION
    
    DECISION -->|Approve| APPROVE
    DECISION -->|Edit| EDIT
    DECISION -->|Reject| REJECT
    
    APPROVE --> FINALIZE
    EDIT --> FINALIZE
    FINALIZE --> AUDIT
    AUDIT --> COMPLETE
    
    REJECT --> AUDIT
    AUDIT --> DISCARD
```

### 5.2 Handover Generation Detail

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     HANDOVER GENERATION PROCESS                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  STEP 1: Document Aggregation                                               │
│  ════════════════════════════                                               │
│                                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                         │
│  │ Lab Report  │  │ ECG Scan    │  │ Clinical    │                         │
│  │ (PDF)       │  │ (Image)     │  │ Notes (TXT) │                         │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘                         │
│         │                │                │                                  │
│         └────────────────┼────────────────┘                                  │
│                          ▼                                                   │
│                   ┌─────────────┐                                           │
│                   │  Document   │                                           │
│                   │  Processor  │                                           │
│                   └──────┬──────┘                                           │
│                          │                                                   │
│  STEP 2: Context Building                                                   │
│  ════════════════════════                                                   │
│                          ▼                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                     STRUCTURED CONTEXT                               │   │
│  │                                                                      │   │
│  │  Patient: John Doe (PAT-001)                                        │   │
│  │  ──────────────────────────────                                     │   │
│  │  Document 1: Lab Report (2025-01-14)                                │   │
│  │    - Hemoglobin: 12.5 g/dL                                          │   │
│  │    - WBC: 7,500/μL                                                  │   │
│  │    ...                                                              │   │
│  │  Document 2: ECG (2025-01-14)                                       │   │
│  │    - [Image description / OCR results]                              │   │
│  │    ...                                                              │   │
│  │  Document 3: Clinical Notes (2025-01-13)                            │   │
│  │    - "Patient reports mild chest discomfort..."                     │   │
│  │    ...                                                              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                          │                                                   │
│  STEP 3: AI Generation                                                      │
│  ═════════════════════                                                      │
│                          ▼                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                     AMAZON BEDROCK (Claude)                          │   │
│  │                                                                      │   │
│  │  System Prompt:                                                      │   │
│  │  "You are a clinical decision support assistant. Generate a         │   │
│  │   structured handover summary. DO NOT provide diagnoses or          │   │
│  │   treatment recommendations. Flag uncertainties explicitly."        │   │
│  │                                                                      │   │
│  │  Output Schema:                                                      │   │
│  │  {                                                                   │   │
│  │    patientSummary: string,                                          │   │
│  │    changesSinceLastShift: string[],                                 │   │
│  │    pendingActions: string[],                                        │   │
│  │    redFlags: string[],                                              │   │
│  │    confidenceScore: number (0-100),                                 │   │
│  │    uncertainties: string[]                                          │   │
│  │  }                                                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                          │                                                   │
│  STEP 4: Output Structure                                                   │
│  ════════════════════════                                                   │
│                          ▼                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  📋 CLINICAL HANDOVER                           Confidence: 87%     │   │
│  │  ════════════════════════════════════════════════════════════════   │   │
│  │                                                                      │   │
│  │  👤 PATIENT SUMMARY                                                 │   │
│  │  ────────────────────                                               │   │
│  │  65-year-old male admitted for observation following reports of     │   │
│  │  chest discomfort. Lab values within normal range. ECG shows...     │   │
│  │                                                                      │   │
│  │  📝 CHANGES SINCE LAST SHIFT                                        │   │
│  │  ─────────────────────────────                                      │   │
│  │  • New lab results received (see attached)                          │   │
│  │  • Patient reported improved comfort levels                         │   │
│  │                                                                      │   │
│  │  ⏳ PENDING ACTIONS                                                 │   │
│  │  ─────────────────────                                              │   │
│  │  • Follow-up ECG scheduled for tomorrow AM                          │   │
│  │  • Cardiology consult pending                                       │   │
│  │                                                                      │   │
│  │  ⚠️  RED FLAGS                                                      │   │
│  │  ─────────────                                                      │   │
│  │  • Monitor for recurring chest discomfort                           │   │
│  │                                                                      │   │
│  │  ⚡ AI UNCERTAINTIES                                                │   │
│  │  ─────────────────────                                              │   │
│  │  • ECG image quality limited interpretation                         │   │
│  │                                                                      │   │
│  │  [🟢 APPROVE]  [✏️ EDIT]  [❌ REJECT]                              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Appointment Workflow

```mermaid
flowchart TD
    START([Appointment needed])
    
    subgraph OUTREACH["📱 AI Outreach"]
        INIT[Send initial SMS<br/>to patient]
        RECEIVE[Receive patient<br/>response]
        PARSE[AI parses natural<br/>language intent]
    end
    
    subgraph NEGOTIATION["🤝 Slot Negotiation"]
        CHECK[Check available<br/>slots]
        PROPOSE[Propose matching<br/>slots to patient]
        CONFIRM_INTENT[Patient confirms<br/>preference]
    end
    
    subgraph HUMAN_GATE["👤 Human Approval"]
        QUEUE[Add to review queue]
        PRESENT_APPT[Present to staff]
        STAFF_DECISION{Staff<br/>Decision}
    end
    
    SEND_CONFIRM[Send confirmation<br/>to patient]
    LOG[Log to audit trail]
    COMPLETE([Appointment booked])
    
    CANCEL[Cancel/reschedule]
    
    START --> INIT
    INIT --> RECEIVE
    RECEIVE --> PARSE
    PARSE --> CHECK
    CHECK --> PROPOSE
    PROPOSE --> CONFIRM_INTENT
    CONFIRM_INTENT --> QUEUE
    QUEUE --> PRESENT_APPT
    PRESENT_APPT --> STAFF_DECISION
    
    STAFF_DECISION -->|Approve| SEND_CONFIRM
    STAFF_DECISION -->|Reject| CANCEL
    
    SEND_CONFIRM --> LOG
    CANCEL --> LOG
    LOG --> COMPLETE
```

### 5.4 Human Review Workflow

```mermaid
stateDiagram-v2
    [*] --> PENDING: AI generates output
    
    PENDING --> IN_REVIEW: Clinician opens item
    
    IN_REVIEW --> APPROVED: Approve action
    IN_REVIEW --> EDITED: Edit action
    IN_REVIEW --> REJECTED: Reject action
    IN_REVIEW --> PENDING: Timeout/close
    
    APPROVED --> FINALIZED: System processes
    EDITED --> FINALIZED: System processes
    REJECTED --> DISCARDED: System processes
    
    FINALIZED --> [*]
    DISCARDED --> [*]
    
    note right of PENDING
        All AI outputs start here
        Never auto-transitions
    end note
    
    note right of IN_REVIEW
        Human is actively reviewing
        Timer for session management
    end note
    
    note right of FINALIZED
        Immutable audit record created
        Content becomes active
    end note
```

---

## 6. AI Integration Design

### 6.1 AI Service Architecture

```mermaid
flowchart TB
    subgraph CALLERS["Calling Services"]
        ORCH[Workflow Orchestrator]
        APPT[Appointment Agent]
    end
    
    subgraph AI_SERVICE["AI Service Layer"]
        ROUTER[Request Router]
        
        subgraph PROMPTS["Prompt Templates"]
            P1[Handover Prompt]
            P2[Intent Parser Prompt]
            P3[Slot Extractor Prompt]
        end
        
        subgraph PROCESSORS["Response Processors"]
            R1[JSON Validator]
            R2[Confidence Calculator]
            R3[Sanitizer]
        end
    end
    
    subgraph BEDROCK["Amazon Bedrock"]
        CLAUDE[Claude 3 Sonnet]
        TITAN[Titan Embeddings]
    end
    
    ORCH --> ROUTER
    APPT --> ROUTER
    
    ROUTER --> PROMPTS
    PROMPTS --> BEDROCK
    BEDROCK --> PROCESSORS
    PROCESSORS --> ROUTER
```

### 6.2 Prompt Engineering Strategy

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        PROMPT DESIGN PRINCIPLES                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  1. ROLE DEFINITION                                                         │
│  ══════════════════                                                         │
│  "You are a clinical decision SUPPORT assistant. You help organize and      │
│   summarize information. You DO NOT diagnose or recommend treatments."      │
│                                                                              │
│  2. EXPLICIT CONSTRAINTS                                                    │
│  ════════════════════════                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ NEVER:                              │ ALWAYS:                       │   │
│  │ • Provide diagnoses                 │ • Cite source documents       │   │
│  │ • Recommend treatments              │ • Flag uncertainties          │   │
│  │ • Make autonomous decisions         │ • Include confidence scores   │   │
│  │ • Speculate beyond data             │ • Structure output clearly    │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  3. OUTPUT SCHEMA                                                           │
│  ════════════════                                                           │
│  All prompts specify exact JSON schema for consistent parsing               │
│                                                                              │
│  4. UNCERTAINTY HANDLING                                                    │
│  ════════════════════════                                                   │
│  "If information is unclear, incomplete, or contradictory, explicitly       │
│   state this in the 'uncertainties' field. Do not guess or interpolate."   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 6.3 Handover Generation Prompt Template

```javascript
const HANDOVER_PROMPT = `
You are a clinical decision support assistant helping with shift handovers.

ROLE: Organize and summarize patient information from multiple documents.
LIMITATION: You do NOT provide diagnoses, treatment plans, or medical advice.

PATIENT DOCUMENTS:
{{documents}}

TASK: Generate a structured handover summary.

OUTPUT FORMAT (JSON):
{
  "patientSummary": "Brief overview of patient status",
  "changesSinceLastShift": ["Change 1", "Change 2"],
  "pendingActions": ["Action 1", "Action 2"],
  "redFlags": ["Flag 1", "Flag 2"],
  "confidenceScore": 0-100,
  "uncertainties": ["Uncertainty 1", "Uncertainty 2"],
  "sourceReferences": [
    {"claim": "...", "source": "Document name", "location": "..."}
  ]
}

RULES:
1. Only include information explicitly stated in documents
2. If documents conflict, note in uncertainties
3. If document quality is poor, reduce confidence score
4. Never infer diagnoses or treatments
5. Flag anything requiring urgent attention in redFlags

Respond with valid JSON only.
`;
```

### 6.4 Confidence Score Calculation

```mermaid
flowchart LR
    subgraph INPUTS["Confidence Inputs"]
        I1[Document Quality<br/>Score: 0-100]
        I2[Information<br/>Completeness: 0-100]
        I3[Source Agreement<br/>Score: 0-100]
        I4[Temporal Relevance<br/>Score: 0-100]
    end
    
    CALC[Weighted<br/>Average]
    
    subgraph OUTPUT["Final Score"]
        CONF[Confidence<br/>0-100%]
    end
    
    I1 -->|25%| CALC
    I2 -->|30%| CALC
    I3 -->|25%| CALC
    I4 -->|20%| CALC
    CALC --> CONF
```

```javascript
function calculateConfidence(factors) {
  const weights = {
    documentQuality: 0.25,
    informationCompleteness: 0.30,
    sourceAgreement: 0.25,
    temporalRelevance: 0.20
  };
  
  return Math.round(
    factors.documentQuality * weights.documentQuality +
    factors.informationCompleteness * weights.informationCompleteness +
    factors.sourceAgreement * weights.sourceAgreement +
    factors.temporalRelevance * weights.temporalRelevance
  );
}
```

---

## 7. Security Architecture

### 7.1 Security Layers

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          SECURITY ARCHITECTURE                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LAYER 1: Network Security                                                  │
│  ═════════════════════════                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  • HTTPS/TLS 1.3 for all communications                             │   │
│  │  • API Gateway with throttling and rate limiting                    │   │
│  │  • VPC for Lambda functions (optional for production)               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  LAYER 2: Authentication & Authorization                                    │
│  ═══════════════════════════════════════                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  • AWS IAM roles for service-to-service auth                        │   │
│  │  • Cognito for user authentication (future)                         │   │
│  │  • Role-based access control (Doctor, Nurse, Staff)                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  LAYER 3: Data Security                                                     │
│  ══════════════════════                                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  • S3 server-side encryption (SSE-S3)                               │   │
│  │  • DynamoDB encryption at rest                                      │   │
│  │  • No real PHI - synthetic data only                                │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  LAYER 4: Audit & Compliance                                                │
│  ═══════════════════════════                                                │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  • Immutable audit logs in DynamoDB                                 │   │
│  │  • CloudTrail for API activity logging                              │   │
│  │  • All AI outputs traced and logged                                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 7.2 IAM Role Structure

```mermaid
flowchart TD
    subgraph ROLES["IAM Roles"]
        R1[ClinFocus-API-Role]
        R2[ClinFocus-Orchestrator-Role]
        R3[ClinFocus-Review-Role]
        R4[ClinFocus-Appointment-Role]
    end
    
    subgraph PERMISSIONS["Permission Boundaries"]
        P1[API Gateway Invoke]
        P2[Lambda Invoke]
        P3[S3 Read/Write]
        P4[DynamoDB Read/Write]
        P5[Bedrock Invoke]
    end
    
    R1 --> P1
    R1 --> P2
    
    R2 --> P3
    R2 --> P4
    R2 --> P5
    
    R3 --> P4
    
    R4 --> P4
    R4 --> P5
```

---

## 8. API Design

### 8.1 API Endpoints Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              API ENDPOINTS                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  PATIENTS                                                                   │
│  ════════                                                                   │
│  POST   /patients              Create new patient                           │
│  GET    /patients/:id          Get patient by ID                            │
│  GET    /patients?search=      Search patients                              │
│                                                                              │
│  DOCUMENTS                                                                  │
│  ═════════                                                                  │
│  POST   /patients/:id/documents      Upload document                        │
│  GET    /patients/:id/documents      List patient documents                 │
│  GET    /documents/:id               Get document details                   │
│  GET    /documents/:id/download      Download document                      │
│                                                                              │
│  HANDOVERS                                                                  │
│  ═════════                                                                  │
│  POST   /patients/:id/handovers      Generate new handover                  │
│  GET    /patients/:id/handovers      List patient handovers                 │
│  GET    /handovers/:id               Get handover details                   │
│  POST   /handovers/:id/review        Submit review decision                 │
│                                                                              │
│  APPOINTMENTS                                                               │
│  ════════════                                                               │
│  GET    /appointments                List all appointments                  │
│  GET    /appointments/:id            Get appointment details                │
│  POST   /appointments/:id/review     Submit review decision                 │
│                                                                              │
│  REVIEW QUEUE                                                               │
│  ════════════                                                               │
│  GET    /reviews/pending             Get pending reviews                    │
│  GET    /reviews/:id                 Get review details                     │
│                                                                              │
│  AUDIT                                                                      │
│  ═════                                                                      │
│  GET    /audit?entity=&from=&to=     Query audit logs                       │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 8.2 Key API Schemas

```javascript
// Handover Generation Response
{
  "handoverId": "HND-001",
  "patientId": "PAT-001",
  "status": "PENDING_REVIEW",
  "generatedAt": "2025-01-15T10:00:00Z",
  "aiOutput": {
    "patientSummary": "...",
    "changesSinceLastShift": ["..."],
    "pendingActions": ["..."],
    "redFlags": ["..."],
    "confidenceScore": 87,
    "uncertainties": ["..."],
    "sourceReferences": [...]
  },
  "metadata": {
    "documentsUsed": ["DOC-001", "DOC-002"],
    "modelVersion": "claude-3-sonnet",
    "generationTimeMs": 2340
  }
}

// Review Submission Request
{
  "action": "APPROVED" | "EDITED" | "REJECTED",
  "edits": {
    "patientSummary": "...",  // Only if action is EDITED
    "pendingActions": ["..."]
  },
  "clinicianId": "DR-001",
  "notes": "Optional reviewer notes"
}

// Audit Log Entry
{
  "auditId": "AUD-001",
  "entityType": "HANDOVER",
  "entityId": "HND-001",
  "action": "APPROVED",
  "performedBy": "DR-001",
  "timestamp": "2025-01-15T10:05:00Z",
  "before": { ... },
  "after": { ... }
}
```

---

## 9. UI/UX Design

### 9.1 Dashboard Layout

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  🏥 ClinFocus AI                              Dr. Smith ▼    🔔 3    ⚙️     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────┐  ┌─────────────────────────────────────────────────────┐  │
│  │              │  │                                                      │  │
│  │  📋 Patients │  │  PATIENT: John Doe (PAT-001)                        │  │
│  │              │  │  ══════════════════════════                         │  │
│  │  📄 Documents│  │                                                      │  │
│  │              │  │  ┌─────────────────────────────────────────────┐    │  │
│  │  🔄 Handovers│  │  │ 📋 Recent Documents                         │    │  │
│  │              │  │  │                                              │    │  │
│  │  📅 Appts    │  │  │  📄 Lab Report        Jan 14  ⬇️            │    │  │
│  │              │  │  │  🖼️ ECG Scan          Jan 14  ⬇️            │    │  │
│  │  ✅ Review   │  │  │  📝 Clinical Notes    Jan 13  ⬇️            │    │  │
│  │     Queue    │  │  │                                              │    │  │
│  │     (3)      │  │  │  [+ Upload Document]                         │    │  │
│  │              │  │  └─────────────────────────────────────────────┘    │  │
│  │  📊 Audit    │  │                                                      │  │
│  │              │  │  ┌─────────────────────────────────────────────┐    │  │
│  │              │  │  │ 🤖 AI Handover                   [Generate] │    │  │
│  │              │  │  │                                              │    │  │
│  │              │  │  │  Last generated: Jan 14, 10:00 AM           │    │  │
│  │              │  │  │  Status: ✅ Approved by Dr. Jones           │    │  │
│  │              │  │  │  [View Details]                              │    │  │
│  │              │  │  └─────────────────────────────────────────────┘    │  │
│  │              │  │                                                      │  │
│  └──────────────┘  └─────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 9.2 AI Output Card Design

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         AI OUTPUT CARD DESIGN                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ 🤖 AI-GENERATED CONTENT                                             │    │
│  │ ═══════════════════════════════════════════════════════════════════ │    │
│  │                                                                      │    │
│  │  ┌────────────────────────────────────────────────────────────┐     │    │
│  │  │  Confidence: ████████████████████░░░░  87%                 │     │    │
│  │  │              ↑ Based on 3 documents, high agreement        │     │    │
│  │  └────────────────────────────────────────────────────────────┘     │    │
│  │                                                                      │    │
│  │  📋 PATIENT SUMMARY                                                 │    │
│  │  ──────────────────                                                 │    │
│  │  65-year-old male admitted for observation following reports        │    │
│  │  of chest discomfort. Lab values within normal range...             │    │
│  │                                          [Source: Lab Report ℹ️]    │    │
│  │                                                                      │    │
│  │  ⚠️ UNCERTAINTIES                                                   │    │
│  │  ─────────────────                                                  │    │
│  │  • ECG image quality may have affected interpretation               │    │
│  │                                                                      │    │
│  │  ┌────────────────────────────────────────────────────────────┐     │    │
│  │  │                     REVIEW ACTIONS                         │     │    │
│  │  │                                                            │     │    │
│  │  │    [🟢 APPROVE]     [✏️ EDIT]     [❌ REJECT]             │     │    │
│  │  │                                                            │     │    │
│  │  │    ⚠️ This content requires your review before use        │     │    │
│  │  └────────────────────────────────────────────────────────────┘     │    │
│  │                                                                      │    │
│  │  ────────────────────────────────────────────────────────────────   │    │
│  │  ℹ️ This is AI-generated content for decision support only.        │    │
│  │     It does not constitute medical advice or diagnosis.             │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 9.3 Review Queue Interface

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  ✅ REVIEW QUEUE                                          Filter: All ▼     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  🟡 PENDING │ Handover │ John Doe (PAT-001)              2 min ago  │    │
│  │  ──────────────────────────────────────────────────────────────────  │    │
│  │  Confidence: 87% │ Red Flags: 1 │ Documents: 3                      │    │
│  │                                                   [Review →]         │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  🟡 PENDING │ Appointment │ Jane Smith (PAT-002)         5 min ago  │    │
│  │  ──────────────────────────────────────────────────────────────────  │    │
│  │  Proposed: Thursday 4pm │ Patient confirmed preference              │    │
│  │                                                   [Review →]         │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  🟡 PENDING │ Handover │ Bob Johnson (PAT-003)          12 min ago  │    │
│  │  ──────────────────────────────────────────────────────────────────  │    │
│  │  Confidence: 72% │ Red Flags: 2 │ Documents: 5                      │    │
│  │                                                   [Review →]         │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─    │
│                                                                              │
│  📊 RECENT REVIEWS                                                          │
│                                                                              │
│  ✅ Approved │ Handover │ PAT-004 │ Dr. Smith │ 1 hour ago                  │
│  ✏️ Edited   │ Handover │ PAT-005 │ Dr. Jones │ 2 hours ago                 │
│  ❌ Rejected │ Appt     │ PAT-006 │ Staff     │ 3 hours ago                 │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Deployment Architecture

### 10.1 AWS Infrastructure

```mermaid
flowchart TB
    subgraph INTERNET["Internet"]
        USER[👤 Clinician Browser]
    end
    
    subgraph AWS["AWS Cloud"]
        subgraph EDGE["Edge"]
            CF[CloudFront CDN]
        end
        
        subgraph STATIC["Static Hosting"]
            S3_WEB[S3 - React App]
        end
        
        subgraph API["API Layer"]
            APIGW[API Gateway]
        end
        
        subgraph COMPUTE["Compute (Lambda)"]
            L1[Orchestrator]
            L2[Review Service]
            L3[Appointment Agent]
        end
        
        subgraph AI["AI Services"]
            BEDROCK[Amazon Bedrock]
        end
        
        subgraph STORAGE["Storage"]
            S3_DOCS[S3 - Documents]
            DDB[DynamoDB]
        end
        
        subgraph MONITORING["Monitoring"]
            CW[CloudWatch]
            CT[CloudTrail]
        end
    end
    
    USER --> CF
    CF --> S3_WEB
    CF --> APIGW
    
    APIGW --> L1
    APIGW --> L2
    APIGW --> L3
    
    L1 --> BEDROCK
    L3 --> BEDROCK
    
    L1 --> S3_DOCS
    L1 --> DDB
    L2 --> DDB
    L3 --> DDB
    
    L1 --> CW
    L2 --> CW
    L3 --> CW
    APIGW --> CT
```

### 10.2 Infrastructure as Code (CDK Structure)

```
infrastructure/
├── bin/
│   └── clinfocus.ts              # CDK app entry point
│
├── lib/
│   ├── clinfocus-stack.ts        # Main stack
│   ├── constructs/
│   │   ├── api.ts                # API Gateway construct
│   │   ├── compute.ts            # Lambda functions
│   │   ├── storage.ts            # S3 + DynamoDB
│   │   ├── ai.ts                 # Bedrock configuration
│   │   └── frontend.ts           # CloudFront + S3 hosting
│   │
│   └── config/
│       ├── dev.ts
│       └── prod.ts
│
└── cdk.json
```

### 10.3 Deployment Pipeline

```mermaid
flowchart LR
    subgraph DEV["Development"]
        CODE[Code Push]
        TEST[Unit Tests]
        LINT[Linting]
    end
    
    subgraph BUILD["Build"]
        FE_BUILD[Build React]
        BE_BUILD[Bundle Lambdas]
        CDK_SYNTH[CDK Synth]
    end
    
    subgraph DEPLOY["Deploy"]
        CDK_DEPLOY[CDK Deploy]
        FE_DEPLOY[S3 Sync]
        INVALIDATE[CF Invalidate]
    end
    
    subgraph VERIFY["Verify"]
        SMOKE[Smoke Tests]
        HEALTH[Health Checks]
    end
    
    CODE --> TEST
    TEST --> LINT
    LINT --> FE_BUILD
    LINT --> BE_BUILD
    
    FE_BUILD --> CDK_SYNTH
    BE_BUILD --> CDK_SYNTH
    
    CDK_SYNTH --> CDK_DEPLOY
    CDK_DEPLOY --> FE_DEPLOY
    FE_DEPLOY --> INVALIDATE
    
    INVALIDATE --> SMOKE
    SMOKE --> HEALTH
```

---

## Appendix A: Technology Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Frontend Framework | React | Component-based, wide ecosystem, team familiarity |
| API Style | REST | Simplicity, broad tooling support |
| Compute | AWS Lambda | Serverless, pay-per-use, auto-scaling |
| AI Platform | Amazon Bedrock | Managed service, Claude access, AWS integration |
| Document Storage | S3 | Scalable, durable, cost-effective |
| Metadata Storage | DynamoDB | Serverless, low-latency, flexible schema |
| IaC | AWS CDK | TypeScript, abstractions, best practices |

---

## Appendix B: Future Considerations

| Area | Future Enhancement |
|------|-------------------|
| Authentication | Add Cognito with MFA |
| Voice Integration | Amazon Connect for voice appointments |
| Analytics | QuickSight dashboards for workflow metrics |
| Multi-tenancy | Clinic/organization isolation |
| Offline Support | PWA capabilities for connectivity issues |
| Model Selection | A/B testing different Bedrock models |

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025 | ClinFocus Team | Initial design for hackathon |
