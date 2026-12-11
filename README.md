<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=230&section=header&text=Data%20Engineering%20Essentials&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Roadmap%20%E2%80%A2%20Daily%20Logs%20%E2%80%A2%20Projects%20%E2%80%A2%20Certifications&descAlignY=60&descSize=18)

### 🚀 From Java backend engineer to data engineer, learning in public

![SQL](https://img.shields.io/badge/SQL-100_Days-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-100_Days-3776AB?style=for-the-badge&logo=python&logoColor=FFD43B)
![Data Modeling](https://img.shields.io/badge/Data_Modeling-30_Days-F59E0B?style=for-the-badge&logo=databricks&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-30_Days-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-30_Days-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Architecture](https://img.shields.io/badge/Data_Architecture-30_Days-8B5CF6?style=for-the-badge&logo=diagramsdotnet&logoColor=white)
![Security](https://img.shields.io/badge/Data_Security-30_Days-EF4444?style=for-the-badge&logo=letsencrypt&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Certifications-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)

![Status](https://img.shields.io/badge/status-in_progress-brightgreen?style=flat-square)
![Days Completed](https://img.shields.io/badge/days_completed-0%2F350-blue?style=flat-square)
![Commits](https://img.shields.io/badge/commit-every_day-orange?style=flat-square)

</div>

---

## 📖 About This Repo

This repository is my **public roadmap and learning journal** for becoming a strong **Data Engineer**. 🧠

I come from a **Java / Spring Boot backend** background, so I already know APIs, microservices and production systems. Now I'm adding the data side: **SQL, Python, modeling, transformation, big data, architecture and security**.

Each challenge has its own folder with daily notes, code, and mini projects. Everything gets committed. 💪

> 💡 **Rule #1:** Show up daily. Small consistent progress beats occasional marathons.

---

## 🗺️ The Big Picture

```mermaid
flowchart LR
    A["🧱 Foundations<br/>SQL + Python<br/>100 days each"]:::found --> B["📐 Data Modeling<br/>30 days"]:::model
    B --> C["🔧 dbt<br/>30 days"]:::dbt
    C --> D["⚡ PySpark<br/>30 days"]:::spark
    D --> E["🏛️ Data Architecture<br/>30 days"]:::arch
    E --> F["🔐 Data Security<br/>30 days"]:::sec
    F --> G["🎓 AWS Certs<br/>+ Capstone"]:::goal

    classDef found fill:#3b82f6,stroke:#1d4ed8,color:#fff,stroke-width:2px
    classDef model fill:#f59e0b,stroke:#b45309,color:#fff,stroke-width:2px
    classDef dbt fill:#ff694b,stroke:#c2410c,color:#fff,stroke-width:2px
    classDef spark fill:#e25a1c,stroke:#9a3412,color:#fff,stroke-width:2px
    classDef arch fill:#8b5cf6,stroke:#5b21b6,color:#fff,stroke-width:2px
    classDef sec fill:#ef4444,stroke:#991b1b,color:#fff,stroke-width:2px
    classDef goal fill:#10b981,stroke:#047857,color:#fff,stroke-width:3px
```

---

## 📅 Suggested Timeline

SQL and Python run **in parallel** (about 1 to 2 hours each per day). The 30-day tracks follow one after another.
Change the start date to your own.

```mermaid
gantt
    title 🗓️ Data Engineering Essentials: 350 Learning Days
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y
    section 🧱 Foundations
    100 Days of SQL            :sql, 2027-01-04, 100d
    100 Days of Python         :py, 2027-01-04, 100d
    section 📐 Modeling & Transform
    30 Days of Data Modeling   :dm, after sql, 30d
    30 Days of dbt             :dbt, after dm, 30d
    section ⚡ Big Data
    30 Days of PySpark         :spark, after dbt, 30d
    section 🏛️ Design & Protect
    30 Days of Data Architecture :arch, after spark, 30d
    30 Days of Data Security   :sec, after arch, 30d
    section 🎓 Certifications
    AWS Data Engineer Associate :crit, cert, after sec, 45d
```

---

## 📊 Progress Tracker

Update this table as you go. Replace the squares as you complete days: 🟩 done, ⬜ todo.

| Challenge | Days | Progress | Status |
|---|:---:|---|:---:|
| 🗃️ [SQL](./01-sql-100-days) | 0 / 100 | ⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜ 0% | 🔜 |
| 🐍 [Python](./02-python-100-days) | 0 / 100 | ⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜ 0% | 🔜 |
| 📐 [Data Modeling](./03-data-modeling-30-days) | 0 / 30 | ⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜ 0% | 🔜 |
| 🔧 [dbt](./04-dbt-30-days) | 0 / 30 | ⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜ 0% | 🔜 |
| ⚡ [PySpark](./05-pyspark-30-days) | 0 / 30 | ⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜ 0% | 🔜 |
| 🏛️ [Data Architecture](./06-data-architecture-30-days) | 0 / 30 | ⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜ 0% | 🔜 |
| 🔐 [Data Security](./07-data-security-30-days) | 0 / 30 | ⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜ 0% | 🔜 |
| ☁️ [AWS Certifications](./08-aws-certifications) | 0 / 3 | ⬜⬜⬜ | 🔜 |

**Legend:** 🔜 Not started · 🚧 In progress · ✅ Completed

---

## 🏗️ What I'm Working Toward

A modern data platform, end to end. Every challenge maps to a piece of this picture:

```mermaid
flowchart LR
    subgraph SRC["📥 Sources"]
        S1["🗄️ Databases"]
        S2["🌐 REST APIs"]
        S3["📄 Files / CSV"]
        S4["📡 Events / Streams"]
    end

    subgraph ING["🚚 Ingestion"]
        I1["🐍 Python"]
        I2["🔄 CDC / Kafka"]
    end

    subgraph LAKE["🪣 Data Lake on S3"]
        L1["🥉 Bronze<br/>raw"]
        L2["🥈 Silver<br/>cleaned"]
        L3["🥇 Gold<br/>business-ready"]
        L1 --> L2 --> L3
    end

    subgraph TRN["⚙️ Transformation"]
        T1["⚡ PySpark"]
        T2["🔧 dbt"]
    end

    subgraph SERVE["📊 Serving"]
        V1["🏢 Warehouse<br/>Redshift / Snowflake"]
        V2["📈 BI Dashboards"]
        V3["🤖 ML / Analytics"]
    end

    SRC --> ING --> L1
    L1 -.-> T1 -.-> L2
    L2 -.-> T2 -.-> L3
    L3 --> V1 --> V2
    L3 --> V3

    ORCH["🎼 Orchestration: Airflow"]:::orch
    SECU["🔐 Security & Governance: IAM · KMS · Lake Formation · Lineage"]:::sec
    ORCH -.- ING
    ORCH -.- TRN
    SECU -.- LAKE
    SECU -.- SERVE

    style SRC fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style ING fill:#dcfce7,stroke:#22c55e,color:#14532d
    style LAKE fill:#fef3c7,stroke:#f59e0b,color:#78350f
    style TRN fill:#ffedd5,stroke:#f97316,color:#7c2d12
    style SERVE fill:#f3e8ff,stroke:#a855f7,color:#581c87
    classDef orch fill:#0ea5e9,stroke:#0369a1,color:#fff
    classDef sec fill:#ef4444,stroke:#991b1b,color:#fff
```

---

# 🗃️ 100 Days of SQL

> **Goal:** Write confident, performant SQL from basics to warehouse-grade queries.
> **Tools:** PostgreSQL · DBeaver · LeetCode / StrataScratch / DataLemur for practice

| Days | Phase | Topics |
|:---:|---|---|
| 1 – 15 | 🌱 **Foundations** | `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`, `DISTINCT`, aggregates, `GROUP BY`, `HAVING`, `NULL` handling, `CASE`, data types |
| 16 – 30 | 🔗 **Joins & Sets** | `INNER`/`LEFT`/`RIGHT`/`FULL`/`CROSS`/self joins, `UNION`, `INTERSECT`, `EXCEPT`, subqueries, `EXISTS` |
| 31 – 50 | 🧩 **Intermediate** | CTEs, recursive CTEs, string and date functions, views, DDL/DML, constraints, transactions, ACID |
| 51 – 70 | 🪟 **Window Functions** | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`/`LEAD`, running totals, frames, `NTILE`, gaps and islands, sessionization |
| 71 – 85 | 🏎️ **Performance** | Indexes, `EXPLAIN ANALYZE`, query plans, partitioning, normalization vs denormalization |
| 86 – 95 | 🏢 **Warehouse SQL** | Pivot/unpivot, JSON, SCD patterns, `MERGE` / upserts, incremental loads, stored procedures |
| 96 – 100 | 🏆 **Capstone** | End-to-end analytics project: design schema, load data, write the report queries |

📁 Folder: [`01-sql-100-days`](./01-sql-100-days)

---

# 🐍 100 Days of Python

> **Goal:** Go from scripting to building reliable, testable data pipelines.
> **Tools:** Python 3.12+ · pandas · pytest · Docker · VS Code

| Days | Phase | Topics |
|:---:|---|---|
| 1 – 20 | 🌱 **Core Python** | Syntax, types, loops, functions, comprehensions, file I/O, exceptions |
| 21 – 35 | 🧱 **Engineering Python** | OOP, modules, virtual envs, type hints, `logging`, `pytest`, packaging |
| 36 – 50 | 🐼 **Data Libraries** | `pandas`, `numpy`, cleaning, joins, groupby, time series |
| 51 – 65 | 🌐 **Ingestion** | `requests`, pagination, retries, JSON, `SQLAlchemy`, `psycopg`, web scraping basics |
| 66 – 80 | 🔄 **ETL Pipelines** | Idempotency, config management, Parquet/PyArrow, validation (`pydantic`, Great Expectations), CLI tools |
| 81 – 90 | ☁️ **Cloud & Orchestration** | `boto3`, S3, Lambda, Docker, Airflow basics |
| 91 – 100 | 🏆 **Capstone** | Production-style ETL pipeline with tests, logging, Docker, and CI |

📁 Folder: [`02-python-100-days`](./02-python-100-days)

---

# 📐 30 Days of Data Modeling

> **Goal:** Design schemas that are fast, understandable, and scalable.

```mermaid
flowchart LR
    W1["🌱 Week 1<br/>Fundamentals"]:::a --> W2["⭐ Week 2<br/>Dimensional Modeling"]:::b --> W3["🏛️ Week 3<br/>Advanced Patterns"]:::c --> W4["🏆 Week 4<br/>Real-World Practice"]:::d
    classDef a fill:#fbbf24,stroke:#b45309,color:#000
    classDef b fill:#f59e0b,stroke:#b45309,color:#000
    classDef c fill:#d97706,stroke:#78350f,color:#fff
    classDef d fill:#b45309,stroke:#451a03,color:#fff
```

| Days | Focus | Topics |
|:---:|---|---|
| 1 – 7 | 🌱 **Fundamentals** | OLTP vs OLAP, ER diagrams, keys, normalization (1NF–3NF), conceptual/logical/physical models |
| 8 – 15 | ⭐ **Dimensional** | Facts and dimensions, grain, star vs snowflake, surrogate keys, **SCD Types 1/2/3**, conformed dimensions, bridge tables |
| 16 – 22 | 🏛️ **Advanced** | Data Vault 2.0, One Big Table, medallion modeling, semi-structured data, modeling for streaming |
| 23 – 30 | 🏆 **Practice** | E-commerce, banking/payments, SaaS subscriptions case studies, then a capstone model |

📁 Folder: [`03-data-modeling-30-days`](./03-data-modeling-30-days)

---

# 🔧 30 Days of dbt

> **Goal:** Build tested, documented, version-controlled transformations.

| Days | Focus | Topics |
|:---:|---|---|
| 1 – 5 | 🚀 **Getting Started** | dbt Core install, `profiles.yml`, project structure, first model, `ref()` and `source()` |
| 6 – 12 | 🧱 **Core Concepts** | Materializations (view/table/incremental/ephemeral), staging → intermediate → marts, naming conventions |
| 13 – 18 | ✅ **Quality & Docs** | Generic and singular tests, `dbt docs`, freshness checks, seeds, snapshots (SCD2) |
| 19 – 24 | 🧙 **Advanced** | Jinja, macros, packages (`dbt-utils`), incremental strategies, hooks, exposures |
| 25 – 30 | 🏆 **Production** | CI/CD with GitHub Actions, slim CI, data contracts, orchestration with Airflow, capstone project |

📁 Folder: [`04-dbt-30-days`](./04-dbt-30-days)

---

# ⚡ 30 Days of PySpark

> **Goal:** Process large datasets efficiently and understand how Spark works under the hood.

| Days | Focus | Topics |
|:---:|---|---|
| 1 – 5 | 🚀 **Spark Basics** | Architecture (driver, executors, DAG), RDD vs DataFrame, `SparkSession`, reading CSV/JSON/Parquet |
| 6 – 12 | 🔄 **Transformations** | Narrow vs wide, actions vs transformations, joins, aggregations, window functions, UDFs vs built-ins |
| 13 – 18 | 🏎️ **Performance** | Partitioning, shuffles, caching, broadcast joins, skew, AQE, reading the Spark UI |
| 19 – 24 | 🧊 **Lakehouse & Streaming** | Delta Lake / Iceberg basics, Structured Streaming, watermarks, checkpoints |
| 25 – 30 | 🏆 **Production** | AWS Glue / EMR / Databricks, testing PySpark code, packaging, capstone pipeline (Bronze → Silver → Gold) |

📁 Folder: [`05-pyspark-30-days`](./05-pyspark-30-days)

---

# 🏛️ 30 Days of Data Architecture

> **Goal:** Think like an architect: choose the right pattern, tool, and trade-off.

```mermaid
flowchart TB
    Q{"📦 Data size and latency needs?"}:::q
    Q -->|"Batch, analytics"| B["🏢 Warehouse / Lakehouse<br/>ELT with dbt"]:::batch
    Q -->|"Near real-time"| S["📡 Streaming<br/>Kafka / Kinesis + Spark"]:::stream
    Q -->|"Both"| H["🔀 Lambda / Kappa<br/>or Lakehouse"]:::hybrid
    classDef q fill:#6366f1,stroke:#3730a3,color:#fff
    classDef batch fill:#10b981,stroke:#047857,color:#fff
    classDef stream fill:#f43f5e,stroke:#9f1239,color:#fff
    classDef hybrid fill:#8b5cf6,stroke:#5b21b6,color:#fff
```

| Days | Focus | Topics |
|:---:|---|---|
| 1 – 7 | 🧱 **Core Patterns** | Data lake vs warehouse vs lakehouse, ETL vs ELT, batch vs streaming, Lambda and Kappa, medallion architecture |
| 8 – 14 | 🔌 **Ingestion & Orchestration** | CDC (Debezium), Kafka/Kinesis, event-driven design, Airflow / Step Functions, idempotency, backfills |
| 15 – 21 | 📚 **Governance & Quality** | Data catalog, lineage, data contracts, quality frameworks, observability, SLAs/SLOs |
| 22 – 26 | 🌐 **Modern Concepts** | Data mesh, data products, cost optimization (FinOps), multi-region and DR |
| 27 – 30 | 🏆 **Capstone** | Design and document a full reference architecture on AWS (with ADRs and diagrams) |

📁 Folder: [`06-data-architecture-30-days`](./06-data-architecture-30-days)

---

# 🔐 30 Days of Data Security

> **Goal:** Build data platforms that are secure by default. This pairs well with DevSecOps skills.

| Days | Focus | Topics |
|:---:|---|---|
| 1 – 7 | 🔑 **Access Control** | IAM, least privilege, RBAC/ABAC, roles vs users, SSO, service accounts |
| 8 – 14 | 🔒 **Encryption & Secrets** | At rest and in transit, AWS KMS, TLS, Secrets Manager, key rotation, tokenization |
| 15 – 21 | 🕵️ **Data Protection** | PII discovery, classification, masking, row/column-level security, AWS Lake Formation, privacy laws (GDPR, POPIA) |
| 22 – 26 | 📜 **Monitoring & Audit** | CloudTrail, CloudWatch, GuardDuty, audit logs, anomaly detection, incident response |
| 27 – 30 | 🛡️ **Secure Pipelines** | Secrets scanning, dependency scanning, IaC security (Terraform), network isolation (VPC endpoints), capstone: secure the platform |

📁 Folder: [`07-data-security-30-days`](./07-data-security-30-days)

---

# ☁️ AWS Certification Path

```mermaid
flowchart LR
    A["🟢 Cloud Practitioner<br/>optional warm-up"]:::opt --> B["🟠 Data Engineer<br/>Associate (DEA-C01)"]:::main
    B --> C["🔵 Solutions Architect<br/>Associate"]:::next
    C --> D["🔴 Security<br/>Specialty"]:::adv
    B -.-> E["🟣 Developer<br/>Associate"]:::opt2
    classDef opt fill:#86efac,stroke:#16a34a,color:#052e16,stroke-dasharray: 5 5
    classDef main fill:#ff9900,stroke:#b45309,color:#000,stroke-width:3px
    classDef next fill:#3b82f6,stroke:#1d4ed8,color:#fff
    classDef adv fill:#ef4444,stroke:#991b1b,color:#fff
    classDef opt2 fill:#c4b5fd,stroke:#7c3aed,color:#2e1065,stroke-dasharray: 5 5
```

| Order | Certification | Why it fits | Status |
|:---:|---|---|:---:|
| 0 | ☁️ AWS Cloud Practitioner *(optional)* | Cloud basics and billing vocabulary | 🔜 |
| 1 | 🧰 **AWS Certified Data Engineer – Associate** | The core target: Glue, Redshift, Kinesis, S3, Lake Formation, Athena | 🔜 |
| 2 | 🏗️ AWS Certified Solutions Architect – Associate | Networking, resilience, and cost design | 🔜 |
| 3 | 🔐 AWS Certified Security – Specialty | Matches the data security track | 🔜 |
| ➕ | 👨‍💻 AWS Certified Developer – Associate *(optional)* | Strong fit with a backend/Java background | 🔜 |

**AWS services to get hands-on with:** `S3` · `Glue` · `Athena` · `Redshift` · `Kinesis` · `Lambda` · `Step Functions` · `EMR` · `Lake Formation` · `IAM` · `KMS` · `CloudWatch` · `DMS` · `MSK`

> 🧪 Tip: build a mini project for every service. Hands-on practice beats memorizing.

---

# 💡 Suggested Extra Skills

Skills that make a data engineer stand out beyond the core tracks:

| Priority | Skill | Why it matters |
|:---:|---|---|
| 🔥 | **Apache Airflow** | The industry-standard orchestrator |
| 🔥 | **Git & CI/CD** (GitHub Actions) | Pipelines should be reviewed, tested, and deployed like software |
| 🔥 | **Docker** & Linux/Bash | Reproducible local environments, essential everyday tooling |
| 🔥 | **Cloud Data Warehouse** (Snowflake / Redshift / BigQuery) | Where analytics actually lives |
| ⭐ | **Terraform** (Infrastructure as Code) | Repeatable, auditable infrastructure |
| ⭐ | **Kafka / Kinesis** | Streaming and event-driven pipelines |
| ⭐ | **Delta Lake / Apache Iceberg** | Modern lakehouse table formats |
| ⭐ | **Data Quality & Observability** (Great Expectations, Soda, Monte Carlo) | Trust in data is everything |
| ⭐ | **Databricks** | Very common in enterprise data teams |
| 🌱 | **Kubernetes** | Running Airflow/Spark at scale |
| 🌱 | **Data Catalog & Lineage** (DataHub, OpenMetadata) | Governance and discoverability |
| 🌱 | **System Design for Data** | Interview and real-world architecture skills |
| 🌱 | **Basic ML / Feature Engineering** | Collaborating with data scientists |
| 🌱 | **Soft skills**: documentation, stakeholder communication | Senior engineers write things down |

### 🧰 Leverage Your Backend Superpowers

| You already know | Applies to data engineering as |
|---|---|
| ☕ Java / Spring Boot | Build ingestion APIs, Kafka consumers, Spark jobs in Scala/Java |
| 🌐 REST APIs | Source system integration and pipeline-triggering services |
| 🐳 Docker / microservices | Containerised pipelines and local data stacks |
| 🧪 Testing discipline | Data pipeline tests and quality checks |

---

# 🏆 Portfolio Projects

Ideas to prove the skills, tied to the tracks above:

1. 🛒 **E-commerce Analytics Platform**: Python ingestion → S3 → PySpark → dbt marts → dashboard
2. 💳 **Payments Pipeline**: CDC from Postgres → Kafka → lakehouse → fraud analytics
3. 🌦️ **Public API Pipeline**: schedule with Airflow, store in S3, query with Athena
4. 🔐 **Secure Data Lake**: Lake Formation, KMS, column masking, audit trail with CloudTrail
5. 📊 **Data Quality Dashboard**: automated checks plus alerting on failures

---

# 📁 Repository Structure

```text
data-engineering-essentials/
├── 📄 README.md
├── 🗃️ 01-sql-100-days/
│   ├── day-001/ ... day-100/
│   └── capstone/
├── 🐍 02-python-100-days/
│   ├── day-001/ ... day-100/
│   └── capstone/
├── 📐 03-data-modeling-30-days/
├── 🔧 04-dbt-30-days/
├── ⚡ 05-pyspark-30-days/
├── 🏛️ 06-data-architecture-30-days/
├── 🔐 07-data-security-30-days/
├── ☁️ 08-aws-certifications/
│   ├── study-notes/
│   └── practice-labs/
├── 🏆 projects/
├── 📚 resources/
└── 🧰 templates/
    └── daily-log-template.md
```

---

# 📝 Daily Log Template

Copy this into each `day-XXX/README.md`:

```markdown
# 📅 Day XXX: <Topic>

**Date:** YYYY-MM-DD
**Track:** SQL / Python / dbt / ...
**Time spent:** X hrs

## 🎯 Goal
What I wanted to learn today.

## 📚 What I Learned
- Key concept 1
- Key concept 2

## 💻 Code / Practice
Link to files or paste the key snippet.

## 🧱 Challenges
What was hard? What did I get wrong?

## 🔜 Tomorrow
What's next.

## 🏷️ Tags
`#sql` `#joins`
```

---

# 📓 Master Journey Log

A quick-glance log. Add a row each day:

| Day | Date | Track | Topic | Notes | Link |
|:---:|:---:|:---:|---|---|:---:|
| 1 | YYYY-MM-DD | 🗃️ SQL | SELECT basics | Setup Postgres | [📂](./01-sql-100-days/day-001) |
| 1 | YYYY-MM-DD | 🐍 Python | Variables & types | Setup venv | [📂](./02-python-100-days/day-001) |

---

# 📚 Resources

| Type | Resource |
|---|---|
| 📖 Book | *Fundamentals of Data Engineering*, Reis & Housley |
| 📖 Book | *Designing Data-Intensive Applications*, Martin Kleppmann |
| 📖 Book | *The Data Warehouse Toolkit*, Ralph Kimball |
| 🎓 Course | dbt Fundamentals (dbt Learn, free) |
| 🎓 Course | DataTalksClub Data Engineering Zoomcamp (free) |
| 🎓 Course | AWS Skill Builder: Data Engineer learning plan |
| 🧪 Practice | LeetCode SQL · StrataScratch · DataLemur · HackerRank |
| 📰 Newsletter | Data Engineering Weekly |

---

# 🤝 Connect

Learning in public is better together. Feel free to ⭐ star the repo, open an issue with suggestions, or follow along.

<div align="center">

![Made with Love](https://img.shields.io/badge/Made_with-❤️_and_☕-red?style=for-the-badge)
![Keep Going](https://img.shields.io/badge/Keep-Going_💪-brightgreen?style=for-the-badge)

*"Consistency is the real shortcut."* 🚀

![footer](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=120&section=footer)

</div>