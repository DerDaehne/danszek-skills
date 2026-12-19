---
name: danszek-testing
description: Test design and flaky-test triage — tests that build their own premises, fixtures that expose axis and rounding errors, expected values independent of the code under test, results read from a channel only the runner writes, mutation self-checks before review, flaky and CI-only failures traced to their cause, and divergence between build paths and environments. Use when writing or changing tests, when a test is flaky or fails only in CI or on one platform, when proving a fix or a performance claim, and when a check stays green where it should fail.
license: CC-BY-4.0
---

# Tests as evidence

A test is evidence only if it fails when the behaviour it names breaks, and only in the environment it claims to cover. Test names, test data and commit types are in `danszek-code-style`; the reviewer's mutation method is in `danszek-review` (its `references/mutation-probes.md`). Read [references/timing-and-races.md](references/timing-and-races.md) when a test waits on events, timers or other processes, a race is suspected, or a unit cannot be created in a test.

## Premises
- **Assert the premises first:** the state before the change, and every environment value the claim rests on (locale, time zone, clock, font, screen size, installed modules). One test failed only on another distribution, at an unrelated later check, because its premise had held by sub-pixel luck with one font version.
- **A premise "X is absent" is built by the test itself** (a deliberately unloadable source, an empty search path), never left to the environment. A new build dependency put a real module on one build path's default import path, and two tests that assumed it absent broke after merge.
- **A negative claim ("never X", "the warning is gone") needs a planted marker or a count of what was really sent** (messages on the bus, requests at a local server). Silence may only mean the probe never fired.

## Fixtures and inputs
- **Odd-sized, asymmetric fixtures** (7 × 3, not 4 × 4; three items, not two): square and even fixtures hide axis swaps and rounding errors. Add degenerate ones for public helpers: 1 × 1, smaller than the helper's own grid, empty, transparent.
- **Two of a kind at once:** a rule written for one item (one hideable entry, one player, one window) often fails for the second.
- **Inputs that tie:** for ported or rounding code, find the inputs that round on .5 or tie before writing expectations.

## Expected values
- **Never through the code's own transform:** both agree while both are wrong. Take expected values from an independent result.
- **"Same as the reference" is computed with the reference's own arithmetic,** read in its source (integer division, truncation, the precision it compares at): a 1 px placement error came from rounding where the reference truncates. Mutate the raw comparison too; if real data fails it, the specification must state the precision.
- **Copy every documented example verbatim into a test.** A documented code example did not work, and only a reviewer who ran it noticed.

## Tests that stay green on a broken change
Look for these shapes in every new or changed test, your own included:
- compares a value with the very constant the code reads (`angle == config.angle`): a wrong constant passes; check the produced result (where parts end up, their colour, the serialized output);
- hands the looked-up object in directly instead of going through the real lookup: a regression that broke the lookup for every caller passed every test;
- a fixture that already carries the field the code should pass on: a broken pass-through stays green; derive the value from what the fixture really holds (its id), and probe every place a new property is passed on;
- identity matching where both sides can be null or missing: "not found" turns into "found the first empty slot", and a comparison with an enum name that does not resolve is undefined on both sides (one `!== undefined` probe settles it); comparing a framework's own handle with your object is a similar trap, and a ten-line probe against the real framework settles it;
- the suite switches motion, timers or network off by default, and a test whose name says "while", "during" or "after" then passes without the thing it names happening;
- a guard that every test sidesteps by waiting for readiness first needs its own test that calls early;
- a code comment's specific claim ("waits for X") untested: probe each such claim, not only the feature; one test for a hidden wait passed on the old code because it checked the wrong moment;
- reads a side effect that holds either way instead of the thing claimed ("X shows over Y" must read X itself);
- ends a call in `|| true`, or checks output but not the exit status: assert the exact status;
- compares UI nodes or framework objects instead of primitives (text, booleans, ids, counts): a failing `expect(element)` printed the whole component graph, 1.4 GB of memory in 5 s. Guard the assertion function at the type level (nodes allow only "is defined") with a check file of expected compile errors.

## Sequences and directions
- **"Both ways", "and back", "open and close":** prove each direction alone, with a mutant that breaks only one. Suites usually cover one direction and one axis.
- **Feedback loops:** when a measurement writes to what an observer watches (a size, a scroll position), prove stability by counting writes over time at fractional inputs (a zoom of 1.25, half-pixel sizes), not by one end result. A resize observer and its own write fed each other only at fractional zoom.
- **Throttles and debounces:** test a change right after the trailing edge, a branch "N changes in one interval" never reaches. A "once per key" guard needs a key that first succeeds and then fails.
- A test that searches for a boundary (a width, a count, a time) has a hard limit in its loop and a named failure; an endless loop costs the whole file to the runner's timeout.
- A test that may fail before its own cleanup gathers its results, cleans up, then asserts.

## Results and logs
- **Read results from a channel only the runner writes** (its exit status, its own report file), never a log other processes share: a helper daemon glued its prefix onto the result line and turned a pass into "no result".
- Loops and stress runs count positive pass lines, never only the absence of "FAIL". A run without a totals line is a crash until shown otherwise; a test count far below the suite size is a partial run.
- **A filter that turns warnings into failures covers only the classes it names.** After adding a code path, grep the full log for any warning: one new path spammed the log while every test stayed green.

## Wiring and glue
- A source-level check that matches a wiring line by its prefix let a data-losing mutant through. Move the decision into a pure function that the host and the test both call; keep at most one source check, with its own mutant, for what then remains.

## Proving a change
- **Mutation self-check before review:** break the invariant each new test names and confirm it fails. Run the classes reviewers found most: one direction or one axis alone, each guard, the condition a fix adds (dropped, inverted, set to its neighbouring state), each call site, each layer a flag passes through. In one long project most review findings were test gaps the author could have caught this way.
- **After hoisting or sharing a helper, A/B the unchanged old caller's performance:** interleaving layout reads and writes after a hoist dropped the frame rate of a caller the diff never touched.
- **Measurements:** interleave base and branch runs on a quiet machine, record the load per set, report median and p95, memory as RSS. "Same as main or a regression?" is settled by the identical timed input on the main build in the same harness, not by reasoning. Before trusting a small idle difference, find out what wakes the process.
- **Before trusting a probe or stress tool, run it once on a known-good and once on a known-bad case.**

## Flaky and CI-only failures
1. **Read the failing run's own log with timestamps and its artifacts** (snapshots, traces, server logs) before reproducing locally: an id of 1 in a long suite once exposed id reuse that no local timing reproduced.
2. **A first CI-only failure is a lead, not noise:** slow runners are where races show. A file-watch test that failed only in CI exposed a real race.
3. **Reproduce under load until it fails reliably,** and measure the failure rate before the fix so the rate after compares. Pinning the test and a few busy loops to the same two cores slows it far more than low-priority load on all cores.
4. **Run a known-bad mutant through the stress probe** before trusting its green.
5. **Bind the wait to the event it really waits for,** never to more time, and fix the pattern suite-wide. An asynchronous call a test fires is awaited or its reply discarded before the test ends; otherwise, on a slow runner, the reply lands in the next test's handler. Prove such a fix with an artificial delay in the other end and about 20 runs under load.
6. **No retries:** fix flakiness in the code. Schedule a periodic stress run (shuffled order, repeats, throttled CPU) that reports where someone reads it, without blocking the main branch.

## Environment divergence
- **Every build or CI path is its own environment** (a hermetic build, a distribution's packaging, a container): what one puts on a default import or library path, another may not. A change to packaging or the build (a new build dependency, a new check step) is proven on every affected path, in that path's own environment (a VM or container of the target system), before review: two divergences otherwise surfaced only after merge.
- Tests run by hand start from a clean environment: an empty environment plus the project's paths, private instances of the services they need, no user configuration. One hand-run test loaded the desktop's real module and read its live message bus.
- After a system update, a running service may be older than the binary on the PATH: read the running process's executable before blaming a version.
- A package rebuilt against a moving dependency, and a CI step that cannot run before a release: `danszek-orchestration` (its `references/ci-and-delivery.md`).
