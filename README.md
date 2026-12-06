# ICP Builder

Builds a commercially actionable ICP for Malaysian B2B teams: segment ranking, buying committee, triggers, and disqualifiers.

## What it does

Most teams describe an ideal customer as an industry and a headcount range, then wonder why
outbound does not convert. This skill builds a **commercially actionable** ideal customer
profile: which segment to pursue first, why it can pay, who inside it decides, what triggers
a purchase, and who to disqualify.

## When to use

**Use when:**
- Entering a new segment or a new Malaysian market.
- Outbound replies are low and the target list is suspected to be wrong.
- Existing customers are profitable but the team cannot say why.
- A sales team needs one page that settles who to pursue and who to refuse.
- Refining segmentation before building a lead-scoring model.

**Do not use when:**
- The user wants a list of companies or contacts. Use lead generation, not this skill.
- The user wants to score individual leads. Use `lead-scoring-designer`.
- The user wants a full market-entry plan. Use `malaysia-market-entry-brief`.
- The product has no defined offer and no delivery capacity; fix that first.

Trigger phrases: "who should we sell to", "define our ICP", "our outbound is not working",
"which segment first", "build an ideal customer profile".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/icp-builder` | `.claude/skills/icp-builder` |
| OpenAI Codex | `~/.agents/skills/icp-builder` | `.agents/skills/icp-builder` |
| OpenCode | `~/.config/opencode/skills/icp-builder` | `.opencode/skills/icp-builder` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/icp-builder.git ~/.claude/skills/icp-builder
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/icp-builder.git ~/.agents/skills/icp-builder
```

Older Codex builds read `~/.codex/skills/icp-builder` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/icp-builder.git ~/.config/opencode/skills/icp-builder
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

A one-page ICP with these labelled sections:

```
## ICP Summary
[One paragraph: who, why now, why us]

## Segment Scores
| Segment | Pain | Pay | Reach | Delivery | Proof | Competition | Total | Decision |

## Primary Segment
[Business type, size, location cluster, operating context]

## Buying Triggers
[Observable events that start a search]

## Buying Committee
| Role | Cares about | Proof needed |

## Disqualifiers
[Five or more concrete signals]

## 30-Day Validation Plan
[Conversations, data checks, stop condition]
```

Worked example (fictional): a Penang software house selling custom operations software.
Primary segment: Malaysian F&B groups with 4–15 outlets, an operations manager, and manual
stock reconciliation between outlet POS and a central spreadsheet. Trigger: opening a new
outlet or a stock discrepancy. Economic buyer: operations director. Champion: outlet manager.
Disqualifier: single-outlet business with no central back office. Validation: five operations
directors, check whether stock reconciliation is a named pain in the last two interviews.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 88.3) on 2026-12-06.

## Regional notes

- Use Malaysia's official industrial classification (MSIC) for industry categories and SSM
  records for entity type. Do not guess codes.
- Treat "SME" as a formal category only when the official definition is checked; otherwise
  describe size by observable signals (outlets, staff, sites).
- Malaysian B2B buying often mixes an owner or founder with an operations lead and a technical
  gatekeeper; do not assume a single decision-maker. This is a working assumption, not a
  statistic.
- Use RM in examples. Use Malaysian location clusters (Klang Valley, Penang, Johor Bahru) only
  when relevant.
- Do not build the profile around protected characteristics. PDPA applies to any personal data
  used later; this skill does not collect it.

**Portability notes (SEA):** classification codes, entity registries, currency, and SME
definitions change by country. Keep the method; swap the local references.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
