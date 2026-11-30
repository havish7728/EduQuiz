# EduQuiz 2.0 — Architecture Documentation

## 1. As-Is Architecture

The existing EduQuiz application follows a monolithic architecture using Flask, Jinja2 templates and an OpenAI-compatible Generative AI API.

### Current Workflow

1. User enters a topic, difficulty and question count.
2. Flask receives the form submission.
3. The application constructs an AI prompt.
4. The LLM generates questions in JSON format.
5. Questions and answers are stored in Flask session cookies.
6. The user completes the quiz.
7. Flask evaluates answers and displays results.

### Current Components

- Presentation Layer: HTML, CSS and Jinja2
- Application Layer: Flask
- AI Layer: OpenAI-compatible API
- State Management: Flask client-side sessions
- Deployment: Local development server

## 2. Architectural Limitations

- Tightly coupled application logic.
- Synchronous LLM requests.
- Client-side storage of correct answers.
- Hardcoded application secret.
- Missing persistent database.
- Missing authentication and authorization.
- Missing server-side input validation.
- Missing RAG-based knowledge retrieval.
- Missing caching and background processing.
- No demonstrated production scalability.

## 3. Proposed To-Be Architecture

EduQuiz 2.0 will initially follow a modular monolithic architecture with independently scalable background workers.

### Proposed Components

- Presentation Layer: HTML, CSS and Jinja2
- Application Layer: Modular Flask application
- Authentication Layer: Secure authentication and authorization
- Service Layer: Quiz, assessment and retrieval services
- Persistence Layer: PostgreSQL
- Vector Search Layer: pgvector
- Caching Layer: Redis
- Background Processing: Celery
- AI Layer: RAG and controlled LLM workflows
- Knowledge Base: Approved programming PDFs
- Deployment Layer: Docker and AWS
- Observability Layer: Structured logging and metrics

## 4. Architectural Decisions

### ADR-001: Retain Flask

Retain the existing Flask framework to minimize unnecessary migration effort.

### ADR-002: Adopt Modular Monolithic Architecture

Separate application responsibilities into modules before considering microservices.

### ADR-003: Adopt PostgreSQL and pgvector

Use PostgreSQL for persistent application data and vector-based knowledge retrieval.

### ADR-004: Introduce Background Processing

Move expensive AI generation workloads outside the main HTTP request lifecycle.

### ADR-005: Implement RAG

Generate programming questions using retrieved evidence from approved PDF documents.

### ADR-006: Security by Design

Implement secure configuration, authentication, input validation, access controls and isolated code execution.

### ADR-007: Performance-Driven Scaling

Validate application capacity using load testing before introducing additional infrastructure.

## 5. Scalability Objective

Support 1,000 concurrent users under a defined workload through caching, background processing, connection pooling, horizontal scaling and controlled AI consumption.

The scalability objective must be verified through performance testing before being claimed as an achieved capability.

## 6. Architecture Status

Proposed. Subject to implementation, testing and architectural review.