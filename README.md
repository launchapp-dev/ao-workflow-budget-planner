# Budget Planning & Variance Analysis Pipeline

Autonomous budget consolidation and variance analysis pipeline — collects departmental budget
submissions, validates line items, consolidates to company-wide view, calculates actuals-vs-budget
variances, produces CFO-ready executive summaries, and updates rolling forecasts.

---

## Workflow Diagram

```
data/submissions/*.csv
        │
        ▼
┌─────────────────────┐
│   init-run          │  (command) Initialize run ID, create output dirs
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ validate-submissions│  (agent: intake-validator / haiku)
│                     │  Checks formatting, GL codes, quarterly math,
│                     │  prior-year anomalies per department
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   consolidate       │  (command: python3)
│                     │  Merges all CSVs by GL category, computes
│                     │  company totals and dept rollups
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ calculate-variances │  (command: python3)
│                     │  Actuals vs. budget math: absolute, %, YTD,
│                     │  run-rate; flags items above thresholds
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐◄─────────────────────────────┐
│  analyze-variances  │  (agent: variance-analyst /  │ rework (max 2x)
│                     │  opus) Root cause analysis,  │
│                     │  memory for prior patterns,  │
│                     │  sequential-thinking for      │
│                     │  ambiguous items              │
└──────────┬──────────┘                              │
           │                                          │
           ▼                                          │
┌─────────────────────┐         rework               │
│ executive-summary   │──────────────────────────────┘
│  (DECISION GATE)    │  (agent: executive-writer /
│                     │  sonnet) CFO-ready report;
│                     │  quality gates analysis
└──────────┬──────────┘
           │ advance
           ▼
┌─────────────────────┐
│  forecast-review    │  (agent: forecast-adjuster / haiku)
│                     │  MAINTAIN/REVISE-UP/REVISE-DOWN per item;
│                     │  persists period data to memory MCP;
│                     │  flags board/CFO escalations
└─────────────────────┘
        │
        ▼
output/reports/budget-variance-{period}.md
output/forecast-adjustments.md
output/revised-forecast.csv
output/executive-summary.md
```

---

## Quick Start

```bash
cd workflows/budget-planner

# Place departmental submission CSVs in data/submissions/
# Place actuals CSV in data/actuals/ (e.g., actuals-q1.csv)

ao daemon start
ao queue enqueue \
  --title "budget-planner" \
  --description "Q1 2026 budget variance analysis" \
  --workflow-ref budget-variance

ao daemon stream --pretty
```

**Monthly automated run** (runs 2nd of every month via schedule):
```bash
ao daemon start --autonomous
# The monthly-actuals-report workflow runs automatically on the 2nd of each month
```

---

## Agents

| Agent | Model | Role |
|-------|-------|------|
| **intake-validator** | `claude-haiku-4-5` | Validates budget submission CSVs for completeness, GL codes, quarterly math, and policy compliance |
| **consolidator** | `claude-sonnet-4-6` | Merges departmental budgets into company-wide view with cost center hierarchy and intercompany reconciliation |
| **variance-analyst** | `claude-opus-4-6` | Deep root cause analysis per flagged item — classifies timing vs. volume vs. rate variances, checks memory for recurring patterns |
| **executive-writer** | `claude-sonnet-4-6` | Produces CFO-ready reports with decision gate — sends back to variance-analyst if analysis is incomplete |
| **forecast-adjuster** | `claude-haiku-4-5` | Recommends MAINTAIN/REVISE-UP/REVISE-DOWN per item; stores actuals in memory for multi-period trend detection |

---

## AO Features Demonstrated

| Feature | Where |
|---------|-------|
| **Multi-agent pipeline** | 5 specialized agents across 3 models |
| **Command phases (python3)** | Real financial math: consolidation, variance calculations, run-rate |
| **Decision contracts** | `executive-summary` phase gates quality before proceeding |
| **Rework loops** | `executive-summary → analyze-variances` (max 2 rework attempts) |
| **Memory MCP** | `variance-analyst` and `forecast-adjuster` persist multi-period data |
| **Sequential-thinking MCP** | `variance-analyst` uses structured reasoning for ambiguous variances |
| **Scheduled workflows** | Monthly actuals report (2nd of month); annual planning cycle (Oct 1) |
| **Output contracts** | Structured CSV + JSON outputs for every command phase |

---

## Requirements

### No API Keys Required
This pipeline uses only:
- `@modelcontextprotocol/server-filesystem` — file read/write
- `@modelcontextprotocol/server-memory` — multi-period budget history
- `@modelcontextprotocol/server-sequential-thinking` — structured reasoning
- `python3` — standard library only (csv, json, os, datetime)

### Input Data Format

**Budget Submissions** (`data/submissions/{department}.csv`):
```
department_code, cost_center, gl_account, description,
q1_budget, q2_budget, q3_budget, q4_budget, annual_budget, headcount, notes
```

**Actuals** (`data/actuals/actuals-{period}.csv`):
```
department_code, cost_center, gl_account, description,
actual_amount, period, notes
```

Sample files for all 4 departments (ENG, MKT, SLS, OPS) and Q1 actuals are included.

### Configuration
- `config/thresholds.yaml` — variance thresholds (absolute: $50K, OPEX: 10%, Revenue: 5%)
- `config/cost-centers.yaml` — company hierarchy, GL chart of accounts, department definitions
- `config/report-config.yaml` — company name, fiscal year, display preferences

---

## Output Files

```
output/
├── validation-report.md          # Per-department PASS/FAIL with specific violations
├── consolidated-budget.csv       # Company-wide budget by GL category
├── variance-data.csv             # All lines: budget, actual, variance $, variance %
├── flagged-items.csv             # Only items exceeding thresholds
├── variance-analysis.md          # Deep analysis with root causes and recommendations
├── executive-summary.md          # CFO-ready executive report
├── action-items.md               # Action items table: owner, deadline, impact
├── forecast-adjustments.md       # Forecast revision recommendations per item
├── revised-forecast.csv          # Updated annual budget figures
└── reports/
    └── budget-variance-{period}.md  # Full consolidated report for distribution
```
