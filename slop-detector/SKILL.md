---
name: slop-detector
description: Find and clean up "AI slop" in a codebase — code that looks professional and passes review but adds cost without adding value, or looks defensive while protecting nothing. Use this skill whenever the user wants to review code for slop, audit a file or pull request for low-value AI-generated patterns, check whether code is over-engineered, find swallowed errors or happy-path assumptions, evaluate test quality, or clean up a codebase after heavy AI use — even if they don't say the word "slop" and just ask to "review this for quality" or "check if this code is doing anything useful."
---

# Slop Detector

## What this skill is for

AI doesn't usually write *broken* code. It writes **plausible** code — code that looks
right, compiles, passes review, and is hard to question precisely because it looks
competent. The danger isn't a loud bug; it's the quiet absence of thought, dressed up
as work.

This skill helps you find that — "slop" — and clean it up safely. Slop is not "bad code."
Slop is **code where nobody made a decision**: a pattern copied because it looked smart,
a guard added "just in case," a test written because it was easy to generate. It costs
more than it looks (review time, CI time, maintenance, false confidence) while adding
nothing.

The goal is not to remove AI from coding. The goal is to keep a human decision behind
every line.

## Two questions that catch most slop

Apply these to any suspicious code. They are the core of the whole skill:

1. **"What breaks if I remove this?"** — If the answer is "nothing," it's slop. This
   catches *redundant* code: ceremony, cargo-culted patterns, defensive constructs guarding
   against a problem that can't occur here.

2. **"What exactly does this protect against — and what happens when it triggers?"** — If
   there's no clear answer, the protection is fake. This catches *deceptive* code: error
   handling that hides the truth, guards that never run, assumptions dressed as safety.

When you report findings, tie each one back to whichever question exposed it. It teaches
the user the detector, not just the fix.

## Workflow

Follow these steps in order. **Do not edit code until the user approves.** The whole point
of slop is that it looks fine — so a human must confirm each removal is actually safe in
their context, which you cannot fully see.

### Step 1 — Scan
Read the target (file, diff, PR, or directory). For each candidate, identify:
- which **category** it falls into (see below),
- which **detector question** exposes it,
- *why* it's slop **in this context** (not just "this pattern is generally bad").

Be honest about uncertainty. A pattern is only slop if the decision behind it is missing.
The same `mutex`, `try/catch`, or memoization can be perfectly correct elsewhere. When you
can't tell from the available context whether a decision was made, say so and ask — don't
assert.

### Step 2 — Report (read-only)
Present findings as a list for review. For each: location, category, the detector
question, the explanation, and a proposed fix. Group by category. Do not change anything yet.
Use this format:

```
### [category] short title — path:line
Detector: [which question]
Why it's slop here: [1-2 sentences, context-specific]
Proposed fix: [what you'd change, and what to verify it's safe]
```

### Step 3 — Wait for approval
Ask the user which findings to act on. Some "slop" may be a deliberate decision you can't
see (e.g. a guard for a real future case). Let them keep, skip, or approve each. Never
batch-clean without sign-off.

### Step 4 — Clean (only approved items)
Apply only the approved fixes. Prefer the **simplest** change that removes the slop —
usually deleting ceremony, not adding more. After editing, briefly note what to verify
(tests to run, behavior to check). Don't introduce new abstractions while cleaning.

## Categories of slop

### 1. Form without thought (redundant)
Code that *does* something nobody needed. Looks professional, adds lines, creates the
feeling of work. Detector: **"what breaks if I remove this?"**

- **Defensive constructs "just in case"** — synchronization (locks/mutexes), guards, or
  try/catch added where the condition they protect against cannot occur in this code path.
  These don't just waste cycles: they **lie about intent**. The next reader sees a lock and
  assumes there's contention, and burns time on a problem that doesn't exist.
- **Memoization / caching of cheap work** — caching a trivial computation costs more
  (storage, comparison, complexity) than just computing it.
- **Over-engineering** — a factory, interface, and three layers of abstraction for a
  three-line task. Abstraction is justified by ≥2 implementations or a real need to mock,
  not "in case we need it later."
- **Cargo-culted patterns** — a "smart" construct copied from elsewhere that does nothing
  in its new home (e.g. magic constants carried from file to file, config that never
  activates).

### 2. Looks protected, but it's a hole (deceptive)
The most dangerous slop, because it passes review *especially* easily — there's a
try/catch, a fallback, some handling, so the reviewer nods. But the protection is fake.
Detector: **"what does it protect against, and what happens when it triggers?"**

- **Silent error swallowing** — catching broadly and returning nothing / a default,
  with no logging. The failure doesn't disappear; it **disguises itself as valid data**.
  A failed load becomes an empty result that flows into UI, analytics, business logic as
  if it were true. No crash → monitoring stays silent → nobody finds out. If the fallback
  value is indistinguishable from a real value (0, empty, default), it's not protection —
  it's concealment.
- **Error-becomes-default** — a failed operation quietly resolves to a default that the
  rest of the system reads as truth.
- **Happy-path bias** — code written only for the case where everything is ideal: chained
  assumptions (this is non-null, the list is non-empty, the cast holds, a match exists)
  with no handling for when one fails. AI is especially prone to this because it learned
  from tutorials that show the happy path. The first non-ideal input crashes the very code
  that was supposed to handle problems.
- **Name ≠ behavior** — a function whose name promises one thing and whose body quietly
  does another (e.g. a "parse to X" that returns the raw input on any failure, lying
  downstream).

### 3. Tests without value
Tests that *look* like tests, sit in coverage, pass review — and catch nothing. Worse than
no test: they create false confidence. Detector for a test: **"what real bug would make
this test fail?"** If you can't name one, the test is slop.

- **Tautological mocks** — the mock is told to return X, and the test asserts it got X.
  It verifies the mock, not your code.
- **Passthrough tests** — testing a function that only forwards arguments, where there's no
  logic to test and the test just re-states the signature.
- **No-assertion tests** — tests that exercise code but assert nothing meaningful (or assert
  a trivial truth like a freshly-created object being non-null).
- **Tests that test the language/framework** — asserting that built-in operations,
  the standard library, or the framework itself behave as documented, instead of testing
  your own logic.
- **Volume over value** — many tests generated quickly because AI can, without asking
  whether each one protects anything. They bloat the codebase and slow CI for zero defense.

## A note on honesty

The same construct can be correct or slop depending on context you may not see. A lock
*is* right when there's real contention. A `WhileSubscribed(5000)` *is* right when there's
a real reason (surviving a config change). Defensive handling *is* right when the failure
mode is real and handled meaningfully. The thing that makes it slop is the **missing
decision**, not the construct itself. When in doubt, surface it as a question, not a verdict.

## Example

**Input** (a function under review):
```
fun userProperties(): Map<String, String> {
    return try {
        val user = userRepository.getUser().getOrThrow()
        mapOf("plan" to user.plan.orEmpty())
    } catch (_: Throwable) {
        emptyMap()
    }
}
```

**Output** (report entry):
```
### [Looks protected, but it's a hole] Silent error swallowing — UserProperties.kt:1
Detector: What does it protect against, and what happens when it triggers?
Why it's slop here: catch (_: Throwable) swallows every failure with no logging and
returns an empty map. A failed user load becomes indistinguishable from "user has no
properties" — that empty data flows downstream as truth, and no crash means monitoring
never sees it. The truth disappears without a trace.
Proposed fix: don't collapse failure into empty data. Surface the error (return a
Result/error state, or log + rethrow) so callers can distinguish "load failed" from
"genuinely empty." Verify: check every caller of userProperties() to see how it treats
an empty map today.
```
