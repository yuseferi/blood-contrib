# ini

Reads and writes INI files, with sections, comments, quoted values and line numbers in errors.

Maintainer: @yuseferi

```sh
blood pkg add github:yuseferi/blood-contrib@v0.2.0 --path packages/ini
```

```blood
let file = ini.parse("; settings\n[core]\neditor = vim\nname = \"Ada ; Lovelace\"\n")?
let editor = file.get("core", "editor") ?? "nano"
let name = file.get("core", "name") ?? ""
file.set("core", "editor", "emacs")
let text = ini.format(file)?
```

`parse` fails with `ini.Error`, which has a line and a reason. `format` fails with the same type, with line 0.

## Functions

- `parse(src) -> File fails { Error }`: reads text.
- `File.get(section, key) -> Option<str>`: the last value of a key. `File.get_all` gives every one.
- `File.set(section, key, value)`: replaces the last such key, or adds it (and the section).
- `format(file) -> str fails { Error }`: writes text that `parse` reads back to the same sections, keys and values.
- `quote(value) -> str`: a value as it is written after `=`.
- `empty() -> File`.

`File` has `sections`, each with a `name`, a `line` and `entries` (`key`, `value`, `line`), in the order of the file. Nothing is merged, so you can see repeated keys and sections. Lines are counted from 1, and are 0 for what `set` added.

## The rules it follows

- `[name]` starts a section. Everything between the brackets is the name, so `[remote "origin"]` has the name `remote "origin"`. Names and keys are case-sensitive. A `;` or `#` after the `]` is a comment, other text is an error.
- Keys before the first header are in a section named `""`.
- `key = value`. Blanks around the key and the value are dropped. A key with no value (`k =`) has the value `""`. A line with no `=` is an error.
- A line that starts with `;` or `#` (after blanks) is a comment. At the end of a value, a `;` or `#` starts a comment only after a blank, or right after the `=` if there was a blank before it: `a#b` and `http://x/#top` are whole, `k = v ; c` is `v`, and `k=#ff00ff` is `#ff00ff`.
- A value that starts with `"` ends at the next `"` that is not escaped, and keeps its blanks and comment marks. The escapes are `\"`, `\\`, `\n`, `\r` and `\t`. Any other escape, or no closing quote, or text after it that is not a comment, is an error. A quote in the middle of a value is just a character.
- Lines end with `\n` or `\r\n`. A byte order mark at the start is skipped.
- Blanks are ASCII spaces and tabs.

## Limits

- No continuation lines: an indented line is read as a new key, and an error if it has no `=`. No `:` as a separator. No `%(name)s` or `${name}` replacement. No numbers or booleans: values are text.
- Comments and the layout are not kept, so `format` does not give back the text that was read, only the same values. It writes `key = value`, with a blank line between sections.
- `format` refuses what cannot be read back: a key with `=` or a line break in it, one that starts with `[`, `;`, `#` or a byte order mark, an empty key, a section name with `]` or a line break, and an unnamed section that is not first.
- Git allows a quote in the middle of a value (`a "b" c`) and its own escapes. This package does not: a quote only counts at the start.

## How it was tested

- **Python's `configparser`:** 4,000 generated files gave the same keys and values, or were refused by both (541 of them). It was set to use only `=`, keep the case, allow repeated keys and not replace `%(name)s`. The files had no values in quotes, which it does not handle, and no continuation lines.
- **Git:** 400 random values in quotes, with escapes, blanks and comment marks, were read the same as by `git config`.
- **Writing:** every generated file that could be read gave the same values after `format` and `parse`.

Very large files and speed were not tested.
