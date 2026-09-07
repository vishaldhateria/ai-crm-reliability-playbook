# Test Strategy

> DRAFT FOR PRIVATE REVIEW — NOT PUBLISHED

## Risk-based priorities

| Risk | Impact | Priority |
|---|---:|---:|
| Duplicate CRM creation | High | P0 |
| Paid enrichment without authorization | High | P0 |
| Unknown create result followed by retry | High | P0 |
| Missing mandatory fields | High | P0 |
| Silent partial bulk failure | High | P0 |
| Incorrect update mapping | High | P1 |
| Stale provider observation | Medium | P1 |
| Unclear dry-run output | Medium | P1 |
| Contact ordering/display issue | Low–Medium | P2 |

## P0 scenarios

### Idempotent create

1. Submit the same record twice with one idempotency key.
2. Simulate a timeout after the CRM accepts the create.
3. Redeliver the job.
4. Reconcile the provider request before creating again.

Expected: one CRM record and one final receipt.

### Existing-record update

1. Synchronize a new record.
2. Persist the returned CRM record ID.
3. Change one mapped field.
4. Synchronize again.

Expected: the same CRM record is updated; record count does not increase.

### Authorization boundary

1. Select an action that consumes enrichment credits.
2. Do not grant authorization.
3. Submit the workflow.

Expected: no paid provider request; user sees an authorization-required result.

### Required-field compatibility

1. Omit a field mandatory in the destination CRM.
2. Run a dry run.

Expected: validation identifies the exact field before any live call.

### Mixed bulk job

Include:

- One create
- One update
- One no-change record
- One validation failure
- One duplicate candidate
- One provider rate-limit response

Expected: job summary reconciles exactly with six record-level outcomes.

## Evidence to retain

- Sanitized request and response metadata
- Provider request ID
- CRM record ID
- Record count before and after
- Field-level comparison
- Job and record statuses
- Retry attempt count
- Screenshots only when synthetic test data is used
