# The AI Force

**A human-led, multi-agent operating model for AI-assisted software delivery.**

![Pixel-art diagram of The AI Force: discovery and design, specification and implementation, independent validation, and cross-functional knowledge management.](assets/ai-force-workflow.png)

AI can generate code faster than people can review, test, and integrate it. Simply adding more coding agents doesn't necessarily mean software reaches customers faster or with better quality.

The AI Force is my experiment in organizing specialized AI agents around the entire software delivery lifecycle, rather than treating code generation as the only opportunity for automation. The aim is better decisions upstream, independent validation downstream, and useful context that survives individual sessions.

## Meet the team

| Agent | Responsibility | Core question |
|---|---|---|
| [Atlas](agents/atlas.md) | Architecture, dependencies, technical feasibility | How does it work, and what might change? |
| [Blueprint](agents/blueprint.md) | Technical product discovery, requirements, solution design | What should we build? |
| Spec | Engineering specification and implementation planning | How should we build it? |
| Build | Code generation and implementation | Build it against the approved specification. |
| [Sentinel](agents/sentinel.md) | Independent technical review | Is it built correctly? |
| [Chaos](agents/chaos.md) | Adversarial QA and regression planning | How could it break? |
| [Scribe](agents/scribe.md) | Documentation and institutional knowledge | What needs to be remembered? |

The published agent definitions cover Atlas, Blueprint, Sentinel, Chaos, and Scribe. Spec and Build are stages rather than published agents: use whichever specification and coding tools you prefer. The workflow can be adapted to your own coding tools.

## The workflow

```mermaid
flowchart TD
    H["Human: strategy, priority and decisions"] --> A["Atlas: investigate"]
    H --> B["Blueprint: define the problem"]
    A --> B
    B --> G1{"Human approves requirements"}
    G1 -->|Approved| F["Spec: engineering specification"]
    F --> N["Build: implementation"]
    N --> S["Sentinel: technical review"]
    N --> C["Chaos: adversarial QA"]
    S --> G2{"Human evaluates evidence"}
    C --> G2
    G2 -->|Changes required| N
    G2 -->|Approved| R["Authorized release"]
    K["Scribe: decisions and documentation"] -.-> B
    K -.-> F
    K -.-> S
    K -.-> R
```

### What makes this different?

- **Specialization:** each agent has a distinct responsibility and output contract.
- **Independent reviews:** Sentinel and Chaos evaluate the same change independently before findings are consolidated.
- **Evidence over opinion:** verified observations, suspected risks, recommendations, and unresolved questions are clearly separated.
- **Human decision authority:** humans own prioritization, scope decisions, risk acceptance, merging, and release authorization.
- **Least privilege:** agents begin with restricted access; prompts are not a substitute for actual tool permissions.
- **Knowledge continuity:** Scribe captures verified behavior, approved changes, and decision rationale.

## Start here

1. [Setup guide](docs/setup.md) — configure the five agents in Orca or adapt them to another agent host.
2. [Operating model](docs/operating-model.md) — roles, handoffs, review gates, and governance.
3. [Decision records](docs/decisions.md) — the rationale behind the workflow.
4. [Example review](examples/duplicate-transaction.md) — a synthetic integration scenario illustrating independent technical and QA assessments.
5. [Handoff template](templates/handoff.md) and [finding template](templates/finding.md) — reusable review artifacts.

## Project status and limitations

This repository documents a practical design and reusable prompt-based agent configurations. I have started experimenting with these roles in Orca using Claude Code and WSL. The repository is not an execution engine, automated orchestration platform, or production deployment. The handoffs and review gates are intentionally described as a manual-first workflow. Examples are synthetic; no empirical improvements in delivery performance or defect detection are claimed.

## About

Created by [Elly Sheppard](https://github.com/ellysheppard9630) as part of an ongoing exploration of agentic AI, technical product management, software delivery, and responsible AI enablement.

This is a personal portfolio project using generalized examples; it contains no employer source code, customer information, internal specifications, or environment-specific credentials.
