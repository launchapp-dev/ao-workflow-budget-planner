# Budget Planner — Example Plan

## Overview
An autonomous budget planning and variance analysis pipeline that consolidates departmental budgets, compares actuals against plan, identifies variances, generates executive summaries, and recommends forecast adjustments. Demonstrates AO for corporate finance operations — real financial math via python3 command phases, data consolidation via jq, and multi-agent review workflows.

## Agents

| Agent | Model | Role |
|---|---|---|
| **intake-validator** | `claude-haiku-4-5` | Validates incoming budget submissions for completeness, correct formatting, and policy compliance |
| **consolidator** | `claude-sonnet-4-6` | Merges departmental budgets into company-wide view, maps cost centers, resolves conflicts |
| **variance-analyst** | `claude-opus-4-6` | Deep-dives into actuals-vs-budget variances, identifies root causes, flags anomalies |
| **executive-writer** | `claude-sonnet-4-6` | Produces CFO-ready variance reports and executive summaries with charts/tables |
| **forecast-adjuster** | `claude-haiku-4-5` | Recommends forecast revisions based on variance trends; verdicts on whether to maintain or revise |

**Models used:** 3 different models (haiku, sonnet, opus) — cost-appropriate allocation across the pipeline.

## Phase Pipeline

```
validate-submissions → consolidate → calculate-variances → analyze-variances → executive-summary → forecast-review
                                                                  ↑                     |
                                                                  └─────────────────────┘ (rework if analysis incomplete)
```

### Phases

1. **validate-submissions** (agent: intake-validator)
   - Input: departmental budget files in `data/submissions/`
   - Check each submission for: required fields, valid cost center codes, reasonable amounts, correct period
   - Flag missing or malformed entries
   - Output: `output/validation-report.md` — pass/fail per department with specific issues

2. **consolidate** (mode: command, python3)
   - Read all validated submissions from `data/submissions/`
   - Merge into unified company budget by cost center and GL account
   - Map department codes to reporting hierarchy
   - Output: `output/consolidated-budget.csv`, `output/consolidation-summary.md`

3. **calculate-variances** (mode: command, python3)
   - Read consolidated budget and actuals from `data/actuals/`
   - Calculate: absolute variance, percentage variance, YTD variance, run-rate projection
   - Flag items exceeding threshold (configurable in `config/thresholds.yaml`)
   - Output: `output/variance-data.csv`, `output/flagged-items.csv`

4. **analyze-variances** (agent: variance-analyst)
   - Read variance data and flagged items
   - For each flagged item: identify root cause, assess materiality, recommend action
   - Cross-reference against prior period trends (from memory MCP)
   - Output: `output/variance-analysis.md` — detailed analysis with root causes and recommendations

5. **executive-summary** (agent: executive-writer) — DECISION CONTRACT
   - Read variance analysis, consolidation summary, and flagged items
   - Produce CFO-ready executive summary with key metrics, material variances, and action items
   - Include formatted tables and trend indicators
   - Verdict: `advance` (analysis is comprehensive) or `rework` (gaps in variance analysis)
   - Output: `output/executive-summary.md`, `output/action-items.md`

6. **forecast-review** (agent: forecast-adjuster)
   - Read executive summary and variance analysis
   - For each material variance: recommend maintain, revise-up, revise-down, or defer
   - Produce updated forecast with adjustments and justifications
   - Store baseline in memory MCP for future period comparisons
   - Output: `output/forecast-adjustments.md`, `output/revised-forecast.csv`

## Workflow Routing

```yaml
phases:
  - validate-submissions
  - consolidate
  - calculate-variances
  - analyze-variances
  - executive-summary:
      on_verdict:
        rework:
          target: analyze-variances
      max_rework_attempts: 2
  - forecast-review
```

## MCP Servers

| Server | Package | Purpose |
|---|---|---|
| **filesystem** | `@modelcontextprotocol/server-filesystem` | Read/write budget files, reports, CSV data |
| **memory** | `@modelcontextprotocol/server-memory` | Store multi-year budget baselines and variance history |
| **sequential-thinking** | `@modelcontextprotocol/server-sequential-thinking` | Structured reasoning for variance root-cause analysis |

## Supporting Files

### config/
- **thresholds.yaml** — variance thresholds by category (e.g., 10% for OPEX, 5% for headcount, $50K absolute)
- **cost-centers.yaml** — cost center hierarchy, GL account mapping, department codes
- **report-config.yaml** — executive summary format, company name, fiscal year settings

### data/submissions/
- **engineering.csv** — Engineering department budget submission
- **marketing.csv** — Marketing department budget submission
- **sales.csv** — Sales department budget submission
- **operations.csv** — Operations department budget submission

### data/actuals/
- **actuals-q1.csv** — Q1 actual spend by cost center and GL account

### templates/
- **executive-summary-template.md** — Template for CFO report format
- **variance-report-template.md** — Template for detailed variance reports

### output/
- All generated files (validation report, consolidated budget, variance data, analysis, executive summary, forecast adjustments)

## Key Design Decisions

1. **Command phases for math**: The consolidation and variance calculation phases use python3 command phases — real arithmetic, not LLM math. This ensures accurate financial calculations.
2. **Memory for history**: The memory MCP stores prior-period baselines so the forecast adjuster can identify multi-period trends.
3. **Rework loop on executive summary**: If the executive writer finds gaps in the variance analysis, it sends back to the analyst for deeper investigation (max 2 rework cycles).
4. **Threshold-based flagging**: Only variances exceeding configured thresholds get deep analysis — mirrors real corporate finance workflows.
5. **Sample data is realistic**: CSV files use realistic GL accounts, cost centers, and dollar amounts so the pipeline produces meaningful output on first run.

## CLAUDE.md Outline

- What the project does (budget planning and variance analysis)
- Directory layout (config/, data/, templates/, output/)
- Agent responsibilities (who does what, boundaries)
- How the rework loop works
- How to customize (thresholds, cost centers, company settings)
- How to add departments or change fiscal periods
