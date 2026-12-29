# editorconfig

Reads EditorConfig files and finds the settings for a path.

Maintainer: @zakarm

```blood
let text = "root = true\n[*]\nindent_style = space\nindent_size = 4\n[*.md]\nindent_size = 2\n"
let files = [editorconfig.Source { path: "/work/.editorconfig", file: editorconfig.parse(text) }]
let found = editorconfig.settings(files, "/work/docs/intro.md")
let size = found.get("indent_size") ?? "8"
```

`size` is `"2"`. The package does not read files itself. `lookups("/work/docs/intro.md")` gives the paths to try, nearest first: read the ones that exist, stop after one with `root`, and pass them on in the same order.

## Functions

- `parse(src) -> File`: reads the text of one file. It never fails: lines that are not valid are skipped and listed in `problems`, with their line number.
- `lookups(path) -> Vec<str>`: where the files for `path` can be.
- `settings(files, path) -> Settings`: what applies to `path`. Later sections win over earlier ones, and nearer files over farther ones.
- `written(files, path) -> Settings`: the same, without the values that `settings` fills in.
- `Settings.get(key) -> Option<str>`: one value, or nothing if it is missing or `unset`.
- `matches(glob, path) -> bool`: tests a section glob alone.

## The rules it follows

These are the rules of the [specification](https://spec.editorconfig.org/), version 0.17.2. Where it leaves something open:

- Values are text, and are not checked. Only the values of `indent_style`, `indent_size`, `tab_width`, `end_of_line`, `charset`, `trim_trailing_whitespace` and `insert_final_newline` are put in lower case.
- `settings` fills in `indent_size` for `indent_style = tab`, and `tab_width` from `indent_size`.
- `unset` stays in `properties` as a value, as the official tests expect. A value that is `unset` or empty is not filled in: `indent_size = 4` with `tab_width = unset` gives no `tab_width`.
- There are no comments at the end of a line, so `a = 1 ; c` has the value `1 ; c`. Only `=` separates a key from its value, not `:`. Older tools can differ in both.
- Pairs below a broken section header are dropped, and not added to the section before it.
- `{a}`, `{}`, and a brace or bracket without a partner are plain characters. So is `[` with a `/` before its `]`.
- `{1..9}` can match a part of the digits: `{1..9}0` matches `50`. Numbers with zeros or a `+` in front, such as `05` and `+5`, do not match.
- `[!a]` also matches a `/`, but `*` and `?` do not.

## Limits

- Paths use `/`. On Windows, change `\` to `/` first. Paths with `.` or `..` parts have to be resolved first.
- Use full paths. For `src/x.c`, `lookups` cannot name the folders above the current one.
- Letters have to have the same case in the glob and the path.
- Globs longer than 4096 bytes match nothing and are listed in `problems`. The specification asks for at least 1024. Numbers in `{1..9}` have at most 18 digits.
- Keys are held in a `Map`, which Blood does not protect against keys chosen to make it slow.
- It does not write files, and does not keep comments.

## How it was tested

- **The [official tests](https://github.com/editorconfig/editorconfig-core-test)** (commit `895b3a6`), through a small command line program: 203 of 203 pass. Three of them check that program or the test tools, not this package. For versions before 0.9.0 that program uses `written`, which one of the tests needs.
- **Generated globs:** 934,160 pairs of a glob and a path gave the same answer as a regular expression made from the glob by a separate Python script. 98,636 of them were matches. All braces in these globs were closed. A second script, by a reviewer who did not write the package, did the same with braces and brackets that are often not closed: 240,000 pairs, 73,167 matches, no difference.
- **The [C library](https://github.com/editorconfig/editorconfig-core-c)** (commit `9455607`): 187,596 of 188,280 pairs gave the same answer. The other 684 are all in globs with a number range, which the C library reads differently: it does not try fewer digits, so `{1..6}**` does not match `12` there, and `{0..3}` does not match `0`. Letters such as `é`, braces like `{x{a,b}}` and braces or brackets without a partner were kept out of this comparison, since the two are known to differ there.
- **Broken input:** 15,990 files of random characters, with 20 paths each, did not crash it.
- **Long globs:** nested braces, many stars and many numbers, up to 4096 bytes, took less than 0.1 seconds each on a path of 4,000 characters.

Windows, macOS and use inside an editor were not tested.
