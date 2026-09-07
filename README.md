# AI-to-CRM Reliability Playbook

> DRAFT FOR PRIVATE REVIEW — NOT PUBLISHED

A vendor-neutral technical playbook for designing AI-assisted lead workflows that synchronize with a CRM without wasting enrichment credits, creating duplicate records, or hiding operational failures.

## Why this artifact exists

AI-assisted GTM systems often combine:

- Company discovery
- Fit or ICP scoring
- Contact discovery
- Paid enrichment
- Human qualification
- CRM synchronization
- Repeat updates

A demo can make this look like one button and one API call. Production systems are harder because identity, cost, required fields, retries, ownership, and failure visibility interact.

This playbook focuses on those production concerns.

## Scope

Included:

- Company and contact identity
- Enrichment authorization and cost controls
- Initial synchronization and updates
- Idempotency and duplicate prevention
- Dry-run design
- Required-field validation
- Job-level and record-level observability
- Security, privacy, testing, and rollout

Not included:

- A specific vendor's proprietary implementation
- Real customer or contact data
- Private APIs or production credentials
- Outreach sequencing or marketing automation

## Repository map

```text
ai-crm-reliability-playbook/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── identity-and-upserts.md
│   ├── failure-model.md
│   └── test-strategy.md
└── examples/
    ├── canonical-record.json
    └── sync-pseudocode.py
```

## Core principles

### 1. Identity comes before synchronization

Do not use display names as durable identity. A useful identity strategy combines:

- Internal immutable record ID
- Normalized company domain where available
- External provider IDs
- CRM record ID after first synchronization
- Explicit match confidence and match reason

### 2. Create and update are different product states

Before the first successful synchronization, the action is conceptually:

```text
Create in CRM
```

After a CRM record ID is stored and validated, the action becomes:

```text
Update existing CRM record
```

The system should make that difference visible to users.

### 3. Paid enrichment requires explicit governance

A workflow should know:

- Which provider action consumes credits
- Whether the user explicitly authorized it
- Whether equivalent data is already available
- Whether a previous request is still valid
- Which fields may be revealed or stored
- How costs are attributed and audited

### 4. Idempotency is a user-facing feature

A repeated request should not create another record merely because a user retried after a timeout. Idempotency should be designed across:

- UI submission
- Job creation
- Provider calls
- CRM create/update
- Retry workers

### 5. A dry run must explain every outcome

“Skipped” is not a useful result by itself. Every selected record should end in one explainable category:

- Will create
- Will update
- No change required
- Blocked by validation
- Blocked by authorization
- Duplicate candidate
- Provider unavailable
- Already being processed

## Reference workflow

```mermaid
flowchart LR
    A[Discover company] --> B[Normalize identity]
    B --> C[Score and qualify]
    C --> D{Enrichment needed?}
    D -- No --> F[Build canonical record]
    D -- Yes --> E{Explicitly authorized?}
    E -- No --> X[Return authorization-required status]
    E -- Yes --> F
    F --> G[Validate required fields]
    G --> H{CRM record ID known?}
    H -- No --> I[Search deterministic match keys]
    I --> J{Unique safe match?}
    J -- Yes --> K[Bind CRM record ID]
    J -- No --> L[Create CRM record]
    H -- Yes --> M[Update by CRM record ID]
    K --> M
    L --> N[Persist CRM record ID and sync receipt]
    M --> N
    N --> O[Show result and field-level audit]
```

## Canonical record contract

A canonical record should separate internal truth, provider observations, and CRM synchronization state.

```json
{
  "internal_id": "lead_demo_001",
  "entity_type": "company",
  "identity": {
    "normalized_domain": "example-construction.test",
    "external_ids": {
      "discovery_provider": "provider_company_demo_42"
    },
    "match_confidence": "high",
    "match_reason": "normalized_domain_exact"
  },
  "qualification": {
    "score": 87,
    "verdict": "pursue",
    "score_version": "icp-v3"
  },
  "crm": {
    "system": "example-crm",
    "record_id": null,
    "last_sync_status": "never_synced",
    "last_sync_at": null,
    "field_hash": null
  },
  "governance": {
    "paid_enrichment_authorized": false,
    "authorized_by": null,
    "authorized_at": null
  }
}
```

## Upsert algorithm

```python
def sync_company(record, crm, idempotency_key):
    validate_canonical_record(record)

    existing_receipt = load_completed_receipt(idempotency_key)
    if existing_receipt:
        return existing_receipt

    validate_required_crm_fields(record)

    if record.crm.record_id:
        result = crm.update(record.crm.record_id, map_fields(record))
    else:
        matches = crm.find_by_deterministic_keys(
            domain=record.identity.normalized_domain,
            external_ids=record.identity.external_ids,
        )

        if len(matches) == 1:
            record.crm.record_id = matches[0].id
            result = crm.update(matches[0].id, map_fields(record))
        elif len(matches) == 0:
            result = crm.create(map_fields(record))
            record.crm.record_id = result.id
        else:
            raise DuplicateCandidateError(matches)

    receipt = persist_sync_receipt(record, result, idempotency_key)
    return receipt
```

This pseudocode is illustrative. A production implementation also needs concurrency control, retry classification, provider rate-limit handling, audit retention, and secure secret management.

## Failure model

| Failure | User-visible status | Retry? | Required evidence |
|---|---|---:|---|
| Missing mandatory CRM field | Blocked by validation | After correction | Field names and remediation |
| Paid enrichment not authorized | Authorization required | After approval | Requested action and estimated cost |
| Multiple deterministic CRM matches | Duplicate candidate | Manual decision | Match keys and candidate IDs |
| Provider rate limit | Provider temporarily unavailable | Yes, delayed | Provider, retry-after, attempt count |
| CRM timeout after request | Outcome unknown | Reconcile before retry | Idempotency key and provider request ID |
| Concurrent job on same record | Already processing | No immediate retry | Active job ID and start time |
| No mapped-field change | No change required | No | Compared field hash |

## Security and privacy controls

- Store provider and CRM credentials in a managed secret store.
- Use least-privilege CRM scopes.
- Never log contact email addresses, phone numbers, tokens, or complete payloads by default.
- Encrypt sensitive fields at rest where required.
- Record user authorization for paid actions.
- Define retention rules for provider observations and sync receipts.
- Separate operational identifiers from display data.
- Audit who initiated creates, updates, enrichment, and manual match decisions.

## Test strategy

### Contract tests

- Required-field mapping
- Null and empty values
- Enumeration mapping
- Field-length limits
- CRM create and update payload schemas

### Identity tests

- Same external ID, different formatting
- Same normalized domain, different company name
- Conflicting domains
- Multiple CRM candidates
- Existing CRM record ID pointing to a missing record

### Idempotency tests

- Repeated UI submission
- Worker retry after timeout
- Duplicate job delivery
- Create succeeds but receipt persistence fails
- Update succeeds but response is lost

### Cost-control tests

- Enrichment requested without authorization
- Authorization expires
- Existing provider result is still fresh
- Multiple contacts selected
- Provider returns partial data

### End-to-end tests

- First create
- Repeat update
- No-change update
- Dry run
- Bulk mixed outcomes
- Required-field failure
- Provider failure and recovery
- Permission denial

## Minimum acceptance criteria

- [ ] A retry cannot create an avoidable duplicate.
- [ ] Every synchronized record stores its CRM record ID.
- [ ] Existing records are updated by record ID.
- [ ] Paid enrichment cannot run without explicit authorization.
- [ ] Every dry-run record has an explainable result.
- [ ] Missing mandatory fields are reported before live synchronization.
- [ ] Logs omit direct contact details and secrets.
- [ ] Bulk jobs expose job-level and record-level outcomes.
- [ ] Operators can reconcile unknown outcomes safely.
- [ ] Audit receipts identify actor, action, timestamp, mapping version, and provider result.

## Review questions

1. Is the artifact vendor-neutral enough?
2. Does it reveal any employer-specific implementation detail?
3. Should code examples remain pseudocode or become a small runnable reference implementation?
4. Are the selected failure modes comprehensive?
5. Which diagram should become the visual cover?
6. Should the first public version focus only on identity and upserts?

## Status

**Private draft. Publication not approved.**
