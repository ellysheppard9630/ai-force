# Example: duplicate transaction processing

**Synthetic example for demonstration only.** No real repository was inspected, and no test was executed.

## Scenario

A fictional integration sends sales from a store application to an ERP. Network retries may deliver the same event more than once. The approved requirement is that one logical sale is posted at most once, including when the receiver commits but the response is lost.

## Atlas handoff

Map the sender, queue, receiver, persistence transaction and acknowledgment boundary. Investigate where the idempotency key is generated, propagated, stored and checked. Determine whether deduplication and recording the sale share an atomic boundary.

## Blueprint handoff

- Scope: duplicate delivery and retry behavior for a single logical sale.
- Acceptance: replaying an existing event key must not create a second sale; parallel delivery must behave consistently; a temporary failure must not permanently suppress a valid sale.
- Open decision: define key scope, retention, and conflict behavior when payloads differ.
- Non-goal: redesigning the entire integration.

## Sentinel independent review (illustrative)

| Finding | Severity | Status | Evidence to verify |
|---|---|---|---|
| Deduplication check and sale creation may be non-atomic | High | Suspected | Transaction boundary, unique constraint, and conflicting-request behavior |
| The retry response may not distinguish successful replay from new processing | Medium | Suspected | API contract and response handling |

No defect is confirmed. Verify against the actual design, schema, transaction behavior and code.

## Chaos independent test matrix (illustrative)

| Scenario | Expected behavior | Priority | Verification |
|---|---|---|---|
| Same event replayed sequentially | Exactly one sale persists | High | Isolated integration test |
| Same event delivered concurrently | Exactly one sale persists | High | Parallel delivery in isolated environment |
| Commit succeeds but acknowledgment is lost | Retry returns consistent result without a duplicate | High | Fault-injection test with mocked network failure |
| Persistence fails before commit | Valid retry eventually succeeds without lost or duplicated sale | High | Controlled transaction rollback |
| Same key, different payload | Defined conflict behavior; no silent corruption | Medium | Contract and integration test |

All tests are proposed; none has been run.

## Human disposition and Scribe

Require validation of the transaction boundary and the concurrency/recovery test cases before accepting the implementation. Scribe records the approved idempotency design, retry contract, test limitations, and unresolved key-retention decision in a decision record.

This example illustrates the workflow's outputs rather than claiming evidence of actual agent performance.
