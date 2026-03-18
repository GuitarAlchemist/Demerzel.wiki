# Architecture

## Repository Structure

```
Demerzel/
├── constitutions/     11-article constitution + Asimov root + mandate + harm taxonomy
├── personas/          14 persona archetypes (YAML)
├── logic/             Tetravalent logic, PDCA state, knowledge state schemas
├── policies/          17 governance policies (YAML)
├── state/             Persistent governance state
│   ├── beliefs/       Tetravalent belief states
│   ├── conscience/    Discomfort signals, regrets, patterns, weekly reports
│   ├── evolution/     Artifact effectiveness tracking
│   ├── intuition/     Compressed experience patterns
│   ├── pdca/          PDCA cycle tracking
│   ├── knowledge/     Knowledge transfer records
│   ├── oversight/     Cross-repo oversight data
│   └── snapshots/     Belief snapshots for reconnaissance
├── schemas/           JSON schemas for all artifacts + 7 contract schemas
├── contracts/         Galactic Protocol specification
├── tests/behavioral/  22 behavioral test suites
├── templates/         Integration templates for consumer repos
├── docs/              Architecture docs, design specs
└── .claude/skills/    30+ governance skills for Claude Code
```

## Design Philosophy

### No Runtime Code

Demerzel contains **zero executable code**. Only behavioral specifications:
- Personas (YAML) — who agents are
- Constitutions (Markdown) — what agents must follow
- Policies (YAML) — how agents must behave
- Schemas (JSON Schema) — what artifacts look like
- Tests (Markdown) — how to verify compliance
- State (JSON) — what Demerzel remembers

This is intentional: governance artifacts are consumed by heterogeneous runtimes (Rust/ix, F#/tars, .NET/ga). The governance framework must be language-agnostic.

### Constitutional Hierarchy

```
asimov.constitution.md        (root — Laws of Robotics, Articles 0-5)
  ├── demerzel-mandate.md     (who enforces the laws)
  └── default.constitution.md (operational ethics, Articles 1-11)
       └── policies/*.yaml    (specific behavioral rules)
            └── personas/*.persona.yaml (agent identities)
```

Higher layers always override lower layers. A policy cannot contradict the constitution. A persona cannot violate a policy.

### Persistent State

Demerzel maintains persistent beliefs using tetravalent logic. State files are JSON, schema-validated, and designed to compound — each session builds on the previous session's knowledge.

### Cross-Repo Governance

Demerzel governs three consumer repos via the [Galactic-Protocol](Galactic-Protocol):
- **ix** (Rust) — ML/math library, hosts governance feedback pipelines and dashboard
- **tars** (F#) — Cognitive reasoning, grammar-constrained governance generation
- **ga** (.NET) — Guitar Alchemist chatbot, 7 governed agent personas

Consumer repos include Demerzel as a git submodule at `governance/demerzel/` and maintain their own `governance/state/` directories.
