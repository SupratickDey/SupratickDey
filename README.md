# Hi, I'm Supratick 👋

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=2F81F7&center=true&vCenter=true&width=640&lines=Lead+Engineer+%26+Solutions+Architect;Go+backends+%C2%B7+Data+platforms+%C2%B7+LLM+systems;Computer+vision+for+manufacturing;AWS+%C2%B7+Azure+%C2%B7+GCP+%C2%B7+Kubernetes;7%2B+years+shipping+at+scale" alt="Lead Engineer & Solutions Architect · Go backends · Data platforms · LLM systems" />
</p>

**Lead Engineer & Solutions Architect** — I design and build backend systems, data platforms and production AI for enterprises. 7+ years shipping software used across pharma, telecom, fintech, manufacturing and security, from Kolkata 🇮🇳.

- 🏗️ **Backend:** Go microservices, GraphQL/REST APIs, sub-second latency under surge traffic
- 🔄 **Data:** ETL, ELT and reverse ETL with Airflow, Spark, dbt, BigQuery, Redshift and Snowflake — batch and streaming at TB/day scale
- 🤖 **AI:** LLM apps, RAG and agents; OCR + Vision Transformers; model serving with vLLM / Ollama
- 🏭 **Manufacturing and automotive:** production planning, CNC operations and OEE, AI vision inspection, shop-floor safety analytics
- ☁️ **Cloud:** AWS, Azure, GCP — Kubernetes, Helm, Terraform, serverless, cost optimization

<div align="center">

| 1M+ | 9+ | TB/day | 99%+ | −50% |
| :---: | :---: | :---: | :---: | :---: |
| users on a digital-ID platform I architected | Asian markets on pharma platforms I built | data processed through Spark pipelines | ID document verification accuracy | manual compliance reporting work |

</div>

## Selected work

Most of my work lives in private client repositories. Highlights:

#### 🏭 Manufacturing and automotive

| Project | What I did | Outcome |
| --- | --- | --- |
| **Automotive production planning platform** | Microservices that replace spreadsheet-based monthly planning: customer forecast and yield intake, capacity and working-day calendars, frozen plan snapshots, demand-change workflow with approvals, AI co-pilot. FastAPI, PostgreSQL with row-level security, Liquibase, RabbitMQ outbox | One audited planning cycle in place of legacy Excel sheets |
| **CNC operations and OEE** (automotive fasteners) | Architecture for 100+ CNC machines over 3 shifts: badge check-in, optimiser-based operator assignment, planned and unplanned downtime tracking, live OEE per machine, cell and shift; ERP, HR, QMS and maintenance integration | Every lost minute attributed to machine, operator or material |
| **AI vision inspection and sorting** (automotive fasteners) | Architecture for 100% inspection of forged and threaded parts: dimensional metrology, thread and surface defect detection, fail-safe pass/fail sorting, SPC and root-cause analysis under IATF 16949 | Replaces manual visual and gauge sampling |
| **Shop-floor monitoring with computer vision** | CCTV pipeline for worker presence, productivity and PPE compliance: YOLO detection and tracking, zone rules in config, multi-GPU processing, evidence-backed reports; anonymous by design, no face recognition | Proof of concept on real shop-floor footage |
| **Drive-through tyre inspection** | Laser-line and camera pipeline that flattens a turning tyre into a tread map; wear, damage and foreign-object findings; bay and admin web app with PDF reports | Working prototype for a multi-outlet tyre retailer |

#### 🔄 Data engineering and ETL

| Project | What I did | Outcome |
| --- | --- | --- |
| **Enterprise reverse ETL platform** | Connectors with secrets in Vault; models with column mappings, transformations, quality rules, joins and de-duplication; full and incremental sync runs with schedules, reconciliation and lineage; SFTP and AS2 / AS4 partner file exchange | Warehouse data delivered back to operational systems and trading partners |
| **data-shipper** (Rust) | Any-to-any data movement engine: 15+ database engines (Postgres and MySQL families, Snowflake, BigQuery, ClickHouse, Trino, DuckDB, ODBC) and S3, GCS, Azure Blob, SFTP and NFS; CSV, Parquet, Avro and JSON Lines; Arrow-based streaming with upsert, truncate-insert and load logs | One tool for bulk loads, migrations and exports |
| **Financial data extraction** (fintech) | Rebuilt legacy pipelines on Lambda, S3, MWAA, dbt and Redshift; PDF / iXBRL extraction with Tesseract + Vision Transformers | **+30%** data accuracy, **−25%** OCR errors, lower infra cost |
| **Pharma data & BI platform** | Led 4 engineers; Airflow DAGs, BigQuery and Dataform across 5 projects | Legacy scripts replaced with automated pipelines |
| **Data security posture SaaS** (security) | Core data-processing team; Spark clusters on public cloud; millisecond-latency cache over large datasets | **Terabytes per day** processed for customers |
| **PII and compliance scanner** (data governance) | Scans files, SharePoint, Teams, Outlook, Postgres, MSSQL, SAP HANA and Azure Blob for PII and leaked secrets; Hugging Face zero-shot classification; cross-source lineage graph; 72-rule DPDP Act compliance engine with 16 report types | Evidence-ready privacy compliance across 12 connectors |

#### 🏗️ Platforms and products

| Project | What I did | Outcome |
| --- | --- | --- |
| **National digital identity platform** (telecom) | Architected microservices for face recognition, ID document verification and OAuth 2.0 login; led a team of 10; on-prem deployment | Built for **1M+ active users**, **99%+** document verification accuracy |
| **Telehealth & vaccination platform** (pharma) | Go + GraphQL backend on Kubernetes with ELK; slot booking, payments, OTP, notifications | **Sub-second** responses through national demand surges |
| **B2B medicine e-commerce** (pharma) | Go + GraphQL services, SAP HANA → Postgres ETL, SAP ordering via SOAP, LDAP | Used across **9+ Asian markets** |
| **Compliance tracking platform** | Python ingestion, Azure Functions, AKS, Azure AD RBAC, Key Vault; led a team of 8 | **−50%** manual reporting work |

### How I build data and AI platforms

```mermaid
flowchart LR
  subgraph SRC["Sources"]
    A["SaaS and APIs"]
    B[("OLTP databases<br/>Postgres · SAP HANA")]
    C["PDFs and documents"]
    K["Shop-floor cameras<br/>CNC machines"]
  end
  subgraph ING["Ingest"]
    D["Kafka · Lambda<br/>Azure Functions"]
    E["Airflow / MWAA"]
    O["OCR + Vision Transformers"]
    P["Computer vision<br/>YOLO + tracking"]
  end
  subgraph STO["Store and transform"]
    F[("Lake / warehouse<br/>S3 · BigQuery · Redshift · Snowflake")]
    G["dbt · Spark"]
  end
  subgraph SRV["Serve"]
    H["Go GraphQL / REST APIs"]
    I["RAG and LLM agents"]
    J["BI, OEE and safety dashboards"]
    R["Reverse ETL<br/>ERP · partners · SFTP / AS2"]
  end
  A --> D
  B --> E
  C --> O
  K --> P
  P --> F
  D --> F
  E --> F
  O --> F
  F <--> G
  F --> H
  F --> I
  F --> J
  F --> R
```

### Career

```mermaid
timeline
  2019 : B.Tech, Computer Science and Engineering
       : Programme Analyst, backend engineering
  2020 - 2021 : Go + GraphQL platforms for pharma across 9+ Asian markets
              : Telehealth and vaccination backend
              : Employee of the Month · Team of the Quarter
  2022 - 2024 : Led data and BI pipelines on Airflow and BigQuery
              : TB/day Spark processing for a security SaaS
              : Digital identity platform for 1M+ users
  2024 - now : Lead Engineer and Solutions Architect
             : Serverless data modernization on AWS
             : LLM agents and RAG systems
             : Automotive production planning and reverse ETL platforms
             : Computer vision and OEE for manufacturing
```

## Tech stack

**Languages**<br>
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Data**<br>
![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)

**AI / ML**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square&logo=ultralytics&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**Cloud & platform**<br>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Datadog](https://img.shields.io/badge/Datadog-632CA6?style=flat-square&logo=datadog&logoColor=white)

**Databases**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

## Currently

- Building LLM agents and RAG systems for sales and hiring workflows
- Modernizing legacy data stacks onto serverless and lakehouse platforms
- Bringing computer vision and OEE analytics to manufacturing shop floors
- Open to **Lead / Staff Engineer, Solutions Architect and Senior Data Engineer** roles (remote or hybrid)

## GitHub activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/0-profile-details.svg" />
  <img src="./profile-summary-card-output/github/0-profile-details.svg" alt="Contribution summary" width="100%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/3-stats.svg" />
  <img src="./profile-summary-card-output/github/3-stats.svg" alt="GitHub stats" width="49%" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/2-most-commit-language.svg" />
  <img src="./profile-summary-card-output/github/2-most-commit-language.svg" alt="Most committed languages" width="49%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/1-repos-per-language.svg" />
  <img src="./profile-summary-card-output/github/1-repos-per-language.svg" alt="Languages by repository" width="49%" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/4-productive-time.svg" />
  <img src="./profile-summary-card-output/github/4-productive-time.svg" alt="Commits by hour of day" width="49%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=SupratickDey&theme=github-dark-blue&hide_border=true" />
  <img src="https://streak-stats.demolab.com/?user=SupratickDey&hide_border=true" alt="Contribution streak" />
</picture>

</div>

## Reach me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/supratick-dey-81285315b/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:me.suprodey@gmail.com)

<sub>B.Tech, Computer Science & Engineering · Certifications: AWS, IBM Docker, Kafka, Spark, Go design patterns</sub>
