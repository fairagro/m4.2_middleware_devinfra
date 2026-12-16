# Proposal

## Why

AI-created issues always open with Markdown **Type** and **Triage** sections that duplicate the org Issue Type and
triage labels already visible in the GitHub UI. That noise pushes Problem / acceptance criteria / Links down and helps
neither humans nor agents.

## What Changes

- **BREAKING** (issue body contract): Drop leading `## Type` and `## Triage` from the canonical create-issue body
  template; bodies start at **Problem** (then Why not now? / Acceptance criteria / Links)
- Stop requiring agents to repeat type/severity/practicality/cost in the Markdown body (including
  `practicality: n/a (no defect path)` prose when the label is omitted)
- Keep org `--type` and allowlisted triage **labels** via `m42-ai issue-create` / `gh` unchanged
- Align skill prose + any synced docs/prompts that still show or require the old skeleton

## Capabilities

### New Capabilities

- (none)

### Modified Capabilities

- `create-issue`: Body template no longer MUST include type/triage blocks; practicality omission is label-only (no body
  triage line required)

## Impact

- `.agents/skills/create-issue/SKILL.md` (template + practicality guidance)
- Thin entrypoints / docs only if they embed the old body skeleton (`docs/create-issue.md`,
  `.cursor/commands/create-issue.md`, `.github/prompts/create-issue.prompt.md` — check and update if needed)
- Callers (`/review-fixer`, `/issue-fixer`) inherit via the skill; no separate OpenSpec unless they hard-code the old
  body
- After merge: Devinfra sync to product consumers
