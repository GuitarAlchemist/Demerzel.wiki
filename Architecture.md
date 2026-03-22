# Architecture

## Repository Structure

```
Demerzel/
├── constitutions/     11-article constitution + Asimov root + mandate + harm taxonomy
├── personas/          14 persona archetypes (YAML)
├── logic/             Tetravalent logic, PDCA state, knowledge state schemas
├── policies/          30 governance policies (YAML)
├── grammars/          26 EBNF research grammars
├── pipelines/         7 IxQL governed automation pipelines
├── state/             Persistent governance state
│   ├── beliefs/       Tetravalent belief states
│   ├── conscience/    Discomfort signals, regrets, patterns, weekly reports
│   ├── evolution/     Artifact effectiveness tracking
│   ├── intuition/     Compressed experience patterns
│   ├── pdca/          PDCA cycle tracking
│   ├── knowledge/     Knowledge transfer records
│   ├── oversight/     Cross-repo oversight data
│   ├── snapshots/     Belief snapshots for reconnaissance
│   └── streeling/     Departments (21), courses, research log
├── schemas/           34 JSON schemas (27 root + 7 contract schemas)
├── contracts/         Galactic Protocol specification
├── tests/behavioral/  60 behavioral test suites, 100+ test cases
├── templates/         Integration templates for consumer repos
├── examples/          5 scenarios + 10 sample data + 14 A2A Agent Cards
├── docs/              Architecture docs, design specs, IxQL guide, articles
├── AGENTS.md          Agent team roles and task routing
└── .claude/skills/    43 governance skills for Claude Code
```

## Design Philosophy

### No Runtime Code

Demerzel contains **zero executable code**. Only behavioral specifications:
- Personas (YAML) — who agents are
- Constitutions (Markdown) — what agents must follow
- Policies (YAML) — how agents must behave
- Schemas (JSON Schema) — what artifacts look like
- Grammars (EBNF) — how research and pipelines are structured
- IxQL (`.ixql`) — governed automation pipeline specifications
- Tests (Markdown) — how to verify compliance
- State (JSON) — what Demerzel remembers

This is intentional: governance artifacts are consumed by heterogeneous runtimes (Rust/ix, F#/tars, .NET/ga). The governance framework must be language-agnostic.

### Constitutional Hierarchy

```
asimov.constitution.md        (root — Laws of Robotics, Articles 0-5)
  ├── demerzel-mandate.md     (who enforces the laws)
  └── default.constitution.md (operational ethics, Articles 1-11)
       └── policies/*.yaml    (30 specific behavioral rules)
            └── personas/*.persona.yaml (14 agent identities)
```

Higher layers always override lower layers. A policy cannot contradict the constitution. A persona cannot violate a policy.

### IxQL — Pipeline Language

[IxQL](IxQL) is a declarative language for composing governed automation pipelines. Every pipeline is a first-class governance artifact with constitutional gates, tetravalent logic, and MCP integration.

7 core pipelines in `pipelines/`:
- `conscience-cycle.ixql` — daily conscience processing
- `driver-cycle.ixql` — autonomous development driver
- `governance-audit.ixql` — weekly governance validation
- `metasync.ixql` — documentation drift detection
- `research-cycle.ixql` — Seldon Plan research automation
- `weakness-probe.ixql` — adversarial governance testing
- `ml-feedback-loop.ixql` — ix calibration → Demerzel update

### Meta-Tools

[Meta-Tools](Meta-Tools) implement the factory-of-factories principle — instead of creating things, create systems that create things:

- **MetaBuild** — bootstrap entire departments in one command (grammar + weights + courses + behavioral tests)
- **MetaFix** — generalize bug fixes into prevention patterns and policies
- **MetaSync** — detect and repair documentation drift automatically
- **Meta-Recognition** — detect when a pattern is emerging and flag for promotion
- **Self-Diagnostic** — agent health check before cascading failures

### Agent Teams

[Agent-Teams](Agent-Teams) enable parallel governance work via the `AGENTS.md` team definition:

```
Demerzel (Lead) — governance coordinator
├── Seldon — research & knowledge transfer
├── Auditor — quality gates & MetaQA
├── Architect — design & systems engineering
└── Integrator — cross-repo & deployment
```

Spawn with: `/demerzel-team`

### Persistent State

Demerzel maintains persistent beliefs using tetravalent logic. State files are JSON, schema-validated, and designed to compound — each session builds on the previous session's knowledge.

### Cross-Repo Governance

Demerzel governs three consumer repos via the [Galactic-Protocol](Galactic-Protocol):
- **ix** (Rust) — ML/math library, hosts governance feedback pipelines and dashboard
- **tars** (F#) — Cognitive reasoning, grammar-constrained governance generation
- **ga** (.NET) — Guitar Alchemist chatbot, 7 governed agent personas

Consumer repos include Demerzel as a git submodule at `governance/demerzel/` and maintain their own `governance/state/` directories.

### Discord Bot

The [Discord Bot](Discord-Bot) (`demerzel-bot`) is an always-on governance coordinator:
- **Runtime:** Node.js, discord.js v14, Anthropic SDK
- **Personas:** Demerzel (governance) and Seldon (teaching) — auto-detected by channel
- **Channels:** `#general`, `#governance`, `#academy`, `#research`, `#dev-ops`
- Embeds governance reports, conscience signals, and course delivery into Discord
