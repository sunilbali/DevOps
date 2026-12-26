# Azure IAM and RBAC Fundamentals

Date: 2026-12-26
Status: Conceptual revision and planned exercise

## Objective

Understand identity management, authorization
and secure access administration in Azure.

## Microsoft Entra ID

Microsoft Entra ID provides identity and
authentication services for users, groups,
applications and workloads.

Authentication verifies an identity.
Authorization determines permitted actions.

## Azure Role-Based Access Control

Azure RBAC controls access to Azure resources
through role assignments.

A role assignment consists of:

- Security principal
- Role definition
- Scope

## Common Built-in Roles

Reader:
View resources without modifying them.

Contributor:
Manage resources but cannot assign Azure
RBAC roles.

Owner:
Manage resources and assign Azure RBAC roles.

Monitoring Reader:
View supported monitoring information.

## Azure RBAC Scopes

- Management group
- Subscription
- Resource group
- Individual resource

Role assignments are generally inherited
by child scopes.

## Illustrative Troubleshooting Scenario

A user reports that an Azure virtual machine
is not accessible in the Azure portal.

The support engineer should:

1. Confirm the user's identity.
2. Confirm the correct tenant and subscription.
3. Review the affected resource scope.
4. Check effective role assignments.
5. Verify whether the requested action is allowed.
6. Review applicable access restrictions.
7. Escalate or request approval if required.

This is an illustrative scenario and not
a documented production incident.

## Planned Practical Exercise

1. Open the existing Azure lab resource group.
2. Navigate to Access control (IAM).
3. Review existing role assignments.
4. Compare Reader and Contributor permissions.
5. Explore the Check access functionality.
6. Document observations without exposing
   sensitive identity information.

Do not modify access permissions without
appropriate authorization.

## Security Best Practices

Follow the principle of least privilege.

Avoid unnecessary Owner assignments.

Use approved access management procedures.

Never publish credentials, tenant IDs,
subscription IDs or personal identity details.

## Learning Status

This document is a conceptual revision.

Practical role assignment changes and
permission validation have not been
verified during this revision.