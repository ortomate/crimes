# Rollup triage: 2026-12-01

**Triages:** the 2026-12-01 import, 21 `fp` verdicts recorded after
2026-08-21. The import itself quotes other repositories' paths and notes,
so it stays on the machine that made it (`~/.crimes/rollup-imports/`).

## What came in

| Entries | What they are |
| --- | --- |
| 20 | Repeats: the 2026-11-12 triage re-pinned verdicts that still fire on 0.32.0, and each re-pin is a fresh rollup entry |
| 1 | New: `duplicated_policy/disagreeing_variants`, recorded against 0.29.0 |

The repeats carry no new information. Each was already counted in
[the 2026-11-12 triage](./2026-11-12-rollup-triage.md), where it is listed
as still open. Before this import, the importer could not tell a repeat
from new feedback, so 20 restatements looked like a batch of 20 complaints. It now
marks an entry whose repository and fingerprint (claim suffix stripped)
an earlier import already held, and counts the repeats in the header.

The new entry is the open item that triage already names: a status
field switched on by unrelated discriminated unions (a parse result, a
save status, chart node types), reported as one policy with drifted
values. That makes two `duplicated_policy` reports of the pattern, from
two repositories.

## Changes

- `scripts/import-rollup.mjs` writes to `~/.crimes/rollup-imports/<date>.md`
  instead of `docs/dogfooding/`, and marks repeats.
- No detector change. The shared-field-name case stays open.
