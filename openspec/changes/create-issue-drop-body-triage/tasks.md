# Tasks

## 1. Skill template and guidance

- [ ] 1.1 Update `.agents/skills/create-issue/SKILL.md` Issue body template: remove `## Type` and `## Triage`; keep
      Problem / Why not now? / Acceptance criteria / Links; verify the fenced example starts with Problem
- [ ] 1.2 Update practicality guidance so omitting the label no longer requires a body triage `n/a` line; verify the
      skill table and any other body-triage mentions match

## 2. Synced docs / entrypoints

- [ ] 2.1 Scan `docs/create-issue.md`, `.cursor/commands/create-issue.md`, `.github/prompts/create-issue.prompt.md` (and
      related references) for the old Type/Triage body skeleton; update or leave unchanged if labels-only; verify no
      stale “body must include Type/Triage” instructions remain

## 3. Verification

- [ ] 3.1 Run `openspec validate create-issue-drop-body-triage --strict` and fix any remaining planning issues
- [ ] 3.2 Grep the skill + create-issue docs for `## Type` / body `## Triage` / `practicality: n/a` body requirements;
      verify only intentional remaining mentions (e.g. docs heading “Triage labels”)

## Workflow follow-up

- Archive the change after the project’s review requirements are satisfied (last `go` on the OpenSpec path).
- Sync create-issue skill/docs to product consumers after merge.
