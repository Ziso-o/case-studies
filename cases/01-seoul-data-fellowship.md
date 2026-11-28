# Street-level Population and Commerce Dashboard

Urban data

| | |
|---|---|
| Client | Seoul Metropolitan Government |
| Period | Jun to Oct 2026 |
| Status | Delivered |
| Key figures | 250,501 cells at 50 m |

![District report view of the dashboard: Seoul population, commercial spending and card totals, with a ranking of the 25 districts by spending.](../assets/seoul-fellowship-dashboard.webp)

## Context

Population and card spending in Seoul were analysed in 250 m cells, too coarse to tell one street from the next. The fellowship team was asked to work at 50 m, across 250,501 cells and 1,643 commercial districts, so policy staff at the Seoul Credit Guarantee Foundation could see where many people pass but little is spent and decide where to look on site.

## My role

Outside my day job, I led the dashboard and system side of a team project. I planned and ran the interviews with the end user and advisors, turned them into requirements and an architecture, built most of the React dashboard and the FastAPI service, added a local LLM, and packaged the system for an offline network. Teammates led the statistical analysis and the policy research view.

## What I did

- Planned and ran four interviews, two with the Seoul Credit Guarantee Foundation as end user and two with advisors, and tested the prototype against a city staff scenario. That surfaced 8 defects, from broken Korean CSV encoding to an open API, and the 6 that would block deployment were fixed first.
- Rebuilt a 7 MB single HTML map into a React and TypeScript dashboard with a FastAPI service, so new CSV files are converted and shown without a redeploy, and added district reports, 50 m day and night population layers and a commercial district view.
- Added a local LLM, Qwen 2.5 7B on Ollama, that answers through 15 data tools and shows the period, area and source behind each figure, then packaged everything in Docker to run with no internet.

## System I shaped

![System I shaped](../assets/01-seoul-data-fellowship.svg)

## Result

Delivered in October 2026 as a working dashboard, an offline Docker package and a user manual, with the scope shaped by four interviews with the end user and advisors.

[Full case on the portfolio site](https://e-portfolio.jinwpark.workers.dev/work/seoul-data-fellowship/) · [All cases](../README.md)
