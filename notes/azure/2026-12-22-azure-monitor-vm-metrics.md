# Azure Monitor: VM Metrics and Resource Scope

Date: 2026-12-22
Learning session: 2026-12-21
Status: Learning in progress

## Objective

Understand Azure Monitor resource scopes
and virtual machine performance metrics.

## Learning Covered

The Azure portal Metrics interface was
explored during the learning session.

The discussion included subscription,
resource group and virtual machine scopes.

CPU credits remaining and available memory
metrics were discussed during metric
selection.

Successful chart analysis and alert creation
have not yet been confirmed.

## Resource Scope

Subscription:
Provides a broad resource selection context.

Resource group:
Helps narrow the resources being monitored.

Virtual machine:
Targets the performance of a specific VM.

Available metrics depend on the selected
resource and metric namespace.

## Important VM Metrics

Percentage CPU:
Measures CPU utilization.

CPU Credits Remaining:
Indicates remaining burst credits for
supported burstable virtual machines.

Available Memory Bytes:
Indicates available memory in bytes.

Available Memory Percentage:
Indicates available memory as a percentage,
where the metric is supported.

Disk and Network Metrics:
Help investigate storage performance
and network activity.

## Planned Practical Exercise

1. Open Azure Monitor in the Azure portal.
2. Navigate to Metrics.
3. Select the lab virtual machine as scope.
4. Select Percentage CPU.
5. Review CPU credits where supported.
6. Review available memory metrics.
7. Inspect disk and network metrics.
8. Compare observations with Linux commands.

## Linux Reference Commands

Check CPU and process activity:

```bash id="co1t8y"
top
```

Check available memory:

```bash id="mic051"
free -h
```

Check filesystem utilization:

```bash id="obwj7v"
df -h
```

These commands provide guest OS observations.
Filesystem utilization is not the same as
Azure disk throughput or IOPS.

## Pending Validation

- Confirm metric availability.
- Review metric aggregation and time ranges.
- Compare Azure and guest OS observations.
- Configure and test a metric alert.
- Review monitoring costs before enabling
  additional agents or log collection.

## Safety and Cost Management

Avoid publishing resource identifiers,
public IP addresses or credentials.

Review monitoring and alert pricing.

Deallocate the lab VM when practice ends.

## Outcome

Azure Monitor fundamentals were introduced.

Practical metric analysis and alert
configuration remain pending verification.