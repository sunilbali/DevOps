# GitHub Actions and CI/CD Fundamentals

Date: 2026-12-27
Status: Conceptual revision and planned exercise

## Objective

Understand automated integration, testing
and delivery workflows using GitHub Actions.

## Continuous Integration

Continuous Integration (CI) automatically
validates code changes through activities
such as building, testing and linting.

## Continuous Delivery and Deployment

Continuous Delivery prepares validated
changes for release.

Continuous Deployment automatically releases
validated changes to a target environment.

## GitHub Actions Components

- Workflow: An automated process.
- Event: A trigger that starts a workflow.
- Job: A collection of execution steps.
- Step: An individual task.
- Runner: An environment that executes jobs.
- Action: A reusable workflow component.

Workflow files use YAML and are stored
in the .github/workflows directory.

## Illustrative Workflow

```yaml id="723pqq"
name: Learning CI

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - name: Verify runner
        run: echo "CI workflow started"
      - name: Check environment
        run: uname -a
```

This is an illustrative workflow only.

It has not been deployed or executed.

## Planned Practical Exercise

1. Open the DevOps GitHub repository.
2. Explore the Actions tab.
3. Review workflow syntax and runner limits.
4. Prepare a minimal manual workflow.
5. Obtain approval before adding the workflow.
6. Run the workflow and inspect its logs.
7. Document actual results.

## Security and Cost Management

Never hardcode credentials or access tokens.

Use minimum required workflow permissions.

Review GitHub Actions usage limits and
potential charges before execution.

Avoid unnecessary cloud deployments.

## Learning Status

This document introduces CI/CD concepts.

Workflow creation, execution and deployment
remain pending practical verification.