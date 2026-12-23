# Data Analyst Job Market Dashboard

An interactive guide to US data analyst job postings, built to help aspiring analysts decide which roles and skills to target.

**[Open the live dashboard](https://m4nasx3-create.github.io/data-analyst-job-market-dashboard/)** · [Download the PDF](dashboard.pdf)

![Dashboard showing job postings, salary trend, salary by role, remote work and top skills](assets/dashboard.png)

## Key findings

Based on 50,605 postings from November 2022 to March 2025:

- **SQL comes first.** It appears in about 55% of postings, well ahead of Excel and Python at about 33% each.
- **Seniority pays.** Median salary is $83,200 for Data Analysts and $96,500 for Senior Data Analysts.
- **Data Scientists earn the most,** with a median of $144,655.
- **Remote work is common.** 37.1% of postings are work-from-home.

| Role | Postings | Median salary | Salary records |
|---|---:|---:|---:|
| Data Analyst | 26,586 | $83,200 | 3,122 |
| Senior Data Analyst | 4,540 | $96,500 | 779 |
| Data Scientist | 2,672 | $144,655 | 320 |
| Business / BI Analyst | 2,752 | $96,500 | 411 |
| **All postings** | **50,605** | **$96,500** | **6,006** |

The four roles don't add up to the total because other job titles are counted only under "All postings".

## What you can do

- Filter the headline numbers and salary trend by quarter and role.
- Hover over the trend to see each quarter's median and sample size.
- Click a chart image to enlarge it.

The salary-by-role, remote-work and skills charts are fixed images and don't respond to the filters.

## Limitations

- Only 6,006 of 50,605 postings (about 12%) include a salary.
- All postings come from US searches for "data analyst", so other roles are under-represented.
- The 2025 Q2 salary is a simple exponential smoothing forecast, not observed data.

## Files

| File | Contents |
|---|---|
| `index.html` | The full dashboard in one file |
| `dashboard.pdf` | Static snapshot of the default view |
| `data/dashboard_summary.csv` | Summary data behind the filters |

## Tools

Python (charts), HTML, CSS and JavaScript.
