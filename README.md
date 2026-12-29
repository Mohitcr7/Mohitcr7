# Mohit Chauhan

AI/ML engineer. I build agent systems and ML models that hold up in production: leakage-safe validation, grounded generation, and a human approval gate in front of anything that acts.

Senior AI Trainer at Mercor & Micro1 (frontier-LLM evaluation). Bachelors, IIT Roorkee, 2026. Based in Mumbai, open to AI/ML Engineer roles, on-site or remote.

[Portfolio](https://mohitcr7.github.io/) · [LinkedIn](https://www.linkedin.com/in/mohit-chauhan-ab5396365) · c_manil@ar.iitr.ac.in

## Selected work

| Project | What it does | Proof it works | Stack |
|---|---|---|---|
| [job-hunt-ai](https://github.com/Mohitcr7/job-hunt-ai) | Five LangGraph agents scrape, match, tailor and review job applications. The final click stays human. | 343 postings → 8 LLM calls per run (98% fewer fit-scoring calls). Guardrail strips fabricated experience before anything reaches an ATS. 7 test modules, CI green. | Bedrock AgentCore, Claude, LangGraph, FAISS, FastAPI, Docker |
| [Credit-Risk-Underwriting-Engine](https://github.com/Mohitcr7/Credit-Risk-Underwriting-Engine) | Probability-of-default model, profit-optimal approval policy and ECOA reason codes on 1.35M LendingClub loans. | Honest out-of-time AUC 0.718 behind a 28-column origination firewall (the leaky baseline scores 0.95+). Profit sweep approves ~93%. MCP server exposes scoring and guarded text2sql as tools. | LightGBM, PySpark, Databricks, SHAP, MLflow, FastAPI |
| [Founder Intelligence Agent](https://github.com/Mohitcr7/founder-intelligence-agent) | Institutional-memory agent over a deliberately contradictory 18-document corpus. Refuses to launder an unratified deviation into "policy". | Claims classified FACT / INFERENCE / HYPOTHESIS / DECISION. Six contradiction detectors. Hash-chained audit log. Tools capability-scoped behind an approval gateway whose credential the agent never holds. 10+ test modules. | Anthropic, OpenAI, BM25 + embeddings, FastAPI |
| [linkedin-growth-strategist-ai](https://github.com/Mohitcr7/linkedin-growth-strategist-ai) | Ten agents research, write, find audiences and draft outreach. Nothing outbound runs without sign-off. | Provider router (Gemini ↔ Nemotron) survived a live outage with zero failures. 21 async endpoints. 35 offline tests in 0.7 s. | LangGraph, FastAPI, PostgreSQL, ChromaDB, Celery, Docker Compose |
| [CalTrack AI](https://github.com/Mohitcr7/caltrack-ai) | Conversational meal logger: text or photo in, structured log out. | Corrections replace rather than append. Daily totals are a SQL `SUM()`, never model arithmetic. 15/15 evals, 6/6 failover tests. | Claude, Gemini failover, LangGraph, FastAPI, SQLite, WhatsApp Cloud API |
| [Satellite-based-Flood-Prediction-Model](https://github.com/Mohitcr7/Satellite-based-Flood-Prediction-Model) | Flood occurrence and severity from Sentinel-1 SAR and 30 m DEM. | Spatial CV with per-fold PCA/SMOTE exposed 0.14 ROC-AUC of hidden optimism. Two-stage hierarchical XGBoost. Automated Earth Engine labelling. | XGBoost, Google Earth Engine, MLflow, Folium |

Also: [Satellite-based-property-evaluation](https://github.com/Mohitcr7/Satellite-based-property-evaluation) (Sentinel-2 plus 15K geospatial features, Optuna-tuned XGBoost, R² 0.914 across 10K+ properties), [AI_tutor_IIT-JEE](https://github.com/Mohitcr7/AI_tutor_IIT-JEE) (concept-aware RAG over 2K verified PYQs and a 657-concept graph, three LLM calls collapsed to one), [campayn-multimodal-ai-assistant](https://github.com/Mohitcr7/campayn-multimodal-ai-assistant) (7-node LangGraph DAG over 56K creator profiles, ~60% latency cut, shipped on Kubernetes).

## How I work

- **Metrics I would defend in a model-risk review.** Out-of-time splits, spatial CV, origination-time whitelists. A real 0.718 AUC beats a leaked 0.95.
- **Agents act only through gates.** Approval gateways hold credentials the agent never sees. Audit logs are hash-chained. Tools are capability-scoped.
- **Grounded before generated.** Retrieval first, schema-validated outputs, self-correction loops, eval harnesses committed to the repo.
- **Failover is a feature.** Every system routes across providers. The outage numbers above came from real incidents, not simulations.
- **Tests and CI on anything that ships.** Pytest suites, GitHub Actions, Dockerfiles, reproducible evals.

## Experience

| When | Role | What |
|---|---|---|
| 2025 – present | **Senior AI Trainer**, Mercor & Micro1 | Rubric-based evaluation, fact-checking and grounding of frontier-LLM outputs |
| Jul – Dec 2025 | **AI/ML Engineer Intern**, Campayn.in, Noida | Multimodal agentic assistant on Kubernetes: 3-tier LLM failover, Redis intent cache, LangSmith tracing |
| Jan – Jun 2025 | **Data Science Intern**, Unbound Studio, Nashik | Flood prediction from SAR and DEM; leakage-safe spatial cross-validation |
| Oct 2024 – Jan 2025 | **AI Engineer Intern**, Eazeplace, IIT Roorkee | RAG over 15K profiles; cross-encoder re-ranking lifted personalization 35%, streaming cut perceived latency 25% |

## Stack

**Agents and LLM** — LangGraph · LangChain · Amazon Bedrock AgentCore · MCP · LangSmith · Claude · Gemini · RAGAS  
**Retrieval** — FAISS · ChromaDB · hybrid BM25 + dense · cross-encoder re-ranking  
**ML** — LightGBM · XGBoost · PyTorch · scikit-learn · SHAP · Optuna · MLflow  
**Data and serving** — PySpark · Databricks / Unity Catalog · DuckDB · PostgreSQL · FastAPI · Docker · Kubernetes · GitHub Actions  
**Geospatial** — Google Earth Engine · Sentinel-1/2 · GeoPandas · PyQGIS
