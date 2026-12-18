<div align="center">

<img src="assets/banner.png" alt="Joseph Bidias, Quantitative Research and AI Governance" width="100%" />

<br/>

[![Portfolio](https://img.shields.io/badge/Live_Portfolio-the7thsenselab.vercel.app-5DA9E9?style=for-the-badge)](https://the7thsenselab.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-eaglepython-161B26?style=for-the-badge&logo=github&logoColor=white)](https://github.com/eaglepython)

![AI2030](https://img.shields.io/badge/AI2030-Global_Fellow-7D3C98?style=flat-square)
![MScFE](https://img.shields.io/badge/MScFE-WorldQuant-1A3A5C?style=flat-square)
![PhD](https://img.shields.io/badge/PhD-Integrative_Medicine-512E5F?style=flat-square)
![Citation](https://img.shields.io/badge/Research-cited_in_U.S._Congressional_oversight-0E6B5E?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-2E7D32?style=flat-square)

**I build and study systems where a wrong answer reaches a real person.**
Quantitative risk, econometrics, and AI governance. Rigorous methods, honest reporting, and results you can reproduce.

</div>

---

## Flagships, working software

Not demos. Real systems you can clone, run, and read.

### FDE AI Engineering Portfolio
*The engineering behind reliable LLM agents*

Six projects on what it takes to make an LLM's answer reliable enough to deploy, and to prove it: an evaluation harness with a pluggable judge (tests, CI, Docker, a CLI, and a dashboard), a retrieval lab, an observable tool-using agent, a CI regression gate, a data-quality studio, and a healthcare domain transfer. Built on real public data (FinQA, PubMedQA), every result runs offline and reproducibly, with honest baselines reported as such. Covers finance and healthcare, my two focus domains.

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![RAG](https://img.shields.io/badge/-RAG_&_retrieval-1A5276?style=flat-square)
![LLM eval](https://img.shields.io/badge/-LLM--as--judge-566573?style=flat-square)
![pytest](https://img.shields.io/badge/-pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

[**All six projects**](https://the7thsenselab.vercel.app/fde.html) · [**Code**](https://github.com/eaglepython/fde-ai-portfolio)

<table>
<tr>
<td width="50%" valign="top">

### QuantRisk
*Fixed-income and credit-risk analytics platform*

A daily risk pipeline that turns a bond and credit portfolio into the numbers a risk desk acts on: valuations and key-rate durations, Value-at-Risk and Expected Shortfall, a named-scenario stress engine, and a credit PD model with macro stress. Roughly **4,800 lines of Python** with **37 passing tests**, an HTML report, and a live Streamlit dashboard. Runs on sample data, or real FRED Treasury curves when configured.

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/-SQLAlchemy-566573?style=flat-square)
![Streamlit](https://img.shields.io/badge/-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/-Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)

[**Live dashboard**](https://quantrisk-xck8k3qxmovw9fr7mgpbgn.streamlit.app/) · [**Code**](https://github.com/eaglepython/quantrisk) · [**Showcase**](https://quantrisk1.netlify.app/)

</td>
<td width="50%" valign="top">

### Regime-Aware Pairs Trader
*Master's capstone, Financial Engineering*

Does pausing a pairs trade during high-volatility regimes improve risk-adjusted performance? A Markov-Switching regime filter tested on the XLE/XOP energy ETF pair across the 2018 oil selloff and the COVID-19 crash, with cointegration tests, VaR backtests, and a stress analysis. I reported it straight: the pair was not cointegrated and neither strategy was profitable, but the filter cut the maximum drawdown and sat out the crash. **An honest null result.**

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![statsmodels](https://img.shields.io/badge/-statsmodels-1A5276?style=flat-square)
![Markov](https://img.shields.io/badge/-Markov--Switching-566573?style=flat-square)

[**Repository and figures**](https://github.com/eaglepython/Regime-aware-pairs-trader)

</td>
</tr>
</table>

---

## How I work

| Rigorous methods | Honest reporting | Reproducible |
|---|---|---|
| Econometrics, statistical tests, and validation. I check whether the assumption holds before I trust the result. | I report results even when they are null or inconvenient. A clean negative finding beats a dressed-up one. | Tests, documentation, and code someone else can run. If it cannot be rerun, it is an anecdote, not a result. |

---

## Quantitative finance

| Project | What it is | |
|---|---|---|
| **Quant AI/ML Portfolio** | Econometrics, option pricing, ensemble signals, and related research. Backtested and educational. | [Repository](https://github.com/eaglepython/quant_ai_ml_portfolio) |

---

## Machine learning and GenAI

An end-to-end suite of sixteen runnable ML and GenAI projects, each its own app built around real models and standard datasets. Streamlit and FastAPI front ends; reference implementations, not production deployments.

| Project | What it is | |
|---|---|---|
| **Traditional ML (11 projects)** | Credit-risk scoring and CECL modeling, fraud detection, stock and energy forecasting, customer churn, supply-chain optimization, recommenders, computer vision, and NLP, each a standalone Streamlit or FastAPI app. | [Repository](https://github.com/eaglepython/Gen_AI-Portofolio/tree/main/ML_EndToEnd_Projects/traditional_ml) |
| **Generative AI (5 projects)** | Code generation, AI content creation, document intelligence, a conversational assistant with intent recognition and entity extraction, and drug-discovery screening, built on open transformer models. | [Repository](https://github.com/eaglepython/Gen_AI-Portofolio/tree/main/ML_EndToEnd_Projects/gen_ai) |

---

## Full-stack and web engineering

| Project | What it is | |
|---|---|---|
| **Bidias E-Commerce Platform** | A MERN-stack storefront: product catalog, user accounts, Stripe payments, and an admin area (React, Node.js, MongoDB, TypeScript). | [Repository](https://github.com/eaglepython/Bidias-E-Com-FullStack-App) |
| **Nexus Weather Intelligence** | A React weather app with geolocation, dynamic theming, and OpenWeatherMap forecasts (React, Vite, CSS). | [Repository](https://github.com/eaglepython/Nexus) |
| **Interactive JavaScript Portfolio** | A vanilla-JavaScript site on the DOM and Canvas APIs, with animated effects and keyboard navigation, no framework. | [Repository](https://github.com/eaglepython/JavaScript-DOM-Portfolio) |

---

## AI governance and policy

Browser prototypes that explore practical problems in AI oversight. Each runs on sample or simulated data and is labeled that way on purpose. None is deployed in an agency or company.

| Project | What it explores | |
|---|---|---|
| **Healthcare LLM Governance Toolkit** | A weighted risk questionnaire for healthcare AI and a mock oversight dashboard | [Code](https://github.com/eaglepython/healthcare-llm-governance-toolkit) · [Demo](https://eaglepython.github.io/healthcare-llm-governance-toolkit) |
| **Multi-LLM Orchestration Platform** | Routing requests across providers to reduce single-vendor dependence | [Code](https://github.com/eaglepython/multi-llm-orchestration-platform) · [Demo](https://eaglepython.github.io/multi-llm-orchestration-platform/) |
| **AI Ethics Monitoring Dashboard** | Which bias and fairness measures an oversight team needs on one screen | [Code](https://github.com/eaglepython/ai-ethics-monitoring-dashboard) · [Demo](https://eaglepython.github.io/ai-ethics-monitoring-dashboard) |
| **Policy Analysis Dashboard** | Market concentration (HHI) and cost analysis from an uploaded CSV | [Code](https://github.com/eaglepython/policy-analysis-dashboard) |

---

## Toolkit

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![R](https://img.shields.io/badge/-R-276DC3?style=flat-square&logo=r&logoColor=white)
![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/-Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## About

I am a quantitative researcher and AI governance specialist. Over more than ten years I have put machine learning and risk systems into public health programs at Texas Health and Human Services, county services at Marin County, clinical research at the University of Florida, and production at Verizon and Apple. Across all of it, the hard question is rarely the model. It is who checks it, what gets measured, and what happens when a check fails.

<div align="center">

**[the7thsenselab.vercel.app](https://the7thsenselab.vercel.app/)**  ·  **[github.com/eaglepython](https://github.com/eaglepython)**

<sub>Released under the MIT License. Prototypes run on sample or simulated data; nothing here is investment advice.</sub>

</div>
