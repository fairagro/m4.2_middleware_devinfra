# Spec Delta

## MODIFIED Requirements

### Requirement: Dev Container paths stay on python-product only

The `python-product` profile MUST allow the shared product Dev Container entry files (at least
`.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`, `.devcontainer/docker-compose.yml`, and
`.devcontainer/starship.toml`). The `foundation`, `gitops`, and `infra-consumer` profiles MUST NOT allow any
`.devcontainer/**` path. The `infrastructure` target’s effective allow MUST NOT include `.devcontainer/**`. Product
targets that include `python-product` MAY sync those files; Infra MUST keep owning its GitOps Dev Container locally
until a dedicated adoption issue explicitly changes that contract. Documentation (`docs/sync.md` and/or
`docs/devcontainer.md`) MUST state this split and MUST list pin-ownership buckets: shared / foundation-eligible
(including Helm, minikube as the current product local-cluster tool, and **git-lfs** as a required shared image
install), python-product-only app/quality pins, and Infra-owned gitops pins (at least argocd, kind, and chart-testing /
`ct`) until adoption.

#### Scenario: Product profile lists Dev Container files

- **WHEN** a contributor inspects the `python-product` profile allow list
- **THEN** the shared `.devcontainer/` entry files above are listed
- **AND** those paths are absent from `foundation`, `gitops`, and `infra-consumer`

#### Scenario: Infra effective allow excludes Dev Container

- **WHEN** sync or a test resolves the effective allow for the `infrastructure` target
- **THEN** no `.devcontainer/` path is included
- **AND** docs state Infra keeps its fat GitOps Dev Container until an adoption issue says otherwise

#### Scenario: Pin ownership is documented

- **WHEN** a contributor reads sync or Dev Container docs for profile overlays
- **THEN** they find shared vs python-product vs Infra-owned pin buckets
- **AND** they learn git-lfs is a required shared image install
- **AND** they learn argocd / kind / ct stay Infra-owned until adoption
- **AND** they learn product minikube→kind is a separate follow-up, not implied by this allowlist split

#### Scenario: Foundation allowlists actionlint install helper

- **WHEN** a contributor inspects the `foundation` profile allow list for quality install helpers
- **THEN** `scripts/install-pinned-tool.sh` is listed (covering actionlint and gitleaks tool ids)
