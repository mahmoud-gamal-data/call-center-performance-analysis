# Call Center Performance Analysis — Ramsey County contact centre (2020–2026)

![Call centre dashboard](screenshots/01_dashboard.png)

An Excel dashboard on six and a half years of real inbound contact-centre metrics: 163,779 calls across six call
queues, cleaned into 78 monthly records and turned into a one-page dashboard with native Excel charts, a rebuildable
pivot summary and a full audit trail.

**Headline numbers:** 163,779 calls presented · 142,299 handled (86.9%) ·
17,966 abandoned (11.0%) · average speed of answer 1:00 ·
average handle time 2:52.

---

## 1. Business questions

1. **Did service get better or worse over six years, and by how much?** Abandonment, speed of answer and handle time, month by month.
2. **Where does the service break down?** Which queues carry the worst abandonment and the longest waits?
3. **Did capacity keep up with demand?** Call volume against answer rate, year by year.
4. **Is there a season?** Which months consistently produce the worst service, and by how much?
5. **How much of the problem is handle time versus staffing?** Is the centre slower per call, or just under-staffed?

## 2. Data

| | |
|---|---|
| Dataset | **Call Center Metrics** — Ramsey County (Minnesota) open data |
| Source page | https://data.ramseycountymn.gov/d/4fqc-s7b9 |
| API / CSV used | `https://data.ramseycountymn.gov/resource/4fqc-s7b9.csv` |
| Licence | **Public Domain** (as published on the dataset page) |
| Attribution | Ramsey County |
| Raw file | `data/raw/ramsey_call_center_metrics.csv` (delivered untouched) |
| Raw size | **870 rows × 16 columns** |
| Raw date range | **16 Mar 2020 – 31 Aug 2026** |
| Grain | One row per call queue (CSQ) per reporting period — daily for the IS General Information queue to Sep 2023, monthly for every queue from 2023 |
| Columns | date, week, month, csq_name, calls_presented, calls_handled, percent_handled, avg_handle_time, max_handle_time, calls_abandoned, percent_abandoned, avg_abandoned_time, max_abandoned_time, avg_speed_of_answer, avg_queue_time, max_queue_time |
| Clean records used | **868** rows → **197** month × queue records → **78** months, **6** queues |
| Queues | Main Line, IS General Information, Spanish, Somali, Karen, Hmong |

**What this dataset does not contain, and why that matters.** It has no agent-level records, no first-call resolution
(FCR) and no customer satisfaction (CSAT) score. Contact centres do not publish those at person level — they are
employee and customer data. No genuine public call log I could find carries agent handle time together with FCR and
CSAT, so this project does not pretend to: it measures the operational service picture (volume, abandonment, speed of
answer, handle time, queue time) and says so. Nothing in this workbook is simulated, imputed or invented; every number
is an aggregation of the county's published figures.

## 3. Cleaning — what was actually done

Full detail with the same numbers is in the workbook's **Cleaning_Log** sheet.

| # | Step | Rows affected | Why |
|---|---|---|---|
| 1 | Raw rows | 870 | Six queues over 78 months, 16 columns |
| 2 | Mixed reporting cadence handled | 635 daily / 233 monthly | The IS General Information queue reports daily to Sep 2023, everything else monthly. Both kept at record level and rolled up to month so the series is comparable |
| 3 | Duration fields parsed | 7 columns | Values arrive as text in two shapes: `0:04:26` and, in 5 cells, an Excel date serial (`1899-12-31T00:04:52.000`). Both converted to whole seconds — the second shape would otherwise average as a date |
| 4 | Percentages rebuilt from counts | 8 rows | Where the published percentage disagreed with handled ÷ presented by more than 0.5pp, the rate was recomputed from the counts so every rate ties back to the call numbers |
| 5 | Rows with no measures dropped | −2 | Two rows carry a call count and nothing else |
| 6 | Impossible durations removed | 5 cells | Five rows publish an average handle time longer than their own maximum handle time (e.g. 4:04:48 average against a 0:43:11 maximum, all on 2024-10-31). An average cannot exceed a maximum, so those averages are blank and excluded from AHT; call counts untouched |
| 7 | Handled > presented corrected | 1 row | One row reported more calls handled than presented; capped at presented |
| 8 | Unaccounted calls flagged | 315 rows | 3,514 calls are neither handled nor abandoned (short abandons, transfers). Left as published; it explains why handled + abandoned does not always equal presented |
| 9 | Aggregation rules | 78 months × 6 queues | Counts are summed; percentages recomputed from sums (never averaged); ASA and AHT weighted by calls handled |
| 10 | **Analysis table** | **868** | The records behind every KPI, pivot and chart |

## 4. What is in the workbook

| Sheet | What it holds |
|---|---|
| **Dashboard** | One page: 6 KPI tiles, 5 native Excel charts, four written findings |
| **Pivot_Summary** | Six labelled blocks: monthly performance (78 months), quarterly performance, queue comparison, annual performance, month-of-year seasonality, and a queue × year abandonment heatmap |
| **Data** | 868 cleaned records with parsed durations, rates and grain |
| **Cleaning_Log** | Every transformation above, with row counts |
| **Read_Me** | KPI definitions, licence, how to rebuild the pivots |

## 5. KPI definitions

| KPI | Definition | Value |
|---|---|---|
| Calls presented | Calls offered to the queue | 163,779 |
| Calls handled | Calls answered by an agent | 142,299 |
| Calls abandoned | Callers who hung up before being answered | 17,966 |
| Handled rate | Handled ÷ presented | 86.9% |
| Abandonment rate | Abandoned ÷ presented | 11.0% |
| Average speed of answer (ASA) | Mean wait before answer, weighted by calls handled | 1:00 |
| Average handle time (AHT) | Mean talk + hold + after-call work per handled call | 2:52 |
| Average queue time | Mean time in queue including abandoned calls | 1:10 |
| Worst month | Highest abandonment rate in a single month | 2024-12 — 36.7% |

## 6. Pivot logic

| Pivot | Rows | Columns | Values |
|---|---|---|---|
| 1 — Monthly performance | Month | — | SUM calls, % handled, % abandoned, weighted AVG ASA/AHT |
| 1b — Quarterly performance | Quarter | — | SUM calls, % abandoned, weighted AVG ASA/AHT |
| 2 — Queue comparison | Queue | — | SUM calls, % abandoned, weighted AVG ASA/AHT, months reported |
| 3 — Annual performance | Year | — | SUM calls, % abandoned, weighted AVG ASA/AHT |
| 4 — Seasonality | Month name | — | AVG calls per month, % abandoned, average AHT |
| 5 — Queue × year heatmap | Queue | Year | AVERAGE % abandoned (colour scale) |

## 7. Findings

**1. Service collapsed between 2020 and 2024, and it has not fully recovered.**
Abandonment went from 3.0% in 2020 to 23.1% in 2024 —
17,966 callers hung up over the period and 7,067 of them did so in 2024 alone. Speed of answer
moved from 0:08 to 2:07. It has improved since — 12.8% in
2025 and 10.1% in the first eight months of 2026 — but it is still three to four times the 2020 level.

**2. The worst month on record is December 2024: 36.7% abandonment, 1,335 callers lost.**
In that month 3,640 calls were presented and only 2,278 were answered, with an
average wait of 4:03. For comparison, the best month in the file is 2020-07 at 2.3%
abandonment with a 0:08 wait.

**3. Demand grew faster than capacity.**
Calls presented rose +26% between 2020 (24,334) and 2024 (30,640) while
the answer rate fell from 96.9%
to 76.5%. The centre was handling more calls with a queue that could not
absorb them: average queue time is now 1:10 and the abandonment rate moves with it, not with handle time
(see the scatter chart — the relationship between wait and abandonment is strong and non-linear).

**4. The language queues are the weakest link.**
Somali answers 67.7% of its calls with a 3:36 average wait; Karen 68.6%
and 2:58; Spanish 73.6% and 3:15. The Main Line answers
85.2% with a 1:27 wait. The small queues are not small problems: Karen alone lost
1,726 callers, and a caller who needs a language line has no alternative route.

**5. Handle time roughly quadrupled — but part of that is a queue change, not a slowdown.**
AHT went from 1:06 in 2020 to 5:07 in 2024 (+365%). That jump
coincides with the county moving its reporting from the IS General Information queue (AHT 1:00,
43 months) to the Main Line queue (AHT 4:31,
44 months), which handles a different kind of call. Even measured only inside the Main Line, AHT is
4:31 against 1:00 on the old information queue, so the two effects are mixed and this
workbook does not claim to separate them.

**6. December is the recurring failure month, every year.**
Pooled across all six years, December carries 16.6% abandonment against 7.3% in April — the best month.
November is second worst at 14.8%. The peak is predictable, which means it is plannable: the
roster for November–December is the single highest-leverage decision in this dataset.

## 8. Limitations

- **No agent-level data, no FCR, no CSAT.** This is the biggest limitation and it is a property of the source, not of the analysis: real public call-centre datasets do not publish per-agent handle time, resolution or satisfaction. Anything in this workbook that looked like an agent scorecard would be fabricated.
- **No service level.** The county publishes average speed of answer, not the share of calls answered within a threshold (e.g. 80/20), so the standard contact-centre service-level KPI cannot be computed.
- **A queue change breaks the series in 2023.** IS General Information stops and Main Line becomes the main queue; AHT and abandonment before and after that point are not strictly comparable, and the dashboard says so on the page.
- **Mixed reporting cadence.** Daily rows for one queue to 2023, monthly rows after. Everything is rolled up to month, so within-month daily detail is lost for the early years.
- **Two partial years.** 2020 starts on 16 March and 2026 ends on 31 August; neither is a full year and neither should be compared with a full one.
- **Small denominators.** Somali has 1,599 calls over 27 months — a handful of bad days moves its rate a lot.
- **Five impossible duration cells were blanked** (average greater than maximum). The call counts are untouched, so rates are unaffected, but AHT for those queue-months is missing.
- **3,514 calls are unaccounted for** (neither handled nor abandoned as published). They do not change the direction of any finding but they do mean handled + abandoned does not always equal presented.
- **No cost, staffing or roster data**, so the analysis cannot say what fixing the problem would cost.

## 9. What I would do next

1. **Staffing model.** With volume, AHT and abandonment, an Erlang-C style model would show how many agents each queue needs in November–December versus what it has.
2. **Forecast the December peak** from the six-year monthly pattern and publish a roster requirement per queue.
3. **Queue-level deep dive on the language lines** — why Karen and Somali abandon three times as often as the Main Line, and whether it is cover, opening hours or call routing.
4. **Add CSAT and FCR from an internal source** if one ever becomes available; the public data will not carry them.
5. **Automate the refresh** from the Socrata API (`$limit`/`$order` on the endpoint) so the dashboard updates monthly without manual work.
6. **Port to SQL + Power BI** with the cleaning rules as views, so the KPI layer is reusable across queues and years.

## 10. Reproducing this

1. Download the raw CSV from the Socrata endpoint above (`resource/4fqc-s7b9.csv`).
2. Apply the ten steps in section 3 / the Cleaning_Log sheet in order.
3. Rebuild the pivots in section 6 on the Data sheet.
4. Every number in this README is the same number shown on the Dashboard or in Pivot_Summary.

*Prepared by Mahmoud Gamal. Data: Ramsey County open data, Public Domain.*
