<p align="center">
  <img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure"/>
  <img src="https://img.shields.io/badge/CIS_Benchmarks-003366?style=for-the-badge" alt="CIS"/>
  <img src="https://img.shields.io/badge/CSPM-DC3545?style=for-the-badge" alt="CSPM"/>
</p>

# Cloud Security Posture Assessment

> **Azure cloud security assessment and hardening** — evaluating cloud infrastructure against CIS Benchmarks and Microsoft security baselines, identifying misconfigurations, and implementing remediation controls.

## Objective

Perform a comprehensive cloud security posture assessment on an Azure environment, identifying misconfigurations across identity, networking, storage, compute, and logging. Map findings to CIS Azure Foundations Benchmark v2.0 and develop a remediation roadmap with prioritized actions.

## Assessment Scope

| Category | Services Assessed | Controls Evaluated |
|----------|------------------|-------------------|
| Identity & Access | Azure AD, RBAC, PIM, MFA | 18 |
| Networking | NSGs, Azure Firewall, Private Endpoints, VPN | 14 |
| Storage | Blob Storage, Key Vault, Encryption | 11 |
| Compute | VMs, Disk Encryption, Update Management | 12 |
| Logging & Monitoring | Activity Logs, Diagnostic Settings, Defender for Cloud | 15 |
| Database | SQL Server, Cosmos DB, TDE | 8 |
| **Total** | | **78** |

## Assessment Methodology

```
Scope Definition → Automated Scanning → Manual Review → Gap Analysis → Risk Scoring → Remediation Plan
```

1. **Scope** — Define Azure subscriptions, resource groups, and services in scope
2. **Automated Scanning** — Microsoft Defender for Cloud Secure Score, Azure Policy compliance
3. **Manual Review** — CIS Benchmark control-by-control assessment
4. **Gap Analysis** — Compare current state against CIS Azure Foundations v2.0
5. **Risk Scoring** — Assign severity based on exploitability and business impact
6. **Remediation** — Prioritized action plan with implementation guidance

## Findings Summary

### Overall Compliance Score

```
CIS Azure Foundations Benchmark v2.0 Compliance

Overall Score:  ██████████████░░░░░░  71%

By Category:
  Identity & Access:     ██████████████████░░  89%
  Logging & Monitoring:  █████████████████░░░  83%
  Networking:            ██████████████░░░░░░  71%
  Storage:               ████████████░░░░░░░░  64%
  Compute:               ██████████░░░░░░░░░░  58%
  Database:              █████████░░░░░░░░░░░  50%
```

### Critical & High Findings

| # | Finding | CIS Control | Severity | Category |
|---|---------|------------|----------|----------|
| 1 | MFA not enforced for all Azure AD users | 1.1.1 | **Critical** | Identity |
| 2 | Storage accounts allow public blob access | 3.7 | **Critical** | Storage |
| 3 | SQL Server auditing not enabled | 4.1.1 | **High** | Database |
| 4 | VM disk encryption not enabled on 3 VMs | 7.2 | **High** | Compute |
| 5 | NSG flow logs not enabled on all subnets | 6.4 | **High** | Networking |
| 6 | Key Vault soft delete not enabled | 8.5 | **High** | Storage |
| 7 | Activity log alerts not configured for security events | 5.2.1 | **High** | Logging |
| 8 | No network watcher enabled in all regions | 6.5 | **Medium** | Networking |
| 9 | Diagnostic settings missing on 5 resources | 5.1.1 | **Medium** | Logging |
| 10 | SQL TDE not enabled with customer-managed key | 4.1.3 | **Medium** | Database |

### Remediation Roadmap

| Priority | Finding | Remediation | Timeline | Effort |
|----------|---------|-------------|----------|--------|
| P0 | MFA not enforced | Enable Azure AD MFA via Conditional Access Policy for all users | 7 days | Low |
| P0 | Public blob access | Disable public access on all storage accounts, use SAS tokens or Private Endpoints | 7 days | Medium |
| P1 | SQL auditing | Enable auditing on all SQL servers, send to Log Analytics | 14 days | Low |
| P1 | VM disk encryption | Enable Azure Disk Encryption (ADE) with Key Vault integration | 14 days | Medium |
| P1 | NSG flow logs | Enable NSG flow logs v2 on all subnets, send to storage + Log Analytics | 14 days | Low |
| P1 | Key Vault soft delete | Enable soft delete and purge protection on all Key Vaults | 7 days | Low |
| P1 | Activity log alerts | Configure alerts for Create/Update/Delete Policy Assignment, NSG, Security Solution | 14 days | Low |
| P2 | Network Watcher | Enable Network Watcher in all active regions | 30 days | Low |
| P2 | Diagnostic settings | Enable diagnostic settings on all PaaS resources | 30 days | Medium |
| P2 | SQL TDE CMK | Rotate to customer-managed keys for TDE | 30 days | High |

## Azure Security Checklist

A detailed control-by-control assessment checklist is available:
- [Azure Security Checklist](checklists/azure-security-checklist.md)

## Key Skills Demonstrated

- Cloud Security Posture Management (CSPM)
- CIS Benchmarks assessment and compliance mapping
- Azure identity and access management (Azure AD, RBAC, PIM)
- Azure networking security (NSGs, Private Endpoints, Firewall)
- Azure storage and encryption security
- Microsoft Defender for Cloud configuration
- Cloud security remediation planning and prioritization
