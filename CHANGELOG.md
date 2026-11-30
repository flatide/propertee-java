# Changelog

The release history of propertee-java. It used to be part of the changelog in `LANGUAGE.md`, this
repository's copy of the spec, between the spec versions' own entries; the 1.7.0 entry follows its
release commit, as the copy did not record it. The spec versions' entries are in the spec's
changelog — [as of v0.13.0](https://github.com/flatide/ProperTee/blob/2410732b37dd7838cb88792117d17131e101f04b/LANGUAGE.md#changelog), the version this runtime implements.

## Unreleased

- `LANGUAGE.md`, this repository's copy of the spec, is removed (user decision: the implementations
  keep no copy and point to the spec in the ProperTee repository). The README links to the spec as
  of v0.13.0; the copy's runtime notes moved to `docs/runtime-notes.md` and its release history to
  this file.

## 1.7.0 — namespace cleanup: everything under `com.flatide.propertee`

Host-API breaking, zero language change (108+1 fixtures byte-identical, 134 tests green). All
packages moved from the bare `com.flatide.{cli,core,interpreter,platform,runtime,scheduler,stepper,task,tests}`
(and the ANTLR `com.flatide.parser` codegen) to `com.flatide.propertee.*`; propertee2-java took
`com.flatide.propertee2.*` in its 0.15.0. The Maven group is unchanged. Hosts replace
`import com.flatide.X` with `import com.flatide.propertee.X` — class names, behavior, and the
stepper/host API are otherwise identical; the CLI main class is `com.flatide.propertee.cli.Main`.
Hosts that cannot migrate stay on 1.6.0.

## 1.6.0 — spec v0.13.0: the edges pinned: integer envelope, spawn containment, dispatch names

Grown from the v1.0-readiness review (ProperTee `docs/design-draft-v1.0-gate.md`): the corners the
fixture suite never covered diverged across the runtimes, now specified. **Breaking in those
corners only.** Integers are pinned to 32-bit signed — out-of-range integer literals
(`Integer literal out of range: …`; this runtime previously leaked a raw
`For input string` message) and overflowing `+`/`-`/`*`/unary `-` on integer operands
(`Integer overflow`; previously silently promoted to scientific-notation decimals) are runtime
errors; `FLOOR`/`CEIL`/`ROUND` stop promoting out-of-range results and `ABS(−2³¹)` errors; data
conversion (`JSON_PARSE`/`TO_NUMBER`) still promotes to decimals. A blocked function reached via
`thread` spawn now fails **that worker only** ([THREAD ERROR] + error Result — 1.5.1 briefly
failed the whole run; worker containment matches every other worker error). Registering host
functions named `PRINT`/`SLEEP`/`FAIL`/`UNWRAP` is a registration-time error. Fixtures 107–111.

## 1.5.1 — fix: the ignore list now blocks user-function thread spawns

The runtime backstop had a hole: the `multi` spawn-processing loop checked `ignoredFunctions` only in its builtin branch, so `setIgnoredFunctions({"foo"})` blocked `foo()` but let `multi do thread : foo() end` run a user-defined `foo` (a long-standing gap — the static validation pass of 1.5.0 did report it, but the runtime must too). The check now runs before any spawn dispatch, in the same order as normal calls. Regression-tested.

## 1.5.0 — static validation pass for host restrictions (ProperTee issue #9)

Adds `ProperTeeInterpreter.validate(tree)` — an opt-in host API that scans the whole parse tree (dead branches included) and reports every hidden-keyword construct and ignored-function call with `line:col` and the runtime's message text, so a sandboxing host can reject a script before execution. No language change, no spec version bump; runtime enforcement is unchanged (backstop). Included in the maintenance line under the security exception (sandboxing defense-in-depth).

## 1.4.0 — spec sync (implements spec v0.12.0)

Implements spec v0.12.0: `visitFunctionDef` rejects all-uppercase function names at definition time. **Breaking** for scripts that define such functions (the error pinpoints the definition line). Language semantics only.

## 1.3.0 — spec sync (implements spec v0.11.0)

Implements spec v0.11.0: `visitFunctionCall` now resolves script-defined functions **before** the builtin table (was builtins-first since the beginning). **Behavior change** for scripts that define a function under a built-in name: the script's function now wins — including a script's own `OK`/`ERR`/`IS_RESULT`, which in 1.2.0 resolved to the spec v0.10.0 built-ins (the 1.2.0 runtime note below is superseded).

## 1.2.0 — spec sync (implements spec v0.10.0)

Implements the spec v0.10.0 additive batch — `FAIL`/`UNWRAP`/`OK`/`ERR`/`IS_RESULT` and the genuine-Result origin (`runtime.TeeResult`). **Non-breaking** for scripts and hosts; language semantics only.

Runtime note: this runtime has always resolved the builtin table before script-defined functions, so a script's own `OK`/`ERR`/`IS_RESULT` now resolves to the new built-ins — rename it to keep the old behavior.

## 1.1.0 — spec sync (implements spec v0.7.0 → v0.9.0)

The spec-frozen era ends: this release implements three spec batches — strict boolean conditions, short-circuit `and`/`or`, `RANDOM`/`SLICE`/`LEN` cleanups (spec v0.7.0), first-class `null` (spec v0.8.0), and `elseif` (spec v0.9.0). **Language semantics only** — the stepper execution model, host API, and Java 7+ compatibility are unchanged. **Breaking for scripts** (see the migration notes in the spec's changelog); the last pre-sync release remains available as `v1.0.0`.

## 1.0.0

- **Cooperative statement-nesting (Strategy C).** `SLEEP` / `multi` spawning / async now suspend cooperatively when they appear in **statement position** inside `if`/`else` bodies, all three `loop` bodies, bare user-function-call statements (`foo()`), `multi` worker bodies, and any nesting of these — other workers and `monitor` ticks keep advancing during the wait. Loops also yield between iterations, so workers interleave per-iteration (matching the propertee-js runtime). Previously a nested `SLEEP` used a blocking `Thread.sleep` fallback that froze the scheduler.
- **Remaining eager seams documented.** A `SLEEP` reached only through an *expression* (assignment RHS, operators, conditions, iterables, arguments), the `multi` setup phase, and `monitor` bodies still run eagerly; async stays cooperative everywhere but resumes via statement replay. These do not affect result correctness (except the async-replay side-effect caveat) — they cost concurrency. Closing them fully is the goal of the separate Java 21+ (virtual-thread) runtime.
- **This is the final feature release of the frozen Java 7/8 line.** Subsequent work moves to the Java 21+ runtime; v1.0.0 receives critical fixes only.

## 0.9.0

- **HTTP request body**: a non-string `HTTP_POST`/`HTTP` body (object/array/number/boolean) is now serialized as JSON (a string body is sent as-is). Previously an object body was sent via Java `toString()` (`{a=1}`), which servers rejected. Also accept `"header"` as an alias for `"headers"` in options.

## 0.8.0

- **HTTP built-ins**: `HTTP_GET(url, [options])`, `HTTP_POST(url, body, [options])`, and the general `HTTP(method, url, [options])`. Host-provided (`PlatformProvider.httpRequest`); async (run off the scheduler thread like `SHELL`). Returns a Result whose `value` is `{status, body, headers}`; `ok` is true only for 2xx, and a transport failure yields `{status: 0, body: <message>, headers: {}}`.

## 0.7.0

- **`_PROPS` reserved object**: all host-injected properties are now also reachable as one object, `_PROPS` (e.g. `PRINT(_PROPS)`, `JSON_FORMAT(_PROPS)`, `KEYS(_PROPS)`, `_PROPS.a`), so a script can dump/iterate/forward the whole input set while individual keys remain directly accessible. Use `::_PROPS` inside functions/`multi` setup. A caller-supplied `_PROPS` input is left as-is.

## 0.4.0

- **File I/O built-ins**: `FILE_EXISTS()`, `FILE_INFO()`, `READ_LINES()`, `WRITE_FILE()`, `WRITE_LINES()`, `APPEND_FILE()`, `MKDIR()`, `LIST_DIR()`, `DELETE_FILE()` for file system operations. `READ_LINES` uses 1-based offset with count limit to avoid loading entire files into memory. All I/O functions return Result pattern for error handling.
- **String matching built-ins**: `CONTAINS()`, `STARTS_WITH()`, `ENDS_WITH()` for simple checks. `MATCHES()` and `REGEX_FIND()` for regex. `REPLACE()` for string substitution.
- **Object extensions**: `VALUES()`, `ENTRIES()`, `MERGE()`, `REMOVE_KEY()` for richer object manipulation.
- **JSON built-ins**: `JSON_PARSE()` converts JSON string to ProperTee values (JSON `null` → `{}`). `JSON_FORMAT()` converts any value to JSON string.
- **Environment**: `ENV(name, [default])` reads environment variables. Returns `{}` if not set and no default provided.
- **Type introspection**: `TYPE_OF()` returns type name as string.
- **String escape processing**: String literals now process escape sequences (`\"`, `\\`, `\n`, `\t`, `\r`) in all contexts — expressions, object keys, and property access. Previously, only thread spawn keys processed escapes.

## 0.3.0

- **Host environment restrictions**: `setHiddenKeywords()` hides language keywords (`if`, `loop`, `function`, `multi`, `thread`, `debug`). `setIgnoredFunctions()` blocks built-in or external function calls. Both produce runtime errors when used.
- **`SHELL()` and `SHELL_CTX()` built-ins**: Execute shell commands from scripts. `SHELL(cmd)` for one-off commands, `SHELL(ctx, cmd)` with a context from `SHELL_CTX(cwd[, env])` for working directory and environment variable control. Async execution — other threads in multi blocks continue while shell commands run.
- **No bare identifier keys**: Object keys must be quoted strings or integers. `{"name": "Alice"}` is valid; `{name: "Alice"}` is now a parse error.
- **`debug` statement**: New keyword for explicit breakpoints in the playground debugger. No-op in normal execution.
- **Deep-copy value semantics**: All assignments (variables, properties, function args, thread args, loop variables) produce independent deep copies. No shared mutable state between variables.
- **Range syntax `..`**: Range array syntax changed from `[start~end]` to `[start..end]` and `[start..end, step]`.
- **Sort functions**: Added `SORT()`, `SORT_DESC()`, `SORT_BY()`, `SORT_BY_DESC()`, and `REVERSE()` built-in functions.
- **No object positional access**: Integer keys on objects always resolve as string keys. `obj.1` reads key `"1"`, not the first entry by insertion order.
- **`KEYS()` built-in**: `KEYS(obj)` returns an array of the object's keys in insertion order.

## 0.2.0

- **`RANDOM()`, `MILTIME()`, `DATE()`, `TIME()` built-ins**: Random numbers, epoch milliseconds, formatted date and time strings.
- **Range array literals**: `[1..5]` produces `[1, 2, 3, 4, 5]`. Optional step: `[1..10, 2]`.
- **`$::var` syntax**: Global variable access in dynamic keys and property access. `obj.$::var` and `thread $::var: func()`.
- **Multi block setup scope isolation**: Setup phase runs in isolated scope. `::` required for global access.
- **Empty dynamic key as unnamed**: Empty `$var`/`$(expr)` key treated as unnamed (auto-keyed `#1`, `#2`).
- **Thread spawn key syntax**: `thread key: func()` prefix syntax. Keys reuse the `access` rule.
- **Auto-key `#` prefix**: Unnamed thread results keyed as `"#1"`, `"#2"` instead of `"1"`, `"2"`.
- **Dynamic thread keys**: `$var` and `$(expr)` syntax for computed keys in thread spawns.
- **Thread status field**: `status` field on Result objects (`"running"`, `"done"`, `"error"`).
- **Multi block result collection**: `multi resultVar do ... end` collects all thread results.
- **`HAS_KEY()` built-in**: `HAS_KEY(obj, key)` returns `true`/`false`.
- **`thread` keyword for spawning**: `thread` repurposed as spawn keyword inside multi blocks.
- **`::` global prefix**: Inside functions, `::x` accesses globals. Thread purity enforced.
- **Truthiness**: Only `true` is truthy.
- **Implicit return**: Functions without `return` produce `{}`.

## 0.1.0

- Initial release with variables, functions, loops, conditionals, arrays, objects, strings, cooperative multithreading, and 30 built-in functions.
