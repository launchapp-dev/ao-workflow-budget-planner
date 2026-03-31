# Budget Planning & Variance Analysis Pipeline — Agent Context

This project is a corporate finance automation pipeline. It collects departmental budget
submissions, validates and consolidates them into a company-wide budget, calculates actuals-vs-
budget variances against real expense data, performs deep root cause analysis, and produces
CFO-ready reports with updated rolling forecasts.

## What This Project Does

### budget-variance workflow (full pipeline)
1. **init-run** (command): Creates output directories, initializes run log with a unique run ID
2. **validate-submissions** (intake-validator/haiku): Validates all CSVs in data/submissions/
3. **consolidate** (command/python3): Merges all departmental CSVs into consolidated-budget.csv
4. **calculate-variances** (command/python3): Computes actuals-vs-budget variance for each GL line
5. **analyze-variances** (variance-analyst/opus): Root cause analysis on flagged items; memory lookup
6. **executive-summary** (executive-writer/sonnet): CFO report + quality gate (rework → analyze-variances)
7. **forecast-review** (forecast-adjuster/haiku): Revision recommendations; stores data in memory

### monthly-actuals-report workflow (lightweight monthly)
- Skips submission collection — goes straight to fetch-actuals → calculate-variances → analyze → report

## Directory Layout

```
budget-planner/
├── .ao/workflows/
│   ├── agents.yaml          # 5 agents: intake-validator, consolidator, variance-analyst,
│   │                        #           executive-writer, forecast-adjuster
│   ├── phases.yaml          # 8 phases: init-run, validate-submissions, consolidate,
│   │                        #           calculate-variances, analyze-variances,
│   │                        #           executive-summary, forecast-review, fetch-actuals
│   ├── workflows.yaml       # budget-variance (full), monthly-actuals-report (lightweight)
│   ├── mcp-servers.yaml     # filesystem, memory, sequential-thinking
│   └── schedules.yaml       # monthly (2nd of month), annual (Oct 1)
├── config/
│   ├── thresholds.yaml      # Variance thresholds: $50K absolute, 10% OPEX, 5% Revenue
│   ├── cost-centers.yaml    # Company hierarchy, GL chart of accounts, dept definitions
│   └── report-config.yaml   # Company name, display preferences, escalation thresholds
├── data/
│   ├── submissions/         # Input: one CSV per department (ENG, MKT, SLS, OPS, FIN, HR)
│   ├── actuals/             # Input: actuals-{q1|q2|q3|q4}.csv or actuals-{YYYY-MM}.csv
│   ├── normalized/          # Intermediate: consolidation-summary.json, variance-summary.json
│   └── run-log.json         # Append-only audit log of all pipeline runs
├── templates/
│   ├── executive-summary-template.md   # CFO report structure
│   └── variance-report-template.md     # Detailed variance analysis structure
├── output/
│   ├── validation-report.md
│   ├── consolidated-budget.csv
│   ├── variance-data.csv
│   ├── flagged-items.csv
│   ├── variance-analysis.md
│   ├── executive-summary.md
│   ├── action-items.md
│   ├── forecast-adjustments.md
│   ├── revised-forecast.csv
│   └── reports/
│       └── budget-variance-{period}.md
└── data/.current-period     # Written by init-run, read by forecast-review for memory keys
```

## Agent Responsibilities and Boundaries

### intake-validator (haiku)
- Reads: data/submissions/*.csv, config/cost-centers.yaml, data/actuals/actuals-prior-year.csv
- Writes: output/validation-report.md
- Does NOT modify input files or make GL corrections — report issues only
- Stop processing if a file is unreadable; note it as a FAIL with "FILE_ERROR"

### variance-analyst (opus)
- Reads: output/variance-data.csv, output/flagged-items.csv, data/normalized/consolidation-summary.json
- Uses memory MCP to check prior period variances (key pattern: "budget-planner:{period}:{gl_account}")
- Uses sequential-thinking MCP for ambiguous root causes (variance > $100K, unclear type)
- Writes: output/variance-analysis.md, output/flagged-items.csv (updated with analysis fields)
- Does NOT modify variance-data.csv or consolidated-budget.csv

### executive-writer (sonnet)
- Reads: output/variance-analysis.md, output/variance-data.csv, output/flagged-items.csv,
         data/normalized/consolidation-summary.json, templates/executive-summary-template.md
- Writes: output/executive-summary.md, output/action-items.md
- MUST output decision contract JSON as final line of response
- Verdict "rework" must include specific gap descriptions (which GL accounts, what's missing)

### forecast-adjuster (haiku)
- Reads: output/executive-summary.md, output/variance-analysis.md, output/variance-data.csv,
         data/normalized/consolidation-summary.json, data/.current-period
- Uses memory MCP to read prior periods and write current period
- Memory key format: "budget-planner:{YYYY-QN}:{gl_account}" (e.g., "budget-planner:2026-Q1:614000")
- Writes: output/forecast-adjustments.md, output/revised-forecast.csv,
          output/reports/budget-variance-{period}.md
- Escalation flags go into output/reports/budget-variance-{period}.md header section

## How the Rework Loop Works

The `executive-summary` phase has a decision contract. When the executive-writer determines
the variance analysis has gaps, it verdicts "rework" and specifies exactly what's missing.
The pipeline routes back to `analyze-variances` (variance-analyst/opus) with the rework
feedback visible in the task context.

The variance-analyst should address the specific gaps identified by the executive-writer
and re-produce output/variance-analysis.md with the additional depth.

Maximum 2 rework cycles. If still insufficient after 2 cycles, the workflow fails.

## GL Account Naming Conventions

- Revenue: 400000–499999 (positive actual = favorable)
- COGS: 500000–599999 (positive actual = unfavorable, increases costs)
- Personnel: 610000–619999 (headcount lines)
- OPEX: 700000–799999 (expense lines)
- CapEx: 800000–899999
- Intercompany: 900000–999999 (must net to zero across all departments)

Variance favorability:
- Revenue lines: actual > budget = FAVORABLE
- All other lines: actual < budget = FAVORABLE (spending less)

## Memory MCP Key Schema

```
budget-planner:{period}:{gl_account}
  → {
      "period": "2026-Q1",
      "gl_account": "614000",
      "budget": 125000.00,
      "actual": 198000.00,
      "variance_abs": 73000.00,
      "variance_pct": 58.4,
      "root_cause_type": "VOLUME",
      "action_taken": "adjust-forecast",
      "note": "Extended contractor contracts due to delayed FTE hires"
    }
```

## How to Customize

- **Add departments**: Add a CSV to data/submissions/ and update config/cost-centers.yaml
- **Change thresholds**: Edit config/thresholds.yaml (absolute_threshold, percentage_threshold_*)
- **Change company name/fiscal year**: Edit config/report-config.yaml
- **Add GL accounts**: Extend the gl_accounts section of config/cost-centers.yaml
- **Change fiscal periods**: Actuals files named actuals-{q1|q2|q3|q4}.csv or actuals-{YYYY-MM}.csv
- **Add monthly actuals schedule**: Already configured in schedules.yaml (runs 2nd of each month)
