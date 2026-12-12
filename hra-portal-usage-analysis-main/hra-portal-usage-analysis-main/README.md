# HRA Portal Usage Analysis
### Analyzing & Visualizing Usage for Human Reference Atlas User Interfaces Using Amazon CloudFront Logs

**Yashoneel Bingley** · Team project

**Project type:** Client project, Indiana University Bloomington, Spring 2026  
**Client:** Rishi Mulkutkar · HRA UI Dev Team / CNS Center, Indiana University  
**GitHub:** https://github.com/Yasho-cloud07/hra-portal-usage-analysis  
**Data (Google Drive):** https://drive.google.com/drive/folders/14KixFe93ZxHf0ps8mBA-hKYqCJHoiRvG  
**Code & Notebooks (Google Drive):** https://drive.google.com/drive/u/1/folders/12W2j2jBTXdcyVI4CiuY4FO9p3f6Rnmd0

---

## Project Overview

The Human Reference Atlas (HRA) Portal is a NIH-funded biomedical research platform at Indiana University, providing three user interfaces for researchers worldwide:

- **RUI** — Registration User Interface (3D tissue block spatial registration)
- **EUI** — Exploration User Interface (anatomical structure browsing)
- **CDE** — Cell Data Explorer (cell-level dataset analysis)

This project delivers the **first structured behavioral analytics study** of the HRA Portal, transforming **12.7 million raw Amazon CloudFront HTTP log records** spanning **28 months (October 2023 – January 2026)** into actionable UX insights for the development team.

### Key Numbers at a Glance

| Metric | Value |
|---|---|
| Raw CloudFront records | 12.7 million |
| Interaction events analyzed | 6,870,577 |
| Coverage window | Oct 2023 – Jan 2026 (28 months) |
| Countries reached | 186 |
| Bot / AI traffic filtered | 37.3% |
| Genuine human events | 4.31M (62.7%) |

---

## Repository Structure

The project files are inside `hra-portal-usage-analysis-main/hra-portal-usage-analysis-main/`.

```
├── README.md                          ← You are here
├── DATA/                              ← Summary CSV files
│   ├── monthly_usage.csv              ← Events and unique users per month per interface
│   ├── traffic_summary.csv            ← Human / bot / AI totals
│   ├── geography_summary.csv          ← Events and users per country code
│   └── feature_frequency.csv          ← Per-endpoint counts (column headers only in this repo)
├── NOTEBOOK/                          ← Python scripts exported from Colab notebooks
│   ├── hra_info_vis_(1).py            ← DuckDB-on-Parquet data pipeline
│   ├── hra_rui_eui_analysis_(1).py    ← RUI and EUI usage analysis
│   ├── hra_insights_analysis.py       ← CDE, bot traffic and geography analysis
│   └── hra_visualization.py           ← Summary figures
└── REPORT/                            ← Final reports (open in a browser)
    ├── HRA_Analysis_Report.html       ← RUI and EUI report
    └── HRA_insights_Report.html       ← CDE, bot traffic and geography report
```

---

## Quick Start — View Results (No Setup Required)

The fastest way to explore the project is to open the pre-built HTML reports directly in your browser. No Python, no Jupyter, no installation needed.

```
1. Download or clone this repository
2. Open  REPORT/HRA_Analysis_Report.html  in any browser
3. Open  REPORT/HRA_insights_Report.html  for CDE and dashboard analysis
```

Everything is self-contained in the HTML files.

---

## Key Findings Summary

### RUI — 818,780 Events
- November 2024 spike: **189,235 events (~10× average monthly volume)** driven by a HuBMAP Consortium release
- Tissue Collision Check endpoint dominates: **436,343 events (53% of all RUI traffic)** — every 3D mouse drag fires a real-time collision API call
- Bot-adjusted genuine human events: ~513,000

### EUI — The Growth Story
- **+200% year-over-year unique user growth**: ~450/month (early 2024) → ~2,900/month (Dec 2025)
- Surpasses RUI in monthly unique users by December 2025
- Bot-adjusted genuine human events: ~380,000

### CDE — Critical Finding
- **78% home-page bounce rate**: users land and leave without exploring
- October 2024 HuBMAP demo spike: 772 new users, **zero lasting retention**
- Only 95 events ever reached `/cde/visualize` (the core tool) across 28 months
- Structural onboarding intervention required — not new feature development

### Traffic & Geography
- **37.3% non-human traffic**: 32.5% traditional bots + 4.8% AI crawlers (GPTBot, ClaudeBot, CCBot)
- Platform reaches **186 countries**; US contributes 74.7% of events
- Singapore (9.9× events/user ratio): strongest legitimate international research hub

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python 3.x | Core analysis language |
| **DuckDB** | High-performance SQL queries on Parquet files (replaced pandas for large queries) |
| Pandas | Data manipulation post-query |
| Matplotlib + Seaborn | Static visualization (Figs 2–7) |
| Plotly | Interactive dashboard elements |
| Jupyter Notebooks | Analysis and exploration environment |
| Amazon CloudFront | Source of raw server-side log data |

---

## License & Citation

This was a client project for the HRA UI Dev Team, completed at Indiana University Bloomington, Spring 2026. All data belongs to the HRA UI Dev Team and CNS Center, Indiana University. Code is available for academic and research reference.

For questions, contact Yashoneel Bingley through the GitHub repository.
