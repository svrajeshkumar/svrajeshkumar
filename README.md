# 👋 Hi, I'm Rajesh Shavi

### Technical Solution Architect · Full-Stack & AI Engineer · Multi-Agent & Generative AI · Computer Vision

# 💫 About Me:
<p align="justify">
I'm a solution architect who still writes and ships production code. Over 20+ years I've taken business problems from use-case definition through architecture to working software, and today most of my work sits where generative AI, computer vision and enterprise systems meet. I build LangGraph multi-agent workflows, RAG pipelines on Azure AI Search, YOLO and OpenCV vision applications, and the FastAPI back ends and React or Angular front ends that put them in front of users.
</p>

<p align="justify">
At GBR Group (Canary Wharf, London) I am technical lead and architect of <b>Kestrel</b>, an Endur-style energy trading and risk management (ETRM) platform. It began as a training and simulation platform and now runs in two editions: Kestrel Academy, which trains ETRM support, BA, test and developer staff, and a production edition being rolled out for a customer's live trading operations. I design and build its AI.
</p>

<p align="justify">
Recent work includes an enterprise multi-agent AI assistant on Azure AI Foundry, a computer-vision exception workflow for US FDA DSCSA drug-traceability compliance, a vision-based returns system that identifies individual pill bottles and posts them to the WMS, and on-device vision for AR smart glasses in warehouse picking. Before that I spent 15 years at BMC Software on BMC Helix and PATROL Agent, working on performance engineering, ITSM/CMDB integrations and pipelines, and grew from engineer to leading teams of up to 25. I have 4 patent applications pending (2 in the UK on generative-AI inference and ETRM commodity data lineage, and 2 in India on AI-driven skincare), have published three books (<i>Intelligent ETRM</i>, <i>Vision LLM Engineering</i> and <i>Prometheus – Quick Start Guide</i>), and am pursuing a part-time PhD in Computer Vision at EIMT.
</p>

## 🌐 Find Me:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2)](https://www.linkedin.com/in/rajesh-kumar-shavi-vasantha-1a4969452/)
[![Email](https://img.shields.io/badge/Email-0078D4?logo=microsoft-outlook&logoColor=white)](mailto:sv_rajesh_kumar@outlook.com)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-4285F4?logo=google-scholar&logoColor=white)](https://scholar.google.com/citations?user=hJqjeQ4AAAAJ&hl=en)
[![Website](https://img.shields.io/badge/Website-000000)](https://www.rkshavi.com/)

## ⚡ Kestrel ETRM: AI inside an energy trading platform
| Capability | What it does | Stack |
|---|---|---|
| **Explainable AI trading assistant** (new, Dec 2026) | Forecasts GB power prices with calibrated P10/P50/P90 bands, turns them into battery charge, discharge or hold decisions, and shows which market drivers moved each decision. A small language model on the customer's own machines writes a plain-English explanation, and its figures are checked against the engine before it is shown | Java 21 · gradient-boosted quantile models · exact TreeSHAP · conformal calibration · llama.cpp · Qwen2.5-1.5B (Apache-2.0) |
| **Quantity lineage** (patent pending, GB2629103.9) | Finds where a commodity quantity went wrong across trading, scheduling, metering, allocation and settlement | Java 21 · PostgreSQL |
| **Live market data** | Half-hourly GB power index from Elexon BMRS, loaded by the end-of-day batch with late-data alerts | Spring Boot · REST |
| **Platform** | Trade capture to settlement, VaR, credit, REMIT, workflow approvals and an Endur-style scripting layer; built, tested and deployed to Azure automatically | Spring Boot 4 · Java 21 · PostgreSQL · Keycloak · Flowable · React · GitHub Actions · Azure |

A research paper on the trading assistant's method is being prepared for Springer Nature.
Kestrel is modelled on Endur's OpenJVS and OpenComponents and is not affiliated with ION Group or Openlink. The Kestrel source is private.

## 🚀 Featured Work
| Project | What it does | Stack |
|---|---|---|
| **Enterprise Multi-Agent AI Assistant** | LangGraph supervisor routes requests to knowledge, research or analytics agents; tenant-aware RAG over company documents | FastAPI · LangGraph · Azure AI Foundry · GPT-5-mini · Azure AI Search · PostgreSQL |
| **DSCSA Compliance Exception Workflow** | Captures three sides of each drug package, reads barcodes with OCR fallback, routes failures into a digital exception workflow | Python · OpenCV · OCR · React · WMS integration |
| **Customer Returns Automation** | YOLO detection identifies each returned item, down to individual small pill bottles, and posts it to the WMS | YOLO · OpenCV · React |
| **Provider-Agnostic GenAI Layer** | Switch between Gemini and self-hosted Ollama by config; cut time-to-insight from ~10 min to under 30 s | Gemini · Ollama · 16 K8s microservices |
| **Edge AI for AR Smart Glasses** | On-device vision for warehouse picking; ~98% scan accuracy, ~25% faster picks | TensorFlow Lite · OpenCV · REST |
| **Real-Time Stock Visibility** | Kafka ingestion at 500k+ events/day with sub-second latency, removing a 4-hour visibility gap | Kafka · AWS EKS · Terraform |

## 💻 Tech Stack

### 🤖 Generative & Agentic AI
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-Pipelines-blue?style=for-the-badge)
![Azure AI Foundry](https://img.shields.io/badge/Azure%20AI%20Foundry-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)

### 🧠 Computer Vision & ML
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=for-the-badge&logo=yolo&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-27338e?style=for-the-badge&logo=opencv&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=PyTorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=TensorFlow&logoColor=white)
![TF Lite](https://img.shields.io/badge/TF%20Lite-On--Device-FF6F00?style=for-the-badge&logo=TensorFlow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![MLflow](https://img.shields.io/badge/mlflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)

### ⚙️ Back End & Front End
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Flask](https://img.shields.io/badge/flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![React](https://img.shields.io/badge/react-20232a?style=for-the-badge&logo=react&logoColor=61DAFB)
![Angular](https://img.shields.io/badge/angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/typescript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)

### ☁️ Cloud & DevOps
![Azure](https://img.shields.io/badge/azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/docker-0db7ed?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/kubernetes-326ce5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-2671E5?style=for-the-badge&logo=githubactions&logoColor=white)
![Grafana](https://img.shields.io/badge/grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

### 🗄️ Data & Streaming
![PostgreSQL](https://img.shields.io/badge/postgresql-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![Redis](https://img.shields.io/badge/redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)

## 📚 Books
- [**Intelligent ETRM: An Insider's Playbook for Applying AI to Energy Trading and Risk Systems in Power and Gas**](https://www.amazon.co.uk/dp/B0HWJQFJ7N)
- **Vision LLM Engineering** – [Kindle eBook](https://www.amazon.in/dp/B0HXVY8694) · [Paperback](https://www.amazon.co.uk/dp/B0HXVP3QLX)
- [**Prometheus – Quick Start Guide: Prometheus – open-source monitoring solution**](https://www.amazon.co.uk/dp/B0HWK43183)

## 🏅 Patents, Education & Certifications
- 📄 **2 UK patent applications filed (patent pending)**, sole inventor:
  - *System and Method for Verification-Gated Adaptive Allocation of Inference Resources to a Generative Language Model Using a Deterministic Computation Engine* – [GB2629268.0](https://www.search-for-intellectual-property.service.gov.uk/GB2629268.0) (filed 8 Dec 2026)
  - *Incremental Quantity-Conservation Lineage System and Method for Localising Data Inconsistencies Across Heterogeneous Commodity Data Systems* – [GB2629103.9](https://www.search-for-intellectual-property.service.gov.uk/GB2629103.9) (filed 5 Dec 2026)
- 📄 **2 Indian patent applications filed (patent pending)** with Intellectual Property India:
  - *System and Method for Cosmetic Product Selection and Dispensing* – No. 202521075993
  - *System and Method for Detecting Skin Conditions and Suggesting Skin Treatment* – No. 202421098307
- 🎓 **PhD in Computer Vision** (part-time, in progress) – EIMT
- 🎓 **MSc Big Data, Machine Learning and AI** – Edge Hill University, UK
- 🎓 **Applied Data Science** – University of Oxford
- 📜 TOGAF® Enterprise Architecture (in progress) · OpenAI certifications · AI Fluency: Framework and Foundations

## 📌 What You'll Find Here
- Multi-agent and RAG experiments with LangGraph and LangChain
- Computer-vision prototypes with YOLO, OpenCV and TensorFlow Lite
- Full-stack apps in FastAPI, Streamlit, React and Angular
- ML notebooks and certification work (TensorFlow, regression modelling)

# 📊 GitHub Stats:
![](https://github-readme-stats.vercel.app/api?username=svrajeshkumar&theme=radical&hide_border=false&include_all_commits=true&count_private=true)<br/>
![](https://github-readme-stats.vercel.app/api/top-langs/?username=svrajeshkumar&theme=radical&hide_border=false&include_all_commits=true&count_private=true&layout=compact)
