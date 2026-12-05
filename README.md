# CivicPulse: NYC 311 Service Request Data Pipeline

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-Orchestration-017CEE?logo=apacheairflow&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft%20Azure-Cloud-0078D4?logo=microsoftazure&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Warehouse-4169E1?logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Analytics-F2C811?logo=powerbi&logoColor=black)

**CivicPulse** turns New York City's public 311 service request dataset into actionable operational insights. Built as an end-to-end cloud data engineering pipeline on Microsoft Azure, it enables operations teams, dispatch units, and executive leadership to monitor service volumes, backlog trends, SLA compliance, and complaint patterns through interactive Power BI dashboards.

---

## Architecture Overview

![CivicPulse Pipeline Architecture](docs/architecture.png)

### End-to-End Implementation & Data Flow
1. **Cloud Storage & Raw Ingestion (`upload_raw_data.py`):** Connects to an **Azure Storage Account** and ingests raw NYC 311 service request data from the source API into the **Bronze** container.
2. **Data Transformation (`transform.py`):** Extracts raw payloads from the **Bronze** container, cleanses and transforms the records in Python, and loads the curated dataset into the **Silver** container.
3. **Database & Data Movement (Azure Data Factory → PostgreSQL):** Provisions **Azure Data Factory (ADF)** and **PostgreSQL**, then runs an ADF pipeline to move transformed data from the **Silver** container into structured PostgreSQL tables.
4. **Pipeline Automation (Apache Airflow):** Configures and schedules **Apache Airflow** DAGs to automate the execution of the ingestion and transformation scripts end-to-end.
5. **Infrastructure as Code (Terraform):** Codifies and provisions the **PostgreSQL** database and **Azure Data Factory** resources using Terraform (`terraform init` / `apply`) for repeatable infrastructure deployments.
6. **Business Intelligence (Power BI):** Connects directly to PostgreSQL to power executive and operational dashboards tracking open backlogs, agency response times, and SLA adherence.

---

## Tech Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Data Source** | NYC Open Data (311 API) | Public municipal service request records |
| **Storage (Bronze & Silver)** | Azure Storage Account | Separates raw ingested payloads (`bronze`) from cleaned datasets (`silver`) |
| **Transformation** | Python | Bronze-to-Silver data cleaning, schema enforcement, and enrichment |
| **ETL & Data Movement** | Azure Data Factory (ADF) | Moves transformed Silver-layer data into PostgreSQL |
| **Analytical Database** | PostgreSQL | Relational serving layer for structured 311 metrics |
| **Orchestration** | Apache Airflow | Automates script scheduling, task dependencies, and monitoring |
| **Infrastructure as Code** | HashiCorp Terraform | Declarative provisioning of PostgreSQL and Azure Data Factory |
| **Visualization** | Microsoft Power BI | Interactive SLA, backlog, and complaint trend dashboards |

---

## Repository Structure

```text
├── dags/                      # Apache Airflow DAG definitions
├── docs/                      # Architecture diagrams & dashboard screenshots
├── src/
│   ├── upload_raw_data.py     # API ingestion script -> Azure Bronze container
│   └── transform.py           # Bronze -> Silver data cleansing & transformation logic
├── terraform/                 # Infrastructure-as-Code files (PostgreSQL & Data Factory)
├── .env.example               # Template for required environment variables
├── .gitignore
├── requirements.txt           # Python dependencies
└── README.md
