# AGENTS.md

Guidance for agents working in this repository. This is Simon Redman's fork of OpenTTD,
developed as OpenTTD-Wargame. Conventions here are distilled from `sredman/poweredge-fan-control`
and the project's working agreements, adapted to the OpenTTD C++ base.

## You carry the correctness

There is no human code reviewer between a change here and the game running it. Verify rather than
believe: build it, run it, break the implementation under a passing test and watch it fail, and
read your own diff as a reviewer would before opening the pull request. Every pull request ends
with a **Verified** section listing the commands you actually ran and their results — not what you
expect someone else will run. Confirm the specific test names you expected appear in the output;
an absence of failures often means nothing ran, and an empty test run is a gate failure.

## The bar is mechanical

Fork CI is the enforceable bar, and a pull request merges only with every required check green at
the exact head being merged. Locally, the same bar is one command:

```sh
scripts/gate.sh <build-dir>            # builds openttd/openttd_test/regression, runs CTest with
                                       # discovery, executes the scenario fixture, fails on empty
                                       # or timed-out runs
```

CI additionally enforces: builds on Linux (GCC SDL2/dedicated, Clang), Windows (x86/x64),
Emscripten, and macOS; the regression suite; the doxygen warning checker; commit-message,
file-description, unused-string, and script-mode checkers; CodeQL and static analysis.

We inherit a large upstream base with thin test coverage. That debt licenses nothing new: every
gameplay increment lands with its own focused behavioral tests, and state it adds gets save/load
and determinism checks. Coverage by deletion is the standard — delete the behaviour and your tests
must fail; rename something unrelated and they must not. If a slice proves unexpectedly large,
propose a smaller runnable increment instead of expanding scope.

## Fork only, always

Agents may open pull requests, comments and labels **only** in `sredman/OpenTTD`. Agents are
never permitted to create an issue, pull request, comment, commit, tag, or branch — anything
outward-facing — on upstream `OpenTTD/OpenTTD` or any third-party repository. That is a boundary,
not a preference. Pulling upstream changes *into* the fork is fine; nothing ever flows out.

## Self-merge in this fork only

This repository has no human code reviewer: the engineer self-reviews against this file, fixes
what the review finds, merges, and confirms the merged state on `master`. Agents are authorized to
merge into `sredman/OpenTTD` default branches. That authorization lives in this fork and travels
nowhere else — any other repository, including upstream, is merged by a person or not at all.

Before the merge click, in this order: confirm the head SHA is the one you tested; confirm all
required checks passed at that head (an infrastructure-cancelled job is retried once and, if still
cancelled, recorded in the pull request rather than ignored); confirm the branch is conflict-free
against the merge target; read the full diff. After merging, find the merge on `master` and record
it. An open pull request is not finished work.

## Conventions

Commit titles follow OpenTTD's style (`Feature:`, `Fix:`, `Codechange:`, `Change:`, `Add:`,
`Remove:`, `Update:`) and end with the tracking ticket, e.g. `[AGEN-149]`. Pull-request bodies
carry: what the change does, why, a **Known limitations** section naming anything knowingly
deferred, and the Verified section. Work continues to arrive with `Assisted-By:` trailers; match
the history you are extending.

Comments describe the code as it is — never the task, ticket, or conversation that produced it.
Where fog, nation, or military semantics touch civilian systems, the civilian meaning is
protected: company accounts, transport ownership, and normal orders keep behaving.
