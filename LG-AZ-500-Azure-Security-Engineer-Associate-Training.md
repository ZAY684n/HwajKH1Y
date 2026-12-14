# Learner Guide: C893 AZ-500 Azure Security Engineer Associate Training

## Overview

This learner guide supports a 4-day AZ-500 Azure Security Engineer Associate course. The labs follow the Microsoft AZ-500 study guide skills measured as of January 22, 2026: secure identity and access, secure networking, secure compute/storage/databases, and secure Azure using Microsoft Defender for Cloud and Microsoft Sentinel.

Microsoft states that AZ-500 retires on August 31, 2026. These labs remain aligned to the current AZ-500 skills outline for learners preparing while the exam is still available.

## Learning Outcomes

By the end of the course, learners will be able to:

1. Implement identity security with Azure RBAC, custom roles, PIM, MFA, Conditional Access, app registrations, service principals, and managed identities.
2. Secure Azure networks with NSGs, ASGs, UDRs, peering, VPN, Virtual WAN, ExpressRoute, private endpoints, Firewall, WAF, Front Door, and DDoS Protection.
3. Secure compute, storage, and database workloads including VMs, AKS, ACI, Container Apps, ACR, API Management, Azure Storage, Azure Files, Blob Storage, and Azure SQL.
4. Implement governance and posture management with Azure Policy, Key Vault, Microsoft Defender for Cloud, Secure Score, compliance, and asset management.
5. Configure threat protection, vulnerability management, DevOps security, Microsoft Sentinel data connectors, analytics rules, automation, and incident response.

## Course Flow

### Day 1: Identity and Access Security

Complete Labs 01 and 02.

Focus on Azure RBAC, custom roles, Microsoft Entra roles, PIM, MFA, Conditional Access, enterprise applications, app registrations, OAuth grants, permission consent, service principals, and managed identities.

### Day 2: Network Security

Complete Labs 03 and 04.

Focus on virtual network security, NSGs, ASGs, UDRs, peering, VPN, Virtual WAN, secured hubs, ExpressRoute encryption, Network Watcher, service endpoints, private endpoints, App Service integration, Firewall, Application Gateway, Front Door, WAF, and DDoS.

### Day 3: Workload, Storage, Database, and Governance Security

Complete Labs 05 to 07.

Focus on VM remote access, Bastion, JIT, AKS, containers, ACR, disk encryption, API Management, storage security, SQL security, Key Vault, policies, backup protection, and asset management.

### Day 4: Defender for Cloud, Sentinel, and Readiness

Complete Labs 08 to 10.

Focus on Microsoft Defender for Cloud posture management, compliance, multi-cloud connectors, EASM, workload protection plans, agentless scanning, vulnerability management, DevOps security, Sentinel connectors, analytics rules, automation, and final readiness.

## Environment Setup

### Step 1: Confirm Azure Access

1. Sign in to the Azure portal.
2. Confirm the subscription assigned for the course.
3. Confirm the Region selected by your instructor.
4. Confirm permission to configure identity, networking, compute, storage, Defender for Cloud, and Sentinel resources.
5. Avoid production subscriptions unless your instructor explicitly provides a controlled environment.

### Step 2: Verify Azure CLI

Run:

```bash
az version
```

Sign in:

```bash
az login
```

Set the subscription:

```bash
az account set --subscription "<subscription-id-or-name>"
```

### Step 3: Verify Azure PowerShell

Run:

```powershell
Get-Module Az -ListAvailable
```

Sign in:

```powershell
Connect-AzAccount
```

### Step 4: Use a Standard Naming Pattern

Use this naming pattern:

```text
c893-lab<lab-number>-<purpose>-<initials>
```

Example:

```text
c893-lab04-firewall-jt
```

### Step 5: Prepare Lab Notes

Use this template for every lab:

```markdown
# Lab Notes

## Security Scenario

## Requirements

## Azure Services Used

## Security Controls Applied

## Validation Evidence

## Risks and Tradeoffs

## Cleanup Completed
```

## Domain Study Path

### Domain 1: Secure Identity and Access

Study checklist:

1. Manage built-in and custom role assignments.
2. Plan and manage PIM settings and assignments.
3. Implement MFA and Conditional Access.
4. Manage enterprise applications, app registrations, permission scopes, consent, service principals, and managed identities.

Recommended labs: 01, 02.

### Domain 2: Secure Networking

Study checklist:

1. Plan and implement NSGs, ASGs, UDRs, peering, VPN, Virtual WAN, secured hubs, and ExpressRoute encryption.
2. Monitor network security with Network Watcher.
3. Implement service endpoints, private endpoints, Private Link services, App Service integration, ASE security, and SQL Managed Instance network security.
4. Implement TLS, Azure Firewall, Firewall Manager, Application Gateway, Front Door, CDN, WAF, and DDoS Protection.

Recommended labs: 03, 04.

### Domain 3: Secure Compute, Storage, and Databases

Study checklist:

1. Secure VM remote access with Bastion and JIT.
2. Configure AKS isolation, authentication, monitoring, and security.
3. Configure security monitoring for ACI and Container Apps.
4. Manage ACR access and disk encryption options.
5. Secure storage accounts, keys, Azure Files, Blob Storage, soft delete, backups, versioning, immutability, BYOK, and double encryption.
6. Secure Azure SQL with Entra authentication, auditing, dynamic masking, TDE, and Always Encrypted.

Recommended labs: 05, 06.

### Domain 4: Secure Azure Using Microsoft Defender for Cloud and Microsoft Sentinel

Study checklist:

1. Create and interpret Azure Policy policies and initiatives.
2. Configure Key Vault networking, access, rotation, backup, and recovery.
3. Use Defender for Cloud Secure Score, inventory, compliance, custom standards, multi-cloud connectors, and EASM.
4. Enable Defender workload protection plans and vulnerability management.
5. Configure DevOps security for GitHub, Azure DevOps, and GitLab.
6. Respond to Defender alerts, configure workflow automation, DCRs, Sentinel connectors, analytics rules, and Sentinel automation.

Recommended labs: 07, 08, 09, 10.

## Lab Reporting Template

For each lab, submit:

1. Scenario and requirement summary.
2. Security controls configured.
3. Validation evidence such as screenshots, CLI output, logs, policy compliance, or alert details.
4. Risks, exceptions, and alternative options.
5. Cleanup confirmation.

## Cleanup Checklist

At the end of each lab:

1. Delete temporary resource groups where permitted.
2. Remove temporary role assignments, PIM assignments, Conditional Access test policies, app registrations, secrets, and managed identities.
3. Delete temporary VNets, firewalls, gateways, private endpoints, public IPs, and monitoring resources.
4. Delete temporary VMs, AKS clusters, container resources, storage accounts, SQL servers, and Key Vaults.
5. Remove temporary Defender or Sentinel test connectors, rules, workbooks, and automation where permitted.
6. Confirm that no unexpected billable resources remain.

## References

- [Microsoft AZ-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-500)
- [Microsoft Defender for Cloud documentation](https://learn.microsoft.com/en-us/azure/defender-for-cloud/)
- [Microsoft Sentinel documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Course Registration](https://www.tertiarycourses.com.sg/az-500-azure-security-engineer-associate-exam-prep.html)
