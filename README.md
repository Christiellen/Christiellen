### Hi, I'm Christiellen 👋

Data architect based in Brasília, Brazil. I build data platforms that people can trust: lakehouses on Databricks, analytics engineering with dbt on BigQuery, ETL pipelines in Pentaho Data Integration (PDI), geospatial databases on PostGIS, analytics and dashboards in Power BI and Apache Superset, graphs in Neo4j and, more recently, GenAI agents that answer questions about the data with guardrails in code. I also build back-end systems in Java with Spring Boot, with Angular front-ends, drawing on my years as a systems analyst.

I have 12+ years in IT and 5+ in data, most of them in the public sector, working on data governance, data quality and analytics for the Brazilian Ministry of Justice and Public Security.

### What I care about

* Numbers you can trust: reconciling with the source, quality gates, audited matching and data dictionaries;
* Pipelines that are easy to maintain: incremental processing, orchestration as code, automated tests and CI;
* Metrics defined once: dimensional models with explicit grain, data contracts and a semantic layer that people and AI agents read the same way;
* AI used responsibly: the model proposes, code validates and a person decides.

### Public work

Power BI dashboards I worked on for the Brazilian Ministry of Justice and Public Security (MJSP), published on the ministry's public pages. Team work; my role is described in each line.

| Dashboard | My role |
|---|---|
| [National ID Card (CIN)](https://app.powerbi.com/view?r=eyJrIjoiYWZmMTJhOTUtZGMxNi00MDFlLThiNmItZDcwNThmMGM0MjY3IiwidCI6ImViMDkwNDIwLTQ0NGMtNDNmNy05MWYyLTRiOGRhNmJmZThlMSJ9) | Built from scratch: data model, DAX measures and report. Issuance KPIs, monthly and cumulative trends, and issuance per capita by state. |
| [Strategic Monitoring 2024-2027](https://app.powerbi.com/view?r=eyJrIjoiNzgyM2Q1Y2UtOGY4NS00MTA4LTk1YTctMWYxYWNiYmU1MDllIiwidCI6ImViMDkwNDIwLTQ0NGMtNDNmNy05MWYyLTRiOGRhNmJmZThlMSJ9) | Built the first version, including the data model and the data refresh pipeline: the ministry's strategic map with views of indicators, projects, SDGs and history. Later maintained by other teams. |
| [Consumidor.gov.br](https://app.powerbi.com/view?r=eyJrIjoiOGE1NTkzYjUtYzMyZS00NzNiLWE5MTItNzgwMzg2YTM1MWZjIiwidCI6ImViMDkwNDIwLTQ0NGMtNDNmNy05MWYyLTRiOGRhNmJmZThlMSJ9) | Maintenance: fixes and data updates for the public consumer complaints dashboard. |

I have also built or maintained internal dashboards (not public) for IT strategic planning, product recalls, metadata management, Power BI licensing and HR records, among others.


### Featured projects

| Project | What it shows |
|---|---|
| [Competitor Price History](https://github.com/Christiellen/competitor-price-history) | Analytics engineering with dbt on BigQuery for intercity bus fare monitoring: about 2.5 million synthetic price captures with real-world mess (resends, late arrivals, inconsistent spellings). Dimensional model with a price-interval fact (gaps and islands), incremental insert_overwrite by affected dates (5x to 34x fewer bytes than a full load), contracts, SCD type 2 history, grain, schema and volume tests, unit test, MetricFlow semantic layer with weighted averages and metadata for AI agents. Operations: runbook, execution log in BigQuery that guided a test-cost optimization, Docker image and an ADR for the scheduled architecture (Cloud Run, Workflows, Workload Identity Federation). Four-page Power BI dashboard (PBIP) on top of the marts. |
| [Public Safety Intelligence Lakehouse](https://github.com/Christiellen/Public-Safety-Intelligence-Lakehouse) | Incremental Databricks lakehouse on Brazilian public safety data (Medallion, star schema, Unity Catalog), Figma-designed BI dashboards in Superset and Power BI, Neo4j graph with spatial statistics, multi-agent assistant (LangGraph + Gemini) with guardrails, GenAI entity resolution and n8n weekly briefing. Asset Bundles, pytest + GitHub Actions. |
| [Disaster Risk Spatial Architecture](https://github.com/Christiellen/disaster-risk-spatial-architecture) | Geospatial data architecture on PostgreSQL + PostGIS for Brazilian disaster records (Civil Defense and IBGE): legacy-modernization baseline, conceptual/logical/physical models, in-database integrity, changelog and optimistic concurrency, traceable loads with quarantine, measured index benchmark (15x to 32x) and a versioned GeoJSON integration contract, tested in CI. |
| [Contract Management](https://github.com/Christiellen/gestao-contratos-java)| System for managing and overseeing public-sector IT contracts: Java 21 + Spring Boot 3 REST API in layers (domain, application, infrastructure), JPA + Flyway on PostgreSQL, Spring Security with revocable tokens and Swagger. Nine-phase service-order workflow with permissions by designated inspector, SLA-based penalties with a 30% cap, committed-budget balance checks and idempotent expiry alerts. Angular 19 front-end, 87 tests (JUnit, MockMvc, Testcontainers) in GitHub Actions. |

### Tech stack

![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![Pentaho PDI](https://img.shields.io/badge/Pentaho%20PDI-005C9C?style=flat&logo=hitachi&logoColor=white)
![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD4?style=flat&logo=delta&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat&logo=googlebigquery&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Apache Superset](https://img.shields.io/badge/Apache%20Superset-20A6C9?style=flat&logo=apachesuperset&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-336791?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat&logo=neo4j&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)


### Education
- Bachelor's degree in Computer Science (IESB);
- Postgraduate degree in Data Science and Big Data (PUC Minas).

### Certifications and Accreditations

- Neo4j Graph Data Science and Neo4j & Generative AI (Neo4j GraphAcademy);
- Azure Databricks Platform Architect and Generative AI Fundamentals (Databricks Academy accreditations);
- Professional Scrum Master II (Scrum.org).

### Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/christiellen-okubo-30b15b2a0)

🇧🇷 Portuguese (native) - English (intermediate)
