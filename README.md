# Remote-Work-Intelligence-Employee-Productivity-and-Workplace-Experience-Analysis-2020-2021

**AnalystLab Africa | Experience Lab Internship Programme | Batch F | Week 7**
**Project:** Remote Work Intelligence, Employee Productivity and Workplace Experience Analysis (2020-2021)

---

## 1. Project summary

This project turns two remote-working survey files (2020: 1,507 responses, 2021: 1,512 responses) into an interactive Power BI dashboard that helps HR and workplace-strategy teams understand remote-working participation, employee preferences, self-reported productivity, organisational support, barriers, time allocation and employer policy.

The work followed one pipeline: **inspect the raw data, clean it in SQL (PostgreSQL), verify the cleaning, model the data, write DAX measures, validate every headline number with independent SQL queries, build five dashboard pages, and write insights and recommendations.**

![Overview page of the dashboard](/overview.png)

> The two survey files are treated as **two separate samples**. There is no respondent-level matching, so nothing in this project claims that the same people changed their views between 2020 and 2021. Productivity is **self-reported**, not measured output.

---

## 2. Business problem, users and decisions supported

**Business problem.** Organisations need to know how remote working affects employee experience and how to structure workplace policy. Preferences, perceived productivity, barriers and support differ across industries, occupations, organisation sizes and households, and without structured analysis it is hard to see what employees prefer or what holds them back.

**Why it matters.**
- Employees: working arrangements affect time, wellbeing and caring responsibilities.
- Employers: arrangements affect retention, recruitment, collaboration and costs.

**Intended users.** HR professionals, workplace-strategy consultants and organisational decision-makers.

**Decisions this dashboard can support.**
- How much remote or hybrid time to offer by default.
- Where to invest to reduce barriers (collaboration, isolation, equipment).
- How clearly to communicate attendance rules and policy changes.
- Which roles or industries need tailored arrangements.

**Limits of the evidence.** Survey self-reports; association, not causation; different questions and reference periods in the two years; Metro/Regional is not evidence of national representativeness.

---

## 3. Business questions answered

| # | Business question (from the brief) | Where it is answered |
|---|---|---|
| Q1 | How did remote-working participation differ between the 2020 and 2021 samples? | Overview, Preferences pages; Finding 1 |
| Q2 | How much remote time was reported and how much preferred? | Preferences page; Finding 2 |
| Q3 | How did preferred arrangements differ across the two years? | Preferences page; Finding 3 |
| Q4 | How was productivity perceived remotely vs at the workplace? | Productivity page; Finding 4 |
| Q5 | What were the most significant barriers? | Barriers page; Finding 5 |
| Q6 | How was organisational support perceived? | Productivity page; Finding 6 |
| Q7 | How did time allocation differ between remote and workplace days? | Productivity page; Finding 7 |
| Q8 | How did preferences vary by industry, occupation, organisation size? | Preferences page; Finding 8 |
| Q9 | What were views on hybrid working and employer policy? | Employer Policy and Hybrid page; Finding 9 |
| Q10 | How did managers see managing remote employees? | Employer Policy and Hybrid page; Finding 10 |
| Q12 | How can stakeholders access validated insights interactively? | The five-page Power BI dashboard with slicers |

Q11 (prediction model) and Q13 (project planning) belong to the Machine Learning and Project Management tracks and are out of scope for this Track A submission.

---

## 4. Data

| File | Description | Records | Columns |
|---|---|---|---|
| `2020_rws.csv` | Remote Working Survey 2020 | 1,507 | 73 |
| `2021_rws.csv` | Remote Working Survey 2021 | 1,512 | 109 |
| Combined | Two separate samples | 3,019 | Different structures |

Respondent profile fields, remote-working frequency and preferences, organisational support, productivity, time allocation, barriers, and (2021 only) employer policy, hybrid work, wellbeing and management questions.

---

## 5. Tools and environment

| Purpose | Tool |
|---|---|
| Database and cleaning | PostgreSQL 18 with pgAdmin 4 (SQL scripts) |
| Independent cross-check of the cleaning | Python (pandas, NumPy), DuckDB test runner |
| Data modelling, DAX measures and dashboard | Power BI Desktop (Power Query for type setting only, DAX) |
| Documentation | Markdown, Word |
| Assistance | Claude (Anthropic) was used to help design the cleaning pipeline, DAX measures and documentation. All results were checked against independent SQL queries. |

---



---

## 7. Methodology

### Step 1. Inspect the raw data (data-quality assessment)

I loaded both files into PostgreSQL **unchanged, every column as TEXT** (schema `rws`, tables `raw_2020` and `raw_2021`), then profiled them with SQL before any cleaning (`03_sql/cleaning/01_data_quality_checks.sql`).

![PostgreSQL tables in pgAdmin](/pgadmin_tables.png)

| Check | Result | Consequence |
|---|---|---|
| Records | 1,507 (2020), 1,512 (2021) | Reconciled to the brief |
| Duplicate Response IDs / duplicate answer rows | None in either file | No de-duplication needed |
| Response IDs shared by both files | 1,507 IDs appear in both | IDs restart each year; **not** an employee key |
| Extra spaces | 2,662 cells in 2020 (for example "Rarely or never ") | Would split categories; trimmed |
| Literal text "NA" | 1,958 cells (2020), 17,248 (2021) | A database import counts "NA" as an answer; converted to NULL |
| Structural blanks 2020 | 250 never-remote respondents have no "last year" attitude answers; the last 136 rows have no manager and no post-COVID answers | Blank means "not asked", not "No" |
| Structural blanks 2021 | Hybrid frequency blank for 591, attendance % for 750, pay-cut amount for 1,027, manager statements for 917, colleague barriers for 616 | Percentages must use the people who were asked |
| 2020 hours | Day totals not forced to 24 (up to 120 hours, one negative) | Flagged with a validity rule |
| Birth year | 3 implausible ages (for example age 120) | Set to blank |
| 2020 barrier columns 55-60 | Question header and answers do not match | Excluded (blocks 1-7 used) |
| Label collision | "Lack of motivation" appears twice in two 5-item blocks | Flagged `Lack of motivation*` |
| Different reference periods and scales | Last year / last 3 months (2020) vs Oct-Dec 2020 / this year / last 6 months (2021); 2021 post-COVID statements use a likelihood scale, 2020 an agree scale | Only comparable questions compared directly |

### Step 2. Clean in SQL (numbered scripts, run in order)

| Script | What it does |
|---|---|
| `00_create_raw_tables.sql` | Creates the schema and raw tables (all TEXT, columns named by position) |
| `01_data_quality_checks.sql` | The inspection checks above |
| `02_reference_tables.sql` | Lookup tables holding the cleaning rules as data: label to number for remote time, productivity, Likert scales, industry names, remote-time bands, barrier change |
| `03_clean_staging.sql` | One rule on every column: trim, collapse double spaces, turn empty text and "NA" into NULL |
| `04_build_fact_respondent.sql` | One comparable respondent table (3,019 rows) |
| `05_build_fact_remote_time.sql` | Reported and preferred remote time per respondent per reference period |
| `06_build_fact_likert.sql` | Agreement statements in long format, plus the question dictionary |
| `07_build_fact_time_allocation.sql` | Hours per activity with a validity flag |
| `08_build_barrier_tables.sql` | Best-worst barrier exposure table and 2021 barrier-change table |
| `09_build_year_specific_tables.sql` | Fields that exist in one year only |
| `10_export_clean_csv.sql` | Exports clean tables for Power BI |
| `11_post_clean_checks.sql` | Proves the cleaning worked |

**Key cleaning decisions and why.**
1. **Respondent key.** `respondent_key = survey_year x 10000 + response_id`, unique across both files and explicit that the data are separate samples.
2. **Remote-time labels to numbers.** "Rarely or never" and "would not prefer remote" = 0; "Less than 10%" = 5 (midpoint assumption); other labels use their stated percentage. Bands: None, Low (up to 20%), Moderate (30-40%), Half (50%), High (60-90%), Full (100%).
3. **Likert answers** scored 1 to 5 on three scales (agree, positive, likelihood). A blank answer creates **no row**, so a missing answer can never count as "disagree".
4. **Productivity labels** converted to a signed percentage (top-coded at plus or minus 50) and grouped Higher / About the same / Lower. Always described as **self-reported**.
5. **Time allocation** mapped by activity label, not column position (2021 lists caring before personal time). A day profile is valid when every hour is between 0 and 24, no cell is missing, and the total is at most 24 hours (2020) or 24 hours plus or minus 0.1 (2021). Invalid profiles are kept but excluded from averages (11 in 2020, 69 in 2021). Sleep exists only in 2021 and is never used in year-to-year comparisons.
6. **Barriers** use a best-worst design, so each barrier is scored as (times picked most significant minus times picked least significant) divided by times shown. This corrects for barriers appearing in different numbers of blocks.
7. **Privacy.** Birth year is converted to an age band and not carried into the model; very small gender groups are merged into "Other / not stated".
8. **No imputation.** Missing answers are structural, so inventing values would be wrong.

The Python script `week7_clean.py` implements the same logic independently. Every output table from the SQL pipeline was compared with the Python output and matched (the only difference is one hours value of 2.8999 vs 2.9 caused by the test engine's rounding, with no effect on any validity flag).

### Step 3. Which questions are comparable across years

| Treatment | Questions |
|---|---|
| Directly comparable | Post-COVID preferred remote time; self-reported productivity; respondent profile (industry, occupation group, organisation size, household, tenure, Metro/Regional, age band, gender) |
| Comparable with a caution note | Organisational support and collaboration statements (reference periods differ); hours in a typical day (2020 hypothetical wording vs 2021 "this year") |
| Not comparable | Reported and preferred remote time for the 2020 and 2021 periods; post-COVID likelihood statements (different scales); hybrid, policy, wellbeing, manager, pay-cut and colleague-barrier questions (2021 only) |

### Step 4. Data model (Power BI)

Star-style model with the respondent table as the hub:

- `dim_survey_year[survey_year]` to `fact_respondent[survey_year]` (one to many)
- `fact_respondent[respondent_key]` to `fact_remote_time`, `fact_likert`, `fact_time_allocation`, `fact_barrier_exposure`, `fact_barrier_change_2021` (one to many)
- `fact_respondent[respondent_key]` to `rws_2021_clean[respondent_key]` (one to one)
- `dim_question[question_id]` to `fact_likert[question_id]`; `dim_barrier_section[section]` to `fact_barrier_exposure[section]`

Every slicer (survey year, industry, occupation group, organisation size, Metro/Regional, age group) sits on `fact_respondent` and filters every fact table through `respondent_key`.

### Step 5. DAX measures

All measures are in `04_dax/week7_measures.dax.txt` and follow four rules:
1. `DIVIDE` instead of `/`, so an empty base gives blank, not an error.
2. The denominator is stated in the measure name or visual title (all respondents, answered only, hybrid workers only).
3. In DAX `BLANK() = 0` is true, so "prefer no remote" is counted from the text band, never `= 0`.
4. Year comparisons use `ALL(dim_survey_year)` so the year slicer does not cancel the comparison.

Examples:

```
Answered Future Pref = COUNT ( fact_respondent[future_pref_pct] )

Prefer Half or More % =
DIVIDE (
    CALCULATE ( COUNTROWS ( fact_respondent ), fact_respondent[future_pref_pct] >= 50 ),
    [Answered Future Pref]
)

Best-Worst Score (pts) =
DIVIDE ( SUM ( fact_barrier_exposure[picked_most] ) - SUM ( fact_barrier_exposure[picked_least] ),
         COUNTROWS ( fact_barrier_exposure ) ) * 100

Hybrid Wants More % =
DIVIDE ( CALCULATE ( COUNTROWS ( rws_2021_clean ), rws_2021_clean[hybrid_pref_direction] = "Wants more" ),
         [Hybrid Base] )
```

### Step 6. Validation (Task 8)

Each headline measure has an independent SQL twin in `03_sql/validation/02_validation_queries.sql` (26 queries, V01-V26). I checked denominators, missing-value handling and year filters.

![SQL validation: correct vs wrong denominator](/validation.png)

Example (V09): for "my organisation encouraged remote working" (2020, last year) the correct base is the **1,257** people who were asked: 611 agree = **48.6%**. Dividing by all 1,507 respondents would give 40.5%, wrongly counting the 250 never-remote respondents as disagreeing. The dashboard uses the correct base.

| Validation requirement | Evidence |
|---|---|
| Three or more calculations independently verified | V04 participation, V07 preference, V08 and V11 productivity, V22 hybrid |
| Correct denominators | V09 (answered vs all), V22 (hybrid base 921, not 1,512), V24 (595 managers with remote staff) |
| Missing not counted as negative | V09 and V10 (250 blank = 250 never-remote) |
| Year filters | V01 and V26 |
| Wording and reference-period differences | `dim_question`, KPI sheet, comparability table in section 7 |

---

## 8. Dashboard guide

Filters on every page: survey year, industry, occupation group (organisation size, Metro/Regional and age group where relevant).

### Page 1. Overview
Total respondents, respondents by survey year, remote-working participation, preference distribution, industry and occupation distribution.

![Overview](/overview.png)

### Page 2. Preferences
Reported vs preferred remote time by reference period, direction of preference (more, same, less), strong preferences (half or more vs none), Metro vs Regional, industry and organisation-size breakdowns.

![Preferences](/preferiences.png)

### Page 3. Productivity and employee experience
Self-reported productivity, organisational support, collaboration, remote-working satisfaction indicators, work-life balance, time allocation.

![Productivity and employee experience](/productivity.png)

### Page 4. Barriers
Most and least significant barriers (best-worst score), barrier comparison by respondent characteristic, 2021 barrier improvement or deterioration.

![Barriers](/barriers.png)

### Page 5. Employer policy and hybrid work (2021)
Policy changes, hybrid frequency now and wanted, required workplace attendance, employee views of policy.

![Employer policy and hybrid work](/employer_policy.png)

---

## 9. Key findings

All figures are from the validated SQL queries. "Base" states who was counted.

**Finding 1. Participation was high in every reference period (Q1).**
Share who worked at least partly remotely: 2020 survey 83.4% (last year) and 97.9% (last 3 months); 2021 survey 93.6% (Oct-Dec 2020) and 90.3% (this year so far). Base: all respondents in each file. These periods are not equivalent, so they are not compared with each other.

**Finding 2. Most people want a different mix from the one they have (Q2).**
2021, this year: average reported remote time 49.3% vs preferred 55.4% (a gap of +6.0 points); 34.7% want more remote time, 44.8% the same, 20.4% less. 2020, last year: 29.4% reported vs 42.7% preferred (+13.3 points); 53.7% wanted more.

**Finding 3. Post-COVID preferences look similar in both samples (Q3).**
Average preferred remote share: 51.1% (2020, n = 1,371 answered) vs 51.7% (2021, n = 1,512). About six in ten want half or more of their time remote (61.9% and 60.4%) and only about 7% want none (6.5% and 7.3%). This describes two samples, not people changing their minds.

**Finding 4. Perceived productivity is mostly positive (Q4).**
Self-reported higher productivity when working remotely: 53.5% (2020) and 63.9% (2021); lower: 17.5% and 14.3%; net +36.0 and +49.6 points. These are perceptions, not measured output.

**Finding 5. Collaboration and isolation outrank equipment as barriers (Q5).**
2020 best-worst scores: difficulty collaborating remotely +14.1, tasks that cannot be done remotely +13.0, feeling left out or isolated +7.1, IT equipment +3.4, connectivity +1.6; caring responsibilities is the least significant (-17.9). 2021 (people with remote colleagues, n = 896): difficulty collaborating with remote colleagues +15.4, interruptions +6.8; lack of privacy the lowest (-11.2). Over the past six months isolation is the only barrier where more people say it worsened (30.7%) than improved (23.3%).

**Finding 6. Organisational support is moderate (Q6).**
2020, last year: 48.6% agree their organisation encouraged remote working (base 1,257 who worked remotely). 2021: 68.5% agree their employer's policy suits them and 13.2% disagree (base 1,512).

**Finding 7. Remote days give time back, but caring time rises (Q7).**
Commute and preparation falls from 1.77 to 0.64 hours on a remote day in 2020 and from 2.22 to 1.14 in 2021 (about 1.1 hours a day). Working hours are slightly higher on remote days (7.79 vs 7.46 in 2020; 8.08 vs 7.82 in 2021), as are caring and domestic hours (2.61 vs 2.27; 3.01 vs 2.76) and personal and family time (4.65 vs 3.95; 4.29 vs 3.81). Base: valid day profiles only, sleep excluded; these are self-estimates of a typical day.

**Finding 8. Preferences differ strongly by industry and organisation size (Q8).**
2021 average preferred remote time is highest in Financial and Insurance (60.2%) and Other Services (59.6%), and lowest in Education and Training (41.6%), Manufacturing (43.3%) and Health Care (44.5%). Sole traders prefer the most (64.1% in 2020, 60.4% in 2021). There is no consistent Metro/Regional gap: Metro was 4.1 points higher in 2020 and Regional 2.1 points higher in 2021. These are descriptive averages, not tested differences.

**Finding 9. Employers have changed policy, but attendance rules are unclear to some (Q9).**
72.9% say their employer updated its remote-working policy; 60.9% worked part of a day remotely and part at the workplace. Of those 921 hybrid workers, 46.5% want the same frequency, 31.7% more and 21.8% less. 50.4% say their employer requires some workplace attendance and 13.1% are unsure.

**Finding 10. Most managers find remote management easy (Q10).**
67.9% of the 595 managers whose staff work remotely agree it is easy to manage remote employees. 32.1% of all 2021 respondents (485) would consider negotiating a pay cut for flexibility; the average largest cut they would accept is 19.1% (median 10%).

---

## 10. Recommendations

| # | Recommendation | Evidence | How an organisation can use it |
|---|---|---|---|
| 1 | Make a flexible hybrid arrangement, centred on about half of working time remote, the default, with room to adjust | About 6 in 10 prefer half or more remote time (Finding 3); 44.8% are content with their current mix and 34.7% want more (Finding 2); 31.7% of hybrid workers want more (Finding 9) | Offer a standard 2 to 3 day pattern, allow teams to adjust, and review it against the actual gap between reported and preferred time |
| 2 | Invest in collaboration and connection, not only equipment | Collaboration and isolation outrank IT equipment and connectivity in both years; isolation is worsening for 30.7% of those affected (Finding 5) | Schedule in-person team days, set shared meeting norms and track a simple collaboration and belonging pulse score |
| 3 | Communicate attendance rules clearly and tailor them by role and industry | 13.1% do not know whether an attendance rule exists, 50.4% have one (Finding 9); preferred remote time ranges from 41.6% to 60.2% across industries (Finding 8) | Publish a one-page policy; let place-based roles use different arrangements from desk-based ones |
| 4 | Do not treat perceived productivity as proven performance | Productivity findings are self-reports from separate samples (Finding 4) | Pair survey results with measured outcomes before changing targets, pay or office space |

---

## 11. Success criteria (Task 3)

| Criterion | How it is measured | Evidence |
|---|---|---|
| Calculations reconcile with independent checks | Each headline KPI matches its SQL twin | 26 queries in `03_sql/validation`; section 7, step 6 |
| Correct denominators and missing-value handling | Percentages use answered/relevant bases; blanks never count as negative | V09, V10, V22, V24 |
| Cleaning reproduced independently | SQL output equals Python output table by table | `03_sql/tests/sql_pipeline_output.txt` |
| Dashboard shows accurate distributions | Year filter and respondent counts reconcile (1,507 / 1,512 / 3,019) | V01, V26 |

---

## 12. Assumptions

- Response IDs are not comparable across years; the two files are separate samples.
- "Less than 10%" of work time = 5%.
- The literal text "NA" means not asked or not applicable.
- Ages under 18 or over 80 derived from birth year are invalid.
- Productivity percentages are top-coded at plus or minus 50 in the source and approximate.
- Survey year is used as the reference year to compute age.

## 13. Limitations

- Self-reported perceptions; association, not causation. No claim is made that remote working caused changes in productivity, wellbeing or job satisfaction.
- The reference periods and wording differ between the two years; only the post-COVID preference and productivity questions are treated as directly comparable.
- 2020 barrier columns 55-60 were unusable, so 7 of 10 blocks are used; "Lack of motivation*" has an ambiguous label.
- 2020 hour answers were not constrained to 24 hours; invalid day profiles are excluded.
- Industry and organisation-size averages are descriptive and some groups are small; small groups are filtered out of charts.
- Metro/Regional is not evidence of national representativeness.

---

## 14. How to reproduce

1. Create a PostgreSQL database and run `03_sql/cleaning/00_create_raw_tables.sql`, then load `2020_rws.csv`, `2021_rws.csv` and `raw_column_map.csv` with the `\copy` lines in that file (or pgAdmin Import).
2. Run `01` to `09` and `11` in order; export the clean tables with `10_export_clean_csv.sql`.
3. Load the clean tables into Power BI, create the relationships in section 7 (step 4) and paste the DAX measures.
4. Optional cross-check: `python 02_scripts/week7_clean.py --raw 00_raw_data --out 01_clean_data`.
5. Run `03_sql/validation/02_validation_queries.sql` and compare with `05_documentation/validation_expected_results.txt`.

## 15. Data protection

Respondent privacy is protected: no names or direct identifiers are in the data, birth year is converted to an age band, and very small demographic groups are merged. The dashboard shows aggregates only.

