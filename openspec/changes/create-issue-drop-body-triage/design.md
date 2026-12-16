# Design

## Context

See proposal.md — Why. Spec `create-issue` currently requires type + triage in the Markdown body; the skill template and
practicality table encode the same. Org Issue Type + labels already surface that data in GitHub.

## Goals / Non-Goals

**Goals:**

- Single body contract: Problem → Why not now? → Acceptance criteria → Links
- Labels/`--type` remain the SoT for classification
- Skill + any skeleton docs stay coherent

**Non-Goals:**

- Migrating or rewriting existing open issues that still have Type/Triage headers
- Changing triage label allowlist, defaults, or `m42-ai issue-create` CLI flags
- Retyping #448 on GitHub (opsx confirmed while keeping Task)

## Decisions

1. **Labels only for triage** — Drop body Type/Triage entirely rather than making them optional; optional headers would
   keep duplicate noise. Alternative: keep Triage for `n/a` practicality only — rejected (still duplicates omit
   semantics).
2. **Practicality omit = no body line** — Agent chat output still notes when practicality was omitted; issue body does
   not.
3. **Thin entrypoints** — Cursor command / Copilot prompt currently do not embed the body skeleton; update
   `docs/create-issue.md` only if it shows the old template (today it documents labels, not the body skeleton).

## Risks / Trade-offs

- [Readers who only open the body miss severity] → Mitigated by GitHub Issue Type + label UI; agent output still returns
  type/labels.
- [Stale agent memory / forks keep old template] → Sync skill; consumers must not fork create-issue.

## Migration Plan

1. Land skill + spec delta; sync to consumers.
2. No backfill of existing issues.
