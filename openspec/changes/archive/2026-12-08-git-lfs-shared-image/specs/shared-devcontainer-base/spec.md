# Spec Delta

## ADDED Requirements

### Requirement: Git LFS pinned in the shared Dev Container image

The shared product Dev Container image MUST install **Git LFS** (`git-lfs`) at `GIT_LFS_VERSION` from `versions.env`
(Compose build-arg / Dockerfile `ARG`, release-binary pattern as gitleaks). The binary MUST be on `PATH` after rebuild.
The shared image build MUST NOT run `git lfs install --system`. Docs MUST list git-lfs as a required shared image
install.

#### Scenario: git-lfs available after rebuild

- **WHEN** a contributor rebuilds the Dev Container from this repo’s compose/Dockerfile
- **THEN** `git-lfs` is on `PATH` at `GIT_LFS_VERSION`
- **AND** Dev Container docs list git-lfs among required shared CLI tools
- **AND** the shared image build did not run `git lfs install --system`

## MODIFIED Requirements

### Requirement: Product Dev Container vs Infra GitOps image ownership

Documentation for the shared Dev Container (`docs/devcontainer.md` and cross-links from `docs/sync.md`) MUST state that
`.devcontainer/Dockerfile`, `devcontainer.json`, `docker-compose.yml`, `starship.toml`, and `versions.env` describe the
**python-product** toolchain synced to api / sql_to_arc / harvester for the Dev Container image, while `versions.env`
itself MAY also sync to Infra via the `foundation` profile as a pin SoT only. They MUST state that `m4.2_infrastructure`
keeps owning its fat GitOps Dev Container (argocd / kind / chart-testing / related tools) until a dedicated adoption
issue explicitly moves Infra onto a shared Devinfra target or overlay. Docs MUST publish pin-ownership buckets
(documentary; one pin file):

- **Shared / foundation-eligible:** Helm, minikube (current product local-cluster tool), **git-lfs** (required shared
  image install at `GIT_LFS_VERSION`), plus other shared CLIs already in `versions.env`
- **python-product:** Python/uv, CST, Trivy, Renovate CLI, git-cliff, product-app image pins, and other product-only
  quality toolchain pins
- **Infra-owned until adoption:** argocd, kind, chart-testing (`ct`)

Docs MUST name the deferred product **minikube → kind** swap as a separate follow-up (not implied by this ownership
doc). This requirement MUST NOT by itself change the installed product image tool set beyond what other requirements
mandate. Docs MUST state that unused keys in a synced `versions.env` on Infra do **not** install tools until a
Dockerfile or hook reads them.

#### Scenario: Docs separate product image from Infra GitOps image

- **WHEN** a contributor reads Dev Container or sync docs about Infra adoption
- **THEN** they learn product `.devcontainer/*` is python-product sync only
- **AND** they learn Infra keeps its fat GitOps image until an adoption issue says otherwise
- **AND** they find the shared / python-product / Infra-owned pin buckets
- **AND** they learn git-lfs is a required shared image install
- **AND** they learn minikube→kind for products is a separate follow-up
- **AND** they learn Infra may receive `versions.env` via foundation without adopting the product Dev Container

### Requirement: Shared Dev Container image and versions.env

The repository MUST provide `.devcontainer/Dockerfile` and repo-root `versions.env` (consumed via Compose build-args /
`.devcontainer/.env` as a **generated copy** of `versions.env`) that define the **shared product Dev Container
toolchain** used by the three m4.2 product repos: base image pin, Python/uv, Node/OpenSpec, GitHub CLI prerequisites,
**jq**, **yq**, **xq**, hadolint, **actionlint**, **kubeconform**, Starship, container-structure-test, yamlfmt, kubectl,
Helm, Minikube, **SOPS**, **age**, **gnupg** (gpg on `PATH`), **default-jre-headless** (or equivalent JRE),
**graphviz**, **Trivy**, the **Renovate** CLI, **Git LFS** (`git-lfs` at `GIT_LFS_VERSION`), plus **Prettier** and
**markdownlint-cli2** (global CLI pins in `versions.env`). The shared image MUST NOT require difftastic. Exact tool
versions MUST live only in `versions.env` (one pin source), except distro packages (e.g. `jq`, `gnupg`, JRE, graphviz)
installed from the base image’s package manager without a separate `versions.env` pin. **yq** (mikefarah), **xq** (XML
query CLI), and **Trivy** MUST be pinned in `versions.env` and installed as release binaries on `PATH`. **Renovate**
MUST be pinned in `versions.env` and installed as a global npm CLI (same pattern as OpenSpec / Prettier). **Git LFS**
MUST be pinned in `versions.env` and installed as a release binary on `PATH`; the shared image build MUST NOT run
`git lfs install --system`. Prettier / markdownlint-cli2 and their IDE extensions (`esbenp.prettier-vscode`,
`davidanson.vscode-markdownlint`) are part of the **shared** toolchain: when synced into product repos they MUST
**replace or supplement** each product’s prior markdown format/lint feature so consumers converge on one stack. Shipping
the Renovate CLI in the image MUST be documented together with the shared Renovate config and per-repo workflow
(`shared-renovate` capability). Shipping Trivy in the image does **not** by itself require shipping a reusable Trivy
GitHub Actions workflow (that remains a separate CI concern). The shared `.devcontainer/docker-compose.yml` MUST bind
the repo at `..:/workspace:cached` (or equivalent consistency flag) so the Compose workspace path matches the shared
`devcontainer.json` `workspaceFolder`. The repository MUST NOT track `.devcontainer/.env` as a git symlink (or other
committed pin duplicate); `versions.env` remains the only committed pin file for those values.

#### Scenario: Rebuild uses pinned shared toolchain

- **WHEN** a contributor rebuilds the Dev Container from this repo’s compose/Dockerfile
- **THEN** the image builds with toolchain versions from `versions.env`
- **AND** the shared product tools listed above are available in the container on the documented happy path
- **AND** `jq`, `yq`, and `xq` are on `PATH`
- **AND** `prettier` and `markdownlint-cli2` are on `PATH` from the shared image pins
- **AND** `trivy` and `renovate` are on `PATH`
- **AND** `git-lfs` is on `PATH` at `GIT_LFS_VERSION`
- **AND** `sops`, `age`, `gpg`, and a JRE/`java` plus `dot` (graphviz) are available on the documented happy path
- **AND** difftastic is not part of the required shared toolchain
- **AND** the Compose service binds the repository at `/workspace` in the container

#### Scenario: Dev Container docs link Renovate CLI to shared automation

- **WHEN** a contributor reads Dev Container docs for Trivy / Renovate local CLIs
- **THEN** they learn `renovate` on `PATH` is for local dry-runs against the shared Renovate config
- **AND** they are pointed at the shared Renovate workflow/docs (not only “workflow deferred to open issues”)
