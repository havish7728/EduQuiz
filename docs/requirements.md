# EduQuiz 2.0 — Software Requirements

## 1. Project Overview

EduQuiz 2.0 is a scalable, secure, AI-powered educational and programming assessment platform that generates grounded questions using Retrieval-Augmented Generation (RAG).

## 2. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | User registration and authentication |
| FR-02 | Topic and programming language selection |
| FR-03 | Beginner, intermediate and advanced difficulty levels |
| FR-04 | Configurable question count |
| FR-05 | Programming PDF ingestion and processing |
| FR-06 | Semantic retrieval from approved knowledge sources |
| FR-07 | PDF-grounded question generation |
| FR-08 | Source document and page citations |
| FR-09 | Automatic MCQ evaluation |
| FR-10 | Coding challenges and isolated code execution |
| FR-11 | Quiz history and performance analytics |
| FR-12 | Question caching and reuse |
| FR-13 | AI-generated question validation |
| FR-14 | Reject questions with insufficient source evidence |

## 3. Non-Functional Requirements

| ID | Requirement | Target |
|---|---|---|
| NFR-01 | Scalability | 1,000 concurrent users under a defined workload |
| NFR-02 | API performance | p95 below 200 ms for standard non-AI endpoints |
| NFR-03 | Availability | 99.9% target |
| NFR-04 | Security | OWASP-aligned security controls |
| NFR-05 | Maintainability | Modular application architecture |
| NFR-06 | Reliability | Controlled retries and graceful error handling |
| NFR-07 | Observability | Structured logs and performance metrics |
| NFR-08 | Deployability | Containerized cloud deployment |
| NFR-09 | Data integrity | Persistent and transaction-safe storage |
| NFR-10 | AI grounding | Programming questions supported by approved PDF evidence |
| NFR-11 | Cost efficiency | Caching, quotas and controlled AI consumption |
| NFR-12 | Testability | Automated unit, integration and load tests |

## 4. Initial Technology Stack

- Python and Flask
- HTML, CSS and Jinja2
- PostgreSQL and pgvector
- Redis
- Celery
- PyMuPDF
- OpenAI-compatible LLM API
- LangChain and LangGraph where justified
- Docker
- GitHub Actions
- AWS
- Locust
- Pytest

## 5. Development Principles

- Security by design
- Modular architecture
- Incremental development
- Separation of concerns
- Evidence-based AI generation
- Test-driven performance optimization
- No secrets committed to Git

## 6. Success Criteria

The application must be deployed securely, generate programming questions supported by approved PDFs, maintain persistent assessment records and demonstrate support for 1,000 concurrent users through documented load testing.

All performance and availability targets remain provisional until validated.