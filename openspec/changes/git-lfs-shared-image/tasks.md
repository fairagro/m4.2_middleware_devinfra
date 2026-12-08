# Tasks

## 1. Pin and image install

- [x] 1.1 Add `GIT_LFS_VERSION=v3.8.1` (or current latest) to `versions.env` and wire `ARG` + Compose build-arg in
      `.devcontainer/Dockerfile` / `docker-compose.yml`; verify the pin appears in both files
- [x] 1.2 Install the `git-lfs/git-lfs` linux-amd64 release tarball onto `/usr/local/bin` in the Dockerfile **without**
      `git lfs install --system`; verify the RUN layer extracts `git-lfs` only
- [x] 1.3 Add a Renovate `custom.regex` manager for `GIT_LFS_VERSION` (`git-lfs/git-lfs`, github-releases) consistent
      with other CLI pins; verify `renovate.json` matchStrings cover the pin

## 2. Docs

- [x] 2.1 Update `docs/devcontainer.md` (and `docs/sync.md` pin buckets) so git-lfs is a **required** shared image
      install, not “eligible / not required”; verify wording matches the ADDED/MODIFIED specs
- [x] 2.2 Adjust README / quality one-liners that still say products must install git-lfs solely because the shared
      image lacks it (keep product hook/`postCreate.d` guidance); verify no stale “not on shared image” claims remain

## 3. Verification

- [x] 3.1 Rebuild or otherwise confirm the Dockerfile install URL resolves for the pinned tag (e.g. `curl -fsI` on the
      asset URL); verify HTTP 200
- [x] 3.2 Run `openspec validate git-lfs-shared-image --strict` and fix any remaining planning issues

## Workflow follow-up

- Archive the change after the project’s review requirements are satisfied (last `go` on the OpenSpec path).
- Sync to python-product consumers; sql-to-arc can drop on-demand apt once the rebuilt image is in use (#393).
