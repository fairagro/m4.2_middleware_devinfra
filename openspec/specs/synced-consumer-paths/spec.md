# synced-consumer-paths Specification

## Purpose

Defines the single allowlist of Devinfra-canonical paths that product consumers must not hand-edit after sync, and that
`/review-fixer` must treat as read-only in consumer checkouts (except documented product-local overlays).

## Requirements

### Requirement: Synced paths allowlist document

The repository MUST provide `docs/synced-paths.yaml` as the **sole** canonical path SoT synced from Devinfra into
consumer repos. The YAML MUST expose:

- `profiles` — a map of named profiles (at least `foundation` and `python-product`), each with an `allow` list
  (paths/globs)
- `targets` — a map of sync consumer keys to `{ repo, profiles: [...] }` (at least the three python-product repos and
  `infrastructure`)
- `exclude` — never copy
- optional `overlays` — product-local exceptions

There MUST NOT be a second hand-maintained sync path list and MUST NOT retain a top-level flat `allow` alongside
`profiles` after this change. The same file MUST remain the source of truth for (1) paths consumers MUST NOT hand-edit
after sync (for the profiles that apply to that consumer), (2) `/review-fixer` read-only synced trees in product
checkouts (effective allow = union of that consumer’s profiles), and (3) product-repo sync automation path selection.
The union of `foundation` and `python-product` allows MUST cover concrete paths or globs for all shipped shared surfaces
currently required for python-product consumers (including AI stack, Renovate artifacts, personal-token helpers, quality
scripts/hooks, Dev Container shared fragments, `docker/Dockerfile.product-app.base`, `.github/workflows/codeql.yml`, and
related docs). `exclude` / `overlays` MUST cover at least: product `middleware/`, `openspec/specs/**`,
`openspec/changes/**`, reusable CI workflow YAML (`reusable-*.yml`), and documented overlays (e.g.
`docs/surface-quality-bar.md`, `openspec/principles.md`, `AGENTS.md`). The root `README.md` Docs index MUST link to this
YAML. Sync of this allowlist MUST NOT overwrite product-local overlay files.

#### Scenario: Contributor looks up what not to edit after sync

- **WHEN** a contributor opens `docs/synced-paths.yaml` in Devinfra or after sync into a product repo
- **THEN** they find profile-based allowlists of Devinfra-canonical synced paths
- **AND** they find named product-local overlay paths that remain editable in consumers

#### Scenario: README indexes the allowlist

- **WHEN** a contributor reads the root `README.md` Docs section
- **THEN** they find a link to `docs/synced-paths.yaml`

#### Scenario: Renovate artifacts are on the allowlist

- **WHEN** a contributor checks whether Renovate config or workflow may be hand-edited in a consumer after sync
- **THEN** `renovate.json` and `.github/workflows/renovate.yml` appear under the `foundation` profile (reachable by
  python-product targets and by `infrastructure`)
- **AND** they learn shared Renovate changes land in Devinfra first

#### Scenario: CodeQL workflow is on the allowlist

- **WHEN** a contributor checks whether `.github/workflows/codeql.yml` may be hand-edited in a product repo after sync
- **THEN** that path appears under a profile used by python-product targets
- **AND** they learn shared CodeQL changes land in Devinfra first

#### Scenario: Allowlist is the only sync path SoT

- **WHEN** sync automation or a contributor looks for “what files are copied to products”
- **THEN** `docs/synced-paths.yaml` is the only hand-maintained path list
- **AND** hard excludes for OpenSpec specs trees and `middleware/` are documented there
- **AND** path selection is expressed via `profiles` + `targets`, not a separate manifest

### Requirement: Foundation profile covers Slice-1 agent surfaces

The `foundation` profile `allow` list MUST include the fleet agent skill trees used by m4.2 eng repos (at least
`review-fixer`, `create-issue`, `code-review`, `issue-fixer`, `arctrl`, `gh`, `docker`, `hadolint`, and `uv`), the
matching Cursor commands and GitHub Copilot prompts for those skills, `.cursor/BUGBOT.md`,
`.github/copilot-instructions.md`, the skill-facing docs under `docs/` for those skills, `scripts/ai/**`,
`scripts/bin/m42-ai`, and the personal-token helper scripts/binaries those skills document (`scripts/dev-tokens.sh`,
`scripts/set-dev-tokens.sh`, and allowlisted `scripts/bin` wrappers required for that flow). After the pre-commit split,
`foundation` MUST also allow the helper files that Infra and foundation hooks need (at least commit-path-check, gitleaks
ignore, the **unified pinned-tool installer**, **kubeconform runner**, and the Node markdown / commitlint manifests used
by those hooks). The `foundation` profile MUST also allow Renovate config/workflow (`renovate.json`,
`.github/workflows/renovate.yml`), Renovate docs (`docs/renovate.md`), and the pin file `versions.env`. The `foundation`
profile MUST NOT include `.pre-commit-config.infrastructure.yaml` (that path MUST live on an Infra-only profile such as
`infra-consumer`), `.python-version`, `.devcontainer/**`, the **python-product** `.pre-commit-config.yaml`, or other
python-product-only quality/CI surfaces. Documentation (`docs/sync.md`) MUST state that Infra receives foundation (+
`gitops` / Infra-only profiles as wired), including Renovate + `versions.env`, that unused pins do not install tools by
themselves, and that product `.devcontainer/**` is never part of the Infra sync set (Infra owns its GitOps image until
adoption).

#### Scenario: Foundation includes skills and m42-ai plumbing

- **WHEN** a contributor inspects the `foundation` profile allow list
- **THEN** agent skills (including `uv`), matching commands/prompts, skill docs, `scripts/ai/**`, and `m42-ai` / token
  helpers are listed
- **AND** `renovate.json`, `.github/workflows/renovate.yml`, `docs/renovate.md`, and `versions.env` are listed under
  `foundation`
- **AND** `.python-version`, Dev Container paths, and python-product `.pre-commit-config.yaml` are not listed under
  `foundation`

#### Scenario: Infra target is foundation-only

- **WHEN** a contributor inspects the `infrastructure` target in `docs/synced-paths.yaml`
- **THEN** its `profiles` list includes `foundation` and MUST NOT include `python-product` (typically `foundation` +
  `gitops` + an Infra-only profile for `.pre-commit-config.infrastructure.yaml`)
- **AND** python-product repos list `foundation`, `python-product`, and `gitops` (or equivalent union that preserves
  today’s product hook set including helm-lint)
- **AND** no `.devcontainer/**` path appears on any profile used by the `infrastructure` target

#### Scenario: Infra effective allow includes Renovate and versions.env

- **WHEN** sync or a test resolves the effective allow for the `infrastructure` target
- **THEN** `renovate.json`, `.github/workflows/renovate.yml`, and `versions.env` are included
- **AND** `.python-version` and `.devcontainer/**` paths are not included

#### Scenario: Foundation allowlists kubeconform install and runner

- **WHEN** a contributor inspects the `foundation` profile allow list for quality helpers
- **THEN** `scripts/install-pinned-tool.sh` and `scripts/run-kubeconform.sh` are listed
- **AND** per-tool `scripts/install-{gitleaks,actionlint,kubeconform,cst,git-cliff}.sh` paths are not listed
- **AND** product helm-lint hooks are not required to call the kubeconform runner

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

### Requirement: Workspace extensions recommendations are allowlisted

`docs/synced-paths.yaml` MUST list `.vscode/extensions.json` under `allow` so products receive the same VS Code / Cursor
extension recommendations as Devinfra after sync. The recommendations set MUST stay aligned with the shared Dev
Container extension list (see `shared-devcontainer-base`).

#### Scenario: extensions.json on allowlist

- **WHEN** a contributor inspects the product sync path allowlist
- **THEN** `.vscode/extensions.json` appears under `allow`
- **AND** it is not listed as a standing sync exclude

### Requirement: Node markdown toolchain manifests are allowlisted

`docs/synced-paths.yaml` MUST list root `package.json` and `package-lock.json` under `allow` so product consumers
receive the same npm scripts and pins used by commit-stage markdown hooks and reusable code-quality CI. Products MUST
NOT treat those manifests as standing sync excludes.

#### Scenario: package.json on allowlist

- **WHEN** a contributor inspects the product sync path allowlist
- **THEN** `package.json` and `package-lock.json` appear under `allow`
- **AND** they learn markdown CI/hooks adopt those files via sync from Devinfra

### Requirement: Root gitignore is allowlisted

`docs/synced-paths.yaml` MUST list root `.gitignore` under `allow` so product consumers receive the shared fleet ignore
baseline after sync. Products MUST NOT treat root `.gitignore` as a standing sync exclude or as a product-owned fork.

#### Scenario: .gitignore on allowlist

- **WHEN** a contributor inspects the product sync path allowlist
- **THEN** `.gitignore` appears under `allow`
- **AND** they learn product-only ignore lines belong in nested `.gitignore` files, not in the synced root file

### Requirement: Nested gitignore overlays for product-only paths

Documentation (`docs/sync.md`) MUST state that product-specific ignore paths (demo output, helm TLS scratch, etc.) MUST
live in nested `.gitignore` files under product-owned trees. Sync MUST NOT overwrite those nested files. Root
`.gitignore` MUST remain verbatim after sync (no post-sync append of product lines).

#### Scenario: Product delta uses nested ignore

- **WHEN** a product needs to ignore a path that is not fleet-common (e.g. `dev_environment/demo_output`)
- **THEN** docs direct placing that rule in a nested `.gitignore` (e.g. under `dev_environment/`)
- **AND** the synced root `.gitignore` is left unchanged in the product checkout

### Requirement: Import-linter is product-owned; quality CLI pins are allowlisted

`docs/synced-paths.yaml` MUST **not** list `.importlinter.global` under `allow`. Product **`.importlinter`** MUST be
listed under `exclude` and/or `overlays` so sync never copies or overwrites it. Documentation (`docs/quality.md`) MUST
state the fleet-required settings every product `.importlinter` must adopt. The allowlist MUST include the fleet quality
CLI pin file used by hooks/CI (`scripts/run-quality-cli.sh`, `scripts/quality-tools-pins.txt`) when that path is the
documented SoT for spawn-safe gates.

#### Scenario: No synced import-linter baseline

- **WHEN** a contributor inspects the product sync path allowlist
- **THEN** `.importlinter.global` does not appear under `allow`
- **AND** a thin synced `scripts/run-import-linter.sh` MAY appear under `allow` (no config merge)

#### Scenario: Quality CLI pin files on allowlist

- **WHEN** a contributor inspects the product sync path allowlist for quality CLI spawn pins
- **THEN** `scripts/run-quality-cli.sh` and `scripts/quality-tools-pins.txt` appear under `allow`

#### Scenario: Product import-linter never overwritten

- **WHEN** a contributor inspects sync overlays / exclude documentation
- **THEN** `.importlinter` is listed so sync does not overwrite that path

### Requirement: Synced `.global` + product overlay naming

When a shared Devinfra file has a product-specific companion that sync must not overwrite, the repository MUST use the
pair **`*.global` / `*.global.*` (synced SoT on `allow`)** and **the same basename without `.global` (product overlay on
`overlays`)**. Examples MUST include at least `openspec/principles.global.md` + `openspec/principles.md` and
`docs/surface-quality-bar.global.md` + `docs/surface-quality-bar.md`. Import-linter MUST NOT be cited as a `.global`
pair (it is product-owned `.importlinter` only). Documentation in `openspec/principles.global.md` and `docs/sync.md`
MUST state this naming rule. Alternate suffixes such as `.product` MUST NOT be used for this split.

#### Scenario: Contributor looks up shared vs product file names

- **WHEN** a contributor reads principles or sync docs for overlay naming
- **THEN** they learn synced SoT files use a `.global` stem and product companions drop `.global`
- **AND** they do not see import-linter presented as a synced `.global` + overlay pair

### Requirement: uv-audit ignore overlay is product-owned

`docs/synced-paths.yaml` MUST list the uv-audit accepted-risk ignore file (path chosen at apply; default
`.uv-audit-ignore`) under `overlays` so sync never overwrites product-local advisory ID ignores. Documentation
(`docs/sync.md` and/or `docs/quality.md`) MUST name the path and how the shared runner applies it.

#### Scenario: Ignore file listed as overlay

- **WHEN** a contributor inspects sync overlays documentation for uv audit
- **THEN** the ignore file path appears under `overlays`
- **AND** sync does not wipe product-local ignore entries

### Requirement: Import-public-gpg-keys script is allowlisted

`docs/synced-paths.yaml` MUST list `scripts/import-public-gpg-keys.sh` under `allow` so products can sync the shared
import runner. `.sops.yaml` and `public_gpg_keys/**` MUST NOT be on `allow` (repo-local recipient content).

#### Scenario: Import script on allowlist

- **WHEN** a contributor inspects the product sync path allowlist
- **THEN** `scripts/import-public-gpg-keys.sh` appears under `allow`
- **AND** `.sops.yaml` and `public_gpg_keys/` do not appear under `allow`

### Requirement: Sync allowlists Conventional Commits release helpers

`docs/synced-paths.yaml` MUST allowlist the fleet files products need for `version_bump: auto` and Conventional Commits
hygiene, including at least: shared `cliff.toml` (or equivalent git-cliff config), the version-detect helper script
under `scripts/`, commitlint config used by the shared pre-commit hook, and any new synced IDE/Copilot commit-message
instruction fragments introduced for this change (including root `.cursorrules` when used for Cursor sparkle, if not
already covered by existing `.vscode/` / `.github/copilot-instructions.md` allow entries).

#### Scenario: Product sync receives cliff and commitlint config

- **WHEN** a maintainer inspects `docs/synced-paths.yaml` after this change
- **THEN** they find allow entries for the shared git-cliff config and commitlint config (and detect script)
- **AND** products receive those paths on the next sync without hand-copy

### Requirement: Pre-commit roots sync by consumer matrix

`docs/synced-paths.yaml` MUST allowlist `.pre-commit-config.yaml` under a profile used by python-product targets and
`.pre-commit-config.infrastructure.yaml` under an Infra-only profile (e.g. `infra-consumer`) that product targets MUST
NOT select. The helm lint runner MUST be allowlisted under `gitops` (or another profile included by both product and
Infra targets). Live docs MUST NOT use obsolete lettered “wave” adopt labels for these paths.

#### Scenario: Pre-commit roots appear on the right profiles

- **WHEN** a contributor inspects allow entries for pre-commit configs
- **THEN** the product root is not on Infra’s effective allow
- **AND** the Infra root is not on the product-union effective allow (only on the infrastructure target)
- **AND** `scripts/run-helm-lint.sh` is available to both product and Infra targets via their profile unions
