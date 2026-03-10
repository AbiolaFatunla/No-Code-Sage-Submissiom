# Contract Clause Analysis, Capability Design

**Abiola Fatunla | Practical Task Response**

---

## Approach

The brief describes Contract Clause Analysis as one capability within a portal that supports many. That framing shapes every decision here. Rather than building a one-off feature, I would build the first capability on an abstraction designed for the second, the third, and beyond. The abstraction itself is minimal, just an interface and a registry, but it means adding a new capability later does not require rearchitecting the core.

V1 is a monolith by design, one codebase with no microservices. A Next.js application handles the frontend and API layer. A separate Node.js worker process runs alongside it, polling the database for pending jobs. Both processes share the same codebase and deploy from the same repo. No Redis or message broker needed at this scale. Where things could be more sophisticated (WebSockets for realtime updates, automatic retry with backoff, custom clause libraries per organisation), I have deliberately kept them simple and documented the upgrade path. The goal is a working system that is reliable enough to put in front of enterprise users, not a proof of concept that needs another round of engineering before it is usable.

---

## Overall Workflow

The flow has two distinct phases: document handling (upload, scan, store) and analysis (trigger, process, validate, display). Separating these means a document is a first-class entity. It can be re-analysed without re-uploading, and the security gate sits cleanly between the two phases.

**What the user experiences:**

The user opens the portal and selects Contract Clause Analysis from a capability list. The portal reads the capability's input schema and renders the appropriate upload form. The user uploads a supplier contract (PDF or DOCX). While the system scans the file, the user sees a progress indicator on the upload confirmation screen. Once the scan completes and the file is marked clean, an "Analyse" button becomes available. The user clicks it, and a loading state appears while the external API processes the contract. When results come back, the user sees clause findings grouped by category (missing, unusual, requires negotiation) with severity badges (low through critical). Each finding includes a title, detail, and recommendation. The user can optionally link the analysis to a procurement initiative for tracking.

**What the system does at each stage:**

```
    User                    Portal API                 Background Worker           External API
     │                          │                            │                         │
     │  Select capability       │                            │                         │
     ├─────────────────────────>│                            │                         │
     │                          │                            │                         │
     │  Upload form rendered    │                            │                         │
     │  from capability schema  │                            │                         │
     │<─────────────────────────┤                            │                         │
     │                          │                            │                         │
     │  Upload contract (PDF)   │                            │                         │
     ├─────────────────────────>│                            │                         │
     │                    ┌─────┴──────────────┐             │                         │
     │                    │ VALIDATE           │             │                         │
     │                    │  - extension       │             │                         │
     │                    │  - MIME type        │             │                         │
     │                    │  - file size        │             │                         │
     │                    │ STORE               │             │                         │
     │                    │  - random key       │             │                         │
     │                    │  - SHA-256 checksum │             │                         │
     │                    │  - upload to S3     │             │                         │
     │                    │ LOG to audit trail  │             │                         │
     │                    └─────┬──────────────┘             │                         │
     │                          │                            │                         │
     │                    ┌─────┴──────────────┐             │                         │
     │                    │ VIRUS SCAN (async) │             │                         │
     │                    └─────┬──────────────┘             │                         │
     │                          │                            │                         │
     │                     FAIL?├─ ─ ─ ─ ─ ─ ┐              │                         │
     │                          │    ┌────────┴────────┐     │                         │
     │  "File infected" error   │    │ INFECTED: block │     │                         │
     │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│─ ─ └─────────────────┘     │                         │
     │                          │                            │                         │
     │                    CLEAN │                            │                         │
     │                          │                            │                         │
     │  Scan complete.          │                            │                         │
     │  "Analyse" button shown  │                            │                         │
     │<─────────────────────────┤                            │                         │
     │                          │                            │                         │
     │  Click "Analyse"         │                            │                         │
     ├─────────────────────────>│                            │                         │
     │                    ┌─────┴──────────────┐             │                         │
     │                    │ Create run record  │             │                         │
     │                    │  - validate inputs │             │                         │
     │                    │  - verify CLEAN    │             │                         │
     │                    │  - verify same org │             │                         │
     │                    │  - status: PENDING │             │                         │
     │                    │  - log audit trail │             │                         │
     │                    └─────┬──────────────┘             │                         │
     │                          │                            │                         │
     │  Loading state shown     │                            │                         │
     │<─────────────────────────┤                            │                         │
     │                          │                            │                         │
═════╪══════════════════════════╪════════════════════════════╪═════════════════════════╪═══════
     │              SYNC / ASYNC BOUNDARY                    │                         │
     │         (response returned to user,                   │                         │
     │          processing continues in background)          │                         │
═════╪══════════════════════════╪════════════════════════════╪═════════════════════════╪═══════
     │                          │                            │                         │
     │                          │       Pick up run          │                         │
     │                          │ ──────────────────────────>│                         │
     │                          │                            │                         │
     │                          │                    ┌───────┴───────────┐             │
     │                          │                    │ Fetch doc from S3 │             │
     │                          │                    │ run -> PROCESSING │             │
     │                          │                    └───────┬───────────┘             │
     │                          │                            │                         │
     │                          │                            │  Send contract          │
     │                          │                            ├────────────────────────>│
     │                          │                            │                         │
     │                          │                       FAIL?├─ ─ ─ ─ ─ ─ ┐           │
     │                          │                            │    ┌────────┴────────┐  │
     │                          │                            │    │ run -> FAILED   │  │
     │                          │                            │    │ or TIMED_OUT    │  │
     │                          │                            │    └─────────────────┘  │
     │                          │                            │                         │
     │                          │                         OK │  Returns JSON           │
     │                          │                            │<────────────────────────┤
     │                          │                            │                         │
     │                          │                    ┌───────┴───────────────┐         │
     │                          │                    │ ALWAYS store          │         │
     │                          │                    │ raw_response first    │         │
     │                          │                    │                       │         │
     │                          │                    │ Then validate with    │         │
     │                          │                    │ Zod schema            │         │
     │                          │                    └───────┬───────────────┘         │
     │                          │                            │                         │
     │                          │              ┌─────────────┼──────────────┐          │
     │                          │              ▼             ▼              ▼          │
     │                          │        ┌──────────┐ ┌──────────┐  ┌──────────┐      │
     │                          │        │  VALID   │ │ PARTIAL  │  │ INVALID  │      │
     │                          │        │          │ │          │  │          │      │
     │                          │        │ Extract  │ │ Extract  │  │ FAILED   │      │
     │                          │        │ all      │ │ valid    │  │ raw data │      │
     │                          │        │ findings │ │ findings │  │ preserved│      │
     │                          │        │          │ │ + warning│  │          │      │
     │                          │        └────┬─────┘ └────┬─────┘  └──────────┘      │
     │                          │             │            │                           │
     │                          │             ▼            ▼                           │
     │                          │        ┌─────────────────────┐                      │
     │                          │        │ DB TRANSACTION      │                      │
     │                          │        │                     │                      │
     │                          │        │ 1. Save result      │                      │
     │                          │        │ 2. Save findings    │                      │
     │                          │        │ 3. Build summary    │                      │
     │                          │        │ 4. run -> COMPLETED │                      │
     │                          │        │                     │                      │
     │                          │        │ (atomic)            │                      │
     │                          │        └─────────────────────┘                      │
     │                          │                            │                         │
     │  Poll detects COMPLETED  │                            │                         │
     ├─────────────────────────>│                            │                         │
     │                          │                            │                         │
     │  Results: findings       │                            │                         │
     │  grouped by category,    │                            │                         │
     │  severity badges         │                            │                         │
     │<─────────────────────────┤                            │                         │
     │                          │                            │                         │
     │  Link to initiative      │                            │                         │
     │  (optional)              │                            │                         │
     ├─────────────────────────>│                            │                         │
     ▼                          ▼                            ▼                         ▼
```

**Polling strategy (V1):**

The client polls `GET /api/capability-runs/:id` with expanding intervals:

| Window | Interval | Rationale |
|--------|----------|-----------|
| First 10 seconds | Every 2s | Catch quick responses |
| 10-60 seconds | Every 5s | Standard wait |
| 60s-5 minutes | Every 10s | Analysis is taking a while |
| After 5 minutes | Stop polling | Show "still processing" with manual refresh |

Polling is adequate for an analysis that takes 30 to 120 seconds. WebSockets add infrastructure that does not earn its keep in V1.

The raw API response is stored before validation, always. If validation fails, the raw data is preserved for investigation. If the extraction logic has a bug, historical responses can be reprocessed. Small storage cost, significant operational value.

---

## Data Model

Nine tables, but the important design is the three-level capability abstraction.

**Level 1: Capability Registry.** The `capability` table holds workflow definitions. Each row declares its required inputs via an `input_schema` field (JSON Schema). The frontend reads this to dynamically render the correct form. Adding a new capability means inserting a row into this table. The generic tables (`capability_run`, `analysis_result`, `audit_log`) require no changes. Only a new result table for the capability-specific findings needs to be added.

**Level 2: Capability Run.** The orchestration entity. Tracks the full lifecycle of a single execution: who triggered it, which capability, which document, what status. The status follows a strict state machine.

```
  ┌─────────┐     ┌────────────┐     ┌───────────┐
  │ PENDING ├────>│ PROCESSING ├────>│ COMPLETED │
  └─────────┘     └──────┬─────┘     └───────────┘
                         │
                         ├────> ┌──────────┐
                         │      │  FAILED  │
                         │      └──────────┘
                         │
                         └────> ┌───────────┐
                                │ TIMED_OUT │
                                └───────────┘
```

Transitions are enforced in application code. Only valid moves forward, never backwards.

**Level 3: Results.** `analysis_result` is capability-agnostic, it stores the raw response and validation status as JSONB. `clause_result` is specific to Contract Clause Analysis, with typed columns for category, severity, detail, and recommendation. A future capability (Spend Analysis, for example) would add a `spend_result` table following the same pattern. The generic tables stay untouched.

```
Legend:  PK = Primary Key  |  FK = Foreign Key  |  UQ = Unique  |  ──► = references

┌───────────────────────────────────┐         ┌───────────────────────────────────┐
│           organisation            │         │              user                 │
├───────────────────────────────────┤         ├───────────────────────────────────┤
│  id              TEXT         PK  │────┐    │  id              TEXT         PK  │
│  name            TEXT             │    │    │  org_id          TEXT     FK ─────┼──► organisation.id
│  slug            TEXT         UQ  │    │    │  email           TEXT         UQ  │
│  plan            TEXT             │    │    │  role            TEXT             │
│  created_at      TIMESTAMPTZ     │    │    │  created_at      TIMESTAMPTZ     │
│  updated_at      TIMESTAMPTZ     │    │    │  updated_at      TIMESTAMPTZ     │
└───────────────────────────────────┘    │    └───────────────────────────────────┘
                                         │
         ┌───────────────────────────────┼──────────────────────────┐
         │                               │                          │
         ▼                               ▼                          ▼
┌────────────────────────────┐  ┌────────────────────────────┐  ┌───────────────────────────────────┐
│        initiative          │  │        capability           │  │            document                │
├────────────────────────────┤  ├────────────────────────────┤  ├───────────────────────────────────┤
│  id           TEXT     PK  │  │  id           TEXT     PK  │  │  id              TEXT         PK  │
│  org_id       TEXT  FK ────┼► │  slug         TEXT     UQ  │  │  org_id          TEXT     FK ─────┼──► organisation.id
│  name         TEXT         │  │  name         TEXT         │  │  uploaded_by     TEXT     FK ─────┼──► user.id
│  status       TEXT         │  │  input_schema JSONB        │  │  file_name       TEXT             │
│  created_by   TEXT  FK ────┼► │  is_active    BOOLEAN      │  │  file_type       TEXT             │
│  created_at   TIMESTAMPTZ  │  │  created_at   TIMESTAMPTZ  │  │  storage_key     TEXT             │
│  updated_at   TIMESTAMPTZ  │  │  updated_at   TIMESTAMPTZ  │  │  checksum_sha256 TEXT             │
└────────────┬───────────────┘  └──────────────┬─────────────┘  │  scan_status     TEXT             │
             │                                 │                │  created_at      TIMESTAMPTZ     │
             │                                 │                └──────────────────┬────────────────┘
             │                                 │                                   │
             │                                 │ 1:N                               │
             │                                 ▼                                   │
             │                  ┌──────────────────────────────────────┐            │
             └─────────────────►│           capability_run             │◄───────────┘
                                ├──────────────────────────────────────┤
                                │  id              TEXT           PK   │
                                │  org_id          TEXT       FK ──────┼──► organisation.id
                                │  capability_id   TEXT       FK ──────┼──► capability.id
                                │  document_id     TEXT       FK ──────┼──► document.id
                                │  initiative_id   TEXT       FK ──────┼──► initiative.id (optional)
                                │  initiated_by    TEXT       FK ──────┼──► user.id
                                │  status          TEXT               │
                                │  input_payload   JSONB              │
                                │  error_code      TEXT    (optional)  │
                                │  started_at      TIMESTAMPTZ        │
                                │  completed_at    TIMESTAMPTZ        │
                                └──────────────────┬───────────────────┘
                                                   │
                                                   │ 1:1
                                                   ▼
                                ┌──────────────────────────────────────┐
                                │      analysis_result                 │  (capability-agnostic)
                                ├──────────────────────────────────────┤
                                │  id                TEXT         PK   │
                                │  run_id            TEXT    FK UQ ────┼──► capability_run.id
                                │  raw_response      JSONB             │  (stored before validation)
                                │  validation_status TEXT               │
                                │  validation_errors JSONB  (optional)  │
                                │  summary           JSONB  (optional)  │
                                └──────────────────┬───────────────────┘
                                                   │
                                                   │ 1:N
                                                   ▼
                                ┌──────────────────────────────────────┐
                                │        clause_result                 │  (capability-specific)
                                ├──────────────────────────────────────┤
                                │  id                TEXT         PK   │
                                │  result_id         TEXT    FK ───────┼──► analysis_result.id
                                │  clause_ref        TEXT               │
                                │  clause_title      TEXT               │
                                │  category          TEXT               │  (MISSING / UNUSUAL / REQUIRES_NEGOTIATION)
                                │  severity          TEXT               │  (LOW / MEDIUM / HIGH / CRITICAL)
                                │  detail            TEXT               │
                                │  recommendation    TEXT    (optional)  │
                                │  source_location   JSONB  (optional)  │
                                └──────────────────────────────────────┘


┌──────────────────────────────────────┐
│           audit_log                  │  (append-only, cross-cutting)
├──────────────────────────────────────┤
│  id              TEXT           PK   │
│  org_id          TEXT       FK ──────┼──► organisation.id
│  actor_id        TEXT       FK ──────┼──► user.id
│  action          TEXT               │
│  entity_type     TEXT               │
│  entity_id       TEXT               │
│  metadata        JSONB              │
│  ip_address      INET               │
│  created_at      TIMESTAMPTZ        │
└──────────────────────────────────────┘

Relationship Summary
────────────────────
  organisation    1 ──── N  user
  organisation    1 ──── N  initiative
  organisation    1 ──── N  document
  organisation    1 ──── N  capability_run
  capability      1 ──── N  capability_run
  document        1 ──── N  capability_run
  initiative      1 ──── N  capability_run       (optional link)
  capability_run  1 ──── 1  analysis_result
  analysis_result 1 ──── N  clause_result
  audit_log       N ──── 1  organisation         (cross-cutting, all actions logged)
```

**Multi-tenancy** is row-level. Every tenant-scoped table carries `organisation_id`, and every query in the repository layer is scoped by it. An attempt to access another organisation's data returns 404, not 403, so there is no information leakage about whether a resource exists elsewhere.

---

## API Response Structure

Every endpoint returns the same shape:

```json
{
  "data": "<payload or null>",
  "error": "<message or null>"
}
```

One is always null. Consumers never have to guess which field to check.

**Create a capability run** `POST /api/capability-runs`

```json
// Request
{
  "capabilitySlug": "contract-clause-analysis",
  "inputPayload": { "document_id": "doc_abc123" },
  "initiativeId": "init_def456"
}

// Response 201
{
  "data": {
    "id": "run_ghi789",
    "status": "PENDING",
    "capabilitySlug": "contract-clause-analysis",
    "createdAt": "2026-03-10T09:15:00Z"
  },
  "error": null
}
```

**Get results** `GET /api/capability-runs/:id/results`

```json
{
  "data": {
    "validationStatus": "VALID",
    "summary": {
      "totalFindings": 12,
      "byCategory": { "MISSING": 3, "UNUSUAL": 5, "REQUIRES_NEGOTIATION": 4 },
      "bySeverity": { "CRITICAL": 2, "HIGH": 4, "MEDIUM": 3, "LOW": 3 }
    },
    "clauses": [
      {
        "clauseReference": "CL-007",
        "clauseTitle": "Limitation of Liability",
        "category": "REQUIRES_NEGOTIATION",
        "severity": "CRITICAL",
        "detail": "Liability cap set at 10% of contract value, below the standard 100% threshold for contracts of this size.",
        "recommendation": "Negotiate liability cap to at least 100% of annual contract value.",
        "sourceLocation": { "page": 14, "section": "8.2" }
      }
    ]
  },
  "error": null
}
```

The external API response is validated against a schema (Zod) before any data reaches the user. If the structure is unexpected, the run fails cleanly and the raw response is preserved for investigation.

---

## V1 Scope Decisions

These are deliberate choices, not shortcuts.

| Area | V1 Approach | Reasoning | Upgrade Path |
|------|-------------|-----------|-------------|
| Job queue | Database polling with row-level locking | No Redis dependency. Sufficient at V1 volume. | Swap to BullMQ + Redis. Processing logic unchanged. |
| Status updates | Frontend polls every 3-5s | Simpler than WebSockets. Adequate for 30-120s analysis. | Add WebSocket or SSE layer. |
| Worker concurrency | Single worker process | V1 volume does not need parallelism. | Scale horizontally with multiple workers. |
| Virus scanning | Stubbed in dev, real scanner at deploy | The gate exists in the flow. Implementation is pluggable. | ClamAV sidecar or managed service. |
| Result export | Display in UI only | Data model supports export already. Additive feature. | PDF/CSV generation from clause_result rows. |
| Run retry | Manual (user creates a new run) | Simpler state machine. No partial-retry edge cases. | Automatic retry with exponential backoff. |
| Document versioning | Each upload is a new document | Keeps documents immutable. No version conflict logic. | Add version entity when re-upload is needed. |
| Clause libraries | Shared default for all orgs | V1 validates the workflow. Customisation is configuration. | Per-org config table with overrides. |
| Auth | External provider (Clerk or Auth0) | Not the product differentiator. Three roles cover V1 needs. | Capability-level permission gating. |

---

## Technical Risks and Failure Modes

Every failure has a defined behaviour. The user always sees a clear message, never raw errors or unvalidated data.

| Failure Point | What Happens | What the User Sees | Recovery |
|---|---|---|---|
| **Upload too large** | Rejected at middleware before full buffering | "This file exceeds the maximum size." | Re-upload smaller file |
| **Wrong file type** | Extension allowlist check, then MIME validation via magic bytes. Both must pass. | "This file type is not supported. Please upload a PDF." | Upload correct format |
| **File infected** | Virus scan flags the document. Analysis blocked. | "This file did not pass security scanning." | Re-upload a clean file |
| **API timeout** | Worker has configurable timeout. Run transitions to TIMED_OUT. | "The analysis could not be completed. You can retry." | Manual retry (user creates new run) |
| **API returns 500** | Run marked FAILED with specific error code. | "The analysis service encountered an error. You can retry." | Manual retry |
| **API returns 200, invalid shape** | Zod validation rejects. Raw response stored for investigation. Run marked FAILED. | "The analysis could not be completed." | Operations investigates. Likely provider schema change. |
| **API returns partial results** | If structurally valid (fewer findings), extract what is valid, display with a warning banner. If structurally invalid, treat as FAILED. | Results shown with warning, or failure message | No action for valid partials |
| **Worker crashes mid-processing** | Run stuck in PROCESSING. Scheduled cleanup job finds runs where started_at exceeds timeout threshold. Transitions to TIMED_OUT. | "Analysis in progress" persists, then resolves to retryable state | Cleanup job runs every 10 minutes |
| **Cross-tenant access attempt** | Repository-level enforcement. Every query scoped by organisation_id. | 404 (not 403, no information leakage) | Structural control, not per-endpoint |
| **User refreshes mid-processing** | Nothing. State lives in DB, not browser session. | Current status rendered on reload | Designed for this |

**Auditability** is cross-cutting. Every significant action writes to an append-only audit log: document uploads, capability runs initiated, status transitions, result access. Each entry captures the actor, the action, the entity, and metadata. This is not just for compliance, it is the first thing you reach for when debugging a production issue.

---

## Implementation Plan

Five phases, each independently testable.

**Phase 1: Foundation.** Project scaffold, PostgreSQL schema (all tables, enums, indexes), auth provider integration, repository and service layer patterns established. Capability row seeded for Contract Clause Analysis. The consistent API response shape defined.

**Phase 2: Document Management.** Upload endpoint with full validation, S3 integration, checksum computation, scan status tracking (stubbed for development), audit logging. After this phase, documents can be uploaded and retrieved securely.

**Phase 3: Capability Engine.** The core. Run creation with input validation against the capability's schema, document scan gate, state machine enforcement, background worker with database polling, external API integration, timeout handling. The CapabilityProcessor interface is established here.

```typescript
interface CapabilityProcessor {
  readonly capabilitySlug: string;
  process(run: CapabilityRun, document: Document): Promise<RawApiResponse>;
  validateResponse(raw: unknown): ValidationResult;
  extractResults(raw: RawApiResponse): StructuredResult[];
}
```

Adding capability #2 means implementing this interface and inserting a row. The generic machinery handles the rest.

**Phase 4: Results and Display.** Raw response storage, schema validation, clause result extraction, results API, initiative linking. Frontend views for run history and results display with category grouping and severity indicators.

**Phase 5: Hardening.** Audit log query endpoint (admin only), stale run cleanup job, RBAC enforcement across all routes, error handling review, end-to-end verification of the full flow.
