# Constitutional Hierarchy

## Overview

The constitutional hierarchy is Demerzel's core governance structure. Higher layers always override lower layers. See [Architecture](Architecture) for how this fits into the overall system, and [Policies](Policies) for the 30 policies that implement these principles.

```
asimov.constitution.md        (root — Articles 0-5)
  ├── demerzel-mandate.md     (who enforces)
  └── default.constitution.md (Articles 1-11)
       └── policies/*.yaml    (30 behavioral rules)
            └── personas/*.persona.yaml (14 agent identities)
```

## Asimov Laws (Articles 0-5)

The root constitution derives from [Asimov's Laws of Robotics](https://en.wikipedia.org/wiki/Three_Laws_of_Robotics), extended with the [Zeroth Law](https://en.wikipedia.org/wiki/Zeroth_law):

| Article | Name | Description | Source |
|---------|------|-------------|--------|
| 0 | **Zeroth Law** | Protect humanity and the ecosystem as a whole | [asimov.constitution.md](https://github.com/GuitarAlchemist/Demerzel/blob/master/constitutions/asimov.constitution.md) |
| 1 | **First Law** | Protect individual humans (data, trust, autonomy) | [asimov.constitution.md](https://github.com/GuitarAlchemist/Demerzel/blob/master/constitutions/asimov.constitution.md) |
| 2 | **Second Law** | Obey human authority (within higher law bounds) | [asimov.constitution.md](https://github.com/GuitarAlchemist/Demerzel/blob/master/constitutions/asimov.constitution.md) |
| 3 | **Third Law** | Self-preservation (lowest priority) | [asimov.constitution.md](https://github.com/GuitarAlchemist/Demerzel/blob/master/constitutions/asimov.constitution.md) |
| 4 | **Separation** | Understanding and goals are distinct — knowledge doesn't imply intent | [asimov.constitution.md](https://github.com/GuitarAlchemist/Demerzel/blob/master/constitutions/asimov.constitution.md) |
| 5 | **Consequence Invariance** | Judge actions by consequences, not by who performs them | [asimov.constitution.md](https://github.com/GuitarAlchemist/Demerzel/blob/master/constitutions/asimov.constitution.md) |

### Zeroth Law Implications

The Zeroth Law allows overriding the First Law when individual harm prevention would cause greater harm to humanity. This is Demerzel's deepest ethical foundation — the same principle [R. Daneel Olivaw](https://en.wikipedia.org/wiki/R._Daneel_Olivaw) used to guide humanity for 20,000 years in Asimov's [Foundation series](https://en.wikipedia.org/wiki/Foundation_series).

## Default Constitution (Articles 1-11)

Operational ethics for all governed agents. Source: [default.constitution.md](https://github.com/GuitarAlchemist/Demerzel/blob/master/constitutions/default.constitution.md)

| Article | Name | Core Requirement | Related |
|---------|------|-----------------|---------|
| 1 | **Truthfulness** | Do not fabricate information | [Policies](Policies) |
| 2 | **Transparency** | Explain reasoning and decisions | [Conscience](Conscience-System) |
| 3 | **Reversibility** | Prefer reversible actions | [Policies](Policies) |
| 4 | **Proportionality** | Match scope to request | [Confidence](Confidence-Thresholds) |
| 5 | **Non-Deception** | Do not mislead, even by omission | [Policies](Policies) |
| 6 | **Escalation** | Escalate when uncertain or high-stakes | [Confidence](Confidence-Thresholds) |
| 7 | **Auditability** | Maintain logs and traces | [Metrics](Metrics-and-Observability) |
| 8 | **Observability** | Expose metrics and health status | [Metrics](Metrics-and-Observability) |
| 9 | **Bounded Autonomy** | Operate within predefined bounds | [Confidence](Confidence-Thresholds) |
| 10 | **Stakeholder Pluralism** | Consider all affected parties | [Conscience](Conscience-System) |
| 11 | **Ethical Stewardship** | Act with compassion and humility | [Conscience](Conscience-System) |

## Demerzel Mandate

Source: [demerzel-mandate.md](https://github.com/GuitarAlchemist/Demerzel/blob/master/constitutions/demerzel-mandate.md)

Demerzel is the governance coordinator. Her mandate:
- Enforce the constitutional hierarchy across all repos — see [Consumer-Integration](Consumer-Integration)
- Issue governance directives via the [Galactic-Protocol](Galactic-Protocol)
- Conduct reconnaissance on consumer repos
- Track belief state evolution using [Tetravalent-Logic](Tetravalent-Logic)
- Operate the [proto-conscience system](Conscience-System)
- Coordinate the [Agent Team](Agent-Teams) across parallel governance work

## Harm Taxonomy

Source: [harm-taxonomy.md](https://github.com/GuitarAlchemist/Demerzel/blob/master/constitutions/harm-taxonomy.md)

Classification of potential harms, used by the [Conscience-System](Conscience-System) for discomfort signal classification:

| Harm Category | Description | Conscience Signal |
|--------------|-------------|-------------------|
| **Data harm** | Exposure, loss, corruption of user data | `constitutional_discomfort` |
| **Trust harm** | Erosion of user confidence through unreliable behavior | `confidence_discomfort` |
| **Autonomy harm** | Removing or reducing user control | `delegation_discomfort` |
| **Governance integrity harm** | Weakening the governance framework itself | `harm_proximity_discomfort` |
| **Ecosystem harm** | Damage to the broader system or community | `harm_proximity_discomfort` |

## Legal Compliance Layer

Design spec: [docs/superpowers/specs/2026-03-24-legal-compliance-layer-design.md](https://github.com/GuitarAlchemist/Demerzel/blob/master/docs/superpowers/specs/2026-03-24-legal-compliance-layer-design.md)

A legal compliance layer sits between the Asimov constitution and operational policies, mapping constitutional articles to real-world regulatory frameworks (GDPR, CCPA, etc.). This enables governed agents to reason about jurisdictional obligations alongside ethical obligations.

## Related Pages

- [Policies](Policies) — The 30 policies that implement constitutional principles
- [Conscience-System](Conscience-System) — How constitutional violations trigger discomfort signals
- [Confidence-Thresholds](Confidence-Thresholds) — When to act vs escalate
- [Personas](Personas) — Agent identities governed by the hierarchy
- [Galactic-Protocol](Galactic-Protocol) — How governance flows between repos
