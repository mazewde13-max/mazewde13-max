# Mikias Zewde
### Senior Quality Engineer | Test Automation | CI/CD | AI-Assisted Quality Engineering

> [!NOTE]
> **Live Portfolio Demonstrations Available Upon Request**
>
> Source repositories and implementation details are intentionally kept private.

Quality Engineering professional with 14+ years of experience in enterprise software testing, QA leadership, business risk mitigation, test automation and technical innovation.

My work spans hands-on quality engineering projects and professional initiatives that improve coverage, delivery confidence and risk visibility.

## Independent Engineering Projects

### AI-Orchestrated Insurance Quality Engineering Platform

An independent quality-engineering project testing the public Motor Insurance Quote Application originally authored by Watutemwa Matuze. This portfolio work focuses on test automation, CI/CD quality gates and AI-assisted failure analysis, not the original application implementation.

- Playwright and TypeScript automation, including BDD/Gherkin and cross-browser testing
- Functional, regression, negative and boundary coverage with requirements traceability
- Consolidated test evidence and automated quality gates
- Validated baseline of 440 test executions across 37 unique automated cases. The 440 figure represents executions, not unique test cases.
- AI-assisted failure classification and recommendations are advisory for human review; the AI does not override the original CI result.

### Enterprise-Style CI/CD Delivery Platform

An independent project demonstrating automated build, test and delivery workflows using GitHub Actions, Docker and Linux cloud infrastructure.

- Multi-environment delivery with automated testing and quality gates
- Container image build and publishing, followed by deployment validation
- Human-approved production deployment gate.

## High-Level Quality Engineering Architecture

```mermaid
flowchart LR
    change["Code change"] --> verification["Automated verification"]
    verification --> gate{"Quality gate"}
    gate -->|Pass| delivery["Environment delivery"]
    delivery --> approval["Production approval"]
    approval --> production["Production"]
    verification --> evidence["Failure evidence"]
    evidence --> triage["AI-assisted failure triage"]
    triage --> review["Human review"]
    gate -->|Fail| unchanged["Failure remains visible"]
```

## Portfolio Demonstrations

### 1. Multi-Environment CI/CD Pipeline

![Multi-environment CI/CD pipeline demonstrating lint, test, build, deployment, and approval stages](screenshots/insurance-cicd-pipeline.png)

This demonstration shows a successful multi-environment delivery workflow, from build through development and staging validation to a human-approved production deployment. Automated quality gates confirm that only verified changes advance through the pipeline.

### 2. AI Failure Triage — Controlled Test Failure

![Controlled test failure and AI-assisted failure triage workflow](screenshots/insurance-ai-failure-triage-01-pipeline.png)

This controlled test failure demonstrates the end-to-end triage workflow: QA evidence is consolidated, AI-assisted analysis is invoked, and the resulting assessment remains visible to reviewers. The workflow preserves the original failed quality gate.

### 3. AI Failure Triage — Assessment and Human Review

![AI failure triage assessment requiring human review](screenshots/insurance-ai-failure-triage-02-assessment.png)

The AI assessment identifies a likely mismatch and provides evidence-based recommendations while clearly stating that human review is required. Successful AI analysis does not override the failed test or quality gate; the failure remains authoritative until independently resolved.

## Professional Experience and Achievements

- Identified critical business requirement gaps and integration defects, influencing project reassessments and release decisions.
- Developed a rate comparison tool that identified hundreds of missing insurance rate changes.
- Reduced Product Owners' backlog creation time by 30–40% or more through Azure DevOps epic cloning and templating.
- Expanded insurance rating validation from 50–100 manual scenarios to 1,000+ automated scenarios.
- Developed a Sentry-to-Azure DevOps integration proof of concept.
- Led quality initiatives across five teams and 20+ QA professionals.
- Recipient of the Mission Excellence Award and Star Award.

## Technical Expertise

| Area | Technologies and Capabilities |
|---|---|
| Test Automation | Playwright, TypeScript, BDD/Gherkin |
| CI/CD and Delivery | GitHub Actions, Azure DevOps, Docker, Linux |
| AI-Assisted Quality | AI agents, GitHub Copilot CLI, structured response validation |
| API and Data Quality | Postman, REST APIs, SQL, business rules, insurance rating |
| Performance Testing | LoadRunner, JMeter, k6, Grafana |
| Quality Leadership | Test strategy, risk-based testing, release governance |

## Quality Engineering Philosophy

Quality engineering goes beyond identifying defects. It means proactively discovering business risks, validating complex requirements, improving delivery efficiency and ensuring that automation and AI strengthen rather than compromise software quality.

Detailed implementation and live technical demonstrations are available upon request.

## Professional Contact

[Connect with me on LinkedIn](https://www.linkedin.com/in/mikias-zewde-a05820448/)
