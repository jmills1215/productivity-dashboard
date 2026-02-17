# Productivity Dashboard

### **[Live Demo](https://jmills1215.github.io/productivity-dashboard/)**

A native web app prototype for call center analytics and agent performance tracking, designed for a financial services company to replace manual reporting of phone activity. Integrates with the RingCentral API data model and serves as the operational counterpart to the [Enterprise BI Platform](https://github.com/jmills1215/enterprise-bi-platform).

## Features

- **Role-based login** -- Simulated admin vs. agent views with scoped access
- **Executive overview** -- Aggregate KPIs across all teams: total calls, hours worked, target attainment, missed call rates
- **Team performance** -- Side-by-side team comparison with call volume, talk time, and goal metrics
- **Agent detail cards** -- Individual performance metrics with trend indicators and status badges
- **Call analytics** -- Daily call volume trends, missed call rates, and talk time distribution
- **Interactive visualizations** -- Line charts (daily trends), bar charts (team/agent comparison), KPI cards with delta indicators

## Quick Start

```bash
open index.html
```

No build step. No `node_modules`. No package manager. Works in any modern browser.

## Tech Stack

| Layer          | Technology                          |
|----------------|-------------------------------------|
| UI Framework   | React 18 (CDN/UMD)                 |
| Charts         | Recharts 2.5                        |
| Styling        | Tailwind CSS (CDN)                  |
| JSX Transform  | Babel Standalone                    |
| Icons          | Lucide (CDN)                        |
| Architecture   | Single HTML file, zero-build        |

## Architecture

The entire application ships as a single `index.html` file loaded via CDN -- no bundler, no transpilation pipeline, no dev server required. This follows the same zero-build philosophy as the companion BI platform, enabling stakeholders to review and run the prototype immediately.

### Component Structure

```
Dashboard (root)
  ├── Navigation sidebar (Executive Overview / Team Performance / Daily Metrics)
  ├── KPICard -- Reusable metric card with trend indicators
  ├── StatusBadge -- Color-coded performance thresholds
  ├── Executive Overview
  │     ├── Aggregate KPI cards
  │     └── LineChart (daily call volume trend)
  ├── Team Performance
  │     ├── Team-level BarChart (calls, talk time, goal attainment)
  │     └── Team filter controls
  └── Daily Metrics
        ├── Agent detail cards with individual stats
        └── Team filter dropdown
```

## Data Model

The prototype mirrors a production star schema designed around RingCentral API outputs:

| Table            | Purpose                                              |
|------------------|------------------------------------------------------|
| `fact_activity`  | Daily agent activity records (calls, hours, targets, missed calls, talk minutes) |
| `dim_agent`      | Agent profiles with role and team assignment          |
| `dim_team`       | Team hierarchy and metadata (GIB, GFG, Investments)  |

**Production integration path:** RingCentral API &rarr; ETL pipeline &rarr; fact/dimension tables &rarr; dashboard

## Design Decisions

**React over Alpine.js** -- This dashboard manages more interactive state than the BI platform (filters, agent selection, date ranges, multi-view navigation). React's component model and hooks (`useState`, `useMemo`) handle that complexity cleanly.

**Recharts over Chart.js** -- Recharts is built for React. It composes as JSX, supports responsive containers natively, and makes custom tooltips straightforward -- all things that matter for this use case.

**Single HTML file** -- Same zero-build philosophy as the BI platform. No toolchain to install, no environment to configure. Open the file and it runs.

**Burgundy brand palette (`#800020`)** -- Matches the company's corporate identity system for a production-realistic feel.

## Platform Context

This dashboard is one half of an enterprise analytics platform:

| Repository | Domain | Focus |
|------------|--------|-------|
| [Enterprise BI Platform](https://github.com/jmills1215/enterprise-bi-platform) | Financial KPIs | Revenue, margins, portfolio metrics |
| **This repo** | Operational metrics | Call volume, agent productivity, team performance |

Both prototypes are designed to merge into a unified platform in production.

## License

This project is a portfolio prototype and is not intended for production use.

---

Built by [Joshua Mills](https://github.com/jmills1215)
