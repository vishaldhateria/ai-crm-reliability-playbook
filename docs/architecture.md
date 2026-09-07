# Architecture

> DRAFT FOR PRIVATE REVIEW — NOT PUBLISHED

## Components

1. **Discovery adapter** — collects company observations from approved sources.
2. **Qualification service** — evaluates fit using a versioned scoring policy.
3. **Enrichment gateway** — applies authorization, freshness, cost, and privacy controls before provider actions.
4. **Canonical record service** — separates durable identity from provider-specific observations.
5. **Synchronization planner** — produces dry-run outcomes and determines create, update, no-change, or blocked states.
6. **CRM adapter** — maps the canonical contract to provider-specific fields.
7. **Sync worker** — executes idempotent jobs with retry classification and concurrency control.
8. **Receipt store** — records the CRM record ID, request identifiers, mapping version, field hash, and outcome.
9. **Operations view** — displays job-level and record-level results without exposing unnecessary personal data.

## Layer boundaries

```text
User intent
   │
   ▼
Workflow / product layer
   │  decides what should happen
   ▼
Canonical domain layer
   │  defines identity and valid state
   ▼
Provider adapters
   │  translate to enrichment and CRM contracts
   ▼
External systems
```

The workflow layer should not directly embed a CRM's field names or an enrichment provider's response structure. Provider-specific details belong in adapters.

## State model

```text
DISCOVERED
  └─► QUALIFIED
        ├─► ENRICHMENT_REQUIRED
        ├─► READY_FOR_SYNC
        └─► DISQUALIFIED

READY_FOR_SYNC
  ├─► CREATE_PLANNED
  ├─► UPDATE_PLANNED
  ├─► NO_CHANGE
  └─► BLOCKED

CREATE_PLANNED / UPDATE_PLANNED
  ├─► PROCESSING
  ├─► SUCCEEDED
  ├─► FAILED_RETRYABLE
  ├─► FAILED_PERMANENT
  └─► OUTCOME_UNKNOWN
```

## Observability contract

Every attempt should record:

- Internal record ID
- Idempotency key
- Actor or initiating service
- Operation: dry-run, create, or update
- CRM provider and mapping version
- Started and completed timestamps
- Attempt count
- Provider request ID where available
- Result category
- Sanitized error code
- Field hash before and after

Do not record sensitive payloads by default.
