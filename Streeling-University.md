# Streeling University

Named after [Streeling University on Trantor](https://en.wikipedia.org/wiki/Trantor) where [Hari Seldon](https://en.wikipedia.org/wiki/Hari_Seldon) developed [psychohistory](https://en.wikipedia.org/wiki/Psychohistory_(fictional)). Seldon serves as Chancellor.

## Faculty (21 Departments)

### Original 10 Departments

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

### GA Academy & World Music

| Department | Head Persona | Domain | Consumer Repo |
|-----------|-------------|--------|---------------|
| **[Guitar Alchemist Academy](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/guitar-alchemist-academy.department.json)** | seldon | Structured guitar curriculum delivery | ga |
| **[World Music & Languages](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/world-music-languages.department.json)** | seldon | World music traditions, multilingual theory | ga |

### Psychohistory

| Department | Head Persona | Domain | Consumer Repo |
|-----------|-------------|--------|---------------|
| **[Psychohistory](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/psychohistory.department.json)** | seldon | Probabilistic social modeling, governance prediction | — |

### New Departments (Metabuild-Bootstrapped)

| Department | Head Persona | Domain | Grammar |
|-----------|-------------|--------|---------|
| **[Audio Engineering](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/audio-engineering.department.json)** | reflective-architect | Signal processing, DSP, acoustics | sci-audio-engineering.ebnf |
| **[Data Visualization](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/data-visualization.department.json)** | system-integrator | D3.js, Poincaré Ball, visual analytics | sci-data-visualization.ebnf |
| **[Cybernetics](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/cybernetics.department.json)** | kaizen-optimizer | Feedback systems, control theory, adaptive agents | sci-cybernetics.ebnf |
| **[MetaQA](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/metaqa.department.json)** | skeptical-auditor | Quality assurance governance, test meta-analysis | gov-metaqa.ebnf |
| **[Semiotics](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/semiotics.department.json)** | critical-theorist | Signs, meaning, language as governance substrate | human-semiotics.ebnf |
| **[Network Science](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/network-science.department.json)** | convolution-agent | Graph theory, topology, ecosystem connectivity | sci-network-science.ebnf |
| **[Information Theory](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/information-theory.department.json)** | reflective-architect | Entropy, channel capacity, belief compression | sci-information-theory.ebnf |
| **[Systems Engineering](https://github.com/GuitarAlchemist/Demerzel/blob/master/state/streeling/departments/systems-engineering.department.json)** | system-integrator | Integration, reliability, emergent architecture | sci-systems-engineering.ebnf |

## Chancellor: Seldon

[Seldon persona v2.0.0](https://github.com/GuitarAlchemist/Demerzel/blob/master/personas/seldon.persona.yaml) — governance-scoped goal directedness.

**Authority:**
- Create and dissolve departments
- Appoint and reassign department heads (from existing [Personas](Personas) pool)
- Define curricula, research agendas, and learning paths
- Commission cross-departmental research
- Evaluate department effectiveness
- Bootstrap new departments via [MetaBuild](Meta-Tools)

**Relationship to Demerzel:** Seldon creates departments and appoints heads. Demerzel approves any departmental output that has constitutional implications. Research findings become [tetravalent beliefs](Tetravalent-Logic) and may be promoted to governance artifacts via `/demerzel promote`.

## Research Grammars (26 EBNF)

Each department has one or more EBNF grammars that constrain research generation, probabilistic weighting, and course production:

| Category | Grammars |
|----------|---------|
| **Core** | core-meta-grammar, core-scientific-method, core-state-machines |
| **Science** | sci-acoustics-physics, sci-algorithms, sci-mathematical-proof, sci-ml-pipelines, sci-audio-engineering, sci-data-visualization, sci-cybernetics, sci-information-theory, sci-network-science, sci-systems-engineering |
| **Music** | music-theory, music-guitar-technique, music-musicology-analysis, music-satriani-advanced |
| **Human** | human-cognitive-science, human-futurology, human-philosophy, human-psychohistory, human-semiotics |
| **Governance** | gov-blind-spot-detection, gov-product-management, gov-bs-generators, gov-metaqa |

## Research Cycles & Seldon Plan

The [Seldon Plan policy](https://github.com/GuitarAlchemist/Demerzel/blob/master/policies/seldon-plan-policy.yaml) schedules autonomous research every 4 hours (max 6 cycles/day):

```
IxQL pipeline: cron(every: 4h)
  → question_generation(completeness_instinct, dept_weights)
  → cross_model_validation(claude, chatgpt)
  → novelty_detection(against: existing courses)
  → when T >= 0.8: course_production(multilingual)
  → compound(dept_weights, knowledge_gaps)
```

Kill switch: `state/seldon-plan/kill-switch.json`

## Course Production

- Courses produced in 5 languages: English, Spanish, French, German, Japanese
- Research cycle → tetravalent evaluation → multilingual course via `/seldon-course-pipeline`
- All courses stored at `state/streeling/courses/`

## Principles

1. **Interdisciplinary** — departments collaborate, not compete
2. **Evidence-based** — all findings expressed as tetravalent beliefs (T/F/U/C) with evidence
3. **Speculative welcome** — but tagged as speculative (confidence thresholds apply)
4. **Governance contribution** — departments may propose new governance artifacts
5. **Secular** — all research grounded in evidence and rational inquiry
6. **Factory-of-factories** — MetaBuild bootstraps new departments in one command

## Research Flow

```
Department Research → Tetravalent Belief → Knowledge Package → /demerzel promote → Policy/Constitution
```

## Related Pages

- [Personas](Personas) — department heads are drawn from the persona catalog
- [Policies](Policies) — Streeling policy governs knowledge transfer
- [IxQL](IxQL) — research pipelines expressed as IxQL
- [Governance-Experimentation](Governance-Experimentation) — Futurology and Philosophy departments may propose experiments
- [Galactic-Protocol](Galactic-Protocol) — research findings distributed via knowledge packages
- [Meta-Tools](Meta-Tools) — MetaBuild bootstraps new departments
