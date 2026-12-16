<!-- Profile README for github.com/suchetrenge — place this file in a public repo named exactly "suchetrenge" -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=210&section=header&text=Suchet%20Renge&fontSize=54&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Data%20Engineer%20%C2%B7%20Azure%20%C2%B7%20AWS%20%C2%B7%20Databricks%20%C2%B7%20Streaming&descAlignY=60&descSize=18" alt="Suchet Renge — Data Engineer" />
</p>

<p align="center">
  <a href="https://github.com/suchetrenge">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=36BCF7&center=true&vCenter=true&width=800&lines=Data+Engineer+%7C+7+years+building+cloud+data+platforms;Azure+%C2%B7+AWS+%C2%B7+Databricks+%C2%B7+Delta+Lake;Batch+%26+streaming+lakehouses+at+scale;Now+extending+into+GenAI+%26+RAG+data+platforms" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/suchet-renge-0b621725/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/suchetrenge?tab=followers"><img src="https://img.shields.io/github/followers/suchetrenge?style=for-the-badge&logo=github&label=Followers&color=24292F" alt="GitHub followers" /></a>
  <img src="https://komarev.com/ghpvc/?username=suchetrenge&label=Profile%20views&color=0e75b6&style=for-the-badge" alt="Profile views" />
</p>

---

## About me

I'm a **data engineer with 7 years of experience** building and operating cloud data platforms on **Azure** and **AWS**. My work centres on **Databricks lakehouses** (PySpark, Delta Lake), event-driven and streaming ingestion, and orchestration of containerised pipelines on Kubernetes.

I care about the parts that decide whether a platform survives in production: **incremental processing, cost-aware compute, table layout and file health, security by managed identity, and observability** of every pipeline run.

### Azure data platform

- **Lakehouse:** ADLS Gen2 + Databricks + Delta Lake, organised as medallion layers (bronze / silver / gold)
- **Streaming and messaging:** Azure Event Hubs with Kafka-protocol compatibility, consumer-group isolation, checkpoint scoping, and Structured Streaming offset management
- **Security:** managed identity authentication and secrets in Azure Key Vault, with no credentials in code
- **Compute and orchestration:** AKS with Argo Workflows and Dagster; Azure Functions (Python v2 model) for event-triggered work
- **Analytics:** Azure Synapse Analytics alongside the lakehouse

### AWS data platform

- **Serverless ETL:** S3 + Lambda + Glue (Spark) pipelines, wired together with S3 event notifications and scheduled with CloudWatch
- **Warehouse loading:** Snowflake with Snowpipe for continuous ingestion, and Power BI for reporting
- **Patterns:** Lambda Layers for shared code, event-driven file validation and alerting

### Lakehouse performance and design

- **Delta optimization:** partitioning strategy, Z-ordering, liquid clustering, compaction, and file-size management
- **Pipeline design:** streaming tables vs materialized views, incremental vs full recompute, SCD handling, and dimensional modelling
- **Architecture patterns:** batch, streaming, Lambda and Kappa, CDC, and TB-to-PB scale ingestion
- **Geospatial:** H3 spatial indexing and OpenStreetMap-based data products

### Now

Moving toward **Senior Data Engineer** and **AI / GenAI Engineer** scope: RAG architectures, vector databases and agent workflows (LangChain, LangGraph) built on top of governed lakehouse data.

---

## Azure and AWS, side by side

I design for both clouds, so I think in terms of the pattern first and the service second.

| Capability | Azure | AWS |
|---|---|---|
| Data lake storage | ADLS Gen2 | Amazon S3 |
| Managed Spark | Databricks, Synapse | AWS Glue, Databricks |
| Streaming ingestion | Event Hubs | Kinesis / Kafka |
| Serverless compute | Azure Functions | AWS Lambda |
| Scheduling and triggers | Dagster, Argo Workflows, Event Hub sensors | CloudWatch schedules, S3 event notifications |
| Secrets and identity | Key Vault, managed identity | Secrets Manager, IAM roles |
| Warehouse and BI | Synapse, Databricks SQL, Power BI | Snowflake (Snowpipe), Power BI |
| Containers | AKS | EKS |

---

## Tech stack

**Lakehouse and processing**

![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-00ADD4?style=for-the-badge)
![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Spark SQL](https://img.shields.io/badge/Spark_SQL-D6336C?style=for-the-badge&logo=apachespark&logoColor=white)
![Structured Streaming](https://img.shields.io/badge/Structured_Streaming-E25A1C?style=for-the-badge)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Hadoop](https://img.shields.io/badge/Hadoop_MapReduce-C9A227?style=for-the-badge&logo=apachehadoop&logoColor=white)
![Hive](https://img.shields.io/badge/Hive-FDEE21?style=for-the-badge&logo=apachehive&logoColor=black)

**Azure**

![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![ADLS Gen2](https://img.shields.io/badge/ADLS_Gen2-0078D4?style=for-the-badge)
![Event Hubs](https://img.shields.io/badge/Event_Hubs-0078D4?style=for-the-badge)
![Key Vault](https://img.shields.io/badge/Key_Vault-0078D4?style=for-the-badge)
![Synapse](https://img.shields.io/badge/Synapse_Analytics-0078D4?style=for-the-badge)
![Azure Functions](https://img.shields.io/badge/Azure_Functions-0062AD?style=for-the-badge&logo=azurefunctions&logoColor=white)
![AKS](https://img.shields.io/badge/AKS-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)

**AWS**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![S3](https://img.shields.io/badge/S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white)
![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white)
![Glue](https://img.shields.io/badge/Glue-8C4FFF?style=for-the-badge)
![CloudWatch](https://img.shields.io/badge/CloudWatch-E7157B?style=for-the-badge)

**Warehouse and BI**

![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![Snowpipe](https://img.shields.io/badge/Snowpipe-14B8A6?style=for-the-badge)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

**Orchestration and platform**

![Dagster](https://img.shields.io/badge/Dagster-4F43DD?style=for-the-badge&logo=dagster&logoColor=white)
![Argo Workflows](https://img.shields.io/badge/Argo_Workflows-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Scala](https://img.shields.io/badge/Scala-DC322F?style=for-the-badge&logo=scala&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

**GenAI (learning)**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white)

---

## GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=suchetrenge&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=suchetrenge&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=suchetrenge&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</p>

---

## Let's connect

I'm always happy to talk about lakehouse architecture, streaming, cross-cloud pipeline design and the move from data engineering to AI engineering.

<p align="center">
  <a href="https://www.linkedin.com/in/suchet-renge-0b621725/"><img src="https://img.shields.io/badge/LinkedIn-suchet--renge-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,50:203A43,100:0F2027&height=120&section=footer" alt="" />
</p>
