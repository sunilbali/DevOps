# GitHub Actions Practical CI Exercise Plan

Date: 2027-01-01
Status: Planned exercise; execution pending

## Objective

Prepare a basic continuous integration
workflow using GitHub Actions without
provisioning Azure infrastructure.

## Prerequisites

- Access to the DevOps repository.
- Basic Git and GitHub knowledge.
- GitHub Actions availability.
- Approval before creating a workflow.

## Proposed Workflow

The following YAML is an illustrative
workflow configuration.

```yaml id="4i5sa6"
name: Basic CI Validation

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - name: Check environment
        run: |
          echo "CI validation started"
          uname -s
          git --version
      - name: Complete validation
        run: echo "CI validation completed"
```

The workflow is manually triggered.

It checks the runner environment and
demonstrates basic job and step execution.

It does not deploy applications or
provision cloud infrastructure.

## Planned Practical Exercise

1. Review repository Actions settings.
2. Confirm applicable runner usage limits.
3. Review the proposed workflow syntax.
4. Obtain approval to create the workflow.
5. Trigger the workflow manually.
6. Inspect individual step logs.
7. Record the actual workflow result.
8. Document errors and troubleshooting.

## Security and Cost Management

Use minimum required permissions.

Never publish credentials or access tokens.

Review applicable GitHub Actions usage
limits before running workflows.

Do not deploy Azure resources as part
of this initial exercise.

## Expected Learning Outcomes

- Understand workflow triggers.
- Understand jobs, runners and steps.
- Interpret workflow execution logs.
- Identify successful and failed steps.

## Learning Status

This document records a practical plan.

The workflow has not been created,
triggered or verified during this revision.

Actual execution results remain pending.