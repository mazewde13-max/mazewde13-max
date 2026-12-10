
# Mikias Zewde
### Senior QA Engineer | Quality Engineering | AI Workflow Orchestration

Quality Engineering professional with 14+ years of experience in enterprise software testing, QA leadership, business risk mitigation, test automation and technical innovation.

My portfolio demonstrates hands-on implementation of enterprise-style CI/CD pipelines, scalable test automation and AI-driven quality engineering workflows.

## Engineering Portfolio

### 1. AI-Orchestrated Insurance QA Platform

[Explore Repository](https://github.com/mazewde13-max/playwright-insurance-lab)

Designed and implemented an advanced quality engineering ecosystem combining insurance application testing, scalable automation, CI/CD and AI-powered failure analysis.

**Key Capabilities**

- Playwright automation using TypeScript
- Native and BDD/Gherkin test frameworks
- Functional, regression, negative and boundary testing
- Cross-browser testing with Chromium, Firefox and WebKit
- Parallel execution using matrix jobs, sharding and workers
- Validated baseline of 440 test executions across 37 unique automated case IDs; four inventory cases are not automated
- The 440 figure counts executions, not unique test cases
- The advanced cross-browser workflow is on `qa/advanced-playwright`; the current `main` schedule runs Chromium only
- Requirements and test case traceability
- Consolidated test reporting and diagnostic artifacts
- Automated quality gates

**AI Failure Triage Agent**

- Automated failure-triggered AI orchestration
- Collection of test reports and diagnostic evidence
- Best-effort redaction of recognized credentials, email addresses, SSN-shaped strings and phone numbers; names, addresses and dates of birth are not comprehensively detected
- The Copilot CLI has a read tool; prompt instructions ask it to use only supplied evidence, but file reads are not technically disabled
- Structured prompt construction
- Live GitHub Copilot CLI integration
- JSON schema response validation
- Evidence-based failure classification
- Confidence assessment and actionable recommendations
- Controlled invocation limits and error handling
- Advisory-only decision-making and human oversight
- Preservation of CI/CD quality gate integrity

[View Live AI Failure Triage Validation](https://github.com/mazewde13-max/playwright-insurance-lab/actions/runs/48214547319)

### 2. Enterprise-Style CI/CD Pipeline

[Explore Repository](https://github.com/mazewde13-max/cicd-demo-app)

Designed and implemented CI/CD infrastructure from scratch using GitHub Actions, Docker and Linux cloud servers.

**Key Capabilities**

- Multi-environment deployment architecture
- Development, staging and production workflows
- Parallel linting, unit and integration testing
- Docker image builds and container registry publishing
- Automated smoke and regression testing
- Secure SSH deployment authentication
- Environment variables and secrets management
- Dependency caching and artifact management
- Conditional workflow execution
- Automated quality gates
- Manual production environment approval; self-review is permitted, so this is not independent approval
- Commit-level deployment traceability

## Quality Engineering Architecture

```mermaid
flowchart LR
    subgraph Deployment["Deployment CI/CD"]
        lab_push["Lab main push"] --> lab_checks["Checks"]
        lab_push --> lab_build["Build and publish image"]
        lab_checks --> lab_dev["Dev deployment and regression"]
        lab_build --> lab_dev
        lab_dev --> lab_staging["Staging deployment and regression"]
        lab_staging --> lab_approval["Manual Prod approval"]
        lab_approval --> lab_prod["Production deployment"]
        demo_push["Demo app push"] --> demo_checks["Lint, unit and integration checks"]
        demo_checks --> demo_build["Build and publish image"]
        demo_build --> demo_staging["Staging deployment and Playwright"]
        demo_staging --> demo_approval["Manual Prod approval"]
        demo_approval --> demo_prod["Production deployment"]
    end
    subgraph Quality["Independent QA and AI triage"]
        qa_trigger["PR check or QA-branch push"] --> qa_run["Chromium check or advanced matrix"]
        qa_run --> qa_evidence["Consolidated QA evidence"]
        qa_evidence --> qa_result{"QA result"}
        qa_result --> qa_pass["QA gate passes"]
        qa_result --> qa_eligible["Eligible failed QA push with opt-in"]
        qa_eligible --> ai_triage["AI failure triage"]
        ai_triage --> advisory["Advisory report for human review"]
        ai_triage --> qa_failed["Original QA result remains failed"]
    end
```

## Professional Achievements

- Identified critical business requirement gaps and integration defects, influencing project reassessments and release decisions.
- Developed a rate comparison tool identifying hundreds of missing insurance rate changes.
- Reduced Product Owners' backlog creation time by 30–40% or more through Azure DevOps epic cloning and templating.
- Expanded insurance rating validation from 50–100 manual scenarios to 1,000+ automated scenarios.
- Developed a Sentry-to-Azure DevOps integration proof of concept.
- Led quality initiatives across five teams and 20+ QA professionals.
- Recipient of the Mission Excellence Award and Star Award.

## Technical Expertise

| Area | Technologies and Capabilities |
|---|---|
| Test Automation | Playwright, TypeScript, BDD/Gherkin |
| CI/CD | GitHub Actions, Azure DevOps, YAML |
| Infrastructure | Docker, Linux, Cloud Servers, SSH |
| AI Orchestration | AI Agents, GitHub Copilot CLI, Prompt Engineering, Response Validation |
| API Testing | Postman, REST APIs, Integration Testing |
| Data Validation | SQL, Business Rules, Insurance Rating |
| Performance Testing | LoadRunner, JMeter, k6, Grafana |
| Quality Leadership | Test Strategy, Risk-Based Testing, Release Governance |

## Future Engineering Roadmap

- Controlled AI-powered test self-healing
- Independent AI repair verification
- Automated repair eligibility and safety gates
- Expanded AI agent accuracy evaluation
- Advanced quality engineering orchestration

## Quality Engineering Philosophy

Quality engineering goes beyond identifying defects. It involves proactively discovering business risks, validating complex requirements, improving delivery efficiency and ensuring that automation and AI strengthen rather than compromise software quality.

## Professional Contact

[Connect with me on LinkedIn](https://www.linkedin.com/in/mikias-zewde-a05820448/)
