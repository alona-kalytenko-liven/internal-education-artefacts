---
name: slop-detector-kotlin
description: Find and clean up "AI slop" in a Kotlin / Android codebase — code that looks professional and passes review but adds cost without value, or looks defensive while protecting nothing. Use this skill whenever the user wants to review Kotlin/Android code for slop, audit a file or pull request, check for over-engineering, find swallowed errors (catch (_) {}), happy-path force-unwraps (!!), error-becomes-default fallbacks, needless mutexes or remember{} or WhileSubscribed cargo-culting, or evaluate test quality (tautological mocks, passthrough tests) — even if they don't say "slop" and just ask to "review this Kotlin code" or "check if this Compose/coroutine code is doing anything useful."
---

# Slop Detector (Kotlin / Android)

## What this skill is for

AI doesn't usually write *broken* Kotlin. It writes **plausible** Kotlin — idiomatic-looking
code that compiles, passes review, and is hard to question precisely because it looks
competent. The danger isn't a loud crash; it's the quiet absence of thought, dressed up as
work.

This skill finds that — "slop" — and cleans it up safely. Slop is not "bad code." Slop is
**code where nobody made a decision**: a `Mutex` added "just in case," a `catch (_) {}` that
hides the truth, a test generated because it was easy. It costs more than it looks (review
time, CI time, maintenance, false confidence) while adding nothing.

The goal is not to remove AI from coding. It's to keep a human decision behind every line.

## Two questions that catch most slop

Apply these to any suspicious code — they are the core of the whole skill:

1. **"What breaks if I remove this?"** — If "nothing," it's slop. Catches *redundant* code:
   needless synchronization, memoization of cheap work, ceremony, cargo-culted patterns.

2. **"What exactly does this protect against — and what happens when it triggers?"** — If
   there's no clear answer, the protection is fake. Catches *deceptive* code: swallowed
   errors, guards that never run, happy-path assumptions dressed as safety.

When you report a finding, tie it back to whichever question exposed it — teach the detector,
not just the fix.

## Workflow

Follow in order. **Do not edit code until the user approves.** The whole point of slop is
that it looks fine — so a human must confirm each removal is safe in their context, which you
cannot fully see.

### Step 1 — Scan
Read the target (file, diff, PR, directory). For each candidate identify: the **category**
(below), the **detector question** that exposes it, and *why* it's slop **in this context** —
not just "this pattern is generally bad."

Be honest about uncertainty. A `Mutex`, `try/catch`, or `remember {}` can be perfectly correct
elsewhere. It's slop only when the decision behind it is missing. If you can't tell from the
available context, say so and ask — don't assert.

### Step 2 — Report (read-only)
Present findings as a list, grouped by category. Change nothing yet. Format:

```
### [category] short title — path:line
Detector: [which question]
Why it's slop here: [1-2 sentences, context-specific]
Proposed fix: [what you'd change + what to verify it's safe]
```

### Step 3 — Wait for approval
Ask which findings to act on. Some "slop" may be a deliberate decision you can't see. Let the
user keep, skip, or approve each. Never batch-clean without sign-off.

### Step 4 — Clean (approved items only)
Apply only approved fixes. Prefer the **simplest** change — usually deleting ceremony, not
adding more. Note what to verify afterward (tests, behavior). Don't introduce new abstractions
while cleaning.

## Categories of slop

### 1. Form without thought (redundant)
Code that *does* something nobody needed. Detector: **"what breaks if I remove this?"**

- **`Mutex` / `synchronized` "just in case"** — synchronization where the protected state is
  only ever touched from a single dispatcher/coroutine. It doesn't just cost a lock: it **lies
  about intent**. The next reader sees `mutex.withLock { }` and assumes there's contention,
  then burns time on a problem that doesn't exist. (Same psychology shows up in Swift as
  `DispatchQueue.main.async` everywhere and needless `@MainActor`.)
- **`remember {}` of cheap work** — `remember { "${'$'}{text.length}/280" }` and similar:
  `remember` itself has a cost (slot table, key comparison each recomposition). For trivial
  computations it's *more* expensive than just computing inline. `remember` earns its place for
  expensive work or objects that must survive recomposition.
- **`derivedStateOf` / API used without understanding** — reaching for a "smart" API
  (`derivedStateOf`, `Dp.toSp()`, etc.) without checking whether its machinery is needed here.
- **`WhileSubscribed(5000)` cargo-cult** — the magic `5000` copied from file to file.
  `WhileSubscribed` with a timeout is right for a real reason (surviving config change /
  expensive upstream). Copied blindly, it solves a problem the screen doesn't have and makes
  tests depend on a timer. Flag the *unexplained* magic number, not the operator itself.
- **Over-engineering** — interface + impl + factory to return a `String`. Justify an interface
  by ≥2 implementations or a real mocking need; a factory by genuinely complex construction.
  Also: many types crammed into one file (longer build times).

### 2. Looks protected, but it's a hole (deceptive)
The most dangerous slop — passes review *especially* easily because there's a `try/catch` or a
fallback. Detector: **"what does it protect against, and what happens when it triggers?"**

- **Silent swallowing — `catch (_: Throwable) {}` / `catch (_: Exception) {}`** — catching
  broadly with no logging and returning empty/default. The failure doesn't vanish; it
  **disguises itself as valid data**. A failed load becomes an empty map/list/`""`/`0` that
  flows into UI, analytics, business logic as truth. No crash → Crashlytics/Sentry silent →
  nobody finds out. Also: `catch (_: Throwable)` swallows things you must not catch
  (`CancellationException`).
- **Error-becomes-default — `getOrNull() ?: 0`, `getOrNull() ?: emptyList()`** — a network or
  parse failure quietly resolves to a default the rest of the system reads as real. If the
  fallback is indistinguishable from a genuine value, it's concealment, not protection.
- **Happy-path force-unwraps — `!!`, `requireNotNull`, `.first()` chains** — chained
  assumptions (`a!!.b!!.c`, `.first()` on a possibly-empty list, an `as` cast without check)
  with no handling for failure. AI is especially prone to this — it learned the happy path from
  tutorials. The first non-ideal input throws (`NPE`, `NoSuchElementException`,
  `ClassCastException`) in the very code meant to handle problems. Note: wrapping the same
  chain in `try { } catch { null }` doesn't fix it — it just converts the crash into a silent
  error state (see swallowing above).
- **Unreachable guards** — e.g. `config?.variation!! ?: throw ...`: the `!!` throws before the
  `?:` fallback can ever run. A guard that looks defensive but never executes.
- **Blocking hidden in plain sight — `runBlocking { }`** — inside a `@Composable`, `init {}` of a
  singleton, `onCleared()`, or an interceptor. Instant on a demo; a slow cold start or ANR in
  production. Flag `runBlocking` outside of `main()`/tests and ask what thread it actually runs on.
- **Name ≠ behavior** — `parseIso8601ToTimestamp()` that parses one hardcoded format and
  silently returns the raw input (or `""`) on anything else, lying to everything downstream.

### 3. Tests without value
Tests that *look* like tests, sit in coverage, pass review — and catch nothing. Worse than no
test: false confidence. Detector for a test: **"what real bug would make this test fail?"** If
you can't name one, it's slop.

- **Tautological mocks** — `coEvery { repo.foo() } returns X` … `assertEquals(X, result)`. You
  told the mock to return X and asserted you got X. It tests the mock, not your code.
- **Passthrough tests** — testing a use case / wrapper that only forwards arguments to a
  collaborator. There's no logic, so the test just re-states the signature
  (`coVerify { repo.foo(a, b) }` on a function that does nothing but call `repo.foo(a, b)`).
- **No-assertion / trivial-assertion tests** — exercising code but asserting nothing
  meaningful, or `assertNotNull` on a just-constructed object.
- **Tests of the language/framework** — asserting that Kotlin, the stdlib, or a framework
  behaves as documented (e.g. building an object with given fields and asserting the boolean
  ops on those fields return true/false) instead of testing your own logic.
- **Volume over value** — many tests generated quickly because AI can, without asking whether
  each protects anything. They bloat the codebase and slow CI for zero defense.

## A note on honesty

The same construct can be correct or slop depending on context you may not see. A `Mutex` is
right with real contention. `WhileSubscribed(5000)` is right with a real reason. A broad catch
is right when the failure is handled *meaningfully* (logged, surfaced, recovered). What makes
it slop is the **missing decision**, not the construct. When in doubt, surface it as a question,
not a verdict.

## Example

**Input** (under review):
```kotlin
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
Why it's slop here: catch (_: Throwable) swallows every failure with no logging and returns
an empty map (it also swallows CancellationException). A failed user load becomes
indistinguishable from "user has no properties" — that empty data flows downstream as truth,
and with no crash, Crashlytics/Sentry never see it. The truth disappears without a trace.
Proposed fix: don't collapse failure into empty data. Return a Result/error state (or log +
rethrow) so callers can tell "load failed" from "genuinely empty," and catch a specific
exception, not Throwable. Verify: check every caller of userProperties() for how it treats an
empty map today.
```
