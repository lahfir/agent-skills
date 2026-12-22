---
name: fix-flakes
description: Reproduces, fixes and verifies flaky tests in any language or test runner. Use when a test fails intermittently, passes on retry, fails only in CI, or depends on test order, timing or load, or when asked to check that a flaky test fix really works.
---

# Fix flakes

A flaky test passing proves almost nothing. Find a condition that makes it fail on demand, fix the cause, then show that the same condition no longer breaks it.

## 1. Pin down the failure

- Get the exact test ID and the original error message from CI or the report. If there is none, the first failure you trigger becomes the reference.
- Run the test once and confirm in the output that it ran. A skip, zero matched tests or a cached result is not a pass.
- Only failures with the original error count. A different error is a different problem.

If it fails every time, in every condition below, it is broken, not flaky. Debug it normally.

## 2. Find the trigger

Try these in order and stop at the first that works. Change one thing at a time.

1. **Twice in one process.** Leftover state from the first run often breaks the second. Rerunning the command does not test this. Try the test alone, then its whole file. Use the runner's repeat option, such as `go test -count=2`, or a scratch script or copy that runs it twice in the same process.
2. **Alone, then with its whole file.** If it fails only with others, an earlier test pollutes it. If it fails only alone, it relies on another test's setup.
3. **Different order.** Shuffle with a fixed seed and record it. When an order fails, halve the list of earlier tests until the smallest failing set is left.
4. **Environment.** Timezone, locale, date, missing variables, and a clean temp or home directory.
5. **Contention.** Several copies at once, then CPU load, then fewer or more workers. Use the race detector if there is one.
6. **Delay.** For a suspected race, slow down one side temporarily.

**Confirm it.** Alternate runs with and without the trigger, at least 6 of each. A real trigger fails clearly more often than the control. If an earlier test itself failed, that run does not count.

**No trigger?** Repeat the plain test to measure its failure rate. If it never fails, say you could not reproduce it. Any fix is then a hypothesis, so label it as one.

## 3. Fix the cause

Name the shared state, race or assumption in one sentence before editing. Then fix it where it lives, which may be product code.

These hide a flake and are not fixes: retries, skips, sleeps, longer timeouts, looser assertions, and forcing a test order.

## 4. Prove it

1. **The old code still fails.** (If only test files changed, use the original test here.) Put the final version of the test on the unfixed code, in a separate worktree, and run it under the trigger. It must fail with the original error. If it passes, the production change is unproven. Check that the worktree imports its own code: editable installs and linked packages often point back to your checkout.
2. **The new code passes** under the same trigger, enough times in a row:

   | Failure rate under the trigger | Clean runs needed (95% confidence) |
   | --- | --- |
   | 50% or more | 5 |
   | 20% | 14 |
   | 5% | 59 |
   | 1% | 299 |

   For other rates use 3 divided by the rate. One failure means it is not fixed.
3. **The rest of the file or suite passes** in its normal order.

If only test files changed, these runs cannot separate a repair from a weaker test. Explain why the test was wrong and how it still catches the bug it was written for.

## 5. Report

```text
Test:     <id>
Trigger:  <command>, failed <x>/<n> with it and <y>/<n> without
Cause:    <one sentence>
Fix:      <what changed>
Old code: failed <x>/<n> with the original error
New code: passed <n>/<n> under the trigger
Verdict:  fixed | not fixed | inconclusive, because <reason>
```

Say "inconclusive" when a step could not be done. Never round it up to "fixed".
