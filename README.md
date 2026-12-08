Reusable GitHub Actions workflows that hold **all** the pipeline logic for my platform
projects. The application and infrastructure repos contain no handwritten pipeline steps.
Their `ci.yml` is a short caller that points here.

## How the repos fit together

| Repo | Role | Uses |
|---|---|---|
| `pipeline-templates` (this) | All pipeline logic | n/a |
| `microservice-orders-api` | .NET 8 API with a Dockerfile | `dotnet-container.yml` |
| `infra-terraform` | Terraform for the AKS cluster | `terraform.yml` |
| `gitops-manifests` | Kubernetes manifests, synced by Flux | n/a (pulled by the cluster) |

```mermaid
flowchart LR
  A[Merge PR in microservice] --> B[Build image]
  B --> C[Push to ACR]
  C --> D[Sign digest with cosign]
  D --> E[GitHub App commits digest to gitops-manifests]
  E --> F[Flux in AKS pulls the change]
  F --> G[New pod runs the signed image]
  H[Merge PR in infra-terraform] --> I[terraform plan]
  I --> J{Manual approval}
  J --> K[terraform apply: AKS, load balancer]
```
## Workflows

**`dotnet-container.yml`**: restore, build and test the app, build the Docker image, and on a merge
push it to Azure Container Registry, sign it by digest, and commit that digest into the GitOps repo.
Pull requests only build; they never push or log in to Azure.

**`terraform.yml`**: `fmt`, `validate`, then `plan`. On a merge to `main` the `apply` job waits for a
required reviewer on the `producti
## No stored passwords

- **Azure access:** OIDC federation with a user-assigned managed identity. Each job gets a short-lived
  token, and Azure only trusts specific repos, branches and environments.
- **Terraform state:** Azure Storage with Entra ID auth, no access keys.
- **Registry:** admin user disabled. The pipeline can push, and the cluster can pull, through role
  assignments only.
- **Writing to the GitOps repo:** a GitHub App whose installation token lasts about an hour. It has
  *Contents: write* on one repo only.
- **Image trust:** images are signed by digest with keyless cosign, and deployments reference the
  digest, never a mutable tag.

The one long-lived secret left is the GitHub App's private key, stored as an Actions secret in the
microservice repo.
## Known limitations

- The cluster does not yet verify image signatures before running them (Kyverno or Ratify would).
- One identity does both plan and apply. A split into read-only and write identities is better.
- Third-party actions are pinned to major versions, not commit SHAs.
- The cluster and registry live in a student subscription with restricted regions.
