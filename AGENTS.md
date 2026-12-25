# For coding agents

This repository holds small packages for the Blood language, one per folder in `packages/`. The rules for people in [CONTRIBUTING.md](CONTRIBUTING.md) apply to you too.

## Add a package

1. Check that Blood does not have it: `blood guide packages` lists its own packages, and `blood guide std` the standard library. Look in `packages/` and the open pull requests too.
2. `./new NAME "What it does." GITHUB_USER` makes `package.blood`, `NAME.blood`, `NAME_tests.blood` and `README.md`, and adds a row to the table in the main README. Ask the person for their GitHub name if you do not know it. If `blood` is not found, try `export PATH="$HOME/.blood/bin:$PATH"`.
3. Show the person the functions you plan. If you cannot ask, go on and put the plan in your report.
4. Write the code and the tests together. Replace the example function and its test. `packages/dockerfile` is an example to copy from.
5. Run `./check NAME` after each step. It prints `FILE: what to do` for unfinished files, then runs `blood check`, `blood lint` and `blood test`.
6. Run `./check` once at the end. It has to print `All good.`

Change only the files of your package, its row in the README, and `package.lock` if you added a dependency.

## Done means

- `./check` prints `All good.`, and lint has no findings for your package.
- The tests cover normal input, empty input and broken input. Broken input gives an error and never a trap (a crash).
- If a well-known tool or a specification does the same, you compared the results with it. The README says how, with real numbers. Never write that you tested something if you did not.
- The README has an example that you ran, and the limits.
- `caps: []`, unless the package cannot work without more. Take text or bytes as input instead of a file name.
- No `unsafe` and no C code, unless the person asked for it.

Tell the person what you did not test. Do not open a pull request, issue or comment unless they ask you to.

## Compare with another tool

Tests cannot read files or start programs. To compare, write a small program that prints what your package reads, and run it and the other tool on the same input:

1. Copy `examples/dockerfile-json` to `examples/tmp-NAME`, and change the names in both files. Git ignores `examples/tmp-*`.
2. Build it with `blood build tmp_NAME.main -o /tmp/NAME`.
3. Write a script that makes many inputs, both normal and broken, and compares the two outputs.
4. Delete the folder, since `./check` includes it.

**Use only input that you made, or public test files. Never search the person's computer for files to test with.** Settings files often have passwords and tokens in them, and what you read can end up in logs.

## Blood in short

Blood is new and changes often, so do not trust your memory. Look things up on the command line:

| Question | Command |
|---|---|
| Syntax | `blood guide language` |
| Signatures of the standard library | `blood guide std` |
| One function | `blood show std.text.join` |
| Everything in one file of a package | `blood map --sig packages/dockerfile/parse.blood` |
| Errors, `fails` and `catch` | `blood guide effects` |
| An error you don't understand | `blood guide traps` |

Things that go wrong most:

- A literal `$` in a string is `$$`. `"$name"` and `"${a.b}"` insert values.
- There are no imports. Write the full path, such as `std.text.join(parts, ", ")`.
- `s[a..b]` on a `str` counts bytes, and crashes if it cuts a character in two. For text from outside, loop over `std.text.chars(s)`.
- `v[i]` crashes when `i` is too large. Check the length first.
- `u64` cannot go below 0: `a - b` crashes if `b` is larger.
- `??` binds more loosely than `==`: write `(x ?? 0) == 1`.
- Numbers need a type when nothing else gives one: `let n: u64 = 0`. For a character, write `let q: std.text.Char = 0`, and later `q = std.text.Char(0)`.
- Parameters are borrowed. To return or store one, write `word.clone()`.
- Character tests such as "is this an ASCII letter" are plain comparisons: `c >= 'a' && c <= 'z'`.
- Small types of plain values need `@derive(Copy)` above them, or `blood lint` mentions it.
- Elements of a list are borrowed in a `for` loop. Use `.clone()` to keep one.
- Failures are declared: `pub fn parse(s: str) -> File fails { Error }`. Return one with `fail Error { .. }`, pass it on with `?`, and look at it in a test with `match try parse(s) { .Ok(f) => .., .Err(e) => .. }`.
- Tests go in `NAME_tests.blood` with `namespace NAME.tests`, and call the package by its full name.

## Dependencies

For one of Blood's own packages, run `blood pkg add xml` inside the folder of your package. This writes `package.lock` at the top of the repository, which belongs in the commit. If that file has a merge conflict, take either side and run `blood pkg lock`. Avoid other dependencies.
