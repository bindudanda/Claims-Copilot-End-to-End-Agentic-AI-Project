
# Claims Copilot – End-to-End Agentic AI Project

## Project Overview

Claims Copilot is an end-to-end Agentic AI solution designed to assist insurance claims adjusters in reviewing claims, retrieving relevant policy information, and making informed decisions.

The solution combines structured insurance claims data with unstructured policy documents using Retrieval-Augmented Generation (RAG), Large Language Models (LLMs), LangGraph agents, Model Context Protocol (MCP), and Microsoft Azure cloud services.

The project demonstrates a comprehensive AI architecture covering data engineering, intelligent document processing, agent orchestration, vector search, AI evaluations, security, CI/CD, and cloud deployment.

## Business Problem

Insurance claims adjusters often need to review multiple sources of information, including:

- Insurance policy documents
- Claims and payment records
- Coverage details and exclusions
- Policy endorsements
- Standard Operating Procedures (SOPs)
- Historical claims and adjuster notes

Manually searching through these sources can be time-consuming and may lead to inconsistent decisions.

Claims Copilot is designed to address these challenges by providing context-aware, source-backed answers while maintaining human oversight for complex and high-risk cases.

## Project Objectives

- Reduce manual effort in insurance claims review.
- Improve the accuracy and consistency of information retrieval.
- Provide AI-generated responses supported by source citations.
- Integrate structured and unstructured insurance data.
- Enable intelligent tool selection through AI agents.
- Escalate uncertain or high-risk cases to human reviewers.
- Establish a scalable, secure, and reliable Azure-based architecture.
- Implement automated testing, AI evaluations, and deployment workflows.

## Key Features

- AI-powered conversational claims assistant
- Intelligent document processing and OCR
- Bronze, Silver, and Gold medallion architecture
- Retrieval-Augmented Generation (RAG)
- Semantic, vector, and keyword-based hybrid search
- LangGraph-based agent orchestration
- Model Context Protocol (MCP) integration
- Policy coverage and exclusion retrieval
- Source-based citations
- Human-in-the-loop escalation
- Personally Identifiable Information (PII) masking
- AI guardrails and content safety
- AI evaluations and performance monitoring
- Automated CI/CD and infrastructure provisioning

## Solution Architecture

The proposed architecture integrates data engineering, generative AI, agent orchestration, enterprise tools, and cloud infrastructure.

```mermaid
flowchart TD
    A[Insurance Claims Adjuster] --> B[Chat UI]
    B --> C[FastAPI Service]
    C --> D[LangGraph Agent]

    D <--> E[Azure OpenAI LLM]
    D <--> F[AI Guardrails]

    D --> G[MCP Claims Lookup]
    D --> H[MCP Policy Search]
    D --> I[MCP Escalation]

    G --> J[Azure SQL Database]
    H --> K[RAG Service]
    I --> L[Human Reviewer]

    K --> M[Azure AI Search]

    N[Claims and Policy Data] --> O[Azure Data Factory]
    P[Policy PDFs and SOPs] --> O

    O --> Q[Bronze Layer]
    Q --> R[Azure Document Intelligence and Databricks]
    R --> S[Silver Layer]
    S --> T[Gold Layer]

    T --> J
    T --> U[Document Chunking and Embeddings]
    U --> M

    V[LangSmith and Azure Monitor] -.-> D
```

## Azure Data and Knowledge Layer

The data and knowledge layer provides the foundation for accurate, reliable, and context-aware AI responses.

It integrates structured insurance data with policy documents through Azure data engineering and document processing services.

### Medallion Architecture

| Layer | Description |
|-------|-------------|
| Bronze | Stores raw claims data, policy documents, and source files. |
| Silver | Cleans, validates, standardizes, and masks sensitive information. |
| Gold | Provides curated, trusted, and AI-ready datasets for downstream applications. |
| Knowledge | Stores document chunks, metadata, and vector embeddings for intelligent retrieval. |

### Data Processing Flow

```mermaid
flowchart LR
    A[Raw Data and PDFs] --> B[Azure Data Factory]
    B --> C[Bronze]
    C --> D[Databricks and Document Intelligence]
    D --> E[Silver]
    E --> F[Gold]
    F --> G[Azure SQL]
    F --> H[Chunking and Embeddings]
    H --> I[Azure AI Search]
```

## Sample Insurance Dataset

The solution design uses a synthetic insurance dataset representing a fictional insurance organization.

| Dataset Component | Count |
|-------------------|------:|
| Relational Tables | 15 |
| Claims | 15,000 |
| Policies | 545 |
| Insured Customers | 330 |
| Adjusters | 250 |
| Claim Coverage Records | 18,152 |
| Claim Payment Records | 35,132 |
| Claim Reserve Records | 81,682 |
| Claim Notes | 43,539 |
| PDF Documents | 132 |

### Insurance Data Model

The relational data model consists of the following 15 tables:

| Category | Tables |
|----------|--------|
| Reference Data | product, coverage_type, peril, policy_form, catastrophe_event |
| People | insured, adjuster |
| Policy Data | policy, policy_coverage, policy_endorsement |
| Claims Data | claim, claim_coverage, claim_payment, claim_reserve, claim_note |

The data model supports claim status lookups, policy coverage verification, payment and reserve analysis, and policy document retrieval.

## Intelligent Document Processing

Insurance policy documents contain important information such as coverage conditions, exclusions, deductibles, and claim handling procedures.

The proposed document processing pipeline includes:

1. Ingest policy PDFs and supporting documents using Azure Data Factory.
2. Store raw documents in Azure Data Lake Storage Gen2.
3. Extract text, headings, and tables using Azure Document Intelligence.
4. Apply OCR to scanned documents.
5. Clean and standardize extracted information.
6. Detect and mask sensitive information.
7. Split documents into meaningful sections and chunks.
8. Generate vector embeddings using Azure OpenAI.
9. Index document chunks and metadata in Azure AI Search.

### Document Chunking and Embeddings

Documents are divided into meaningful sections based on their structure rather than relying exclusively on fixed-size text splitting.

Each chunk contains relevant metadata, including:

- Document ID
- Policy form number
- Product code
- Policy edition date
- Section title
- Sub-clause
- Claim ID, where applicable

Azure OpenAI embeddings convert document text into numerical vector representations.

Azure AI Search uses these embeddings together with keyword search and metadata filters to retrieve relevant policy information.

## Retrieval-Augmented Generation (RAG)

Retrieval-Augmented Generation enhances LLM responses by retrieving relevant information from enterprise knowledge sources before generating an answer.

### RAG Workflow

1. Receive the user's question.
2. Retrieve relevant policy sections from Azure AI Search.
3. Apply metadata filters and hybrid search.
4. Include the retrieved information in the LLM prompt.
5. Generate a context-aware response.
6. Provide citations to the supporting documents.
7. Escalate or indicate insufficient information when reliable evidence is unavailable.

RAG is intended to reduce hallucinations and improve the reliability of AI-generated responses.

## Agentic AI with LangGraph

LangGraph is used to design a stateful AI agent that determines which tools and information sources are required to answer a user's question.

The agent is designed to:

- Identify the user's intent.
- Determine whether the question requires claims data, policy information, or both.
- Select the appropriate MCP tools.
- Maintain conversation state and context.
- Combine structured data with retrieved policy information.
- Generate responses with supporting citations.
- Escalate uncertain or high-risk cases to human reviewers.

## Model Context Protocol (MCP)

Model Context Protocol provides a standardized mechanism for AI agents to interact with external tools and enterprise data sources.

The proposed solution includes three MCP servers.

| MCP Server | Example Tool | Purpose |
|------------|--------------|---------|
| Claims Database | get_claim_status() | Retrieve structured claims information from the database. |
| Policy Search | search_policy() | Retrieve relevant policy sections through the RAG service. |
| Escalation | create_review_task() | Create a review task for a human adjuster. |

Each tool is designed with defined input and output schemas, authentication, and audit logging.

## End-to-End Workflow

Example user question:

> Is water damage covered for Claim #4521?

The proposed system processes the request as follows:

1. The claims adjuster submits a question through the chat interface.
2. FastAPI receives the request.
3. The LangGraph agent identifies the question type.
4. The MCP Claims Database tool retrieves claim details.
5. The MCP Policy Search tool retrieves relevant policy clauses.
6. Azure AI Search returns relevant document chunks.
7. Azure OpenAI generates a response using the retrieved evidence.
8. AI guardrails validate the response and protect sensitive information.
9. The response is displayed with supporting citations.
10. If the response has insufficient confidence or involves high risk, the case is escalated to a human reviewer.

This example illustrates the proposed workflow rather than an actual insurance coverage determination.

## Technology Stack

### Application and Backend

| Technology | Purpose |
|------------|---------|
| Python | Backend development and AI integration |
| FastAPI | REST API development |
| Streamlit / Chainlit | Conversational user interface |

### Artificial Intelligence

| Technology | Purpose |
|------------|---------|
| Azure OpenAI | Large Language Models and embeddings |
| GPT-4o / GPT-4o-mini | AI response generation and model routing |
| LangChain | LLM integration and RAG workflows |
| LangGraph | Stateful AI agent orchestration |
| MCP / FastMCP | Standardized tool integration |
| Azure AI Search | Hybrid, semantic, and vector search |
| LangSmith | AI tracing, monitoring, and evaluation |

### Azure Data Engineering

| Technology | Purpose |
|------------|---------|
| Azure Data Factory | Data ingestion and pipeline orchestration |
| Azure Data Lake Storage Gen2 | Cloud-based data storage |
| Azure Databricks | Data transformation and processing |
| Delta Lake | Bronze, Silver, and Gold data management |
| Azure SQL Database | Structured claims and policy information |
| Azure Document Intelligence | PDF processing and OCR |
| Azure AI Language | PII detection and masking |
| Microsoft Purview | Data governance |

### DevOps and Cloud Infrastructure

| Technology | Purpose |
|------------|---------|
| Git and GitHub | Version control and collaboration |
| GitHub Actions | CI/CD automation |
| pytest | Automated Python testing |
| Docker | Application containerization |
| Terraform | Infrastructure as Code |
| Azure Container Registry | Container image management |
| Azure Container Apps | Application deployment |
| Azure Key Vault | Secrets management |
| Azure Monitor | Infrastructure and application monitoring |
| Application Insights | Application performance monitoring |
| Managed Identity and RBAC | Secure authentication and access control |

## AI Evaluations and LLMOps

The proposed solution includes an evaluation framework to measure the quality, reliability, and performance of AI-generated responses.

A golden dataset of 50 representative questions, expected answers, and supporting sources is planned for evaluation.

### Proposed Evaluation Targets

| Evaluation Metric | Target |
|-------------------|--------|
| Response Groundedness | At least 95% |
| Citation Accuracy | At least 98% |
| Missed Required Escalations | 0 |
| Response Latency | Less than 2 seconds |

These metrics represent proposed quality targets and are not measured implementation results.

LangSmith, Azure AI Foundry evaluations, and Application Insights support the planned evaluation and monitoring processes.

## CI/CD and Azure Deployment

The proposed CI/CD pipeline automates application testing, quality validation, containerization, and cloud deployment.

```mermaid
flowchart LR
    A[GitHub Repository] --> B[Pull Request and Review]
    B --> C[Automated Tests]
    C --> D[AI Evaluation Gate]
    D --> E[Docker Build]
    E --> F[Azure Container Registry]
    F --> G[Terraform]
    G --> H[Development]
    H --> I[Testing]
    I --> J[Production Approval]
    J --> K[Production]
```

### Deployment Strategy

- GitHub Actions for continuous integration and delivery.
- Automated linting, unit tests, and MCP tool tests.
- AI evaluation gates before deployment.
- Docker for consistent application packaging.
- Terraform for Azure infrastructure provisioning.
- Separate development, testing, and production environments.
- Manual approval before production deployment.
- Continuous monitoring and alerting.

## Security, Governance, and Responsible AI

The proposed architecture incorporates security and responsible AI practices throughout the system.

- Personally Identifiable Information (PII) detection and masking
- Azure Key Vault for secure secrets management
- Managed Identity for service authentication
- Role-Based Access Control (RBAC)
- Azure AI Content Safety and AI guardrails
- Data governance through Microsoft Purview
- Audit logging and traceability
- Source-based responses and citations
- Human-in-the-loop review for critical decisions
- Monitoring of application errors, latency, and operational costs

Claims Copilot is designed to assist insurance professionals rather than replace human judgment or independently make final claims decisions.

## Project Documentation

The following interactive architecture walkthroughs provide detailed explanations of the proposed solution.

| Document | Description |
|----------|-------------|
| [Claims Copilot Blueprint](./Claims%20Copilot%20Blueprint.html) | End-to-end Agentic AI architecture covering RAG, LangGraph, MCP, evaluations, CI/CD, and Azure deployment. |
| [Azure Data and Knowledge Layer](./Azure%20Data%20and%20Knowledge%20Layer.html) | Detailed Azure data architecture covering insurance data modeling, medallion architecture, document processing, embeddings, and knowledge retrieval. |

### How to View the Interactive Documentation

1. Download the HTML files from this repository.
2. Open the downloaded files in a web browser.
3. Use the Next and Back buttons to navigate through the architecture.
4. Use the Play button to view the animated walkthrough.
5. Use the full-screen option for a presentation view.

The interactive documents provide visual explanations of the architecture, data flow, and individual system components.

## Repository Structure

```text
Claims-Copilot--End-to-End-agentic-AI-project/
│
├── README.md
├── Claims Copilot Blueprint.html
└── Azure Data and Knowledge Layer.html
```

## Expected Business Benefits

- Reduced manual effort in claims review
- Faster access to policy and claims information
- Improved consistency in claims evaluation
- Increased transparency through source citations
- Improved operational efficiency
- Enhanced data quality and governance
- Scalable AI-powered decision support
- Improved collaboration between AI systems and human reviewers

## Key Learning Areas

This project explores the integration of modern AI, data engineering, software development, and cloud technologies to address a real-world business problem.

Key learning areas include:

- End-to-end Agentic AI architecture
- Enterprise data engineering
- Insurance domain data modeling
- Intelligent document processing
- Retrieval-Augmented Generation (RAG)
- Large Language Model integration
- LangGraph agent orchestration
- Model Context Protocol (MCP)
- AI evaluations and LLMOps
- Azure cloud architecture
- Infrastructure as Code
- CI/CD automation
- Security and responsible AI

## Project Status

**Current Phase: Solution Architecture and Design**

This repository documents the proposed end-to-end architecture, technical design, and data and knowledge layer for the Claims Copilot solution.

The interactive HTML documents serve as architectural blueprints and educational resources for understanding the integration of AI agents, enterprise data, cloud services, and automated deployment workflows.

Implementation, integration, testing, evaluation, and deployment can be carried out in subsequent project phases.




