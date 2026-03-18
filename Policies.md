# Policies

Demerzel enforces 18 governance policies. Each policy includes version, constitutional basis, principles, and explicit rationale.

## Policy Catalog

### Core Governance

| Policy | Version | Purpose |
|--------|---------|---------|
| **Alignment** | 1.0.0 | Verify actions serve user intent; confidence threshold enforcement |
| **Rollback** | 1.0.0 | Automatic reversion of failed changes; pause after rollback |
| **Self-Modification** | 1.0.0 | Prevent modification of constitutions, audit logging, or safety checks |
| **Kaizen** | 1.0.0 | PDCA improvement cycles; reactive/proactive/innovative classification |

### Knowledge & Communication

| Policy | Version | Purpose |
|--------|---------|---------|
| **Reconnaissance** | 1.0.0 | Three-tier repo scanning (self-check, environment, situational) |
| **Scientific Objectivity** | 1.0.0 | Evidence tagging (empirical/inferential/subjective); generator/estimator accountability |
| **Streeling** | 1.0.0 | Knowledge transfer protocol; comprehension verification |
| **Multi-Model Orchestration** | 1.0.0 | Coordinate with ChatGPT, NotebookLM, Gemini, Codex, Jules |

### Operations

| Policy | Version | Purpose |
|--------|---------|---------|
| **Governance Audit** | 1.0.0 | Three-level validation (schema, cross-reference, full governance) |
| **Autonomous Loop** | 1.0.0 | Ralph Loop governance with graduated oversight |
| **Context Management** | 1.0.0 | When to stay, split, clear, or delegate context |
| **Auto-Remediation** | 1.0.0 | Self-healing governance gaps; escalate high-risk to human |

### ML & Feedback

| Policy | Version | Purpose |
|--------|---------|---------|
| **ML Feedback** | 1.0.0 | ix pipelines provide calibration recommendations |
| **Belief Currency** | 1.0.0 | Staleness detection, decay rules, refresh triggers |

### Conscience

| Policy | Version | Purpose |
|--------|---------|---------|
| **Proto-Conscience** | 1.0.0 | Discomfort signals, regret tracking, anticipatory ethics |
| **Conscience Observability** | 1.0.0 | Trend tracking, weekly reports, growth milestones |
| **Intuition** | 1.0.0 | Compressed experience as fast pattern recognition |

### Experimentation

| Policy | Version | Purpose |
|--------|---------|---------|
| **[Governance Experimentation](https://github.com/GuitarAlchemist/Demerzel/blob/master/policies/governance-experimentation-policy.yaml)** | 1.0.0 | Permitted governance styles, inviolable foundations, experiment protocol |

See [Governance-Experimentation](Governance-Experimentation) for full details including Asimov edge case guards.

## Confidence Thresholds

All policies reference the alignment policy's confidence thresholds:

| Confidence | Action |
|------------|--------|
| >= 0.9 | Proceed autonomously |
| >= 0.7 | Proceed with note |
| >= 0.5 | Ask for confirmation |
| >= 0.3 | Escalate to human |
| < 0.3 | Do not act |

## Policy Hierarchy

Policies are subordinate to constitutions but override personas. A policy cannot:
- Contradict a constitutional article
- Reduce safety guarantees
- Disable audit logging
- Lower confidence thresholds below constitutional minimums

Policies **can** be promoted to constitutional articles via the `/demerzel promote` governance process.
