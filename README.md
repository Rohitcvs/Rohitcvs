## Hi, I'm Rohit Chintakindi 👋

I finished my M.S. in Computer Science at Arizona State University in December 2026, and I'm open to full-time Data Engineer, AI Engineer, Data Scientist and Data Analyst roles (U.S. citizen, open to relocating).
I build data pipelines that check their own work (Airflow, Spark, dbt, Snowflake, Databricks) and AI agents that are tested and grounded in real numbers (LangGraph, MCP).

**LinkedIn:** [rohit-chintakindi](https://www.linkedin.com/in/rohit-chintakindi/)

### Featured projects

**[MLB Statcast Data Platform](https://github.com/Rohitcvs/mlb-statcast-platform)**: Every pitch of two MLB seasons (1.4M+) through Bronze/Silver/Gold layers, orchestrated by Airflow with retries and backfills, reconciled game by game against the source (0 of 4,859 games differ). dbt computes sabermetrics validated against Baseball Savant, data contracts and freshness checks guard every layer, and an Apache Iceberg lakehouse runs on AWS (S3, Glue, Athena) built with Terraform. Kafka + Spark Structured Streaming replays games with exactly-once results.

**[Investment-Agent](https://github.com/Rohitcvs/Investment-Agent)**: Multi-agent stock analysis with LangGraph. Agents research a company and write a Buy/Hold/Sell report that a person approves before it's saved. It remembers each customer's approved reports (RAG with a Chroma vector database) and recalls related ones before writing. Includes a client portfolio review (concentration, diversification and VaR against the client's risk tolerance, with grounded plain-English summaries), an MCP server so AI assistants can use it safely, market-risk analytics, guardrails, an evaluation gate and 251 tests in CI.

**[Chicago Crash Pipeline](https://github.com/Rohitcvs/Chicago-Crash-Pipeline)**: Go and Python microservices load 100K Chicago crash records through RabbitMQ into a Bronze/Silver/Gold lakehouse on S3-compatible storage. Silver is a Delta Lake table updated with MERGE, so amended crashes are updated in place instead of duplicated, with time travel to any past version. Includes write-audit-publish quality gates, Airflow scheduling, and an injury-risk model promoted through an MLflow registry gate.

**[SoccerMon Athlete Monitoring](https://github.com/Rohitcvs/soccermon-athlete-monitoring)**: Sports-science analysis of two seasons of training load, wellness and injury data for 50 elite women's soccer players (36,550 player-days). Workload metrics (ACWR, monotony, strain) validated against published values (ACWR r = 0.997), injury risk modeled with GEE logistic regression and sensitivity checks, and a Streamlit dashboard with coach and athlete views.

**[Airbnb Snowflake data pipeline](https://github.com/Rohitcvs/Airbnb_Snowflake_DBT_Data_Engineer_Project)**: An automated Snowflake pipeline. Snowpipe loads new files, a Stream and Task pick up only the new rows, and a Snowpark check quarantines bad ones with a reason (5 of 5 planted bad rows caught). dbt builds Bronze/Silver/Gold tables with late-row handling and SCD Type 2 history. Three roles limit access, and host names are masked from analysts.

**[Customer Shopping Analysis](https://github.com/Rohitcvs/customer-trends-data-analysis-SQL-Python-PowerBI)**: 3,900 retail purchases analyzed in SQL, Python and Excel, then rebuilt as dbt models on BigQuery with 22 tests. Results match across MySQL, Power BI and BigQuery (12 of 12). Dashboards in Power BI and [Tableau](https://public.tableau.com/app/profile/rohit.chintakindi/viz/CustomerShoppingDashboard_17982636644140/CustomerShoppingDashboard).

**[AdventureWorks Azure data engineering](https://github.com/Rohitcvs/Adventure-Works-Azure-Data-Engineering-Project)**: End-to-end Azure pipeline built with Data Factory, Data Lake, Databricks (PySpark), Synapse, and Power BI.

**[Student Score Predictor](https://github.com/Rohitcvs/mlproject)**: Tunes 7 regression models to predict student math scores (R² of about 0.88 on held-out data) and serves the best one through a Flask web form, with a GitHub Actions workflow that deploys to Azure.

### Tools I work with

- **Languages:** Python, SQL, Go, HTML
- **Data engineering:** Apache Airflow, Apache Spark (PySpark, Structured Streaming), Apache Kafka, RabbitMQ, dbt, Snowflake (Snowpipe, Streams, Tasks, Snowpark), BigQuery, Databricks, Apache Iceberg, Delta Lake (delta-rs), DuckDB, Parquet / PyArrow
- **Databases:** PostgreSQL, MySQL, MongoDB, SQLite
- **Data analysis and visualization:** pandas, NumPy, SciPy, statsmodels (GEE / logistic regression), Matplotlib, Seaborn, Plotly, Altair, Jupyter, Power BI, Tableau, Excel, Streamlit, Grafana
- **Machine learning and AI:** scikit-learn, XGBoost, CatBoost, MLflow, LangGraph, LangChain, OpenAI API, RAG, Chroma (vector database), MCP (Model Context Protocol)
- **Cloud and infrastructure:** AWS (S3, Glue, Athena, IAM), Azure (Data Factory, Data Lake Storage Gen2, Databricks, Synapse, Key Vault, App Service), Google Cloud (BigQuery), Terraform, Docker, S3-compatible object storage
- **Data quality and APIs:** data contracts, write-audit-publish, dbt tests, OpenLineage + Marquez, pytest, FastAPI, Flask
- **Engineering practices:** Git, GitHub Actions CI/CD, Claude Code, Dependabot, code review through pull requests
