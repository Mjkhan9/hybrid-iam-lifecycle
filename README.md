# Hybrid IAM User Lifecycle Automation (Active Directory + Microsoft Entra ID)

PowerShell and Python automation for the user lifecycle in a hybrid Active Directory and Microsoft Entra ID environment: provisioning, deprovisioning, group membership sync, dormant-account detection and a compliance audit.

History: the original AWS version of this project is preserved at tag [`v1-aws`](https://github.com/Mjkhan9/Automated-IAM-User-Lifecycle-Management-System-Project/tree/v1-aws).

## Why

Provisioning one user by hand meant doing the same work in two directories:

1. Active Directory: create the account, set the OU, add security groups (1-2 hours)
2. Microsoft Entra ID: repeat for the cloud identity (1-2 hours)
3. Permissions: role-based access and directory roles (1 hour)
4. Documentation: record the change for audit (30 minutes)

That is 4+ hours per user. These scripts do the same steps in minutes.

## What it does

| Phase | What happens |
|-------|--------------|
| Provisioning | Creates the user in AD and Entra ID with role-based groups and directory roles |
| Deprovisioning | Disables the account, archives the home directory and revokes access |
| Group sync | Keeps AD group membership in line with HR data |
| Dormant accounts | Finds inactive accounts for deprovisioning review |
| Compliance audit | Checks mapped to the CIS Microsoft 365 Foundations Benchmark (for example MFA for all users, emergency access accounts) |
| Audit trail | Microsoft Entra audit and sign-in logs archived to Storage |

## Architecture

```
HR system (CSV/API)
   |
   +-- PowerShell scripts ------> Active Directory
   |                                create user, set OU, assign groups
   |
   +-- Python / Microsoft Graph --> Microsoft Entra ID
   |                                create user, assign directory roles, add security groups
   |
   +-- Azure Key Vault ----------> credentials
   +-- Graph sendMail -----------> manager approval / credential delivery
   +-- Entra audit logs ---------> audit archive (Storage)
```

- On-premises: PowerShell scripts manage Active Directory.
- Cloud: Python and Microsoft Graph handle Entra ID users, groups and directory roles.
- Credentials: Azure Key Vault.

### Components

Active Directory (PowerShell, `scripts/powershell/`)
- `New-ADUserProvision.ps1`: creates users with OU placement and security groups
- `Remove-ADUserDeprovision.ps1`: offboarding: disables the account, archives the home directory, optional mailbox preservation
- `Get-DormantAccounts.ps1`: finds inactive accounts for review
- `Sync-ADGroupMembership.ps1`: syncs group membership with HR data

Microsoft Entra ID (Python, `scripts/python/`)
- `entra_provisioner.py`: creates Entra users with least-privilege directory roles based on role; uses Microsoft Graph (REST), Azure Key Vault and Azure Blob Storage clients
- `compliance_audit.py`: compliance checks with CIS Microsoft 365 Foundations Benchmark v5.0.0 rule IDs

Infrastructure (Bicep, `deploy/bicep/main.bicep`)
- Key Vault for credentials
- Storage account for the audit log archive
- User-assigned managed identity for the automation, with role assignments on the vault and the archive only
- Notifications use Microsoft Graph sendMail (no extra resource); audit data comes from Microsoft Entra audit and sign-in logs

## Getting started

### Prerequisites

- Azure CLI signed in to the target subscription
- An Entra app registration or managed identity with Microsoft Graph application permissions: `User.ReadWrite.All`, `Group.ReadWrite.All`, `RoleManagement.ReadWrite.Directory`, `Mail.Send`, `AuditLog.Read.All` (sign-in activity needs Microsoft Entra ID P1)
- Python 3.12 (the version CI runs)
- PowerShell 5.1+ and Active Directory access for the AD scripts

### Deploy and run

```bash
git clone https://github.com/Mjkhan9/Automated-IAM-User-Lifecycle-Management-System-Project.git
cd Automated-IAM-User-Lifecycle-Management-System-Project

# Azure infrastructure
az deployment group create \
    --resource-group rg-iam-automation \
    --template-file deploy/bicep/main.bicep \
    --parameters environment=dev

# Python dependencies
pip install -r requirements.txt

# Provisioning demo
python scripts/python/entra_provisioner.py

# Compliance audit
python scripts/python/compliance_audit.py
```

### Usage from Python

```python
from entra_provisioner import EntraProvisioner, UserRequest

provisioner = EntraProvisioner(demo_mode=True)
request = UserRequest(
    username="jsmith",
    email="jsmith@company.com",
    department="Engineering",
    role="Developer",
    first_name="John",
    last_name="Smith"
)
result = provisioner.create_user(request)
print(result.success, result.groups_assigned, result.policies_attached)
```

```python
from compliance_audit import IAMComplianceAuditor

auditor = IAMComplianceAuditor(demo_mode=True)
report = auditor.run_full_audit()
auditor.print_report(report)
```

## Tests

- Python: 61 pytest tests (`tests/python/`)
- PowerShell: 33 Pester tests for `New-ADUserProvision.ps1` (`tests/powershell/`)

CI (GitHub Actions, `.github/workflows/ci.yml`) runs flake8 and black, pytest with coverage, PSScriptAnalyzer, Pester, a Bicep build and a Bandit scan.

```bash
pip install -r requirements.txt
pytest tests/python/ -v --cov=scripts/python
```

```powershell
Install-Module -Name Pester -Force -SkipPublisherCheck -MinimumVersion 5.0.0
Invoke-Pester tests/powershell/ -Output Detailed
```

## Project structure

```
.github/workflows/ci.yml
deploy/bicep/main.bicep            Azure infrastructure
docs/                              interactive walkthrough (GitHub Pages)
scripts/python/
    entra_provisioner.py           Entra ID provisioning
    compliance_audit.py            compliance checks
scripts/powershell/
    New-ADUserProvision.ps1
    Remove-ADUserDeprovision.ps1
    Get-DormantAccounts.ps1
    Sync-ADGroupMembership.ps1
tests/python/                      pytest
tests/powershell/                  Pester
data/sample_data/users.csv         example user data
requirements.txt
```

## Design decisions and limitations

Decisions
- Two languages on purpose: PowerShell for Active Directory (the native module), Python with Microsoft Graph for Entra ID.
- Credentials live in Key Vault with RBAC authorization and soft delete; the automation runs as a managed identity with role assignments on the vault and the archive only.
- Directory roles are assigned by role with least privilege.
- Graph calls retry on throttling (HTTP 429), up to 3 retries.
- Audit archive: HTTPS only, TLS 1.2 minimum, no public blobs; moves to the archive tier after 90 days and is deleted after 2,555 days (7 years) by a lifecycle policy. The immutability policy is deployed only for production.
- The provisioning and deprovisioning scripts support `-WhatIf` (`SupportsShouldProcess`); deprovisioning asks for confirmation (`ConfirmImpact = High`).
- Both Python scripts have a demo mode that runs without touching a tenant.

Limitations
- CLI only; there is no web console.
- Provisioning runs on demand, not event-driven.
- Single tenant.
- The compliance audit reads Entra sign-in activity, which needs Microsoft Entra ID P1.
- The Entra diagnostic setting that feeds the audit archive is configured outside the Bicep template.
- Pester tests cover `New-ADUserProvision.ps1` only.

## Author

Mohammad Khan  
Information Technology Specialist | IAM & Microsoft Security @ Accredo Packaging  
AWS Certified Solutions Architect – Associate · SC-300 Microsoft Identity and Access Administrator (exam scheduled Nov 2026)  
University of Houston (B.S., Computer & Information Systems Security / Information Assurance)

[LinkedIn](https://linkedin.com/in/mohammad-jkhan) · [GitHub](https://github.com/Mjkhan9)

## License

MIT License, see [LICENSE](LICENSE).
