## Hi, I'm Rohit Chintakindi 👋

I finished my M.S. in Computer Science at Arizona State University in December 2026, and I'm open to full-time Data Engineer, AI Engineer, Data Scientist and Data Analyst roles (U.S. citizen, open to relocating).
I build data pipelines that check their own work (Airflow, Spark, dbt, Snowflake, Databricks) and AI agents that are tested and grounded in real numbers (LangGraph, MCP).

**Portfolio:** [rohitcvs.github.io](https://rohitcvs.github.io) · **LinkedIn:** [rohit-chintakindi](https://www.linkedin.com/in/rohit-chintakindi/)

### Featured projects

**[MLB Statcast Data Platform](https://github.com/Rohitcvs/mlb-statcast-platform)**: Every pitch of two MLB seasons (1.4M+) through Bronze/Silver/Gold layers, orchestrated by Airflow with retries and backfills, reconciled game by game against the source (0 of 4,859 games differ). dbt computes sabermetrics validated against Baseball Savant, data contracts and freshness checks guard every layer, and an Apache Iceberg lakehouse runs on AWS (S3, Glue, Athena) built with Terraform. Kafka + Spark Structured Streaming replays games with exactly-once results.

**[Investment-Agent](https://github.com/Rohitcvs/Investment-Agent)**: Multi-agent stock analysis with LangGraph. Agents research a company and write a Buy/Hold/Sell report that a person approves before it's saved. It remembers each customer's approved reports (RAG with a Chroma vector database) and recalls related ones before writing. Includes a client portfolio review (concentration, diversification and VaR against the client's risk tolerance, with grounded plain-English summaries), an MCP server so AI assistants can use it safely, market-risk analytics, guardrails, an evaluation gate and 242 tests in CI.

**[Chicago Crash Pipeline](https://github.com/Rohitcvs/Chicago-Crash-Pipeline)**: Go and Python services load 100K Chicago crash records through RabbitMQ into a Bronze/Silver/Gold lakehouse on S3-compatible storage, with write-audit-publish quality gates, Airflow scheduling, and an injury-risk model promoted through an MLflow registry gate.

**[Airbnb Snowflake + dbt pipeline](https://github.com/Rohitcvs/Airbnb_Snowflake_DBT_Data_Engineer_Project)**: Bronze/Silver/Gold medallion pipeline in Snowflake with dbt, using incremental models, Jinja macros, and SCD Type 2 snapshots.

**[AdventureWorks Azure data engineering](https://github.com/Rohitcvs/Adventure-Works-Azure-Data-Engineering-Project)**: End-to-end Azure pipeline built with Data Factory, Data Lake, Databricks (PySpark), Synapse, and Power BI.

### Tools I work with

- **Languages:** Python, SQL, Go
- **Data engineering:** Apache Airflow, Apache Spark (PySpark, Structured Streaming), Apache Kafka, RabbitMQ, dbt, Snowflake, Databricks, Apache Iceberg, DuckDB, Parquet / PyArrow
- **Databases:** PostgreSQL, MySQL, MongoDB, SQLite
- **Data analysis and visualization:** pandas, NumPy, SciPy, Matplotlib, Seaborn, Plotly, Altair, Jupyter, Power BI, Excel, Streamlit, Grafana
- **Machine learning and AI:** scikit-learn, XGBoost, CatBoost, MLflow, LangGraph, LangChain, OpenAI API, RAG, Chroma (vector database), MCP (Model Context Protocol)
- **Cloud and infrastructure:** AWS (S3, Glue, Athena, IAM), Azure (Data Factory, Data Lake Storage Gen2, Databricks, Synapse, Key Vault, App Service), Terraform, Docker, S3-compatible object storage
- **Data quality and APIs:** data contracts, write-audit-publish, dbt tests, OpenLineage + Marquez, pytest, FastAPI, Flask
- **Engineering practices:** Git, GitHub Actions CI/CD, Dependabot, code review through pull requests
