---
name: danszek-code-style
description: Code style for agent-written code that humans must understand by reading — readable code over comments, shallow nesting and short functions, one repository language, lean but not dense, tests named as behaviour with safe test data, honest commits, errors with a way out, privacy-safe public repositories. Use before writing, refactoring or reviewing code or tests.
license: CC-BY-4.0
---

# Code style

## Code
- **Intent in code, not comments:** names, small functions, explicit types, plain control flow; several plain lines beat one dense line.
- **Nesting ≤ 2** per function: `while { if { } }` is the limit (3 only with a stated reason); use guard clauses, early returns, extracted functions.
- **Functions ≤ ~40 lines**, split into named steps; enforce both limits with a linter where one exists.
- **Lean:** no unrequested features, options, abstractions or defensive branches; guard only what the real concurrency model allows. A fix changes only what it needs, keeping public names, signatures and error types; report other findings.
- **Derive, don't store** facts the data already holds (no marker files, name suffixes, extra columns).
- **One language** (the repository's) everywhere; user-facing text follows the product language.

## Comments
- Only what code cannot say: a non-obvious why, a workaround's cause, a security or concurrency invariant, a simplification's limit. One line. Never restate code, narrate changes or cite tickets in any form ("ticket 123", "report 123", not only `#123`: scans catch one form).
- Doc comments only for non-obvious contracts (units, side effects, errors, invariants): **one sentence**, updated with the contract.

## Errors
- Stable code + one-line message + concrete way out: `CONFIG_UNREADABLE: cannot read app.toml: permission denied; fix the file mode or pass --config PATH`.
- Each cause (input, I/O, memory, caller) gets its own code and a way out true for every path reaching it. Nothing secret.

## Tests
- Names are behaviour sentences (`test_expired_token_is_rejected`); assert everything the name claims.
- Data: example.com, 192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24, 2001:db8::/32, even when a ticket quotes real values.
- Test every behaviour you add or change, error paths and the program's exit status and stderr included.
- Bug fix: a failing test first, one per trigger. Existing tests are specification: change one only with a reason in the commit.
- Every new test must fail on a mutant of its invariant: break the code, run, restore. Trap: expected values captured before the data exists.
- Clean up in `finally`; reset shared state per test; stub service starts; test handler return values.
- Premises, fixtures, expected values, assertions that stay green on a broken change, timing, flaky and CI-only failures: `danszek-testing`.
- Ports or parallel implementations, input limits, design traps, scripted edits: read `references/situational.md`.

## Commits and reports
- One logical change per commit; honest types (`test:` tests only, `fix:`/`feat:` code); ticket reference only at the end of the subject.
- Report commands and output verbatim: no trimming, "...", placeholders or unchecked claims.

## Hygiene
- Dependencies: standard library → platform → package, each justified. Format only changed hunks.
- Scripted edits: anchor on text, replace literally, check the diff. Lint changed files directly; trust the exit status.
- Public repositories: no personal names, e-mails, paths, hostnames, credentials or internal references, commit metadata included.

## Before reporting
Tests green; each new test killed its mutant; nesting ≤ 2, functions ≤ 40 lines; every comment, error path and test value checked against these rules.
