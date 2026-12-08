# Hi, I'm Redouane Maamri 👋

**Final-year engineering student in Data & AI at EMSI Casablanca.** I build data pipelines and AI assistants that run locally, and I measure whether they actually work.

🎯 **Looking for a 4–6 month PFE internship (end-of-studies) in Data Engineering or AI, starting February 2027.**

📬 maamriredouane9@gmail.com · [LinkedIn](https://www.linkedin.com/in/redouane-maamri-487895292/) · Instagram: [@__redouane1__](https://www.instagram.com/__redouane1__/) (educational Data & AI content)

---

## ⭐ Featured projects

### [DocuMind AI](https://github.com/Redouane-Maamri/Application-de-recherche-documentaire): a local document assistant that checks its own answers
Ask questions about your PDFs and get answers with the exact file and page. Runs 100% locally (Ollama), and no document ever leaves the machine.
- **Verified answers:** every sentence is checked against the passage it cites (semantic similarity, plus every number and date must appear in the source)
- **Measured on 30 reference questions:** 92–96% correct answers, 0% false refusals, 100% correct "not in the documents" on out-of-scope questions, citation accuracy 16% → 64–76%
- Prompt-injection filter (4/4 hidden instructions resisted), document-type classifier, audit log
- `Python` `Ollama` `qwen2.5` `ChromaDB` `Streamlit` `scikit-learn` `Docker` `GitHub Actions CI` `pytest`, built as a 2-person team

### [Multi-Agent Learning Assistant](https://github.com/Redouane-Maamri/multi-agent-communication-assistant-main)
RAG assistant where four specialised agents (retrieval, explanation, summary, validation) work together on course documents, with local LLMs.
`Python` `RAG` `local LLMs` `vector embeddings`

### [News Data Pipeline](https://github.com/Redouane-Maamri/Pipeline-de-donn-es-scraping-ETL-avec-PostgreSQL-et-visualisation-via-Metabase): scraping → ETL → dashboards
Daily Airflow pipeline that scrapes Moroccan news, cleans it through a **Medallion architecture (Bronze / Silver / Gold)**, loads it into PostgreSQL and serves dashboards in Metabase.
`Airflow` `BeautifulSoup` `Pandas` `PostgreSQL` `Metabase` `Docker Compose`

### [EnergyPulse](https://github.com/Redouane-Maamri/EnergyPulse): energy consumption anomaly detection
PySpark pipeline on the London Smart Meter dataset, with one Isolation Forest model per household and an interactive Streamlit dashboard.
`PySpark` `scikit-learn` `Isolation Forest` `Streamlit` `Plotly`

### [RetailIQ AI](https://github.com/Redouane-Maamri/RetailIQ-AI): retail analytics platform
Upload a sales dataset; it is validated, cleaned and loaded into PostgreSQL, then explored in an interactive dashboard (KPIs, products, customers, geography).
`Python` `Pandas` `PostgreSQL` `SQLAlchemy` `Streamlit` `Plotly`

---

## 🧰 Tech stack

**Data engineering:** Python · SQL · Pandas · PySpark · Airflow · PostgreSQL · ETL / Medallion architecture
**AI / ML:** scikit-learn · RAG · LangChain · OpenAI API · Ollama (local LLMs) · ChromaDB · embeddings
**Visualisation:** Streamlit · Plotly · Power BI · Metabase
**Engineering:** Docker · Git / GitHub · GitHub Actions CI · pytest · Linux

## 🎥 Beyond code

I create educational Data & AI content on Instagram and mentor students on their projects. Explaining technical work simply is part of how I learn.
