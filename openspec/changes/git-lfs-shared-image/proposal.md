# Proposal

## Why

Products that use Git LFS (sql-to-arc) leave LFS hooks in `.git/hooks` while the shared Dev Container image has no
`git-lfs` binary. After an image rebuild that skips `postCreate`, checkout/rebase fail closed. Required Dev Container
tools belong at **image build** time; the prior “git-lfs not required on the shared happy path” rule must flip so
consumers inherit a pinned binary without on-demand apt.

## What Changes

- Pin **Git LFS** in `versions.env` (`GIT_LFS_VERSION`) and install the GitHub release binary in
  `.devcontainer/Dockerfile` (Compose build-arg), so `git-lfs` is on `PATH` before `postCreate`
- **Do not** run `git lfs install --system` in the shared image — filter/hook setup stays product-owned (`postCreate.d`
  / product scripts)
- Keep shared git hooks (`setup-git-hooks.sh` / `pre-push.d/50-quality`) independent of LFS
- Update Dev Container / sync pin-ownership docs: git-lfs is a **required** shared image install
- Add Renovate tracking for the new pin (same GitHub-release CLI pattern as gitleaks / actionlint)

## Capabilities

### New Capabilities

- (none)

### Modified Capabilities

- `shared-devcontainer-base`: Require pinned `git-lfs` on the shared image happy path; drop the MUST NOT require / MUST
  NOT install rules; keep MUST NOT run `git lfs install --system` at shared image build; update pin-ownership bucket
  wording from “eligible, not required” to required shared install
- `synced-consumer-paths`: Align pin-ownership / foundation-eligible wording so git-lfs is documented as a required
  shared image pin (not merely eligible)

## Impact

- `.devcontainer/Dockerfile`, `.devcontainer/docker-compose.yml`, `versions.env`
- `renovate.json` (regex manager for `GIT_LFS_VERSION`)
- `docs/devcontainer.md`, `docs/sync.md` (and brief cross-links if needed)
- OpenSpec main specs after archive: `shared-devcontainer-base`, `synced-consumer-paths`
- Product follow-up after sync (out of this change): drop on-demand apt for git-lfs where the binary is now in the image
  (sql-to-arc #393)
