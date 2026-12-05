# Result review — A-013 `ag: migrate to latest agentflow`

## Observed limits

- Bash/shell was disabled in the review session. The reviewer could not run `git diff`, `git show`, or hashing commands, so it did not independently verify the three SHA-256 values or the base-versus-worktree byte comparison.
- The reviewer used direct reads of the working tree and installed Agentflow skill assets and references.

## Outcome

| Required outcome | Result |
|---|---|
| Migrate schema 13 to schema 14 | PASS |
| Add missing `switches.save-evidence: off` | PASS |
| Preserve valid existing choices | PASS |
| Set `next_update_date` to `2026-12-07` | PASS, subject to confirming the UTC lookup date |
| Add both required root `AGENTS.md` adoption directives | PASS |
| Capture the owner request in Ask A-013 | PASS |

## Findings

### C-1 — Refresh STATUS before closeout

`.agentflow/devlog.md` still reported schema 13 and no active work. Refresh Current and Proven for A-013 and schema 14 before closing the round.

### C-2 — Save the round record and changed keys

Because `switches.omit-run` is `off`, save a RUN event for the substantial migration milestone. Report the changed keys once in the saved result.

### C-3 — Disclose the stale Claude Code plugin installation

The resolved Agentflow skill at `C:\Users\kirinlin\.agents\skills\agentflow` is version 9.1.18. A separate Claude Code plugin copy remains at version 9.1.14. Both bundled templates use schema 14, so this does not affect the project configuration migration. Updating the plugin copy requires separate owner approval.

### N-1 — Switch ordering needs no change

`save-evidence` follows `saving-mode`. The ascending-order requirement applies to the bundled template, while live migration must preserve existing key order. Appending the new key is conformant.

### N-2 — Preserve the existing model mapping

The pre-existing `model-family.claude.cheap` value is not part of this migration. Preserving it is the minimal conformant action.

### N-3 — Retain the review brief

The review brief is a needed work draft. Agentflow requires retaining needed drafts even when `save-evidence` is `off`.

### N-4 — No CHANGELOG entry is required

The change affects Agentflow project infrastructure rather than the writing skill product. Omitting a CHANGELOG entry is consistent with the repository rules and the prior Agentflow migration round.

## Verification gaps and checks

- Confirm that the release lookup ran on UTC 2026-12-05. If it did, `next_update_date: 2026-12-07` is correct.
- Inspect the configuration diff and confirm that only `schema-version`, `save-evidence`, and `next_update_date` changed.
- Search tracked Markdown for duplicate Agentflow activation directives.
- Compare every installed Agentflow skill version and bundled schema. The reviewer observed schema 14 in both the 9.1.18 and 9.1.14 copies.

## Verdict

PASS. Outcome, intent, minimality, and conformance hold for the migration. No rework of `.agentflow/ag.json` or `AGENTS.md` is required. Complete C-1 and C-2 before closeout, and disclose C-3 as a separate approval-bound follow-up.

Risk: low. The persisted behavior changes are one schema stamp, one default-valued switch, one scheduling date, and two adoption directives. All are Git-reversible. Material uncertainties are the reviewer's inability to execute a diff or hash check, the UTC date boundary, and whether the owner wants the separate Claude Code plugin copy updated.
