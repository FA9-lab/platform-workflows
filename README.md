# platform-workflows

Reusable GitHub Actions workflows used by the platform's generated deployment repositories.

## Terraform workflows (v2.0.0)

| Workflow | Runs from | Azure identity (secret) |
| --- | --- | --- |
| `terraform-plan.yml` | pull request | PLAN (`AZURE_CLIENT_ID_PLAN`), read-only |
| `terraform-apply.yml` | `main` only | APPLY (`AZURE_CLIENT_ID_APPLY`) |
| `terraform-destroy-plan.yml` | manual run on `main` | APPLY |
| `terraform-destroy.yml` | manual run on `main` | APPLY |
| `terraform-ci.yml` | any | none (format and validate only) |

All Terraform workflows also need `AZURE_TENANT_ID` and `AZURE_SUBSCRIPTION_ID`.
They accept an optional `WORKLOADS_PRINCIPAL_ID` secret, passed to Terraform as
`TF_VAR_workloads_principal_id` (used by the resource group path only).

The plan identity can only be used by `pull_request` runs and has read-only access.
The apply identity can only be used by runs on `refs/heads/main`. The workflows also
refuse to run apply or destroy from any other ref.

## Inputs

| Input | Default | Purpose |
| --- | --- | --- |
| `deployment-name` | required | Canonical deployment name; the state key is `<deployment-name>.tfstate` |
| `terraform-version` | `1.9.8` | Terraform version |
| `working-directory` | `.` | Directory with the Terraform code |

State is stored in `tfstatefa9lab1234`, container `tfstate` (hardcoded for the dev lab).
State access uses Entra ID (no storage keys), so the identity needs
Storage Blob Data Contributor on that storage account.

## Versions

- `v1.x`: single identity (`AZURE_CLIENT_ID`), backend settings hardcoded.
- `v2.0.0`: separate plan and apply identities, main-branch guard,
  no storage key lookup (resource group name removed from backend config). Breaking change: callers must provide `AZURE_CLIENT_ID_PLAN`
  and `AZURE_CLIENT_ID_APPLY` instead of `AZURE_CLIENT_ID`.
