# Situational lessons

Read when a test is flaky or timing-dependent, a race is suspected, code is ported, a unit cannot be instantiated in a test, or edits are scripted.

## Events and timing
- Log the real event order (which handler runs first, which loop turn each event arrives in) before trusting a cause or flipping a state flag; deliver events in separate loop turns when the source does.
- Drive a feature through its real upstream chain (dispatcher, service), not the component's setters. Put identity choices (which owner, window, record) in a function tests can call with stand-ins, and keep one test through the real lookup path.
- Compare a new request with the last request you made, not with the state of an asynchronous system, which may lag.
- An object scheduled for destruction lingers until the event loop runs: check its own end state, not its absence from a list.
- Wait for the operation's own completion event: a fuzzy "value equals X" or a busy flag passes mid-change. Read "from zero" values synchronously after the trigger. A wait for on-demand output (redraw, flush) requests it. Give each wait helper a timing check on a negative case.
- After one timing flake, convert every fixed wait or fuzzy compare followed by a strict check in the suite at once.

## Races and rare failures
- Reproduce a flaky test under synthetic load until it fails reliably; measure the failure rate before the fix so the rate after compares.
- Widen the window rather than only adding load: many independent readers, a probe that sets the near-miss value, a runner that stops the process at random points (SIGSTOP/SIGCONT). Try several orderings before calling a race untestable. A crash that vanishes under a debugger shows with many instances under load and the core dumps read afterwards.

## Hard-to-test code
- Untestable glue: test the pieces on either side and name the gap; at most one source-level check, with its own mutant, for the one property that decides.
- Optional dependency: rerun the same tests with it removed.
- Real framework not loadable in the runner: drive real instances over their own interface (IPC, HTTP, CLI). Unix socket paths stay under about 108 bytes.
- Injected input that does nothing: check the target's state and where input is intercepted before debugging your code; route test input through the path real input takes.
- Ports: run the original in a harness for expected values; find inputs that tie or round on .5 before writing tests.
- Captured output: inspect one capture by eye first. Fits and tolerances get measured bounds at both ends. After a hot swap, confirm the new code runs before comparing.
- Release shared resources at each test's start too (runners may reorder tests); skip permission-based tests when running privileged.

## Design
- Models imitate the surrounding code more than rules: keep the repository language even where old code deviates.
- Derive an amount from what it acts on, not from a multiple of an unrelated unit.
- Before deleting a guard that survives its own mutation, build the uneven case it may exist for (one of several parts alone).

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
