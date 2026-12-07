
# Production Web API - Release Report

## 1. Release Details

- Project: Production Web API CI/CD
- Prepared by: Anitha Kodamanchili
- Role: FDE Intern - Resolence (People Tech Group)
- Date: 07 December 2026
- Release branch: main
- Deployment environment: Test

## 2. Objective

Implement an automated CI/CD pipeline for a web API with
source control, automated testing, quality gates, versioned
artifact publishing and automated test deployment.

## 3. Implementation Summary

- Implemented a REST API using Python and FastAPI.
- Followed Git feature branch and pull request workflows.
- Configured automated CI/CD using GitHub Actions.
- Implemented lint checks and automated unit tests.
- Enforced a minimum test coverage threshold of 80%.
- Containerized the application using Docker.
- Configured a non-root container user and health check.
- Published versioned Docker images to GHCR.
- Automated test deployment and smoke testing.
- Documented rollback procedures.

## 4. Validation Results

| Validation | Status |
|---|---|
| Source control and PR workflow | PASS |
| Dependency installation | PASS |
| Lint checks | PASS |
| Unit tests | PASS |
| Minimum 80% coverage gate | PASS |
| Docker image build | PASS |
| Versioned image publishing | PASS |
| Automated test deployment | PASS |
| Application health check | PASS |
| Functional smoke tests | PASS |
| Failed test blocking build | VERIFIED |
| Rollback procedure | DOCUMENTED |

## 5. Failure Handling and Corrective Actions

### Intentional Test Failure

A test assertion was intentionally modified to demonstrate
quality gate enforcement.

Result:
- Unit test failed.
- Quality job failed.
- Build and deployment were blocked.

Corrective action:
- Restored the correct assertion.
- Verified successful pipeline execution.

### Deployment Startup Failure

An initial deployment encountered a connection reset
while the application was starting.

Corrective action:
- Improved the smoke test retry mechanism using
  curl --retry-all-errors.
- Verified successful deployment and smoke tests.

## 6. Known-Good Release

Commit SHA:

addd1e045e87df9c3821ecf4ddede399d699221b

Docker image:

ghcr.io/anitharesolence/production-web-api:addd1e045e87df9c3821ecf4ddede399d699221b

This release successfully completed quality checks,
image publishing, deployment and smoke testing.

## 7. Release Evidence

| Evidence | Location |
|---|---|
| Application source code | app/ |
| Automated tests | tests/ |
| CI/CD configuration | .github/workflows/ci-cd.yml |
| Container configuration | Dockerfile |
| Test results | GitHub Actions artifacts |
| Coverage reports | GitHub Actions artifacts |
| Versioned Docker images | GHCR |
| Failed test demonstration | GitHub Actions history |
| Deployment validation | GitHub Actions logs |
| Rollback procedure | ROLLBACK.md |

Workflow execution history:

https://github.com/anitharesolence/production-web-api/actions

## 8. Limitations

- Deployment is performed in a temporary GitHub-hosted
  test environment.
- No permanent production infrastructure is provisioned.
- Rollback instructions are documented but an actual
  version rollback has not been executed.
- GitHub Actions artifacts are subject to retention limits.
- Production release approval is outside the scope
  of this demonstration.

## 9. Release Decision

Technical implementation: PASSED

Automated CI/CD validation: PASSED

Test deployment: PASSED

Quality gate enforcement: VERIFIED

Assessment submission status: READY

## 10. Sign-off

Prepared by: Anitha Kodamanchili

FDE Intern - Resolence (People Tech Group)

Date: 07 December 2026

Reviewer approval: Pending
