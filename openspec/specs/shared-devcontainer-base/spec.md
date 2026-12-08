# shared-devcontainer-base Specification

## Purpose

Canonical shared Dev Container image, version pins, generic postCreate, and verbatim-shared `devcontainer.json` plus
`docker-compose.yml` (`/workspace`, basename window title and volumes) so product repos adopt those entry files without
post-sync hand-edits; product-only container env uses optional non-synced `product.env` and/or CI inputs.

## Requirements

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

### Requirement: Actionlint pinned in the shared Dev Container image

The shared product Dev Container image MUST install **actionlint** at the version pinned by `ACTIONLINT_VERSION` in
`versions.env` (Compose build-arg / Dockerfile `ARG`, same pattern as gitleaks). The binary MUST be on `PATH` after
rebuild so commit-stage actionlint hooks work without a separate host install. Documentation (`docs/devcontainer.md`
and/or `docs/quality.md`) MUST name actionlint among shared CLI tools.

#### Scenario: actionlint available after rebuild

- **WHEN** a contributor rebuilds the Dev Container from this repo’s compose/Dockerfile
- **THEN** `actionlint` is on `PATH` at `ACTIONLINT_VERSION`
- **AND** Dev Container docs list actionlint with the other shared lint CLIs

### Requirement: Kubeconform pinned in the shared Dev Container image

The shared product Dev Container image MUST install **kubeconform** at the version pinned by `KUBECONFORM_VERSION` in
`versions.env` (Compose build-arg / Dockerfile `ARG`, same pattern as gitleaks and actionlint). The binary MUST be on
`PATH` after rebuild so local and consumer CI scripts can use the shared runner without a separate host install.
Documentation (`docs/devcontainer.md` and/or `docs/quality.md`) MUST name kubeconform among shared CLI tools.

#### Scenario: kubeconform available after rebuild

- **WHEN** a contributor rebuilds the Dev Container from this repo’s compose/Dockerfile
- **THEN** `kubeconform` is on `PATH` at `KUBECONFORM_VERSION`
- **AND** Dev Container docs list kubeconform with the other shared lint CLIs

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

### Requirement: git-cliff pinned for Conventional Commits version detection

The shared Dev Container toolchain MUST pin **git-cliff** in `versions.env` (exact version SoT, same pattern as other
CLI pins) and install it on `PATH` in the shared image so contributors can dry-run bump detection locally. Release
GitHub Actions jobs that resolve `version_bump: auto` MUST use the same pin. Documentation (`docs/devcontainer.md`
and/or `docs/ci.md`) MUST mention `git-cliff` for local bump dry-runs tied to release auto-detect.

#### Scenario: git-cliff available in Dev Container

- **WHEN** a contributor uses the shared Dev Container after this change
- **THEN** `git-cliff` is on `PATH` at the version pinned in `versions.env`

#### Scenario: Pin is single SoT

- **WHEN** an operator updates the git-cliff version
- **THEN** they change only `versions.env` (plus any lockstep install recipe)
- **AND** Dev Container and Release jobs document consuming that pin

### Requirement: Generic postCreate installs hooks, optional public GPG keys, and IDE extensions

`scripts/devcontainer-post-create.sh` MUST remain free of hardcoded product workspace names. On Dev Container create it
MUST: fix documented volume permissions when present; sync `.python-version` via `scripts/load-versions-env.sh`; run
`uv sync --dev --all-packages` when a root `pyproject.toml` exists (dev dependency group and all uv workspace members —
aligned with shared reusable code-quality CI) **with uv malware check enabled** (`UV_MALWARE_CHECK=1` or equivalent);
install the commit-stage hook with `pre-commit install --hook-type pre-commit` (via the synced environment); run
`./scripts/setup-git-hooks.sh`; import public GPG keys by invoking the shared **`scripts/import-public-gpg-keys.sh`**
when that script exists (the script MUST import `public_gpg_keys/*.asc` when present and MUST exit successfully when the
directory is absent or empty); attempt to install recommended IDE extensions via Cursor/VS Code remote CLI when
available (at least `charliermarsh.ruff`; MUST NOT fail the whole postCreate if the CLI or an extension install is
missing); and **after** those shared steps (**T-late**), run every `scripts/devcontainer-post-create.d/*` drop-in in
lexicographic order when that directory has matching entries (`nullglob`: absent or empty directory MUST skip cleanly).
Each present drop-in MUST be a regular file and executable; a missing execute bit or non-zero exit MUST fail the whole
postCreate (**hard-fail**). Shared postCreate MUST NOT hard-code optional product-local script names (e.g.
`scripts/install-dev-hooks.sh`, `scripts/setup-git-lfs.sh`). Shared postCreate MUST NOT refresh `versions.env`-pinned
CLI tools (including gitleaks, actionlint, and kubeconform) via `scripts/install-pinned-tool.sh` or equivalent
downloads; those binaries come from the Dev Container **image**. The Ruff CLI MUST come from the uv project environment
after sync. This repository’s `devcontainer.json` MUST list the shared product IDE extension set (Docker / Helm / Python
/ Ruff / Pylint / Mypy / PlantUML / Prettier / markdownlint / signageos SOPS, Kubernetes Tools, and related helpers used
across the three product repos) and postCreate MUST attempt soft-fail install of that same set via remote CLI when
available. The list MUST include at least: `charliermarsh.ruff`, `jebbs.plantuml`, `signageos.signageos-vscode-sops`
(Open VSX / Cursor-supported SOPS editor; MUST NOT require `shipitsmarter.sops-edit` in the shared recommendation list),
`esbenp.prettier-vscode`, `davidanson.vscode-markdownlint`, and `ms-kubernetes-tools.vscode-kubernetes-tools`.

#### Scenario: Fresh Dev Container create

- **WHEN** postCreate runs in this repo’s Linux Dev Container after create
- **THEN** `.python-version` matches `PYTHON_VERSION` from `versions.env`
- **AND** the commit-stage pre-commit hook is installed
- **AND** project hooks from `scripts/git-hooks/` are installed via `setup-git-hooks.sh` (dispatcher +
  `pre-push.d/50-quality`)
- **AND** `uv run ruff --version` works after sync when ruff is a project dependency
- **AND** postCreate does not abort solely because an IDE extension could not be installed
- **AND** if `public_gpg_keys/*.asc` is absent, postCreate still completes successfully
- **AND** if `scripts/devcontainer-post-create.d/` is absent or empty, postCreate completes successfully
- **AND** postCreate does not call `scripts/install-dev-hooks.sh` or `scripts/setup-git-lfs.sh` by those hard-coded
  names even if those files exist

#### Scenario: Post-create sync enables malware check

- **WHEN** postCreate runs `uv sync` because a root `pyproject.toml` exists
- **THEN** the malware check is enabled for that sync

#### Scenario: Product postCreate drop-ins run at T-late

- **WHEN** postCreate runs and `scripts/devcontainer-post-create.d/` contains one or more executable drop-in scripts
- **THEN** those scripts run in lexicographic order after shared hook install and the other shared postCreate steps
- **AND** if any drop-in exits non-zero, postCreate fails

#### Scenario: Non-executable drop-in fails hard

- **WHEN** postCreate runs and `scripts/devcontainer-post-create.d/` contains a non-executable regular file matching the
  drop-in glob
- **THEN** postCreate fails without treating the file as optional soft-skip

#### Scenario: Public GPG keys present

- **WHEN** postCreate runs and `public_gpg_keys/*.asc` files exist
- **THEN** those public keys are imported with `gpg` (via `scripts/import-public-gpg-keys.sh` when that script exists)
  for SOPS encrypt / recipient checks

#### Scenario: Public GPG keys imported via shared script

- **WHEN** postCreate runs and `scripts/import-public-gpg-keys.sh` exists
- **THEN** postCreate invokes that script (not an inline one-off import loop)
- **AND** when no `.asc` files are present, the script and postCreate still succeed

#### Scenario: Kubernetes Tools is on the shared extension list

- **WHEN** a contributor inspects `.devcontainer/devcontainer.json` extensions and the postCreate extension array
- **THEN** both include `ms-kubernetes-tools.vscode-kubernetes-tools`

#### Scenario: postCreate does not refresh pinned CLIs

- **WHEN** postCreate runs in this repo’s Linux Dev Container
- **THEN** it does not invoke `scripts/install-pinned-tool.sh` (or equivalent) to refresh gitleaks, actionlint, or
  kubeconform

### Requirement: Shared import-public-gpg-keys script

The repository MUST provide `scripts/import-public-gpg-keys.sh` that imports every `public_gpg_keys/*.asc` with
`gpg --batch --import`, exits 0 when no keys are present, and fails closed when `gpg` is missing but keys exist.
Documentation (`docs/devcontainer.md`) MUST describe root `public_gpg_keys/` + `.sops.yaml` as the per-repo recipient
layout (content not synced) and MUST note that adding a recipient requires `sops updatekeys` on existing ciphertext by
someone who can decrypt.

#### Scenario: Import script soft-skips empty key dir

- **WHEN** a contributor runs `scripts/import-public-gpg-keys.sh` with no `public_gpg_keys/*.asc`
- **THEN** the script exits 0 without failing

#### Scenario: Docs describe recipient layout

- **WHEN** a contributor reads Dev Container / secrets docs
- **THEN** they learn public keys live under `public_gpg_keys/` and recipients under `.sops.yaml`
- **AND** they learn `sops updatekeys` is required after adding fingerprints to existing enc files

### Requirement: Synced workspace recommendations match Dev Container extensions

The repository MUST provide `.vscode/extensions.json` with a `recommendations` array whose extension IDs are exactly the
same set as `.devcontainer/devcontainer.json` `customizations.vscode.extensions` (and the postCreate install list). That
file MUST be on the product sync allowlist. Products MUST NOT need a forked recommendations file for the shared set.

#### Scenario: Recommendations align with Dev Container

- **WHEN** a contributor compares `.vscode/extensions.json` `recommendations` to the Dev Container extension list
- **THEN** the two sets contain the same extension IDs (including Kubernetes Tools)
- **AND** `.vscode/extensions.json` appears on the sync allowlist

### Requirement: Synced IDE settings for Helm templates and kubeconfig alerts

Synced `.vscode/settings.json` MUST set `files.associations` so paths under `**/charts/**/templates/**` with extensions
`.yaml`, `.yml`, and `.tpl` use language mode `helm`. It MUST NOT keep associations for deprecated `helmchart/` or
`helm/` template globs. It MUST set `vs-kubernetes.suppress-kubeconfig-not-found-alerts` to `true`. It MUST NOT set
`vs-kubernetes.suppress-kubectl-not-found-alerts` solely for this change. Those Helm/`vs-kubernetes` keys MUST live in
`.vscode/settings.json` and MUST NOT be duplicated under `.devcontainer/devcontainer.json`
`customizations.vscode.settings`. Documentation MUST note that Helm templates use language `helm` via Kubernetes Tools
and that missing-kubeconfig alerts are suppressed for chart editing without a cluster config. Documentation MUST state
that **`charts/`** is the only fleet chart root for IDE associations.

#### Scenario: Helm associations and kubeconfig suppress in workspace settings

- **WHEN** a contributor inspects synced `.vscode/settings.json`
- **THEN** `files.associations` maps `charts/**/templates` to `helm`
- **AND** associations do not include deprecated `helmchart/**` or `helm/**` template globs
- **AND** `vs-kubernetes.suppress-kubeconfig-not-found-alerts` is `true`
- **AND** those keys are absent from `devcontainer.json` `customizations.vscode.settings`

### Requirement: Synced IDE settings for mypy and pylint

Synced `.vscode/settings.json` MUST configure the recommended Mypy and Pylint extensions to use the workspace `.venv`
interpreter and the shared fragment files (`mypy.ini`, `.pylintrc`) as their only policy source. Settings MUST be
limited to interpreter / import strategy, config-file path (or equivalent pointing at those fragments), and cwd of the
workspace. They MUST NOT restate fragment-expressible policy (rule selects, line length, severity). They MUST NOT embed
product `middleware/` path overlays; `MYPYPATH` and pylint `--source-roots` remain process env / reusable CI inputs
(including optional `.devcontainer/product.env`). Those keys MUST live in `.vscode/settings.json` (not duplicated under
`devcontainer.json` `customizations.vscode.settings`).

#### Scenario: Mypy and pylint extensions use shared fragments

- **WHEN** a contributor inspects synced `.vscode/settings.json` with the mypy-type-checker and pylint extensions
  installed
- **THEN** both extensions are pointed at `${workspaceFolder}/.venv` and at `mypy.ini` / `.pylintrc`
- **AND** the settings do not list product package path overlays
- **AND** those keys are absent from `devcontainer.json` `customizations.vscode.settings`

### Requirement: Bashrc-free PATH for venv and scripts/bin

This repository’s Dev Container `remoteEnv` MUST prepend `/workspace/.venv/bin` and `/workspace/scripts/bin` on `PATH`
(scripts/bin before or after `.venv/bin` is allowed as long as both appear before the inherited container `PATH`). The
PATH value MUST use the fleet in-container workspace path `/workspace` literally — not `${workspaceFolder}` — so Cursor
agent shells (which do not expand that variable) still resolve `scripts/bin` wrappers. `remoteEnv` MUST also set
`VIRTUAL_ENV` to `/workspace/.venv` so IDE and agent shells treat the project venv as active without sourcing `activate`
or patching `~/.bashrc`. Shared postCreate and personal-token helpers MUST NOT patch `~/.bashrc` (or other user shell
profiles) to inject that PATH/VIRTUAL_ENV or to source a load-env script. Documentation MUST state that the
**verbatim-synced** `devcontainer.json` carries this `remoteEnv` contract so every integrated terminal and remote
process sees uv tool binaries and `scripts/bin` wrappers without home-profile mutation.

#### Scenario: Devinfra remoteEnv includes venv and scripts/bin

- **WHEN** a contributor inspects this repository’s `.devcontainer/devcontainer.json` `remoteEnv`
- **THEN** both `/workspace/.venv/bin` and `/workspace/scripts/bin` appear on `PATH`
- **AND** `VIRTUAL_ENV` is `/workspace/.venv`
- **AND** the PATH value does not rely on `${workspaceFolder}` expansion
- **AND** postCreate does not append a `source …/load-env.sh` (or equivalent) line to `~/.bashrc`

#### Scenario: Docs require the same PATH contract for products

- **WHEN** a contributor reads Dev Container adoption docs for product sync
- **THEN** they learn synced `devcontainer.json` MUST set the same `remoteEnv.PATH` prepend for `.venv/bin` and
  `scripts/bin` under `/workspace` and MUST set `VIRTUAL_ENV` to `/workspace/.venv`
- **AND** they learn the fleet MUST NOT rely on patching `~/.bashrc` for that PATH or venv activation

### Requirement: Prompt shows host folder basename

The shared `devcontainer.json` MUST set `remoteEnv.DEVCONTAINER_REPO_NAME` to `${localWorkspaceFolderBasename}` and MUST
point `STARSHIP_CONFIG` at a synced Starship config under `.devcontainer/` that displays that variable as the leading
prompt identity. Documentation MUST state that the cwd basename under `/workspace` is not used as the repo name in the
prompt.

#### Scenario: remoteEnv carries repo basename for Starship

- **WHEN** a contributor inspects `.devcontainer/devcontainer.json` `remoteEnv`
- **THEN** `DEVCONTAINER_REPO_NAME` is `${localWorkspaceFolderBasename}`
- **AND** `STARSHIP_CONFIG` references the synced `.devcontainer/starship.toml`
- **AND** that Starship config is on the product sync allowlist

### Requirement: kubectl and docker shortcut wrappers on scripts/bin

The repository MUST provide executable wrappers under `scripts/bin/` that invoke the shared Dev Container’s kubectl and
docker installs (`/usr/local/bin/kubectl` from the shared Dockerfile pin; `/usr/bin/docker` from the Docker-in-Docker
feature) under the short names formerly used as product bash aliases (`k`, `d`). Those wrappers MUST be listed on the
product sync allowlist with other `scripts/bin` helpers. The wrappers MUST NOT search `PATH` for alternate binaries,
MUST NOT load personal tokens, and MUST NOT patch shell profiles.

#### Scenario: Short names resolve via scripts/bin

- **WHEN** `scripts/bin` is on `PATH` and a contributor runs `k` or `d` in the shared Linux Dev Container
- **THEN** `k` execs `/usr/local/bin/kubectl` and `d` execs `/usr/bin/docker`
- **AND** the wrappers do not source `dev-tokens.sh` or modify `~/.bashrc`

### Requirement: Image bash-completion for kubectl and docker short names

The shared Dev Container image MUST install bash-completion entries under `/usr/share/bash-completion/completions/` for
the short names `k` and `d` that register the same completion functions as `kubectl` and `docker` (respectively),
without patching `~/.bashrc`. The `k` entry MUST reuse the image’s kubectl completion (already generated at image
build). The `d` entry MUST bind to docker’s completion function when the docker completion file is available in the
running container (e.g. after the Docker-in-Docker feature installs the client). Documentation MUST state that
short-name completion comes from the shared image, not from product `load-env.sh`.

#### Scenario: k completion registered in the image

- **WHEN** a contributor inspects `/usr/share/bash-completion/completions/k` in the shared image
- **THEN** that file registers programmable completion for `k` using `__start_kubectl`
- **AND** it does not instruct products to patch `~/.bashrc` for that binding

#### Scenario: d completion registered for docker short name

- **WHEN** bash-completion loads the `d` completion entry and docker’s completion function is available
- **THEN** `d` is registered with `__start_docker` (or equivalent docker completion entrypoint)
- **AND** no `~/.bashrc` mutation is required for that registration

### Requirement: Optional postCreate decrypt of integration env ciphertext

When postCreate runs in a Linux Dev Container and the repository root contains a SOPS-encrypted `.env.integration.enc`,
postCreate MUST attempt to decrypt it to repo-root `.env` using `sops` when available. If `.env` already exists and is
non-empty, postCreate MUST skip decryption. If the ciphertext file is absent, or `sops` / keys are unavailable,
postCreate MUST skip cleanly without failing the whole create. PostCreate MUST NOT patch `~/.bashrc` to auto-`source`
`.env` into interactive shells; leaving the plaintext `.env` file for `dev_environment` / tests that read it is
sufficient.

#### Scenario: Ciphertext present and decrypt succeeds

- **WHEN** postCreate runs and `.env.integration.enc` exists as SOPS ciphertext and decrypt succeeds
- **THEN** repo-root `.env` is written (or left unchanged if already non-empty)
- **AND** postCreate does not append bashrc lines that `source` `.env`

#### Scenario: Ciphertext absent

- **WHEN** postCreate runs and `.env.integration.enc` is missing
- **THEN** postCreate completes successfully without requiring SOPS decrypt

### Requirement: Consumer overlay documentation

Documentation (`docs/devcontainer.md`, `docs/sync.md`, `docs/quality.md`, and/or README) MUST state that
`.devcontainer/devcontainer.json` and `.devcontainer/docker-compose.yml` are **verbatim** sync blobs (on the sync
allowlist): products MUST adopt them without post-sync hand-edits. The shared JSON MUST use `workspaceFolder`
`/workspace`, window `name` from `${localWorkspaceFolderBasename}`, and named volume `source=` values derived from
`${localWorkspaceFolderBasename}` so repos do not need product-specific JSON keys for those concerns. The shared Compose
MUST use the matching `..:/workspace` bind. Repo-specific container environment (e.g. `MYPYPATH`, `CST_BAKE_TARGET`)
MUST NOT be edited into synced JSON or Compose; documentation MUST point to an optional product-owned
`.devcontainer/product.env` (not synced; referenced from shared Compose when present) and/or process env / reusable CI
inputs — not Dev Container `remoteEnv` for those product overlays. Shared fragments MUST NOT hardcode another product’s
host folder name as `workspaceFolder` or as a fixed volume source prefix. Docs MUST state that product **ciphertext**
and recipient config (`.sops.yaml`, encrypted secret files) and `public_gpg_keys` **content** stay in each product repo,
while the shared image provides sops/age/gpg/JRE/graphviz and postCreate performs key import when keys are present. Docs
MUST state that **Git LFS** is not part of the shared image or shared hook installer: products that need LFS MUST own
install and hook overlay entirely in the product repo (independent of Devinfra); shared `setup-git-hooks.sh` MUST NOT
remove LFS hooks or foreign `pre-push.d` fragments; shared postCreate MUST NOT hard-code product LFS script names;
products MUST use `scripts/devcontainer-post-create.d/` drop-ins for optional postCreate work (including LFS setup);
docs MUST NOT recommend editing synced JSON `postCreate` for LFS. Docs MUST NOT describe a standing “thin
`devcontainer.json` overlay” adopt pattern. Docs MUST state the bashrc-free shell contract: synced `devcontainer.json`
MUST set `remoteEnv.PATH` to prepend `.venv/bin` and `scripts/bin`; fleet shell init MUST NOT patch `~/.bashrc` for
PATH, aliases, tokens, completions, or sourcing `load-env.sh`; kubectl/docker short-name bash completion is provided by
the shared image; optional `.env.integration.enc` decrypt runs in shared postCreate and does not auto-export into every
shell; product-local `load-env.sh` / bashrc wiring is deprecated in favor of this contract (product migration tracked in
follow-up issues).

#### Scenario: Contributor reads overlay guidance

- **WHEN** a contributor opens the Dev Container docs for product adoption
- **THEN** they learn `devcontainer.json` and `docker-compose.yml` are adopted verbatim from Devinfra sync
- **AND** they learn the in-container workspace path is `/workspace` for all middleware repos
- **AND** they learn window title and history/gh volume names come from `${localWorkspaceFolderBasename}`
- **AND** they learn product-only env belongs in optional `.devcontainer/product.env` and/or CI/hook env — not in synced
  JSON/Compose `remoteEnv` overlays such as `MYPYPATH`
- **AND** they learn secret file **content** stays product-local while tooling and key-import behavior are shared
- **AND** they learn Prettier + markdownlint-cli2 (and their extensions) are the shared markdown format/lint stack that
  replaces or supplements prior product-local markdown tooling on sync
- **AND** they learn Git LFS is product-owned; restore after create uses `scripts/devcontainer-post-create.d/` (not
  synced JSON `postCreate` edits and not hard-coded shared callbacks to LFS script names)
- **AND** they learn synced `remoteEnv.PATH` prepends `.venv/bin` and `scripts/bin` without patching `~/.bashrc`
- **AND** they learn `k`/`d` bash completion comes from the shared image completion files
- **AND** they learn product `load-env.sh` / bashrc sourcing is not the shared pattern after sync adopt

### Requirement: Verbatim shared devcontainer.json and compose

The repository MUST provide a fleet-generic `.devcontainer/devcontainer.json` that products adopt verbatim via sync. It
MUST set `workspaceFolder` to `/workspace`, MUST set `name` to `${localWorkspaceFolderBasename}` (or equivalent
substitution that yields a distinct window title per opened folder), and MUST derive additional named volume `source=`
values from `${localWorkspaceFolderBasename}` (e.g. bashhistory and gh-config volumes). It MUST prepend
`/workspace/.venv/bin` and `/workspace/scripts/bin` on `remoteEnv.PATH` (literal `/workspace`, not
`${workspaceFolder}`), MUST set `VIRTUAL_ENV` to `/workspace/.venv`, MUST set `DEVCONTAINER_REPO_NAME` to
`${localWorkspaceFolderBasename}`, and MUST point `STARSHIP_CONFIG` at a synced `.devcontainer/starship.toml`. It MUST
NOT embed product-only `remoteEnv` keys such as product `MYPYPATH` or `CST_*`, and MUST NOT require product-specific
`postStartCommand` for the shared happy path. It MUST set `initializeCommand` to an OS-resolving host entry
(`scripts/devcontainer-prepare-env`) that removes any existing `.devcontainer/.env` (including a symlink) and copies
repo-root `versions.env` to `.devcontainer/.env` before Compose parses build-args — so checkouts with
`core.symlinks=false` still get pin substitution. On Linux and macOS that entry MUST run the shared bash prepare script;
on Windows it MUST run PowerShell (`Remove-Item` then `Copy-Item`) and MUST NOT invoke `bash` (System32 `bash.exe` is
the WSL launcher and fails when the only distro is `docker-desktop`). The repository MUST provide those host scripts
under `scripts/` and list them on the product sync allowlist with the other Dev Container entry files. The repository
MUST provide a matching fleet-generic `.devcontainer/docker-compose.yml` that binds `..:/workspace` for the devcontainer
service and MUST list the shared Dev Container entry files (including `starship.toml` and the prepare-env scripts) on
the product sync allowlist (MUST NOT list them under sync `exclude` as standing product-owned overlays). Shared Compose
MAY reference an optional `.devcontainer/product.env` with soft-fail / `required: false` semantics so absence does not
break Dev Container start. Root `.gitignore` MUST ignore the generated `.devcontainer/.env` (no `!.devcontainer/.env`
force-add exception).

#### Scenario: Shared JSON is path-generic

- **WHEN** a contributor inspects `.devcontainer/devcontainer.json` in this repository
- **THEN** `workspaceFolder` is `/workspace`
- **AND** `name` uses `${localWorkspaceFolderBasename}` (or equivalent)
- **AND** named volume sources use `${localWorkspaceFolderBasename}`-based names
- **AND** `remoteEnv.PATH` includes `.venv/bin` and `scripts/bin`
- **AND** `remoteEnv.VIRTUAL_ENV` is `/workspace/.venv`
- **AND** `remoteEnv.DEVCONTAINER_REPO_NAME` uses `${localWorkspaceFolderBasename}`
- **AND** the file does not hardcode another product’s workspace path or volume prefix

#### Scenario: Shared Compose matches /workspace

- **WHEN** a contributor inspects `.devcontainer/docker-compose.yml` in this repository
- **THEN** the devcontainer service binds the repo at `/workspace`
- **AND** build-args come from `versions.env` via a generated `.devcontainer/.env` copy (not a tracked symlink)

#### Scenario: Host prepare copies versions.env before Compose

- **WHEN** a contributor opens the folder in Dev Containers (or runs the shared prepare script on the host)
- **THEN** `.devcontainer/.env` is a regular file whose contents match repo-root `versions.env`
- **AND** an existing symlink or stale `.devcontainer/.env` is removed before the copy
- **AND** `devcontainer.json` `initializeCommand` invokes the OS-resolving `scripts/devcontainer-prepare-env` entry

#### Scenario: Windows host prepare does not invoke bash

- **WHEN** a contributor opens the folder in Dev Containers on Windows where `bash` resolves to `System32\bash.exe`
- **THEN** `initializeCommand` runs the PowerShell prepare path (via the `.cmd` companion)
- **AND** the command does not invoke `bash`
- **AND** missing `versions.env` still fails the command

#### Scenario: Sync allowlists both entry files

- **WHEN** a contributor inspects the product sync path allowlist
- **THEN** `.devcontainer/devcontainer.json`, `.devcontainer/docker-compose.yml`, and `.devcontainer/starship.toml` are
  allowlisted for verbatim sync
- **AND** the prepare-env scripts (extensionless entry, `.sh`, `.cmd`, `.ps1`) are allowlisted with other python-product
  Dev Container scripts
- **AND** none of those paths are standing sync excludes
