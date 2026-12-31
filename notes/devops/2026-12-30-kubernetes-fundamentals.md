# Kubernetes Fundamentals

Date: 2026-12-30
Status: Conceptual revision and planned exercise

## Objective

Understand container orchestration and
Kubernetes fundamentals for DevOps
and cloud infrastructure operations.

## Kubernetes Overview

Kubernetes manages containerized workloads
through declarative configuration,
scheduling and reconciliation.

It supports application scaling,
service discovery and workload recovery.

## Core Components

- Cluster: A collection of computing resources.
- Control plane: Manages cluster desired state.
- Worker node: Runs application workloads.
- Pod: The smallest deployable workload unit.
- Deployment: Manages replicated application pods.
- Service: Provides stable network access to pods.
- Namespace: Organizes cluster resources.
- Kubelet: Manages pod execution on a node.

## Illustrative Commands

Check the kubectl client version:

```bash id="69lsjj"
kubectl version --client
```

Check the current cluster context:

```bash id="0h7i41"
kubectl config current-context
```

List cluster nodes:

```bash id="3g9l8u"
kubectl get nodes
```

List pods across namespaces:

```bash id="hnr7ap"
kubectl get pods -A
```

List deployments:

```bash id="y40yr6"
kubectl get deployments -A
```

List services:

```bash id="028fmd"
kubectl get services -A
```

Inspect an illustrative pod:

```bash id="l0k7kh"
kubectl describe pod example-pod
```

Review illustrative application logs:

```bash id="1joefs"
kubectl logs example-pod
```

The example pod must exist in the selected
namespace for these commands to succeed.

These commands are illustrative and have
not been executed during this revision.

## Illustrative Troubleshooting Scenario

An application pod repeatedly restarts.

A support engineer should:

1. Confirm the correct cluster and namespace.
2. Review pod status and restart counts.
3. Inspect pod events.
4. Review current and previous container logs.
5. Check resource limits and health probes.
6. Identify the cause before modifying workloads.

This is an illustrative scenario, not
a documented production incident.

## Planned Practical Exercise

1. Review local Kubernetes options.
2. Check available memory and disk space.
3. Verify Docker and kubectl availability.
4. Review cluster configuration requirements.
5. Obtain approval before creating a cluster.
6. Explore nodes, pods and services.
7. Document actual observations.

## Security and Cost Management

Use least-privilege access permissions.

Verify the active cluster context before
executing commands.

Never publish kubeconfig files, credentials
or Kubernetes secret values.

Review Azure Kubernetes Service costs
before provisioning cloud resources.

Do not modify production workloads without
appropriate authorization.

## Learning Status

This document introduces Kubernetes concepts.

Cluster creation, workload deployment
and troubleshooting exercises remain
pending practical verification.