# Hybrid IAM User Lifecycle Automation

Project page: https://mjkhan9.github.io/

PowerShell and Python scripts that run the user lifecycle across Active Directory and Microsoft Entra ID: provisioning, deprovisioning, group membership, dormant-account detection and a compliance audit. Every change is written to an audit trail, and both Python scripts have a demo mode that runs without a tenant.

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
HR event (CSV/API)
  -> Active Directory account      PowerShell: create user, set OU, assign groups
  -> Entra ID provisioning         Python + Microsoft Graph: user, groups, directory roles
  -> Azure Key Vault               initial credentials, read and written by a managed identity
  -> Graph sendMail                manager notification
  -> Entra audit log               archived to Blob Storage
```

## Components

- Active Directory (PowerShell, `scripts/powershell/`): `New-ADUserProvision.ps1`, `Remove-ADUserDeprovision.ps1`, `Sync-ADGroupMembership.ps1`, `Get-DormantAccounts.ps1`.
- Microsoft Entra ID (Python, `scripts/python/`): `entra_provisioner.py` for provisioning through Microsoft Graph, `compliance_audit.py` for the CIS-mapped checks.
- Infrastructure (Bicep, `deploy/bicep/main.bicep`): Key Vault, a Storage account for the audit archive, and a user-assigned managed identity with role assignments on those two only.

## Run

Prerequisites: Python 3.12, Windows PowerShell 5.1 or later with the ActiveDirectory module for the AD scripts, Azure CLI for the infrastructure. Against a real tenant the identity needs the Microsoft Graph application permissions `User.ReadWrite.All`, `Group.ReadWrite.All`, `RoleManagement.ReadWrite.Directory`, `Mail.Send` and `AuditLog.Read.All` (sign-in activity needs Microsoft Entra ID P1).

```bash
git clone https://github.com/Mjkhan9/hybrid-iam-lifecycle.git
cd hybrid-iam-lifecycle
pip install -r requirements.txt

# Demo mode (DEMO_MODE = True at the top of each script) makes no tenant calls
python scripts/python/entra_provisioner.py
python scripts/python/compliance_audit.py

# Tests
pytest -q tests/python
```

```powershell
Invoke-Pester -Path tests/powershell
.\scripts\powershell\New-ADUserProvision.ps1 -FirstName "John" -LastName "Doe" -Department "IT" -Title "Developer" -WhatIf
```

```bash
az bicep build --file deploy/bicep/main.bicep
az deployment group create --resource-group rg-iam-automation --template-file deploy/bicep/main.bicep --parameters environment=dev
```

## Results

Measured on 2026-11-06 from this repository:

- `pytest -q tests/python`: 61 passed (Python 3.12).
- `Invoke-Pester -Path tests/powershell`: 33 passed, 0 failed (Windows PowerShell 5.1).
- `az bicep build`: the template compiles to 9 resources (the immutability policy is deployed only for production).
- Demo run of `entra_provisioner.py`: 3 users processed, 3 successful, 0 failed.
- Demo run of `compliance_audit.py`: 5 users scanned, 13 findings (2 critical, 2 high, 5 medium, 3 low), compliance score 7.7%.

CI (`.github/workflows/ci.yml`) runs flake8 and black, pytest with coverage, PSScriptAnalyzer, Pester, the Bicep build and a Bandit scan.

## Design decisions and limitations

Decisions
- I used PowerShell for Active Directory because the ActiveDirectory module is the native tool there, and Python with Microsoft Graph for Entra ID because Graph is the supported API for the cloud side.
- I keep credentials in Key Vault, with RBAC authorization and soft delete, instead of config files; the automation runs as a managed identity with role assignments on the vault and the archive only.
- I assign directory roles by job role with least privilege, and the audit flags standing privileged roles.
- I made Graph calls retry on throttling (HTTP 429), up to 3 retries.
- I set the audit archive to HTTPS only, TLS 1.2 minimum and no public blobs; a lifecycle policy moves it to the archive tier after 90 days and deletes it after 2,555 days (7 years). The immutability policy is deployed only for production.
- I gave the provisioning and deprovisioning scripts `-WhatIf` support, and deprovisioning asks for confirmation (`ConfirmImpact = High`), so a change can be checked before it is made.
- I added a demo mode to both Python scripts so the project runs without a tenant.

Limitations
- CLI only; there is no web console.
- Provisioning runs on demand, not event-driven.
- Single tenant.
- The compliance audit reads Entra sign-in activity, which needs Microsoft Entra ID P1.
- The Entra diagnostic setting that feeds the audit archive is configured outside the Bicep template.
- Pester tests cover `New-ADUserProvision.ps1` only.

## Author

Mohammad J. Khan — Houston, TX — linkedin.com/in/mohammad-jkhan

## License

MIT License, see [LICENSE](LICENSE).
