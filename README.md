### Hi, I'm Jerry Zachary Bannister

**Applied statistician, data scientist and AI/ML engineer** in Bauchi, Nigeria. I specialise in Bayesian, spatial and causal inference, and I build the models, AI assistants and pipelines that put the results to use, mostly on Nigerian health, poverty, disability and displacement data.

Senior Statistician at Abubakar Tafawa Balewa University (ATBU), with over ten years' experience. Registered statistician (CISON), PhD student in Statistics, and an author on seven peer-reviewed papers.

#### What I do

- **Bayesian and spatial statistics:** hierarchical models, small-area estimation, change-point detection and survey analysis, in PyMC and R-INLA. See [food insecurity in 774 LGAs](https://github.com/batestguy/food-insecurity-nigeria) and [74 years of rainfall](https://github.com/batestguy/Bayesian-Change-Point-Detection-in-Nigerian-Rainfall-Patterns-A-Hierarchical-Analysis-Climate-Zones).
- **Causal inference:** causal graphs, synthetic control, event studies and double machine learning, with placebo and sensitivity checks. See [Causal Presidents](https://github.com/batestguy/causal-presidents-regime-Naija) and [Curb Cut](https://github.com/batestguy/curb-cut).
- **Machine learning engineering:** models taken from training to use, with weekly retraining, a fine-tuned FinBERT, tests on later data, versioning, drift alerts and rollback. See [price intelligence](https://github.com/batestguy/tobacco-price-intelligence), [CombatFinRiskAfrica](https://github.com/batestguy/CombatFinRiskAfrica) and [DTM Sentinel](https://github.com/batestguy/nigeria-idp-drift-monitor).
- **AI engineering:** assistants that quote their sources, have their answers checked before anyone sees them, and work within a spending cap; multi-step agents in LangGraph; speech and search models that run offline on a phone. See [Disability Rights Assistant](https://github.com/batestguy/NGOdisabilityRAG), [CombatFinRiskAfrica](https://github.com/batestguy/CombatFinRiskAfrica) and [Saurara](https://github.com/batestguy/saurara-transcription-app).
- **Data engineering:** scheduled collection, SQL and dbt models, data checks and automated tests. See [NaijaDrugWatch](https://github.com/batestguy/NaijaDrugWatch) and [Curb Cut](https://github.com/batestguy/curb-cut).
- **Packages and accessible apps:** R packages [studydesignflow](https://github.com/batestguy/studydesignflow) and [bayesdiagrams](https://github.com/batestguy/bayesdiagrams), [disability-access-charts](https://pypi.org/project/disability-access-charts/) on PyPI, and web apps built for keyboard and screen-reader use.
- **Statistical consulting and training** through JJMB Data Science Hub.

#### Featured projects

| Project | Why it matters | Tools | Links |
|---|---|---|---|
| DTM Sentinel: displacement monitoring<br>📍 **Nigeria** | **Finds the change a total hides:** North-East Nigeria's displaced count rose 1.5%, Gombi's rose 80%. Checks every IOM survey round against each area's own past (306 totals, 13 alerts) for a person to judge. Recovery proven: model rebuilt exactly on an empty machine. Alert accuracy not yet reviewed. | **DVC, Databricks, Cloudflare Durable Objects, ntfy** (only here); Python, MLflow registry, DuckDB, FastAPI, Pydantic, Docker, GitHub Actions, uv, DeepSeek | [3-min demo](https://batestguy.github.io/nigeria-idp-drift-monitor/demo/) · [live monitor](https://batestguy.github.io/nigeria-idp-drift-monitor/) · [repo](https://github.com/batestguy/nigeria-idp-drift-monitor) |
| Disability Rights Assistant (DRLCA / Robolexi)<br>📍 **Nigeria** | **Nigerian disability law in five languages, every quote checked against its source.** Finds the right passage for 63–65% of unseen questions. Works by voice, keyboard, screen reader and offline on Android. Not yet reviewed by a lawyer. | Python, LangChain, LangGraph, FAISS, scikit-learn, RapidOCR, Streamlit, DeepSeek, Gemini, Kotlin, ONNX Runtime, SQLite FTS5, Playwright + axe | [live app](https://ngodisabilityrag.onrender.com) · [Android APK](https://github.com/batestguy/NGOdisabilityRAG/releases/download/v2.1.0/Robolexi-phone-arm64.apk) · [demo](https://cdn.jsdelivr.net/gh/batestguy/NGOdisabilityRAG@main/docs/media/demo.mp4) · [repo](https://github.com/batestguy/NGOdisabilityRAG) |
| CombatFinRiskAfrica: fraud and credit risk<br>📍 **Nigeria / Uganda** | **A fraud and credit desk that shows its evidence.** Tests fraud rules and review workload (70 to 35 a week), and credit risk on a 1.35M-loan benchmark (AUC 0.6685). In six live tests, all three wrong AI answers were caught before the user saw them. | Python, LightGBM, scikit-learn, dbt, DuckDB, PostgreSQL, SQLite, MLflow, Evidently, Pydantic, Starlette, LangChain, LangGraph, DeepSeek, Docker, Playwright | [app](https://batestguy.github.io/CombatFinRiskAfrica/) · [live sandbox](https://combatfinrisk-sandbox.onrender.com) · [video](https://cdn.jsdelivr.net/gh/batestguy/CombatFinRiskAfrica@main/demo.mp4) · [evidence](https://github.com/batestguy/CombatFinRiskAfrica/blob/main/docs/portfolio_evidence.md) · [repo](https://github.com/batestguy/CombatFinRiskAfrica) |
| Causal Presidents: causal inference<br>📍 **Nigeria** | **Causal inference that says what the data cannot prove.** 36 causal graphs (DAGs), fixed-effects dose-response, local projections, synthetic control against 99 countries and an event study, stress-tested with placebos and 129 model versions. Only 2 of 36 questions earned a number, neither claimed as causal. | **Causal inference (R):** dagitty, ggdag, fixest, Synth, synthdid, gsynth, quadprog, sandwich, strucchange; **Python:** statsmodels, cvxpy, dbt, DuckDB, Streamlit; offline PWA | [app](https://batestguy.github.io/causal-presidents-regime-Naija/) · [demo](https://cdn.jsdelivr.net/gh/batestguy/causal-presidents-regime-Naija@main/docs/demo/demo.mp4) · [repo](https://github.com/batestguy/causal-presidents-regime-Naija) |
| Curb Cut: Nigerian disability data<br>📍 **Nigeria** | **Replaces a borrowed figure with a measured one:** 3.0% of adults disabled, not the assumed 15%. Households with a severely disabled member are 11.7 points more likely to be poor than comparable ones (95% CI 6.1–17.2; pre-registered association). 37 accessible state pages. | Python, **DoubleML, pyfixest**, R (survey, sae, spdep, **sensemakr**), dbt, DuckDB, FastAPI, uv, Playwright + axe, PyPI | [site](https://batestguy.github.io/curb-cut/) · [walkthrough](https://batestguy.github.io/curb-cut/walkthrough.html) · [PyPI](https://pypi.org/project/disability-access-charts/) · [DOI](https://doi.org/10.5281/zenodo.24050358) · [repo](https://github.com/batestguy/curb-cut) |
| studydesignflow: study flow diagrams<br>📍 **Nigeria** | **Shows where two reviewers disagreed, not just what was left.** Draws study-flow diagrams, checks its own counts and describes each one for screen readers. Free no-code builder. Paper prepared; not on CRAN yet. | R, ggplot2, testthat, roxygen2, pkgdown, Shiny, Shinylive (WebAssembly) | [no-code builder](https://batestguy.github.io/studydesignflow/builder/) · [site](https://batestguy.github.io/studydesignflow/) · [walkthrough](https://cdn.jsdelivr.net/gh/batestguy/studydesignflow@main/web/media/studydesignflow-walkthrough.mp4) · [DOI](https://doi.org/10.5281/zenodo.25059599) · [repo](https://github.com/batestguy/studydesignflow) |
| Food insecurity in every LGA<br>📍 **Nigeria** | **Severe food insecurity estimated for all 774 LGAs.** 115 are above 50% (95% interval 101–130). Tested by hiding whole regions and predicting them. | R, R-INLA (BYM2), sf, spdep, survey, Python, LaTeX | [paper](https://github.com/batestguy/food-insecurity-nigeria/blob/main/paper.pdf) · [repo](https://github.com/batestguy/food-insecurity-nigeria) |
| NaijaDrugWatch: medicine prices vs licences<br>📍 **Nigeria** | **Are medicines on sale still licensed?** Matched 559 of 2,800 pharmacy prices to NAFDAC records; 154 sit on licences that are not active. Citable dataset, with all 7,629 figures re-checked at every build. | Python, SQL, PostgreSQL, pgvector, pg_trgm, FastEmbed, Playwright, GitHub Actions | [site](https://batestguy.github.io/NaijaDrugWatch/) · [walkthrough](https://cdn.jsdelivr.net/gh/batestguy/NaijaDrugWatch@main/docs/media/naijadrugwatch-walkthrough.mp4) · [DOI](https://doi.org/10.5281/zenodo.24356426) · [repo](https://github.com/batestguy/NaijaDrugWatch) |
| RoadSense: satellites vs road spending<br>📍 **Nigeria** | **Can free satellites track road spending? An honest no.** 850 federal highway corridors scored 0.39 (95% CI 0.32–0.47) against a bar of 0.60 set beforehand. Also exposed a data leak that could have passed for success. | Python, Sentinel-2, Digital Earth Africa STAC, rasterio, DuckDB, SciPy, GitHub Actions, Hugging Face | [report](https://batestguy.github.io/roadsense-nigeria/publish/) · [1-min video](https://cdn.jsdelivr.net/gh/batestguy/batestguy@main/media/roadsense-demo.mp4) · [paper](https://doi.org/10.5281/zenodo.24081356) · [dataset](https://huggingface.co/datasets/JBZABC/roadsense-nigeria) · [repo](https://github.com/batestguy/roadsense-nigeria) |
| Saurara: Hausa speech to English text<br>📍 **Nigeria** | **Record a Hausa interview, correct it by ear, hand in English.** Speech model runs inside the phone, no internet needed for the first draft. 34.5% of words were wrong in that draft (95% CI 30.3–39.1), so people check every part. Trial 1.3. | **sherpa-onnx, Omnilingual, Capacitor, Cloudflare D1** (only here); Cloudflare Workers, Kotlin, JavaScript, ONNX Runtime, LangGraph, DeepSeek, Hugging Face | [Android APK (406 MB)](https://github.com/batestguy/saurara-transcription-app/releases/download/v1.3.0/Saurara-1.3-arm64.apk) · [demo](https://cdn.jsdelivr.net/gh/batestguy/batestguy@main/media/saurara-demo.mp4) · [repo](https://github.com/batestguy/saurara-transcription-app) |
| Can volunteered maps guide farmland protection?<br>📍 **Nigeria** | **A warning for planners:** OpenStreetMap farmland follows mapped roads, not farms (rank correlation 0.05). Protecting 20% of land by it saves 22% of cropland; satellites save 41%. Journal submission, December 2026. | R, R-INLA, sf, terra, spdep, Python, osmium, Quarto | [walkthrough](https://cdn.jsdelivr.net/gh/batestguy/urban-agriculture-nigeria-spatial@master/urbanag-walkthrough.mp4) · [paper source](https://github.com/batestguy/urban-agriculture-nigeria-spatial/blob/master/manuscript/manuscript.qmd) · [repo](https://github.com/batestguy/urban-agriculture-nigeria-spatial) |
| Crude Blend Optimizer<br>📍 **Nigeria** | **Within $0.005 a barrel of the exact answer.** Machine learning stands in for refinery yields (R² at least 0.982), a search finds the best crude mix, and 10,000 price scenarios show the risk. | Python, scikit-learn, SciPy (differential evolution, linear programming), marimo, Plotly, Docker | [site](https://batestguy.github.io/dangote-refinery-optimizer/) · [demo](https://cdn.jsdelivr.net/gh/batestguy/batestguy@main/media/crude-blend-demo.mp4) · [repo](https://github.com/batestguy/dangote-refinery-optimizer) |
| Price intelligence pipeline<br>📍 **Nigeria** | **From market news to a price decision.** Forecasts miss by 10.9%, against 13.8% for a simple guess; fine-tuned FinBERT reads news tone at 76.8%, up from 71.0%. Sales data are synthetic. | Python, XGBoost, FinBERT (Transformers), NLTK VADER, SciPy, Groq, Supabase, Streamlit, GitHub Actions | [dashboard](https://tobacco-price-intelligence.streamlit.app) · [demo](https://github.com/batestguy/tobacco-price-intelligence/blob/main/docs/screenshots/demo.gif) · [repo](https://github.com/batestguy/tobacco-price-intelligence) |
| Naija 2027 election simulator<br>📍 **Nigeria** | **Votes alone do not win Nigeria.** Test the 25%-in-24-states rule: move swing, turnout and party mergers, and see which state decides it. Not a forecast. | Power BI (PBIP/PBIR), DAX, Python, Shapely, TopoJSON | [demo](https://cdn.jsdelivr.net/gh/batestguy/powerbi-naija-2027-elections-gap@main/docs/demo/naija_demo.mp4) · [repo](https://github.com/batestguy/powerbi-naija-2027-elections-gap) |
| Nigerian Port Operations Sentinel<br>📍 **Nigeria** | **Apapa shipping lists in, a checked morning briefing out.** Daily, weekly and monthly reports from Excel, where no PDF leaves without a reviewer's approval. | Excel VBA, Power Query (M), PowerShell, Python | [demo](https://cdn.jsdelivr.net/gh/batestguy/Nigerian-Pilgrimage-Port-Operations@main/DemoVideo/Apapa-Walkthrough.mp4) · [repo](https://github.com/batestguy/Nigerian-Pilgrimage-Port-Operations) |
| Dandali: health and project dashboard<br>📍 **Nigeria** | **51,022 health facilities on one live map**, with an offline fallback. Upload an Excel workbook and it becomes charts and a project tracker, with nothing to install. | JavaScript, Leaflet, Chart.js, SheetJS, ArcGIS REST (GRID3) | [live demo](https://batestguy.github.io/HealthMgtDashboard/) · [walkthrough](https://cdn.jsdelivr.net/gh/batestguy/HealthMgtDashboard@main/docs/media/dandali-walkthrough.mp4) · [repo](https://github.com/batestguy/HealthMgtDashboard) |
| Fieldmargin: crop margin planner<br>📍 **Nigeria** | **Will this crop pay?** Farmers enter costs, yields and bag sizes and see the margin. Installs on a phone and keeps working offline. | React, TypeScript, Vite, PWA service worker, Python, Cloudflare Pages | [app](https://crop-value-predictor.pages.dev/) · [demo](https://cdn.jsdelivr.net/gh/batestguy/crop-value-predictor@main/docs/media/demo-walkthrough.mp4) · [repo](https://github.com/batestguy/crop-value-predictor) |
| Nigeria Equity Atlas<br>📍 **Nigeria** | **Poverty, conflict and climate on one map.** Multidimensional poverty for 36 states and the FCT, with a trend over four survey rounds. | Tableau, Tableau Hyper API, Python, Shapely, SciPy | [demo](https://cdn.jsdelivr.net/gh/batestguy/NigeriaEquityAtlas-Tableau@master/docs/demo/atlas_demo.mp4) · [repo](https://github.com/batestguy/NigeriaEquityAtlas-Tableau) |
| Bayesian World Cup | **22 World Cups, 50,000 simulated tournaments.** Teams with little history borrow strength from the rest, and you can ask "what if?" with causal `do()` scenarios. | Python, PyMC, NumPyro, ArviZ, NetworkX, Gradio | [app](https://bayesian-world-cup-prediction.onrender.com) · [repo](https://github.com/batestguy/soccer-eurovsSA) |
| Sol Searching<br>📍 **Nigeria** | **Who in Kaduna should buy solar first?** 50 checked businesses ranked as sales leads, each with payback time and risk. | Python, Streamlit, Folium, Plotly, OpenStreetMap | [app](https://kaduna-solar-lead-ge-y3wljh2pqvkadljhlytgkg.streamlit.app) · [walkthrough](https://cdn.jsdelivr.net/gh/batestguy/kaduna-solar-lead-gen@main/docs/demo/sol_searching_walkthrough.mp4) · [repo](https://github.com/batestguy/kaduna-solar-lead-gen) |

#### Education and honours

- 🎓 **PhD Statistics, ATBU (2026–present):** in progress; hybrid Bayesian deep learning for spatio-temporal risk forecasting
- 🥇 **MSc Statistics, ATBU (2024):** **Best in class** (top 1%)
- 🥈 **BSc Statistics, University of Maiduguri (2013):** **2nd best in class** (top 2%)
- 🏅 **MTN Foundation Scholarship (2009–2012)**, plus a place on the **Dean's List** every year from 2009 to 2012
- 📜 **Commendation letter** from my university (2021)
- 🏛️ **CISON / NANS** — **Registered Statistician**, member ID 20260732, joined September 2026

#### More apps and tools

- [Academic Planning Portal](https://github.com/batestguy/atbu-proflist-nuc-updates): a desktop app that manages 223 professor records and exports them in the regulator's format. Python, Flet and SQLite.

#### Research

7 peer-reviewed papers in health and applied statistics, 5 citations.

[Google Scholar](https://scholar.google.com/citations?user=oKaejtMAAAAJ) · [ORCID](https://orcid.org/0009-0002-3302-9558) · [Zenodo](https://zenodo.org/search?q=%28creators.orcid%3A%220009-0002-3302-9558%22%20OR%20creators.name%3A%22Zachary%2C%20Jerry%20Bannister%22%20OR%20%22Jerry%20Bannister%20Zachary%22%29)

**Additional reproducible research pipelines** (raw data to manuscript tables and figures):
- [Bayesian change-points in Nigerian rainfall](https://github.com/batestguy/Bayesian-Change-Point-Detection-in-Nigerian-Rainfall-Patterns-A-Hierarchical-Analysis-Climate-Zones): a hierarchical model of 74 years of rainfall at 9 stations in 3 climate zones; LOO cross-validation rejects the no-change model in every zone. Python and PyMC; manuscript in preparation.
- [Avian influenza in Nigeria, systematic review](https://github.com/batestguy/avian-influenza-nigeria-systematic-review): PRISMA 2020 screening of 2,157 records from six databases down to 113 included studies.
- [Anti-trypanosomal plant extracts](https://github.com/batestguy/comparative-anti-trypanosomal-activity-azadirachta-indica-moringa-oleifera): parses a messy Excel workbook into tidy data and runs block-level non-parametric tests with Holm adjustment through to a Word report. R and Quarto.
- [Non-O157 *E. coli* in fermented milk](https://github.com/batestguy/nono-analysis): prevalence with 95% CIs, ANOVA and antibiotic-susceptibility profiles for 200 isolates.

#### Toolbox

**Work with most**

- **Languages:** Python, R, SQL
- **Statistics:** PyMC, ArviZ, R-INLA, sf, spdep, survey, fixest, SciPy
- **Machine learning:** scikit-learn, XGBoost, LightGBM
- **Data and automation:** DuckDB, dbt, PostgreSQL, SQLite, Git, GitHub Actions, pytest
- **Apps and reports:** Streamlit, Quarto, Plotly, ggplot2, Playwright + axe

**Have also built with**

- **Languages:** TypeScript/JavaScript, Kotlin, Excel VBA, Power Query, PowerShell
- **Causal inference:** dagitty, ggdag, DoubleML, pyfixest, sensemakr, Synth, synthdid, gsynth
- **Language models and speech:** LangChain, LangGraph, FAISS, pgvector, Hugging Face Transformers, ONNX Runtime, RapidOCR, sherpa-onnx, DeepSeek, Gemini
- **MLOps and cloud:** MLflow, DVC, Databricks, Evidently, Docker, FastAPI, Pydantic, uv, Cloudflare (Pages, Workers, Durable Objects, D1), Supabase, Render, Hugging Face Hub
- **Interfaces:** R Shiny, React, Leaflet, Gradio, Jetpack Compose, Capacitor, Tableau, Power BI

#### Off the clock

♟️ Chess, peak 2000+ in rapid on [Chess.com](https://www.chess.com/member/BayesianRules), as **BayesianRules**.

#### Contact

[batesthommie@gmail.com](mailto:batesthommie@gmail.com) · [Blog](https://batestguy.github.io/QuartoWebsite-blog-others/)

#### Support my work

Every tool here is free, and I build them in my own time. Your gift pays for the time, the data and the hosting behind the next one, so Nigeria gets more of them.

[![Fund the next tool: donate via Flutterwave](https://img.shields.io/badge/%E2%99%A5_Fund_the_next_tool-via_Flutterwave-0a7d8c?style=for-the-badge&labelColor=24292f)](https://flutterwave.com/donate/gmyzcbwwzafs)
