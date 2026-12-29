### Hi, I'm Jerry Zachary Bannister

Statistician and data scientist in Bauchi, Nigeria. I build uncertainty-aware models and open tools for health, poverty, inclusion, and fintech risk.


I have over ten years of experience in institutional statistics at Abubakar Tafawa Balewa University (ATBU), where I am now a Senior Statistician, supporting National Universities Commission (NUC) reporting, accreditation and Senate decisions.

#### What I do

- **Bayesian and machine-learning models**, always reported against an honest baseline and with their uncertainty shown.
- **AI and LLM applications (RAG)**: retrieval measured on held-out question sets, answers that cite their sources and are checked automatically, and an AI judge used alongside human-checked ground truth. Examples: [DRLCA](https://github.com/batestguy/NGOdisabilityRAG) and [CombatFinRiskAfrica](https://github.com/batestguy/CombatFinRiskAfrica).
- **End-to-end pipelines** on free cloud infrastructure: scheduled ingestion, provenance manifests, tests and CI.
- **Accessible apps**: screen-reader-safe layouts, keyboard navigation, voice input and high contrast.
- **Reproducible research**: raw data to manuscript-ready tables and figures in code, with R, Python and Quarto.
- **Statistical consultancy and training** through JJMB Data Science Hub.

#### Featured projects

| Project | Result | Stack | Links |
|---|---|---|---|
| Disability Rights Assistant (DRLCA / Robolexi)<br>📍 **Nigeria** | Live 5-language Nigerian legal RAG web app (corpus v2) plus offline Android APK and 6-agent LangChain/LangGraph prototype (corpus v3). Verbatim checked citations (0.63–0.65 held-out recall, 23/23 judge), DRAC `08000-3000-100` pinned, WCAG 2.2 AA (0 axe issues). No lawyer review yet. | Python, LangChain, LangGraph, Streamlit, DeepSeek/Gemini, Kotlin, ONNX | [repo](https://github.com/batestguy/NGOdisabilityRAG) · [live app](https://ngodisabilityrag.onrender.com) · [Download Android APK](https://github.com/batestguy/NGOdisabilityRAG/releases/download/v2.1.0/Robolexi-phone-arm64.apk) · [mobile demo](https://cdn.jsdelivr.net/gh/batestguy/NGOdisabilityRAG@main/docs/media/demo_mobile.mp4) · [web demo](https://cdn.jsdelivr.net/gh/batestguy/NGOdisabilityRAG@main/docs/media/demo.mp4) · [v2.1.0 release](https://github.com/batestguy/NGOdisabilityRAG/releases/tag/v2.1.0) |
| CombatFinRiskAfrica: fintech fraud & credit risk<br>📍 **Nigeria / Uganda** | 6-tab risk intelligence platform (offline GitHub Pages + isolated Render sandbox): fraud rule what-if sandbox, capacity simulator (70→35 weekly reviews), decision-time network, SuperLender timing audit kept ON HOLD alongside a 1.35M Lending Club out-of-time benchmark (LightGBM AUC 0.6685, 6.4× D1→D10 spread), and guarded DeepSeek Copilot (90/90 offline; 3/6 live exact, 3/6 caught & reverted, 0/6 leaked). 137 checks pass. | Python, LightGBM, scikit-learn, Starlette, SQLite, PostgreSQL, dbt, MLflow, Docker, LangChain, LangGraph, DeepSeek, Playwright, Render | [repo](https://github.com/batestguy/CombatFinRiskAfrica) · [offline app](https://batestguy.github.io/CombatFinRiskAfrica/) · [live sandbox](https://combatfinrisk-sandbox.onrender.com) · [walkthrough video](https://cdn.jsdelivr.net/gh/batestguy/CombatFinRiskAfrica@main/demo.mp4) · [download video](https://github.com/batestguy/CombatFinRiskAfrica/raw/main/demo.mp4?download=true) · [evidence](https://github.com/batestguy/CombatFinRiskAfrica/blob/main/docs/portfolio_evidence.md) |
| DTM Sentinel: IDP drift monitor<br>📍 **Nigeria** | MLOps pipeline watching IOM Nigeria displacement figures for unusual shifts per state and LGA, with MLflow model versions, rollback, DVC data lineage, and a human review log. Stages 1–5 of 8 built. | Python, MLflow, DVC, Databricks, uv | [repo](https://github.com/batestguy/nigeria-idp-drift-monitor) |
| Curb Cut: Nigerian disability data<br>📍 **Nigeria** | Shows DHS 2024 measures 3.0% adult disability (not the assumed 15%), pre-registered NBS MPI poverty gap (+11.7 pts, 95% CI 6.1–17.2), 37 accessible state pages, and `disability-access-charts` on PyPI with self-tested alt text. | Python, dbt, DuckDB, Playwright + axe, PyPI | [repo](https://github.com/batestguy/curb-cut) · [site](https://batestguy.github.io/curb-cut/) · [walkthrough video](https://batestguy.github.io/curb-cut/walkthrough.html) · [PyPI package](https://pypi.org/project/disability-access-charts/) · [DOI](https://doi.org/10.5281/zenodo.24050358) |
| studydesignflow: study flow diagrams<br>📍 **Nigeria (ATBU)** | R package drawing screening and study-flow diagrams that show dual-reviewer disagreements, count checks, and full screen-reader descriptions. Archived with a DOI (`v0.1.0`); paper prepared for *Research Synthesis Methods*. Not on CRAN yet. | R, ggplot2, pkgdown, Shiny/Shinylive | [repo](https://github.com/batestguy/studydesignflow) · [site](https://batestguy.github.io/studydesignflow/) · [no-code builder](https://batestguy.github.io/studydesignflow/builder/) · [paper and supplement](https://github.com/batestguy/studydesignflow/tree/main/notes/rsm-submission) · [paper film](https://cdn.jsdelivr.net/gh/batestguy/studydesignflow@main/web/media/studydesignflow-paper-scroll.mp4) · [walkthrough video](https://cdn.jsdelivr.net/gh/batestguy/studydesignflow@main/web/media/studydesignflow-walkthrough.mp4) · [DOI](https://doi.org/10.5281/zenodo.25059599) |
| Food insecurity, LGA level<br>📍 **Nigeria** | Bayesian small-area estimates of severe household food insecurity across all 774 LGAs from 2024 DHS: 115 LGAs above 50% (95% interval 101–130), capturing pairwise dependence. Validated by withholding whole regions. | R, R-INLA, sf, LaTeX | [repo](https://github.com/batestguy/food-insecurity-nigeria) · [paper (PDF)](https://github.com/batestguy/food-insecurity-nigeria/blob/main/paper.pdf) |
| NaijaDrugWatch: medicine prices vs licences<br>📍 **Nigeria** | Nine-night collection of 2,800 pharmacy prices joined to 10,967 NAFDAC registrations (559 matched; 154 on non-Active licences). Frozen, citable vintage; build re-checks all 7,629 figures with 0 unexplained. | Python, PostgreSQL, pgvector, GitHub Actions | [repo](https://github.com/batestguy/NaijaDrugWatch) · [site](https://batestguy.github.io/NaijaDrugWatch/) · [walkthrough video](https://cdn.jsdelivr.net/gh/batestguy/NaijaDrugWatch@main/docs/media/naijadrugwatch-walkthrough.mp4) · [DOI](https://doi.org/10.5281/zenodo.24356426) |
| RoadSense: satellites vs road spending<br>📍 **Nigeria** | Sentinel-2 change scores across 850 federal highway corridors tested against open procurement under a pre-set 0.60 bar. Published honest negative result (0.39, 95% CI 0.32–0.47) and caught a data-coverage leak (r = 0.94). | Python, Sentinel-2, DuckDB, Hugging Face | [repo](https://github.com/batestguy/roadsense-nigeria) · [report](https://batestguy.github.io/roadsense-nigeria/publish/) · [paper (DOI)](https://doi.org/10.5281/zenodo.24081356) · [dataset](https://huggingface.co/datasets/JBZABC/roadsense-nigeria) · [1-min video](https://cdn.jsdelivr.net/gh/batestguy/batestguy@main/media/roadsense-demo.mp4) |
| Causal Presidents<br>📍 **Nigeria** | Interactive causal-inference explorer of Nigerian presidential transitions (1999–present) using difference-in-differences and synthetic control with diagnostics and sensitivity bounds. Refuses unidentifiable questions and installs offline (~5 MB). | Python, dbt, DuckDB, PWA | [repo](https://github.com/batestguy/causal-presidents-regime-Naija) · [app](https://batestguy.github.io/causal-presidents-regime-Naija/) · [demo video](https://cdn.jsdelivr.net/gh/batestguy/causal-presidents-regime-Naija@main/docs/demo/demo.mp4) |
| Crude Blend Optimizer<br>📍 **Nigeria** | ML yield surrogates (5-fold R² ≥ 0.982) drive differential evolution within $0.005/bbl of exact LP optimum, plus VaR/CVaR over 10,000 price scenarios and 140 offline tests. | Python, scikit-learn, SciPy, Docker | [repo](https://github.com/batestguy/dangote-refinery-optimizer) · [site](https://batestguy.github.io/dangote-refinery-optimizer/) · [demo video](https://cdn.jsdelivr.net/gh/batestguy/batestguy@main/media/crude-blend-demo.mp4) |
| Price intelligence pipeline<br>📍 **Nigeria** | XGBoost demand forecast (10.9% MAPE vs 13.8% naive), fine-tuned FinBERT (76.8% vs 71.0%), and LP price and stock optimiser. Synthetic sales data, documented clearly. | Python, XGBoost, FinBERT, SciPy, Supabase, GitHub Actions | [repo](https://github.com/batestguy/tobacco-price-intelligence) · [dashboard](https://tobacco-price-intelligence.streamlit.app) · [demo](https://github.com/batestguy/tobacco-price-intelligence/blob/main/docs/screenshots/demo.gif) |
| Naija 2027 election simulator<br>📍 **Nigeria** | Code-built Power BI what-if simulator for Nigeria's 25%-in-24-states rule with 2023 state results, turnout and zone sliders, party mergers, and deciding-state tracker. Script-checked `v1.0.0`. | Power BI (PBIP/PBIR), Python | [repo](https://github.com/batestguy/powerbi-naija-2027-elections-gap) · [demo video](https://cdn.jsdelivr.net/gh/batestguy/powerbi-naija-2027-elections-gap@main/docs/demo/naija_demo.mp4) |
| Nigerian Port Operations Sentinel<br>📍 **Nigeria** | Macro-driven Excel and Power Query tool turning Apapa shipping lists into validated daily, weekly, and monthly briefings with reviewer approval and automated PDF export. | Excel VBA, Power Query, PowerShell | [repo](https://github.com/batestguy/Nigerian-Pilgrimage-Port-Operations) · [demo video](https://cdn.jsdelivr.net/gh/batestguy/Nigerian-Pilgrimage-Port-Operations@main/DemoVideo/Apapa-Walkthrough.mp4) |
| Dandali: Nigeria health & project dashboard<br>📍 **Nigeria** | Zero-framework dashboard mapping 51,022 live GRID3 health facilities with offline fallback, turning uploaded Excel workbooks into interactive charts and project trackers. | JavaScript, Leaflet, HTML/CSS | [repo](https://github.com/batestguy/HealthMgtDashboard) · [live demo](https://batestguy.github.io/HealthMgtDashboard/) · [walkthrough](https://cdn.jsdelivr.net/gh/batestguy/HealthMgtDashboard@main/docs/media/dandali-walkthrough.mp4) |
| Can volunteered maps guide farmland protection?<br>📍 **Nigeria** | National test of OpenStreetMap against three satellite cropland maps across all 774 LGAs. Its 10,482 farmland features barely track cropland (rank correlation 0.05) but rise 4.4× per SD of mapped roads; protecting 20% of land by it captures 22% of cropland vs 20% at random and 41% by satellite. Submitted to *Applied Spatial Analysis and Policy*, December 2026. | R, R-INLA, sf, terra, spdep, Python, Quarto | [repo](https://github.com/batestguy/urban-agriculture-nigeria-spatial) · [walkthrough video](https://cdn.jsdelivr.net/gh/batestguy/urban-agriculture-nigeria-spatial@master/urbanag-walkthrough.mp4) · [methods and equations](https://github.com/batestguy/urban-agriculture-nigeria-spatial#methods-and-equations) · [paper source](https://github.com/batestguy/urban-agriculture-nigeria-spatial/blob/master/manuscript/manuscript.qmd) · [maps](https://github.com/batestguy/urban-agriculture-nigeria-spatial/blob/master/results/national/fig1_maps.png) |
| Fieldmargin (crop value predictor)<br>📍 **Nigeria** | Offline-first crop-margin planner for Nigerian farmers with custom crops, bag equivalents, and cost/yield assumptions. Installs on a phone and keeps working offline. | React, TypeScript, Cloudflare Pages | [repo](https://github.com/batestguy/crop-value-predictor) · [app](https://crop-value-predictor.pages.dev/) · [demo video](https://cdn.jsdelivr.net/gh/batestguy/crop-value-predictor@main/docs/media/demo-walkthrough.mp4) |
| Nigeria Equity Atlas<br>📍 **Nigeria** | State-level Multidimensional Poverty Index across 36 states and FCT with conflict and climate overlays and a four-round trend from a re-runnable pipeline. | Python, Tableau | [repo](https://github.com/batestguy/NigeriaEquityAtlas-Tableau) · [demo video](https://cdn.jsdelivr.net/gh/batestguy/NigeriaEquityAtlas-Tableau@master/docs/demo/atlas_demo.mp4) |
| Bayesian World Cup | Hierarchical model of 22 World Cups with partial pooling, 50,000-run Monte Carlo tournament, and counterfactual `do()` scenarios served from precomputed posteriors. | Python, PyMC, Gradio | [repo](https://github.com/batestguy/soccer-eurovsSA) · [app](https://bayesian-world-cup-prediction.onrender.com) |
| Messi vs Ronaldo, weighted | Difficulty-weighted scoring rates (FAMD weighting) with a 10,000-resample match bootstrap, reporting intervals and effect sizes instead of p-value labels. | R, Shiny, bslib, Docker | [repo](https://github.com/batestguy/messi-vs-ronaldo-r) · [dashboard](https://qqxot9-batest-hommie.shinyapps.io/messi-vs-ronaldo-r/) · [demo video](https://cdn.jsdelivr.net/gh/batestguy/batestguy@main/media/messi-vs-ronaldo-demo.mp4) |
| Sol Searching<br>📍 **Nigeria** | 50 verified Kaduna businesses from OpenStreetMap turned into a ranked solar sales pipeline with payback and risk–reward estimates. | Python, Streamlit, OpenStreetMap | [repo](https://github.com/batestguy/kaduna-solar-lead-gen) · [demo](https://kaduna-solar-lead-ge-y3wljh2pqvkadljhlytgkg.streamlit.app) · [walkthrough video](https://cdn.jsdelivr.net/gh/batestguy/kaduna-solar-lead-gen@main/docs/demo/sol_searching_walkthrough.mp4) |

#### Education and honours

- 🎓 **PhD Statistics, ATBU (2026–present):** in progress; hybrid Bayesian deep learning for spatio-temporal risk forecasting
- 🥇 **MSc Statistics, ATBU (2024):** **Best in class** (top 1%)
- 🥈 **BSc Statistics, University of Maiduguri (2013):** **2nd best in class** (top 2%)
- 🏅 **MTN Foundation Scholarship (2009–2012)**, plus a place on the **Dean's List** every year from 2009 to 2012
- 📜 **Commendation letter** from ATBU's Directorate of Academic Planning (2021)
- 🏛️ **CISON / NANS** — **Registered Statistician**, member ID 20260732, joined September 2026. All three fees paid; status and membership verified on the portal.

#### More apps and tools

- [ATBU Academic Planning Portal](https://github.com/batestguy/atbu-proflist-nuc-updates): a desktop app that manages 223 professor records and exports them in NUC format. Python, Flet and SQLite.

#### Research

7 peer-reviewed papers in health and applied statistics, 5 citations.

[Google Scholar](https://scholar.google.com/citations?user=oKaejtMAAAAJ) · [ORCID](https://orcid.org/0009-0002-3302-9558) · [Zenodo](https://zenodo.org/search?q=%28creators.orcid%3A%220009-0002-3302-9558%22%20OR%20creators.name%3A%22Zachary%2C%20Jerry%20Bannister%22%20OR%20%22Jerry%20Bannister%20Zachary%22%29)

**Additional reproducible research pipelines** (raw data to manuscript tables and figures):
- [Bayesian change-points in Nigerian rainfall](https://github.com/batestguy/Bayesian-Change-Point-Detection-in-Nigerian-Rainfall-Patterns-A-Hierarchical-Analysis-Climate-Zones): a hierarchical model of 74 years of rainfall at 9 stations in 3 climate zones; LOO cross-validation rejects the no-change model in every zone. Python and PyMC; manuscript in preparation.
- [Avian influenza in Nigeria, systematic review](https://github.com/batestguy/avian-influenza-nigeria-systematic-review): PRISMA 2020 screening of 2,157 records from six databases down to 113 included studies.
- [Anti-trypanosomal plant extracts](https://github.com/batestguy/comparative-anti-trypanosomal-activity-azadirachta-indica-moringa-oleifera): parses a messy Excel workbook into tidy data and runs block-level non-parametric tests with Holm adjustment through to a Word report. R and Quarto.
- [Non-O157 *E. coli* in fermented milk](https://github.com/batestguy/nono-analysis): prevalence with 95% CIs, ANOVA and antibiotic-susceptibility profiles for 200 isolates.

#### Toolbox

- **Languages:** Python, R, SQL, TypeScript/JavaScript, Kotlin, Excel VBA, PowerShell
- **Statistics & ML:** PyMC, R-INLA, scikit-learn, XGBoost, LightGBM, TensorFlow/Keras, ONNX Runtime, SciPy optimisation, causal, spatial, survival & time-series models
- **AI & Apps:** LangChain, LangGraph, FAISS, DeepSeek, Gemini, RapidOCR, FastAPI, Starlette, Streamlit, Jetpack Compose, R Shiny, Gradio, React, Leaflet, Quarto, Tableau, Power BI, Power Query
- **Data & MLOps:** dbt, DuckDB, PostgreSQL (pgvector), SQLite FTS5, MLflow, Evidently, DVC, Git, GitHub Actions, Docker, Playwright + axe, Supabase, Cloudflare Pages, Render

#### Off the clock

♟️ Chess, peak 2000+ in rapid on [Chess.com](https://www.chess.com/member/BayesianRules), as **BayesianRules**.

#### Contact

[batesthommie@gmail.com](mailto:batesthommie@gmail.com) · [Blog](https://batestguy.github.io/QuartoWebsite-blog-others/)

#### Support my work

Every tool here is free, and I build them in my own time. Your gift pays for the time, the data and the hosting behind the next one, so Nigeria gets more of them.

[![Fund the next tool: donate via Flutterwave](https://img.shields.io/badge/%E2%99%A5_Fund_the_next_tool-via_Flutterwave-0a7d8c?style=for-the-badge&labelColor=24292f)](https://flutterwave.com/donate/gmyzcbwwzafs)
