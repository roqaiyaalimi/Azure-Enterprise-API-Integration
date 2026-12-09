
# Azure Integration Services — Service Desk API Modernisation

### Enterprise Software Engineering | Cloud Architecture | Backend Engineering | DevOps

![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge)
![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge)
![DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge)
![Bicep](https://img.shields.io/badge/Bicep-0078D4?style=for-the-badge)
![REST](https://img.shields.io/badge/REST_APIs-009688?style=for-the-badge)
![Testing](https://img.shields.io/badge/Automated_Testing-238636?style=for-the-badge)

---

## Project Overview

| Category | Details |
|---|---|
| Project | Azure Integration Services — Service Desk API Modernisation |
| Industry Partner | Massey University Information Technology Services (ITS) |
| Role | Software Engineering Capstone Team Member |
| Project Type | Enterprise Integration Proof of Concept |
| Year | 2026 |
| Team Size | Four Software Engineering Students |
| Academic Result | Grade A |
| Methodology | Agile Software Development |

An industry-focused software engineering project involving the design, development, testing and deployment of a cloud-based enterprise integration proof of concept using Microsoft Azure Integration Services.

The solution supports synchronous and asynchronous service desk operations, secure API access, fault-tolerant message processing, automated deployment and operational monitoring.

---

## Individual Engineering Achievements

| Metric | Result |
|---|---:|
| Completed Work Items | 67 |
| Commits Reported | 65 |
| Share of Team Pull Requests | 27% |
| Lines of Code Added | 2,256 |
| Lines of Code Removed | 311 |
| Automated Solution Testing Milestone | 92/92 Passed |
| Academic Result | Grade A |

Activity metrics are reported in the final Week 12 group report and summarised in my October 2026 individual assessment. They represent development activity rather than standalone measures of software quality.

---

## Project Objectives

- Modernise enterprise service desk API integration.
- Support synchronous and asynchronous communication.
- Improve integration reliability and fault tolerance.
- Implement secure API access.
- Enable repeatable infrastructure deployment.
- Improve operational monitoring and observability.
- Validate software behaviour through automated testing.
- Deliver maintainable technical documentation.

---

## High-Level System Architecture

```mermaid
flowchart TD
    A[Client Application] --> B[Azure API Management]
    B --> C[ASP.NET Core Web API]
    C --> D[Azure Service Bus Queue]
    C --> F[Service Management System]
    D --> E[Worker Service]
    E --> F
    D --> G[Dead-Letter Queue]
    H[Azure Key Vault] -.-> C
    H -.-> E
    C -.-> I[Application Insights]
    E -.-> I
    I --> L[Monitoring Workbook and Dashboard]
    J[Azure DevOps CI/CD] --> K[Bicep Infrastructure]
    K -.-> B
    K -.-> C
    K -.-> D
```

This is a simplified conceptual representation of the integration architecture.

---

## Technology Stack

| Engineering Domain | Technologies |
|---|---|
| Programming | C# |
| Backend Engineering | ASP.NET Core, .NET |
| Cloud Computing | Microsoft Azure |
| API Gateway | Azure API Management |
| Application Hosting | Azure App Service |
| Messaging | Azure Service Bus |
| Background Processing | .NET Worker Service |
| Security | Azure Key Vault, Managed Identities, RBAC |
| Infrastructure as Code | Bicep |
| Deployment Automation | Azure CLI |
| DevOps | Azure DevOps, CI/CD Pipelines |
| Observability | Application Insights |
| Operational Monitoring | Azure Workbooks, Azure Dashboards |
| Version Control | Git |
| Project Management | Azure Boards |
| Documentation | Azure DevOps Wiki, ADRs |
| Software Quality | Unit Testing, Regression Testing, Code Reviews |
| API Documentation | OpenAPI, RAML |

---

## My Individual Technical Contributions

### 1. Backend Engineering and REST API Development

- Implemented initial API endpoint functionality.
- Developed the work-kinds reference API endpoint.
- Implemented service, controller and DTO components.
- Implemented shared action-type lookup functionality.
- Registered scoped services using dependency injection.
- Contributed to shared API and Worker integration components.
- Implemented field mapping and validation.
- Addressed technical review feedback and strengthened API contracts.

### 2. Azure Cloud Engineering

- Contributed to Azure App Service deployment.
- Implemented Azure API Management product configuration.
- Associated imported APIs with APIM products.
- Contributed to Azure Service Bus provisioning.
- Contributed to Worker hosting configuration.
- Worked with cloud resource configuration and deployment.

### 3. Infrastructure as Code

- Implemented and updated Bicep infrastructure definitions.
- Contributed to Service Bus namespace and queue provisioning.
- Configured dead-letter queue settings.
- Implemented infrastructure configuration supporting APIM security.
- Contributed to repeatable cloud deployment processes.

### 4. API Security and Access Control

- Implemented APIM subscription-key protection.
- Verified unauthorised requests returned HTTP 401.
- Verified authorised requests returned HTTP 200.
- Implemented Worker Service Bus receiver RBAC.
- Implemented global APIM CORS configuration.
- Configured exposed response headers.
- Contributed to secure integration and access-control practices.

### 5. Enterprise System Integration

- Verified upstream service management API behaviour.
- Investigated endpoint response structures.
- Verified field projections and response contracts.
- Identified RAML field-schema limitations.
- Investigated composite API route behaviour.
- Verified upstream boolean-field behaviour.
- Implemented integration components based on verified upstream responses.
- Used synthetic test data and sanitised evidence.

### 6. Software Architecture and Shared Components

- Implemented reusable DTO patterns.
- Implemented shared action-type lookup services.
- Applied dependency injection.
- Contributed to shared client extraction for API and Worker components.
- Contributed to architecture decision documentation.
- Maintained separation between shared services and route-specific business logic.

### 7. Asynchronous Messaging and Worker Services

- Contributed to Worker Service scaffolding.
- Implemented asynchronous Service Bus queue sender functionality.
- Added automated queue sender tests.
- Implemented Worker ticket-creation handler functionality.
- Integrated Worker processing with the upstream service management API.
- Contributed to Worker health endpoint configuration.
- Contributed to Worker hosting and dependency documentation.
- Worked with HTTP 202 Accepted asynchronous processing patterns.

### 8. Reliability and Fault Tolerance

- Implemented custom exceptions for invalid upstream data.
- Implemented HTTP 502 Bad Gateway error handling.
- Implemented HTTP 502 handling for asynchronous queue-send failures.
- Investigated retry and dead-letter queue behaviour.
- Supported controlled poison-message testing.
- Verified message failure after five delivery attempts.
- Documented failure scenarios and operational behaviour.

### 9. API Performance and Caching

- Implemented APIM caching for work-kinds reference data.
- Contributed to cache policy verification.
- Documented supporting caching evidence.
- Evaluated caching behaviour using policy configuration and test evidence.

### 10. Observability and Operational Monitoring

- Developed an Azure monitoring workbook.
- Contributed to Azure dashboard configuration.
- Implemented configurable Trace ID parameters.
- Updated monitoring queries to support selected trace identifiers.
- Verified parameter-driven query behaviour.
- Corrected dashboard definitions.
- Captured operational monitoring evidence.
- Contributed to failed-request metrics and test-index updates.
- Documented manual monitoring deployment procedures.

### 11. Software Testing and Quality Assurance

- Developed service-level and controller-level unit tests.
- Implemented tests using an in-memory fake integration client.
- Verified HTTP 200, 400, 404 and 502 response paths.
- Implemented regression tests for upstream field behaviour.
- Developed independent filtering-condition tests.
- Implemented controller exception-path tests.
- Implemented Worker ticket-creation tests.
- Implemented asynchronous queue sender tests.
- Supported retry and dead-letter verification.
- Participated in automated CI validation and technical code reviews.

### 12. Data Privacy and Sanitisation

- Designed privacy-focused DTO structures.
- Restricted unnecessary upstream personal information.
- Implemented reflection-based privacy regression tests.
- Used synthetic data for integration verification.
- Sanitised technical screenshots and documentation.
- Applied privacy-conscious evidence and logging practices.

### 13. DevOps and Continuous Deployment

- Contributed to App Service deployment automation.
- Implemented API-to-product association using Azure CLI.
- Contributed to Worker CI/CD integration.
- Worked with feature branches and pull requests.
- Managed assigned Azure Boards work items.
- Resolved CI validation issues.
- Responded to technical review feedback.
- Maintained traceability between implementation, testing and documentation.

### 14. Developer Experience

- Completed and published Developer Portal work.
- Contributed to API consumer onboarding.
- Verified subscription-based API access.
- Developed supporting Developer Portal documentation.

### 15. Technical Documentation

- Contributed to architecture decision records.
- Documented upstream API route behaviour.
- Documented RAML findings.
- Documented Worker dispatch and ticket-creation behaviour.
- Documented retry and dead-letter findings.
- Documented monitoring workbook and dashboard deployment.
- Maintained Wiki and testing evidence.
- Contributed final report sections covering customisation, known limitations and source distribution/licensing.

### 16. Agile Collaboration and Project Delivery

- Managed assigned engineering tasks through Azure Boards.
- Collaborated within a four-person development team.
- Participated in technical discussions and code reviews.
- Coordinated dependencies across connected components.
- Addressed implementation feedback.
- Contributed to final project reporting and presentation.

---

## Engineering Quality and Validation

| Validation Area | Documented Result |
|---|---|
| API Access Without Subscription Key | HTTP 401 |
| API Access With Valid Subscription Key | HTTP 200 |
| Invalid Upstream Data | HTTP 502 |
| Asynchronous Queue-Send Failure | HTTP 502 |
| Automated Solution Test Milestone | 92 Passed, 0 Failed |
| Controlled Poison-Message Test | Dead-lettered After Five Attempts |
| Monitoring Trace Parameter | Parameter-driven Queries Verified |
| Privacy Regression Testing | Restricted DTO Properties |

---

## Software Engineering Workflow

```mermaid
flowchart LR
    A[Azure Boards] --> B[Feature Branch]
    B --> C[Implementation]
    C --> D[Automated Tests]
    D --> E[Pull Request]
    E --> F[Code Review]
    F --> G[CI Validation]
    G --> H[Merge]
    H --> I[Deployment and Verification]
    I --> J[Documentation]
```

---

## Technical Competencies Demonstrated

- Enterprise Software Engineering
- Backend Development
- RESTful API Development
- Cloud Integration Architecture
- Distributed Systems Fundamentals
- Asynchronous Message Processing
- API Security and Access Control
- Infrastructure as Code
- Deployment Automation
- DevOps and CI/CD
- Software Reliability
- Error Handling
- API Performance and Caching
- Operational Monitoring
- Distributed Tracing
- Automated Software Testing
- Data Privacy and Sanitisation
- Technical Documentation
- Agile Software Development
- Collaborative Engineering

---

## Engineering Lessons

This project strengthened my understanding of:

- Evidence-driven software engineering.
- Verifying external API contracts before implementation.
- Designing reusable and maintainable software components.
- Testing failure scenarios alongside successful operations.
- Distinguishing asynchronous acceptance from successful processing.
- Designing monitoring tools for operational users.
- Incorporating security and privacy into software design.
- Maintaining traceability throughout the software development lifecycle.
- Responding constructively to technical review.
- Distinguishing a working proof of concept from a production-ready service.

---

## Project Outcomes

- Industry-focused enterprise cloud integration proof of concept.
- Practical experience across application development, infrastructure, deployment, testing and operations.
- Documented individual contributions across multiple engineering domains.
- Successful automated testing and controlled failure-verification milestones.
- Academic achievement of Grade A.

---

## Repository Purpose

This repository serves as a personal software engineering portfolio case study.

Future additions may include independently developed demonstrations, conceptual architecture diagrams, API examples and automated testing examples.

---

## Confidentiality and Intellectual Property

This portfolio describes an academic industry project.

Proprietary source code, credentials, private repository links, internal infrastructure identifiers and sensitive operational information are excluded.

Publication of project-specific information is subject to appropriate university and industry-partner permissions.

---

## Author

**Roqaiya Alimi**

Computer Science Graduate | Software Engineering Student

[GitHub](https://github.com/roqaiyaalimi) |
[LinkedIn](https://www.linkedin.com/in/roqaiya-alimi-b9556a252)

---

*Engineering reliable solutions. Driving innovation. Pursuing excellence.*
