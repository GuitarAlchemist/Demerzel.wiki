# MCP/A2A Integration

Cross-repo integration via Model Context Protocol (MCP) and Agent-to-Agent (A2A) communication.

Full spec: [cross-repo-mcp-glue.md](https://github.com/GuitarAlchemist/Demerzel/blob/master/docs/specs/cross-repo-mcp-glue.md)

## Current State

| Source | Target | Mechanism | Status |
|--------|--------|-----------|--------|
| TARS GrammarMlBridge | ix ML pipeline | IxCaller function type | Designed, not wired |
| TARS GovernanceGeneration | Demerzel schemas | JSON serialization | Working |
| ix-dashboard | Demerzel state/ | File reader (Rust) | Working |
| ix governance tools | Demerzel artifacts | In-process loading | Working |
| ix_tars_bridge | TARS | MCP tool | Registered |
| ix_ga_bridge | GA | MCP tool | Registered |

## Key Gap: IxCaller → MCP

TARS's `GrammarMlBridge.fs` defines `IxCaller = string -> string -> Async<Result<string, string>>` — the exact shape of an MCP tool call. Wiring this to ix's MCP tools is the **P0 integration**.

## Priority Tool Wiring

### ix tools TARS needs (via MCP)

| Tool | Use Case | Priority |
|------|----------|----------|
| `ix_ml_pipeline` | Train classifiers on grammar production features | P0 |
| `ix_ml_predict` | Score new productions before execution | P0 |
| `ix_evolution` | Breed novel grammar productions | P1 |
| `ix_governance_check` | Validate generated directives against constitution | P1 |

### TARS tools ix needs (via MCP)

| Tool | Use Case | Priority |
|------|----------|----------|
| Grammar distillation | Compress ix pipeline definitions | P1 |
| Governance generation | Generate valid Galactic Protocol messages | P1 |
| AI Function execution | LLM-powered analysis on governance data | P2 |

## A2A Governance Automation

```
Demerzel conscience signal (weight >= 0.7)
  → TARS GovernanceGeneration (grammar-constrained directive)
  → ix_governance_check (validate against constitution)
  → Galactic Protocol delivery
  → Consumer repo receives directive
  → Compliance report back to Demerzel
```

## Implementation Phases

1. **Wire IxCaller to MCP** — connect TARS GrammarMlBridge to ix tools
2. **Governance automation** — conscience → TARS generation → ix validation
3. **Dashboard live data** — ix-dashboard queries TARS MCP for agent status
4. **A2A protocols** — full bi-directional agent communication

## Related Pages

- [Architecture](Architecture) — system design
- [Galactic-Protocol](Galactic-Protocol) — message types and contracts
- [Governance-Experimentation](Governance-Experimentation) — governance styles
- [Consumer-Integration](Consumer-Integration) — repo integration status
