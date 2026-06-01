# BigQuery Comeback

A structured 12-week plan to return to data engineering after a 3-year career break.
Focus: rebuild a strong BigQuery base, close a real Python gap, and ship one
portfolio-grade project that proves current skills.

**Start date:** _[fill in]_
**Target:** First applications out by Week 12; Singapore data-engineer roles
(fintech / banking / Smart Nation).

---

## Why this plan looks the way it does

- 7 years of SQL, schema design, ETL, and partitioning fundamentals don't decay
  much — the gap is the last ~3 years of platform change, not core skill.
- Python is a genuine gap (prior experience = altering existing scripts). It is
  load-bearing for data-engineer roles, so it is built *into* BigQuery work, not
  treated as separate study.
- BigQuery is the strong base first, by design. Python is sequenced in once the
  BigQuery footing is solid.

## The big shifts to absorb (2022 → 2026)

- BigQuery ML now bundles generative AI + predictive ML into SQL
  (TimesFM forecasting, LLM structured extraction, row-wise inference, Gemini/OSS models).
- Continuous queries (real-time streaming) reached GA.
- New pipe syntax (incl. the DISTINCT pipe operator) and MATCH_RECOGNIZE for pattern recognition.
- Vector search + vector indexes.
- Lakehouse direction: BigLake, Apache Iceberg external tables.
- Advanced runtime becoming the default.
- Ecosystem: dbt, Airflow/Cloud Composer, and Terraform are now standard expectations
  around BigQuery, not bonuses.

---

## Cardinal rules

1. **No copy-paste-and-pray.** Every script she commits, she can explain line by line.
2. **`learnings.md` is updated before every commit.** It is the sync mechanism.
3. **Conventional commit format** (`feat:`, `fix:`, `docs:`, `chore:`).
4. **Public repo, but no employer names or proprietary data/schemas** from past work.
5. **SQL is her strength — do not use it to dodge Python.** Leaning only on SQL + dbt
   caps her at analytics-engineer roles and screens her out of better-paid DE postings.

---

## Roadmap

### Phase 1 — Reactivation & Gap Audit (Weeks 1–2)
Knock the rust off SQL; take honest inventory of what changed.
- Daily SQL drills: window functions, CTEs, arrays/structs, QUALIFY (StrataScratch, DataLemur, LeetCode SQL medium/hard).
- Rebuild BigQuery sandbox (free tier, 1 TB/month query allowance).
- Read release notes 2022 → now in one structured pass; write a personal cheat sheet.
- Rewrite 3 old-style queries using new syntax (pipe syntax, GROUP BY on structs/arrays).

**Milestone 1:** Repo live with `learnings.md`; a 2-page "State of BigQuery 2022→2026"
summary in her own words; 30 medium/hard SQL problems solved.

### Phase 2 — Modern BigQuery Core + Python Entry (Weeks 3–4)
Hands-on with new features; Python enters through the BigQuery client library.
- Partitioning/clustering optimization, materialized views, search indexes, advanced runtime.
- Pipe syntax fluency; MATCH_RECOGNIZE for sessionization/funnels.
- Cost & performance: on-demand vs slot reservations, reading query plans, BI Engine.
- Python via `google-cloud-bigquery`: authenticate, run a query from a script,
  load a CSV to a table, read results into pandas.

**Milestone 2:** A documented notebook benchmarking on-demand vs reserved slots on a
public dataset, with a before/after query optimization showing measurable cost/time gain.
**Python checkpoint:** writes a ~30-line script that does something real, no template.

### Phase 3 — Python Proper + dbt (Weeks 5–6)  *(hardest stretch — give it room)*
- Python: functions, error handling, calling APIs, file I/O, basic data validation.
  Vehicle: a real ingestion script (API → clean → load to BigQuery).
- dbt on BigQuery: models, tests, incremental materializations, docs (raw → staging → marts).

**Milestone 3:** An end-to-end dbt project with tests and docs, fed by her own Python
ingestion script, committed to the repo.

### Phase 4 — BigQuery ML / AI + Orchestration (Weeks 7–8)
- BQML in SQL (her strength): ML.GENERATE_TEXT, structured extraction, TimesFM
  forecasting, embeddings + vector search.
- Airflow / Cloud Composer: schedule the Python pipeline from Phase 3.

**Milestone 4:** A working BQML mini-project (forecasting OR embeddings+vector search),
SQL only; plus the pipeline running on a schedule in Airflow.

### Phase 5 — Flagship Project (Weeks 9–11)
One portfolio piece that ties it together and proves she's current.
- Ingestion (batch or streaming) → BigQuery → dbt transforms → BQML/analytics layer
  → orchestration → (stretch) Terraform for dataset provisioning.
- Pick a domain she finds genuinely interesting (transit, finance, retail).

**Milestone 5:** Deployed, documented project with a case-study README. Interview centerpiece.

### Phase 6 — Job Sprint (Week 12)
- CV/LinkedIn reframed around 7 years + the comeback project.
- Target Singapore fintech/banking + Smart Nation roles.
- GCP Professional Data Engineer cert optional but a useful credibility signal after a gap.

**Milestone 6:** CV updated, first applications out, flagship project pinned.

---

## Repo structure

```
bigquery-comeback/
├── README.md              # this file
├── learnings.md           # sync log — updated before every commit
├── phase-1-reactivation/
│   ├── sql-drills/
│   └── state-of-bigquery.md
├── phase-2-bq-core/
│   ├── benchmarks/
│   └── python-entry/
├── phase-3-python-dbt/
│   ├── ingestion/
│   └── dbt_project/
├── phase-4-bqml-orchestration/
│   ├── bqml/
│   └── airflow/
└── phase-5-flagship/
```
