# robots

Reads robots.txt and says whether a crawler may open a page, following [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309).

Maintainer: @el-noir

```blood
let file = robots.parse("User-agent: *\nDisallow: /private/\nAllow: /private/help.html\n")
assert file.allows("ExampleBot", "https://example.com/about.html")
assert !file.allows("ExampleBot", "https://example.com/private/data.html")
assert file.allows("ExampleBot", "/private/help.html")
if file.rule_for("ExampleBot", "/private/data.html") is .Some(rule) {
    assert rule.pattern == "/private/" && rule.line == 2
}
```

You download the file yourself and pass its text, so the package needs no access to the network.

## Functions

- `parse(src) -> File`: reads the text. It never fails: lines that make no sense are skipped, as the RFC asks.
- `File.allows(agent, url) -> bool`: whether the crawler may open the page. `agent` is the short name of the crawler, such as `ExampleBot` or `ExampleBot/2.1`, and not the whole `User-Agent` header. `url` is a whole URL, or a path that starts with `/`.
- `File.rule_for(agent, url) -> Option<Rule>`: the line that decides, or nothing if no line is about that page.

`File` has `groups`, each with `agents` and `rules` (`allow`, `pattern`, `line`), and `sitemaps`, in the order of the file.

## The rules it follows

- The groups with the name of the crawler count, all of them together. The groups for `*` only count if there are none. Names are compared whole and without regard to case, so `Example` is not `ExampleBot`.
- The longest pattern that matches wins. If an `Allow` and a `Disallow` are equally long, the `Allow` wins. A page that no pattern matches is allowed, and so is `/robots.txt`.
- `*` is any text, and `$` at the end of a pattern is the end of the URL. Paths are case-sensitive.
- `/é`, `/%C3%A9` and `/%c3%a9` are the same, and so are `/a` and `/%61`. `/%2F` is not the same as `//`.
- Only an `Allow` or `Disallow` line ends a list of `User-agent` lines. Empty lines, `Sitemap` and unknown lines do not.
- Lines end with `\n`, `\r\n` or `\r`. A byte order mark at the start is skipped.

## Limits

- It does not download anything. The RFC also says what to do when that goes wrong: everything is allowed after a 4xx status, and nothing after a 5xx.
- `Crawl-delay` and other lines that are not in the RFC are skipped. So are misspelled names such as `Dissallow`, and lines without a `:`.
- Google also reads `Allow: /index.html` as `Allow: /$`. This package does not.
- In a URL, marks such as `:` are not the same as their escapes such as `%3A`. The RFC has an example where they are.
- The size of the input is not limited. Cut off a file from a stranger before you parse it. The RFC asks to read at least 500 KiB. A file of that size that was made to be slow took one second for one URL of 2,000 characters.

## How it was tested

5,000 generated files with 12 URLs each were compared with each of these, without a difference in the 60,000 answers:

- **[gpyrobotstxt](https://pypi.org/project/gpyrobotstxt/) 1.0.0**, a Python port of Google's parser: groups, lists of names, wildcards, comments, unknown lines and all line ends. The files had no escaped letters such as `%61`, which it does not read.
- **[Protego](https://pypi.org/project/Protego/) 0.7.0**, the parser of Scrapy: the same, with escaped letters. The files had no unknown lines, byte order marks, or marks such as `:` and `?`, because Protego treats those differently.
- **`urllib.robotparser` of Python 3.13**: files without wildcards, with one group for each name and the longest rule first, since it takes the first rule that matches.

The tests have the examples of sections 2.2.2, 2.2.3 and 5 of the RFC, except the one in Limits. 20,000 files of random junk were read without a crash. Only Linux was tested.
