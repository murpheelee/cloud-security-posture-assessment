# Azure Security Assessment Checklist

Based on CIS Microsoft Azure Foundations Benchmark v2.0

## 1. Identity and Access Management

| # | Control | CIS Ref | Status | Notes |
|---|---------|---------|--------|-------|
| 1.1 | Ensure MFA is enabled for all Azure AD users | 1.1.1 | FAIL | Conditional Access policy not enforced for all users |
| 1.2 | Ensure MFA is enabled for all privileged users | 1.1.2 | PASS | PIM requires MFA for role activation |
| 1.3 | Ensure guest users are reviewed monthly | 1.3 | PASS | Access review configured |
| 1.4 | Ensure no custom subscription owner roles exist | 1.23 | PASS | |
| 1.5 | Ensure PIM is used for Azure AD roles | 1.1.4 | PASS | Global Admin and Security Admin require PIM |
| 1.6 | Ensure Security Defaults or Conditional Access is enabled | 1.1.1 | FAIL | Legacy auth not blocked |

## 2. Microsoft Defender for Cloud

| # | Control | CIS Ref | Status | Notes |
|---|---------|---------|--------|-------|
| 2.1 | Ensure Defender for Cloud is set to On for all resource types | 2.1.1-2.1.15 | PASS | All plans enabled |
| 2.2 | Ensure auto-provisioning of monitoring agent is enabled | 2.1.16 | PASS | |
| 2.3 | Ensure email notifications for high severity alerts | 2.1.19 | PASS | SOC distribution list configured |
| 2.4 | Ensure Secure Score is above 70% | N/A | PASS | Current score: 76% |

## 3. Storage

| # | Control | CIS Ref | Status | Notes |
|---|---------|---------|--------|-------|
| 3.1 | Ensure storage accounts require HTTPS | 3.1 | PASS | |
| 3.2 | Ensure storage account access keys are rotated within 90 days | 3.2 | PASS | Key rotation policy enabled |
| 3.3 | Ensure storage logging is enabled for Blob service | 3.10 | PASS | |
| 3.4 | Ensure public access is disabled on storage accounts | 3.7 | FAIL | 2 storage accounts allow public blob access |
| 3.5 | Ensure soft delete is enabled for blob containers | 3.8 | PASS | 7-day retention configured |
| 3.6 | Ensure storage encryption uses customer-managed keys | 3.9 | PASS | Key Vault CMK configured |

## 4. Database

| # | Control | CIS Ref | Status | Notes |
|---|---------|---------|--------|-------|
| 4.1 | Ensure SQL Server auditing is enabled | 4.1.1 | FAIL | 2 SQL servers without auditing |
| 4.2 | Ensure SQL Threat Detection is enabled | 4.2.1 | PASS | |
| 4.3 | Ensure TDE is enabled | 4.1.2 | PASS | Service-managed keys currently |
| 4.4 | Ensure TDE uses customer-managed key | 4.1.3 | FAIL | Using service-managed keys |

## 5. Logging and Monitoring

| # | Control | CIS Ref | Status | Notes |
|---|---------|---------|--------|-------|
| 5.1 | Ensure diagnostic settings capture all activities | 5.1.1 | FAIL | Missing on 5 resources |
| 5.2 | Ensure Activity Log alert for Create Policy Assignment | 5.2.1 | FAIL | Not configured |
| 5.3 | Ensure Activity Log alert for Delete NSG | 5.2.2 | FAIL | Not configured |
| 5.4 | Ensure Activity Log alert for Create/Update Security Solution | 5.2.5 | FAIL | Not configured |
| 5.5 | Ensure Activity Logs are retained for 365+ days | 5.1.2 | PASS | |

## 6. Networking

| # | Control | CIS Ref | Status | Notes |
|---|---------|---------|--------|-------|
| 6.1 | Ensure no NSG allows inbound from 0.0.0.0/0 to port 22 | 6.1 | PASS | |
| 6.2 | Ensure no NSG allows inbound from 0.0.0.0/0 to port 3389 | 6.2 | PASS | |
| 6.3 | Ensure NSG flow logs are enabled | 6.4 | FAIL | Missing on 2 subnets |
| 6.4 | Ensure Network Watcher is enabled in all regions | 6.5 | FAIL | Missing in 2 regions |

## 7. Compute

| # | Control | CIS Ref | Status | Notes |
|---|---------|---------|--------|-------|
| 7.1 | Ensure VM agent is installed and healthy | 7.4 | PASS | |
| 7.2 | Ensure Azure Disk Encryption is enabled | 7.2 | FAIL | 3 VMs without ADE |
| 7.3 | Ensure only approved VM extensions are installed | 7.5 | PASS | |
| 7.4 | Ensure endpoint protection is installed | 7.6 | PASS | Defender for Endpoint on all VMs |
