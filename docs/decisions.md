# Design decisions

## 001 — Separate investigation from implementation

**Decision:** Atlas evaluates current architecture; Blueprint defines requirements; specification and implementation are separate stages.

**Why:** Code generation is expensive to unwind when the problem or architecture was misunderstood. Separate outputs make assumptions and trade-offs visible earlier.

**Trade-off:** Extra handoffs add latency. For a small change, use a lightweight version of the workflow.

## 002 — Separate review from adversarial QA

**Decision:** Sentinel and Chaos work independently before their reports are consolidated.

**Why:** Code quality and failure-mode testing are related but distinct review objectives. Independent initial assessments may uncover different issues.

**Trade-off:** Duplicate investigation and overlapping findings require consolidation. Shared models can still have shared blind spots.

## 003 — Keep humans responsible for decisions

**Decision:** An agent may recommend action, but human owners decide priority, risk acceptance, scope, merging, and release.

**Why:** Agent confidence is not authority. Decisions require accountability and business context.

**Trade-off:** Approval gates have a cost; keep them proportionate to the risk.

## 004 — Preserve institutional knowledge throughout

**Decision:** Scribe captures approved decisions, verified behavior, and knowledge gaps throughout the lifecycle.

**Why:** Repeated rediscovery wastes time and can cause inconsistent implementation.

**Trade-off:** Documentation can become stale or confidently wrong; evidence and revision references are required.

## 005 — Start with read-only permissions and manual handoffs

**Decision:** Begin with bounded investigations, no background activity, and explicit handoffs.

**Why:** This allows permission, output quality, and operational cost to be evaluated before adding autonomous activity.

**Trade-off:** It requires human coordination initially. Automated orchestration is an experiment to evaluate, not a capability assumed here.
