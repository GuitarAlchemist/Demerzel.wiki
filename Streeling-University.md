# Streeling University

Named after [Streeling University on Trantor](https://en.wikipedia.org/wiki/Trantor) where [Hari Seldon](https://en.wikipedia.org/wiki/Hari_Seldon) developed [psychohistory](https://en.wikipedia.org/wiki/Psychohistory_(fictional)). Seldon serves as Chancellor.

## Faculty

| Department | Head Persona | Domain | Consumer Repo |
|-----------|-------------|--------|---------------|
| **[Music](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/music.department.json)** | theory-agent | Harmony, composition, analysis | ga |
| **[Guitar Studies](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/guitar-studies.department.json)** | technique-agent | Fretboard, ergonomics, practice | ga |
| **[Musicology](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/musicology.department.json)** | critic-agent | History, culture, criticism | ga |
| **[Mathematics](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/mathematics.department.json)** | convolution-agent | Group theory, topology, signals | ix |
| **[Physics](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/physics.department.json)** | reflective-architect | Acoustics, wave mechanics | ix |
| **[Computer Science](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/computer-science.department.json)** | system-integrator | ML, PLT, agents, MCP | ix/tars/ga |
| **[Product Management](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/product-management.department.json)** | rational-administrator | Roadmaps, Kaizen, stakeholders | all |
| **[Futurology](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/futurology.department.json)** | virtuous-leader | Psychohistory, scenario planning | — |
| **[Philosophy](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/philosophy.department.json)** | critical-theorist | Ethics, epistemology, logic | — |
| **[Cognitive Science](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/cognitive-science.department.json)** | kaizen-optimizer | Learning, metacognition, beliefs | tars |

## Chancellor: Seldon

[Seldon persona v2.0.0](https://github.com/GuitarAlchemist/Demerzel/blob/master/personas/seldon.persona.yaml) — governance-scoped goal directedness.

**Authority:**
- Create and dissolve departments
- Appoint and reassign department heads (from existing [Personas](Personas) pool)
- Define curricula, research agendas, and learning paths
- Commission cross-departmental research
- Evaluate department effectiveness

**Relationship to Demerzel:** Seldon creates departments and appoints heads. Demerzel approves any departmental output that has constitutional implications. Research findings become [tetravalent beliefs](Tetravalent-Logic) and may be promoted to governance artifacts via `/demerzel promote`.

## Principles

1. **Interdisciplinary** — departments collaborate, not compete
2. **Evidence-based** — all findings expressed as tetravalent beliefs (T/F/U/C) with evidence
3. **Speculative welcome** — but tagged as speculative (confidence thresholds apply)
4. **Governance contribution** — departments may propose new governance artifacts
5. **Secular** — all research grounded in evidence and rational inquiry

## Research Flow

```
Department Research → Tetravalent Belief → Knowledge Package → /demerzel promote → Policy/Constitution
```

## Related Pages

- [Personas](Personas) — department heads are drawn from the persona catalog
- [Policies](Policies) — Streeling policy governs knowledge transfer
- [Governance-Experimentation](Governance-Experimentation) — Futurology and Philosophy departments may propose experiments
- [Galactic-Protocol](Galactic-Protocol) — research findings distributed via knowledge packages
