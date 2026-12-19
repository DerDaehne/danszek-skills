# Situational lessons

Read when code is ported or exists twice, input has limits, a type gains a member, or edits are scripted. Timing, races, flaky tests and units a test cannot create are in `danszek-testing`.

## Design
- Models imitate the surrounding code more than rules: keep the repository language even where old code deviates.
- Derive an amount from what it acts on, not from a multiple of an unrelated unit.
- Before deleting a guard that survives its own mutation, build the uneven case it may exist for (one of several parts alone).
- Before adding a member to a base type, search its subtypes for the name: a subtype's same-named member silently overrode the base one.

## Input and parity
- Classify input before checking limits: lines the format ignores (blank, comments) are skipped before any capacity or length check, or a trailing comment reports "too many entries".
- A validation check is no wider than the conversion behind it: a digit test that accepts non-ASCII digits in front of an ASCII-only parser turns a coded error into a crash.
- Two implementations of one behaviour (a port, bindings, a CLI beside its library): run both on the same inputs, line endings and character classes included, and diff before claiming they match.

## Scripted edits
- Edit code containing regexes or `$` with an exact-replacement tool; substitute literally (`replace` may interpret `$&`).
- Conflict resolution by script: check the called tools exist, inspect each hunk, grep for markers afterwards.
- Code inside a macro or escape layer (packaging spec, template, CI file): check the expansion with that tool's own expander; prefer forms without backslashes.
- Match the structured field you mean, not the raw text: a regex over a whole JSON event also fires on a description that mentions the command.
- Run a formatter only on changed hunks, or read its diff.
