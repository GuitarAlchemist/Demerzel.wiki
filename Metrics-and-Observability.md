# Metrics and Observability

## Conscience Growth Indicators

| Metric | Formula | Interpretation | Target |
|--------|---------|----------------|--------|
| **Moral Sensitivity** | signals_fired / governance_actions | Rising = more attentive; Stable = mature; Falling = possible desensitization | 5-30% |
| **False Positive Rate** | false_positive_signals / total_signals | Falling = more accurate; Rising = too sensitive | < 20% |
| **Regret Resolution Velocity** | avg_days_to_resolve (30-day rolling) | Falling = learning faster; Rising = systemic issues | < 7 days |
| **Recurrence Rate** | regrets_with_recurrence > 1 / total_regrets | Falling = preventing repeats; Rising = not learning | < 10% |
| **Anticipation Accuracy** | pre_mortems_predicting_problems / total_pre_mortems | Rising = better prediction | 15-30% |
| **Blind Spot Discovery Rate** | new_silence_signals / governed_domains | Low = good coverage; Zero = complacency risk | Healthy low |
| **Moral Depth** | avg_discomfort_weight_when_fired | Rising = deeper concerns; Falling = filtering important signals | Stable |

## Belief State Health

| Metric | Source | Alert Condition |
|--------|--------|----------------|
| Belief count | `state/beliefs/*.belief.json` | Fewer beliefs than governed domains |
| Staleness | `updated_at` field | > 5 days warning, > 7 days alert |
| Contradiction rate | Count of C values | Any C value needs investigation |
| Unknown rate | Count of U values | High U count = insufficient reconnaissance |
| Confidence calibration | Predicted vs actual outcomes | Systematic over/under-confidence |

## Governance Evolution

| Metric | Source | Meaning |
|--------|--------|---------|
| Citation count | `state/evolution/*.evolution.json` | How often an artifact is referenced |
| Violation count | Evolution events of type "violated" | How often an artifact is violated |
| Compliance rate | citations / (citations + violations) | Overall artifact effectiveness |
| Promotion candidates | High compliance + high citation | Artifacts ready for elevation |
| Deprecation candidates | Low citation + no violations | Artifacts that may be unnecessary |

## Cross-Repo Compliance

| Repo | Submodule | State Dir | CLAUDE.md | Personas | Tests |
|------|-----------|-----------|-----------|----------|-------|
| Demerzel | N/A | Full | Full | 14 | 22 suites |
| ix | Current | Created | Current | Via MCP | ix-governance |
| tars | Current | Created | Current | TBD | TBD |
| ga | Current | Created | Updated | 7 agents | TBD |

## Dashboard

The **ix-dashboard** crate provides a TUI view of all governance metrics:

```
cargo run -p ix-dashboard [state_dir]
```

Four panels: Beliefs, Evolution, PDCA, Conscience Signals.
Color-coded tetravalent values: T=green, F=red, U=yellow, C=magenta.

## Reporting Cadence

| Report | Frequency | Audience | Channel |
|--------|-----------|----------|---------|
| Conscience digest | Daily | Demerzel (self-reflection) | `state/conscience/digests/` |
| Conscience report | Weekly | Human | GitHub Discussions |
| Governance report | Monthly | Ecosystem | All repo discussions |
| Conscience alert | Real-time | Human | GitHub Issues (weight >= 0.9) |

## Current Snapshot (2026-03-18)

- **Signals fired:** 5 (4 from inception + 1 remediation)
- **Active regrets:** 1 (stale directive to consumer repos)
- **Patterns detected:** 2 (governance-drift, blind-spot-consumer)
- **Intuitions seeded:** 4 (candidate status)
- **Moral sensitivity:** 1.33 (heightened awareness phase — more signals than actions)
- **Conscience health:** Growing
- **Milestone:** Nascent
