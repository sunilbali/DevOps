# Azure Log Analytics and KQL Fundamentals

Date: 2026-12-25
Status: Conceptual revision and planned exercise

## Objective

Understand centralized log collection and
basic Kusto Query Language queries for
Azure infrastructure troubleshooting.

## Previous Learning

Azure Monitor metrics, metric alerts and
action groups were previously documented.

Practical alert deployment and notification
testing remain pending confirmation.

## Metrics vs Logs

Metrics are numerical measurements used
to track resource performance over time.

Logs contain records and events that
support detailed investigation.

## Log Analytics Workspace

A Log Analytics workspace provides a
central location for collecting and
querying supported monitoring data.

Data collection depends on resource
configuration, diagnostic settings,
agents and data collection rules.

## KQL Fundamentals

Kusto Query Language is used to filter,
summarize and analyze monitoring records.

Common operators include:

- where: Filter records.
- project: Select columns.
- summarize: Aggregate results.
- sort: Order query results.
- take: Return a limited number of records.

## Illustrative Queries

Review recent heartbeat records:

```kql id="n8nc1t"
Heartbeat
| where TimeGenerated > ago(1h)
| take 10
```

Summarize heartbeat records by computer:

```kql id="zplhe1"
Heartbeat
| where TimeGenerated > ago(1h)
| summarize Records=count() by Computer
```

Review recent Azure activity records:

```kql id="x49w4z"
AzureActivity
| where TimeGenerated > ago(24h)
| take 10
```

These examples require the relevant tables
and data collection configuration.

No query execution or results have been
verified during this revision.

## Planned Practical Exercise

1. Open Azure Monitor in the Azure portal.
2. Explore the Logs interface.
3. Review available workspaces and tables.
4. Understand data collection requirements.
5. Review ingestion and retention costs.
6. Run sample queries where data exists.
7. Document actual observations.
8. Remove unnecessary test resources.

## Security and Cost Management

Avoid publishing sensitive log records,
resource identifiers or credentials.

Review ingestion and retention charges
before enabling additional log collection.

Deallocate the lab VM after practice.

## Learning Status

This document introduces conceptual
Log Analytics and KQL fundamentals.

Workspace configuration, data ingestion
and query execution remain pending
practical verification.