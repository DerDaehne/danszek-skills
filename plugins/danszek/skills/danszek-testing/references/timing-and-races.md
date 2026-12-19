# Timing, races and hard-to-test code

Read when a test waits on events, timers or other processes, a race is suspected, or a unit cannot be created in a test.

## Events and timing
- Log the real event order (which handler runs first, which loop turn each event arrives in) before trusting a cause or flipping a state flag; deliver events in separate loop turns when the source does.
- Drive a feature through its real upstream chain (dispatcher, service), not the component's setters. Put identity choices (which owner, window, record) in a function tests can call with stand-ins, and keep one test through the real lookup path.
- Compare a new request with the last request you made, not with the state of an asynchronous system, which may lag.
- An object scheduled for destruction lingers until the event loop runs: check its own end state, not its absence from a list.
- Wait for the operation's own completion event: a fuzzy "value equals X" or a busy flag passes mid-change, and a value that follows another one a loop turn later needs its own wait. Read "from zero" values synchronously after the trigger. A wait for on-demand output (redraw, flush) requests it. Give each wait helper a timing check on a negative case.
- A "nothing happens while at rest" check waits for the state the last asynchronous event sets (activation, exposure after a window is created), not for one quiet frame.
- A test that shortens a timeout and then looks from outside can miss the state on a slow runner: record state changes inside as they happen, and run the check once with a throttled CPU.
- After one timing flake, convert every fixed wait or fuzzy compare followed by a strict check in the suite at once.

## Races and rare failures
- Reproduce a flaky test under synthetic load until it fails reliably; measure the failure rate before the fix so the rate after compares.
- Widen the window rather than only adding load: many independent readers, a probe that sets the near-miss value, a runner that stops the process at random points (SIGSTOP/SIGCONT), an input much larger than the author's. Try several orderings before calling a race untestable. A crash that vanishes under a debugger shows with many instances under load and the core dumps read afterwards.
- A race is proven by a small test that fails on the unchanged code, not by reasoning about event order.
- When a fix replaces a synchronous side effect with an asynchronous one (a commit instead of a direct destroy), re-check every actor that was ordered behind it, and repeat the case many times with a small artificial delay on the new path.
- An asynchronous check started on a user's choice (a file read, a decode, a measurement) re-checks at every step that the choice is still current; test it by changing the choice right after the check starts.

## Hard-to-test code
- Untestable glue: test the pieces on either side and name the gap; at most one source-level check, with its own mutant, for the one property that decides.
- Optional dependency: rerun the same tests with it removed.
- Real framework not loadable in the runner: drive real instances over their own interface (IPC, HTTP, CLI). Unix socket paths stay under about 108 bytes.
- Injected input that does nothing: check the target's state and where input is intercepted before debugging your code; route test input through the path real input takes.
- Synthetic input devices: keep one virtual device connected for the whole run (a device per command changes what the system thinks is attached and leaves stale hover state), and trigger a known built-in action first to tell a broken device from broken code.
- Ports: run the original in a harness for expected values.
- Captured output: inspect one capture by eye first. Fits and tolerances get measured bounds at both ends. After a hot swap, confirm the new code runs before comparing.
- Pixel and motion probes: sample the drawn ink, not the item's box; fit a whole motion curve with a start-lag tolerance instead of single frames; a screenshot cannot catch a motion shorter than its own latency.
- Release shared resources at each test's start too (runners may reorder tests); skip permission-based tests when running privileged.
