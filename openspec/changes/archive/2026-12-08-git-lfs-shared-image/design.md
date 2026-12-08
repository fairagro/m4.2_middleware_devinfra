# Design

## Context

See proposal.md — Why. Today the shared Dockerfile omits `git-lfs`; specs and docs still say it is shared-eligible but
**not** a required image install. LFS products install via postCreate; bind-mounted hooks then fail after rebuilds that
skip postCreate. Fleet pin pattern: `versions.env` + Compose `ARG` + GitHub release binary on `/usr/local/bin`. Latest
upstream release at propose time: **v3.8.1** (`git-lfs/git-lfs`, asset `git-lfs-linux-amd64-v3.8.1.tar.gz`).

## Goals / Non-Goals

**Goals:**

- Pin and install `git-lfs` at image build so it is on `PATH` for every python-product consumer after rebuild
- Flip OpenSpec + docs from “eligible / MUST NOT require” to required shared install
- Track the pin with Renovate like other GitHub-release CLIs

**Non-Goals:**

- Running `git lfs install --system` (or rewriting product LFS hooks) in the shared image
- Changing `setup-git-hooks.sh` / shared `pre-push.d` LFS independence
- Extending `install-pinned-tool.sh` for host/CI (optional follow-up)
- Editing product repos in this change (sql-to-arc on-demand apt removal after sync)

## Decisions

1. **GitHub release binary, not apt** — Matches kubectl/Helm/gitleaks; exact pin + Renovate. Apt would drift from
   `versions.env` and fight the “one pin SoT” rule.
2. **`GIT_LFS_VERSION=v…` with `v` prefix** — Same style as `GITLEAKS_VERSION` / `TRIVY_VERSION`; strip `#v` in the
   tarball URL where the asset name embeds the tag.
3. **Binary only; no `--system`** — Fixes missing-binary failures without taking ownership of filter/smudge hooks that
   products already configure. Alternatives considered: system install at build (rejected — couples shared image to LFS
   repo config); leave apt in postCreate (rejected — fails the rebuild/skip-postCreate path).
4. **Dedicated ADDED requirement + MODIFIED toolchain/ownership text** — Same shape as actionlint/kubeconform pins;
   avoids burying the new MUST in docs-only language.
5. **Renovate regex on `versions.env`** — `git-lfs/git-lfs` + `github-releases`, fold into existing “GitHub release
   CLIs” / `versions.env CLI pins` groups.

## Risks / Trade-offs

- [Image size / tools for non-LFS products] → Accept small binary; same class as other shared CLIs.
- [Asset name / arch drift on future git-lfs releases] → Fail closed at build; Renovate PR will surface breakages.
- [Products still apt-install after sync] → Harmless redundancy until product follow-up removes it; document in PR /
  sql-to-arc #393.
- [MODIFIED ownership wording in synced-consumer-paths still mentions install-pinned-tool] → Keep scenario intent; do
  not expand helper surface in this change.

## Migration Plan

1. Land pin + Dockerfile + docs + Renovate in Devinfra; rebuild Dev Container locally to confirm `git-lfs version`.
2. Sync to python-product consumers; sql-to-arc can drop on-demand apt once the new image is in use.
3. Rollback: revert the pin/install commit and rebuild (hooks still need a binary somewhere — product apt remains the
   interim escape).

## Open Questions

- None for this MVP (host `install-pinned-tool.sh` support deferred).
