# m4.2_middleware_devinfra

Shared source of truth for agent skills, quality tooling, Dev Container base, and reusable GitHub Actions used by:

- [m4.2_advanced_middleware_api](https://github.com/fairagro/m4.2_advanced_middleware_api)
- [m4.2_sql_to_arc](https://github.com/fairagro/m4.2_sql_to_arc)
- [m4.2_middleware_harvester](https://github.com/fairagro/m4.2_middleware_harvester)

Canonical shared files live **here**. Product repos consume them via sync PRs. Do **not** hand-edit synced paths in
consumers — land shared changes in this repo first. The allowlist is [`docs/synced-paths.yaml`](docs/synced-paths.yaml)
(AI review policy, Finder entries, fixer skills/commands, `scripts/ai/`, personal-token helpers,
`openspec/principles.global.md`, and other profile-based sync paths). Roadmap:
[epic #1](https://github.com/fairagro/m4.2_middleware_devinfra/issues/1).

## Agent skills

First-party shared skills (hand-maintained here; sync to products) include `/review-fixer`, `/create-issue`,
`/code-review`, `/issue-fixer`, and the **arctrl** usage reference under `.agents/skills/arctrl/`. They are **not**
`gh skill` pins.

### Vendor agent skills

Committed vendor skills live under `.agents/skills/{gh,docker,hadolint,uv}/`. **Do not hand-edit** those trees —
reinstall or update via `gh skill`, then commit the result.

Install (project scope; Cursor / Copilot share `.agents/skills/`):

```bash
gh skill install cli/cli gh --scope project --agent cursor -f
gh skill install Mindrally/skills docker --scope project --agent cursor -f
gh skill install rshade/agent-skills hadolint --scope project --agent cursor -f
gh skill install balintdecsi/skills uv --scope project --agent cursor -f
```

Update to newer upstream releases when intentional:

```bash
gh skill update
```

Markdownlint and Prettier already exclude those paths. The shared [`.pre-commit-config.yaml`](.pre-commit-config.yaml)
applies the same vendor excludes.

## Quality (pre-commit)

Shared commit-stage / pre-push skeleton and helpers — see [`docs/quality.md`](docs/quality.md). Includes syncable Python
quality fragments (`ruff.toml`, `mypy.ini`, `.pylintrc`). IDE, hooks, and GitHub CI must use those shared configs and
produce matching gate outcomes ([environment parity](docs/quality.md#environment-parity-ide-hooks-ci)). Needs `uv` (and,
for the markdownlint hook, Node/`npm`: Dev Container has them global; on a host clone run `npm install` once). Prefer
`uv run pre-commit …` so the tool need not be on `PATH`:

```bash
uv sync
npm install   # host clones; optional in Dev Container (global markdownlint/prettier)
./scripts/quality-check.sh          # commit-stage, non-mutating
./scripts/quality-fix.sh            # autofix hooks
uv run pre-commit install --hook-type pre-commit   # also run from Dev Container postCreate
./scripts/setup-git-hooks.sh        # dispatcher + pre-push.d/50-quality (also from postCreate / after clone)
```

Pre-push **git** hook (dispatcher + `pre-push.d/50-quality`: pre-commit pre-push stage) is installed by
`./scripts/setup-git-hooks.sh` — see [`docs/quality.md`](docs/quality.md). CST runner params (`CST_BAKE_TARGET`,
`CST_IMAGE_TAG`, `CST_CONFIG`) are documented there. Git LFS (`git-lfs`) is on the shared Dev Container image
(`GIT_LFS_VERSION`); products that use LFS still own filter/hook setup (e.g. sql-to-arc `postCreate.d` /
`pre-push.d/10-git-lfs`).

**OpenSpec split:** product `openspec/specs/` and `openspec/changes/` stay local. The shared principles base is
`openspec/principles.global.md`; each repo extends it with a local `openspec/principles.md` (do not weaken Supported
environment or Type Safety in the local file).

## Reusable CI

Shared workflows — code-quality, check, Docker build/release, Helm publish — call with
`uses: fairagro/m4.2_middleware_devinfra/.github/workflows/…@<ref>`. See [`docs/ci.md`](docs/ci.md) for inputs, refs,
caller snippets, and the build→check artifact contract. PyPI and ns-pages stay product-local.

## Personal tokens

Personal `GH_TOKEN` (see [path conventions](docs/conventions.md)):

- **Dev Container only:** `/commandhistory/tokens.env` (volume-backed). No host `~/.config/…` store.
- **Precedence:** non-empty store wins over process/host env; otherwise a non-empty process value is kept (e.g. host
  tokens via `remoteEnv` `${localEnv:GH_TOKEN}`). Default loads do **not** prompt. Interactive prompt only from
  `scripts/bin/gh` (TTY, still empty) or `source ./scripts/set-dev-tokens.sh` (force / override host by writing the
  store). Legacy `GITGUARDIAN_API_KEY` may still load from the store if present; fleet secret scan is **gitleaks** and
  does not prompt for GitGuardian.
- **Load path:** `scripts/bin/gh` and `scripts/bin/git` are first on `PATH` (`remoteEnv` uses literal
  `/workspace/…/scripts/bin`, not `${workspaceFolder}`) and source `scripts/dev-tokens.sh`. `git` is load-only (Cursor
  SCM polls must not steal the TTY); `gh` may prompt. No `~/.bashrc` patch. Tokens are **not** injected into agent
  process env — wrappers load them per invoke. The project `.venv` is activated via
  `remoteEnv.VIRTUAL_ENV=/workspace/.venv` (not only PATH).
- **Empty prompt** is not persisted (no skip marker); a later `gh` / `set-dev-tokens` may use host env or ask again.
- Do **not** put tokens in the git worktree.
- If agents report `GH_TOKEN` missing while the store is set, check `command -v gh` — `/usr/bin/gh` means PATH wrappers
  are missing (rebuild after sync of `remoteEnv.PATH`), not a bad store.

Quality / CST / `load-versions-env` / `m42-ai` also run on a **host** checkout; token helpers and `scripts/bin` wrappers
do not — on the host, keep using your own env (e.g. `~/.bashrc`) or `gh auth`. See
[Script environments](docs/quality.md#script-environments).

## Tool versions

Toolchain pins live in [`versions.env`](versions.env) (single source of truth). [`.python-version`](.python-version)
stays aligned with `PYTHON_VERSION` from that file. See [Dev Container](docs/devcontainer.md) for edit and rebuild
steps.

## Docs

- [Dev Container](docs/devcontainer.md) — open, rebuild, tools, auth, postCreate
- [Path conventions](docs/conventions.md) — tokens, volumes, package root
- [Quality / pre-commit](docs/quality.md) — commit-stage scripts, CST runner, git-hooks install (wired from postCreate)
- [Reusable CI](docs/ci.md) — `uses:` contract, Bake product-app images, check artifacts
- [Renovate](docs/renovate.md) — shared config/workflow, bot token, dry-run, Dependabot migration
- [Product sync](docs/sync.md) — allowlist push into API / sql-to-arc / harvester (`#13`)
- [AI review policy](docs/ai_review_policy.md) — Finder/Fixer policy (Copilot, Bugbot, `/review-fixer`)
- [Synced paths allowlist](docs/synced-paths.yaml) — sole SoT for synced paths (`profiles` / `targets` / `exclude` /
  `overlays`)
- [Surface quality bar (path map)](docs/surface-quality-bar.global.md) — synced default path→surface map; products
  extend via local `docs/surface-quality-bar.md`
- [Review-fixer](docs/review-fixer.md) — open-work triage + no auto-commit for `/review-fixer`
- [Create-issue](docs/create-issue.md) — org issue types, triage labels, sub-of vs linked for `/create-issue`
- [Code-review](docs/code-review.md) — first-party branch/PR review for `/code-review`
- [Issue-fixer](docs/issue-fixer.md) — triage → OpenSpec (Feature/Refactoring) or Task/Bug fast path → draft PR for
  `/issue-fixer`
- [Shared principles](openspec/principles.global.md) — synced foundation; extend via
  [`openspec/principles.md`](openspec/principles.md)

## Layout

| Path                                      | Role                                                                                |
| ----------------------------------------- | ----------------------------------------------------------------------------------- |
| `.vscode/settings.json`                   | Shared IDE baseline (interpreter, Ruff, pytest, Prettier)                           |
| `docs/`                                   | Feature documentation (grows over time)                                             |
| `docs/ai_review_policy.md`                | Canonical AI review (Finder/Fixer) policy                                           |
| `docs/synced-paths.yaml`                  | Sole sync path SoT (`profiles` / `targets` / `exclude` / `overlays`)                |
| `docs/sync.md`                            | Product-repo sync workflow, dry-run/skip, shared bot token                          |
| `docs/surface-quality-bar.global.md`      | Synced default path→surface map (products: local `surface-quality-bar.md`)          |
| `docs/review-fixer.md`                    | Thin index for `/review-fixer`                                                      |
| `docs/create-issue.md`                    | Org issue types + triage labels + relation for `/create-issue`                      |
| `docs/code-review.md`                     | Thin index for `/code-review`                                                       |
| `docs/issue-fixer.md`                     | Thin index for `/issue-fixer`                                                       |
| `docs/quality.md`                         | Pre-commit skeleton, quality scripts, CST params, Python config fragments           |
| `docs/ci.md`                              | Reusable CI workflows (`uses:` contract: quality, check, build, release, Helm)      |
| `docs/renovate.md`                        | Shared Renovate config/workflow, token, dry-run, Dependabot migration               |
| `renovate.json`                           | Shared Renovate config (sync to products)                                           |
| `.github/workflows/renovate.yml`          | Per-repo self-hosted Renovate job (`DEVINFRA_BOT_TOKEN`)                            |
| `.github/workflows/sync-products.yml`     | Devinfra-only: opens sync PRs into products (`DEVINFRA_BOT_TOKEN`; not synced)      |
| `scripts/sync-products.py`                | Sync driver (Devinfra-only; not on sync allowlist)                                  |
| `docker/Dockerfile.product-app.base`      | Shared product-app image base (Bake export stage; sync to products)                 |
| `docker/examples/`                        | Example last-stage + `docker-bake.hcl` stubs (A4; not Devinfra CST)                 |
| `scripts/quality-check.sh`                | Commit-stage quality check                                                          |
| `scripts/quality-fix.sh`                  | Commit-stage autofix hooks                                                          |
| `scripts/run-container-structure-test.sh` | Templated Docker + container-structure-test runner                                  |
| `scripts/setup-git-hooks.sh`              | Install dispatcher + `pre-push.d/50-quality` from `scripts/git-hooks/`              |
| `scripts/git-hooks/`                      | Dispatcher + quality fragment (pre-commit pre-push stage)                           |
| `.pre-commit-config.yaml`                 | Shared pre-commit skeleton (commit + pre-push stages)                               |
| `.bandit`                                 | Bandit config for `middleware/` consumers                                           |
| `scripts/ai/`                             | `m42-ai` CLI (Devinfra: workspace member; consumers: `uv run --project scripts/ai`) |
| `openspec/principles.global.md`           | Shared principles base (synced; do not diverge in consumers)                        |
| `openspec/principles.md`                  | Repo-local principles extension (points at `.global`)                               |
| `.agents/skills/review-fixer/`            | Shared `/review-fixer` Fixer skill                                                  |
| `.agents/skills/create-issue/`            | Shared `/create-issue` creator skill                                                |
| `.agents/skills/code-review/`             | Shared `/code-review` first-party review skill                                      |
| `.agents/skills/issue-fixer/`             | Shared `/issue-fixer` Fixer skill                                                   |
| `.agents/skills/arctrl/`                  | Shared arctrl ≥ 3.2.1 usage reference (first-party; not a vendor pin)               |
| `.agents/skills/gh/`                      | Vendor `gh` skill (committed; do not hand-edit)                                     |
| `.agents/skills/docker/`                  | Vendor Docker skill (committed; do not hand-edit)                                   |
| `.agents/skills/hadolint/`                | Vendor hadolint skill (committed; do not hand-edit)                                 |
| `.agents/skills/uv/`                      | Vendor `uv` skill (committed; do not hand-edit)                                     |
| `.cursor/commands/review-fixer.md`        | Cursor slash command for review-fixer                                               |
| `.cursor/commands/create-issue.md`        | Cursor slash command for create-issue                                               |
| `.cursor/commands/code-review.md`         | Cursor slash command for code-review                                                |
| `.cursor/commands/issue-fixer.md`         | Cursor slash command for issue-fixer                                                |
| `.github/prompts/`                        | Copilot prompts (review-fixer, create-issue, code-review, issue-fixer)              |
| `.cursor/`                                | Shared Cursor config (incl. `BUGBOT.md`)                                            |
| `.github/`                                | Shared workflows / prompts (incl. `copilot-instructions.md`)                        |
| `scripts/dev-tokens.sh`                   | Personal token load (prompt only via `gh` / `set-dev-tokens`)                       |
| `scripts/bin/`                            | `gh` / `git` PATH wrappers                                                          |
| `scripts/`                                | Shared scripts                                                                      |
| `.devcontainer/`                          | Dev Container definition                                                            |
| `versions.env`                            | Toolchain version pins                                                              |
