# glob

Matches file paths against glob patterns (`*`, `**`, `?`, `[a-z]`, `\`) using a linear-state iterative DP matcher (no exponential backtracking).

Maintainer: @PriyanujBora

```sh
blood pkg add github:yuseferi/blood-contrib@v0.3.0 --path packages/glob
```

```blood
let pat = glob.compile("src/**/*.blood")?
assert pat.matches("src/main.blood")
assert pat.matches("src/app/ui/view.blood")
assert !pat.matches("src/app/view.rs")

assert (glob.matches("[a-z][0-9].txt", "k7.txt")?)
```

`compile`, `compile_with`, `matches`, and `matches_with` fail with `glob.Error { at: u64, reason: str }`, where `at` is the 0-based character index of the syntax error.

## Functions

- `default_options() -> Options`: `case_sensitive: true`, `literal_separator: true`, `match_leading_dot: true`.
- `compile(pattern: str) -> Pattern fails { Error }`: compiles a pattern with `default_options()`.
- `compile_with(pattern: str, options: Options) -> Pattern fails { Error }`: compiles with custom options.
- `Pattern.matches(path: str) -> bool`: matches `path` against a compiled pattern.
- `matches(pattern: str, path: str) -> bool fails { Error }` / `matches_with(pattern: str, path: str, options: Options) -> bool fails { Error }`: compile and match in one call.

## The rules it follows

- `*` matches zero or more characters (excluding `/` when `literal_separator` is `true`, and excluding a leading `.` at the start of a path segment when `match_leading_dot` is `false`).
- `?` matches exactly one character under the same separator and leading-dot rules.
- `**` standing as a full path segment matches zero or more segments (`**/`, `/**`, `/**/`, `**`). For example, `src/**/test.blood` matches `src/test.blood` and `src/a/b/test.blood`; `src/**` matches `src`, `src/`, and `src/a/b.blood`, but not `src2/a.blood`.
- `[...]` matches one character from a list or inclusive range (`[a-z]`, `[!0-9]`, `[^a-c]`). A leading `]` (`[]a]`) or trailing `-` (`[a-]`) is literal. Backslash escapes characters both outside and inside classes. In case-insensitive mode, range endpoints stay as written and a character matches if either it or its ASCII case-swapped counterpart falls in the range, so punctuation near `Z`..`a` (such as `_` in `[0-Z]` or `[A-z]`) keeps its place.
- Patterns and paths are walked by Unicode scalar value (`std.text.chars`), so multi-byte UTF-8 characters are matched as single characters and never sliced mid-character.
- Empty `[]`, unclosed `[`, reversed range `[z-a]`, and trailing `\` return `Error`.

## Limits

- No brace expansion (`{a,b}`), extglobs (`@(a|b)`), or POSIX character classes (`[[:alpha:]]`).
- Case-insensitive mode folds ASCII letters (`A-Z`, `a-z`) only, not full Unicode case folding.
- Uses POSIX `/` separators; does not normalize Windows `\` separators.
- Pure in-memory matcher (`caps: []`); does not walk the filesystem.

## How it was tested

- **Python 3.14 differential test:** compared via a temporary harness (`examples/tmp-glob`, deleted before commit) with seed `20261230`:
  - Regex oracle (covering `*`, `**`, `**/`, `/**`, `?`, `[a-z]`, `[!0-9]`, escapes, Unicode, `literal_separator` true/false): **2,103/2,103** — **0 mismatches**.
  - `fnmatch.fnmatchcase` cross-check (`literal_separator: false`, patterns without `**`): **585/585** — **0 mismatches**.
  - Malformed patterns: **9/9** rejected with `Error`.
- **Unit tests:** `packages/glob/glob_tests.blood` covers basic wildcards, `**` segments, character classes/negation/escapes/Unicode, all three `Options` flags, malformed patterns, and worst-case backtracking resistance (`a*a*a*a*a*a*a*a*a*a*b` against 100 `'a'`s).

Not tested: very large path trees, Windows backslash paths, or performance benchmarks.