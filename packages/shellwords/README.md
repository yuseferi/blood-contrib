# shellwords

Splits POSIX shell command lines into words and quotes words for shell commands.

Maintainer: @PriyanujBora

```sh
blood pkg add github:yuseferi/blood-contrib@v0.3.0 --path packages/shellwords
```

```blood
let words = shellwords.split("cp 'my file' /tmp")?
// ["cp", "my file", "/tmp"]

let with_comments = shellwords.split_with_comments("echo hi # greeting")?
// ["echo", "hi"]

let args: Vec<str> = ["cp", "my file", "it's", ""]
let cmd = shellwords.join(args)
// "cp 'my file' 'it'\"'\"'s' ''"
```

`split` and `split_with_comments` fail with `shellwords.Error`, which has `at` (the 0-based character index of the unclosed quote or trailing backslash) and `reason`.

## Functions

- `split(src) -> Vec<str> fails { Error }`: splits a command line into words using POSIX-style quoting and backslash escapes. Treats `#` as ordinary text.
- `split_with_comments(src) -> Vec<str> fails { Error }`: like `split`, except an unquoted, unescaped `#` starts a comment through the next `\n` or end of input.
- `quote(word) -> str`: quotes a single word so a POSIX shell and `split` read it back unchanged. Empty words become `''`.
- `join(words) -> str`: quotes each word with `quote` and joins them with single spaces.

## The rules it follows

The behavior matches Python 3.14's `shlex.split(..., posix=True)`, `shlex.quote`, and `shlex.join`:

- Whitespace is ASCII space, tab, `\r`, and `\n` (not `\v`, `\f`, or non-breaking space).
- Adjacent quoted and unquoted parts form one word: `a"b c"d` becomes `ab cd`. Empty quotes `""` and `''` still produce an empty word.
- Inside single quotes `'...'`, every character is literal, including `\`.
- Inside double quotes `"..."`, `\` escapes only `"` and `\`. Before any other character, the backslash stays in the output.
- Outside quotes, `\` escapes the next character literally, including spaces, quotes, `#`, and `\n`.
- An unclosed single quote, an unclosed double quote, or a trailing backslash (outside quotes or inside double quotes) returns `Error`.
- `quote` leaves a non-empty word unchanged only when every character is in ASCII `A-Z`, `a-z`, `0-9`, `_`, `@`, `%`, `+`, `=`, `:`, `,`, `.`, `/`, or `-`. Any other word (including empty strings and non-ASCII text) is wrapped in single quotes, with each `'` written as `'"'"'`.

## Limits

- Only splits and quotes words. It does not parse shell operators (`|`, `;`, `&&`, `>`, parentheses), expand variables (`$HOME`), run command substitutions, or expand globs.
- Differences from a full POSIX `/bin/sh`:
  - Inside double quotes, `\` escapes only `"` and `\`, not `$`, `` ` ``, or newline.
  - Unquoted `\\\n` keeps a literal `\n` in the word instead of removing the line continuation.
  - In `split_with_comments`, an unquoted, unescaped `#` starts a comment even in the middle of a word (`a#b` becomes `["a"]`), matching Python `shlex.split(..., comments=True)`.
- Non-ASCII characters are always quoted by `quote`, even if a shell would accept them unquoted.
- Input is walked by Unicode scalar value (`std.text.chars`), so multi-byte UTF-8 characters are preserved and never split mid-character.

## How it was tested

- **Python 3.14 `shlex`:** compared via a temporary harness (`examples/tmp-shellwords`, deleted before commit) with seed `20261229`:
  - `split`: 3,091 inputs (91 hand-picked edge cases plus 3,000 generated ASCII/Unicode/control-character lines; 1,941 accepted, 1,150 rejected as errors) — 0 mismatches.
  - `split_with_comments`: the same 3,091 inputs (2,132 accepted, 959 rejected) — 0 mismatches.
  - `quote`: 6,317 words (including every ASCII byte `1..127`, empty string, quotes, metacharacters, and multi-byte UTF-8) — 0 mismatches.
  - `join`: 1,635 word lists — 0 mismatches, and 1,635/1,635 round-tripped back identically through `shlex.split` in both comment modes.
- **Unit tests:** `packages/shellwords/shellwords_tests.blood` covers basic splitting, whitespace, empty input and empty quotes, single/double quotes, backslash escapes, comment mode, multi-byte UTF-8, error positions on broken inputs, and `quote`/`join` round-trips.

Not tested: executing quoted output in an actual POSIX `/bin/sh`, very large inputs, or performance.