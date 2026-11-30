# propertee-java runtime notes

The language is specified in `LANGUAGE.md` in the ProperTee repository, and this repository keeps
no copy of it. propertee-java implements spec **v0.13.0** (since 1.6.0; 1.7.0 changed package
names only): [`LANGUAGE.md` as of v0.13.0](https://github.com/flatide/ProperTee/blob/2410732b37dd7838cb88792117d17131e101f04b/LANGUAGE.md). The [current specification](https://github.com/flatide/ProperTee/blob/main/LANGUAGE.md) also
describes later versions, which this runtime does not implement.

These notes say how this stepper runtime carries out the spec and where it falls short of it. Each
heading is the name of the spec section a note belongs to and links to it in the v0.13.0 text.
They were runtime notes inside `LANGUAGE.md`, this repository's copy of the spec, until that copy
was removed after 1.7.0; the release history it carried is in [`CHANGELOG.md`](../CHANGELOG.md).

## [Name Resolution](https://github.com/flatide/ProperTee/blob/2410732b37dd7838cb88792117d17131e101f04b/LANGUAGE.md#name-resolution)

This runtime's dispatch is ignored functions → script functions → `FAIL`/`UNWRAP` → the builtin
table, which holds catalog built-ins, `PRINT`/`SLEEP`, and externals in one map — until 1.3.0 the
builtin table was checked before script functions.

## [Reserved Function Names](https://github.com/flatide/ProperTee/blob/2410732b37dd7838cb88792117d17131e101f04b/LANGUAGE.md#reserved-function-names)

Enforced in `ProperTeeInterpreter.visitFunctionDef`, before registration, with the definition's
line:col.

## [SLEEP](https://github.com/flatide/ProperTee/blob/2410732b37dd7838cb88792117d17131e101f04b/LANGUAGE.md#sleep)

**Java runtime limitation (current).** Cooperative, non-blocking `SLEEP` (and spawning / async) works whenever it appears as a **statement** inside an `if`/`elseif`/`else` body, a `loop` body, a bare function-call statement (`worker()`), a `multi` worker body, or any nesting of these — other `multi` workers and `monitor` ticks keep advancing during the wait. Loops also yield between iterations, so workers interleave per-iteration (matching the propertee-js runtime).

A few cases still run eagerly. They do **not** change results (timing and values stay correct) — they cost concurrency: while the eager region runs, other `multi` workers and `monitor` ticks pause.

- **`SLEEP` reached through an expression** (not a statement): an assignment right-hand side (`x = worker()`), an operator (`a + worker()`), an `if`/`loop` condition, a loop iterable, or a function argument. Calling a function this way runs its **whole body eagerly**, so a `SLEEP` inside falls back to a **blocking** `Thread.sleep`.
- **The setup part of a `multi` block** runs eagerly. A `SLEEP` there (including a setup `loop` that spawns) blocks — so a `multi` nested inside a worker, whose setup sleeps, pauses the outer workers.
- **`monitor` bodies** run synchronously: a `SLEEP` there blocks, and an async function call there is a **runtime error**.

Separately, async functions (`SHELL`, `HTTP`, host async externals) stay cooperative even in expressions — but they resume by re-running the statement, so side effects placed *before* an async call in the same statement run twice (keep such side effects on their own line). Single-threaded scripts are unaffected by the blocking cases above. A future release may make these fully cooperative.

## [Blocking and Suspension](https://github.com/flatide/ProperTee/blob/2410732b37dd7838cb88792117d17131e101f04b/LANGUAGE.md#blocking-and-suspension)

In this stepper runtime the guarantee holds at statement positions — the eager seams listed under
[SLEEP](#sleep) trade concurrency, never correctness.

## [Genuine Results, `FAIL`, and `UNWRAP`](https://github.com/flatide/ProperTee/blob/2410732b37dd7838cb88792117d17131e101f04b/LANGUAGE.md#genuine-results-fail-and-unwrap)

- The brand is `com.flatide.propertee.runtime.TeeResult`, a `LinkedHashMap` subclass returned by
  the `Result` factory — hosts embedding this runtime can `instanceof`-check values they receive;
  Gson serializes it as the plain Map it is.
- `FAIL` is an ordinary synchronous runtime error — it does not interact with the async
  statement-replay machinery.

## [Host Environment Restrictions](https://github.com/flatide/ProperTee/blob/2410732b37dd7838cb88792117d17131e101f04b/LANGUAGE.md#host-environment-restrictions)

The opt-in static validation pass is `ProperTeeInterpreter.validate(tree)`, added in 1.5.0.

## Spec versions and releases

| Spec | propertee-java |
| --- | --- |
| v0.13.0 | 1.6.0 |
| v0.12.0 | 1.4.0 |
| v0.11.0 | 1.3.0 |
| v0.10.0 | 1.2.0 |
| v0.7.0 – v0.9.0 | 1.1.0 |
| v0.6.0 (the HTTP built-ins) | 0.8.0; 0.9.0 sends a non-string request body as JSON |
| v0.5.0 (`_PROPS`) | 0.7.0 |
| v0.1.0 – v0.4.0 | 0.1.0 – 0.4.0 (the spec's entries of the same numbers) |

The other releases changed the runtime or the host API only: 1.0.0 made suspension in statement
position cooperative (see [SLEEP](#sleep)), 1.5.0 added the static validation pass, 1.5.1 fixed
the ignore list for thread spawns, and 1.7.0 renamed the packages. The details are in
[`CHANGELOG.md`](../CHANGELOG.md).
