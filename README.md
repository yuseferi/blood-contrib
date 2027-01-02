# blood-contrib

Community packages for [Blood](https://github.com/anomalyco/blood). Pull requests are welcome.

Blood itself does not take outside pull requests. If you wrote something useful for it, or want to, it can live here with tests, CI and releases already set up.

This is a community project. It is not part of Blood, and the Blood team does not run or endorse it.

## Packages

| Package | What it does | Maintainer |
|---|---|---|
| [accept](packages/accept) | Reads the HTTP headers Accept, Accept-Language and Accept-Encoding, and picks the best offer | @danyalyrn |
| [bencode](packages/bencode) | Reads and writes bencode, the format of BitTorrent files | @danyalyrn |
| [dockerfile](packages/dockerfile) | Reads Dockerfiles into their instructions | @yuseferi |
| [editorconfig](packages/editorconfig) | Reads EditorConfig files and finds the settings for a path | @zakarm |
| [glob](packages/glob) | Matches file paths against glob patterns (*, **, ?, [a-z]) | @PriyanujBora |
| [icalendar](packages/icalendar) | Reads and writes iCalendar events (.ics) and expands common recurrence rules | @Slavov88 |
| [ini](packages/ini) | Reads and writes INI files, with sections, comments, quoted values and line numbers in errors | @yuseferi |
| [multipart](packages/multipart) | Reads and writes multipart/form-data bodies with size and part limits | @PriyanujBora |
| [plist](packages/plist) | Reads and writes Apple XML and binary property lists | @Slavov88 |
| [robots](packages/robots) | Reads robots.txt and says whether a crawler may open a page | @el-noir |
| [shellwords](packages/shellwords) | Splits POSIX shell command lines into words and quotes words for shell commands | @PriyanujBora |
| [stun](packages/stun) | Encodes and decodes STUN messages (RFC 8489) for IPv4 and IPv6 | @PriyanujBora |
| [ulid](packages/ulid) | Encodes, decodes, and orders 128-bit ULIDs (Crockford Base32) | @PriyanujBora |
| [vcard](packages/vcard) | Reads and writes vCard 4.0 contact cards (.vcf) | @Slavov88 |

To use one:

```sh
blood pkg add github:yuseferi/blood-contrib@v0.3.0 --path packages/dockerfile
```

Blood is pre-alpha and changes often. This repository is tested with Blood 0.0.23.

## Add yours

Fork and clone this repository, and [install Blood](https://github.com/anomalyco/blood#get-started) 0.0.23. Then choose how you want to work.

### Write it yourself

```sh
./new            # asks three questions, then makes the files, with a test that passes
./check my_name  # says what is still missing, and runs what CI runs
```

### Let a coding agent write it

Open the repository in Claude Code, Codex, OpenCode or another agent, and change this to what you need:

```text
Read AGENTS.md, then add a package called ini that reads and writes INI files.
My GitHub name is YOUR_NAME. Show me the functions you plan before you write them.
Stop when ./check passes, and tell me what you did not test.
```

[AGENTS.md](AGENTS.md) has the steps, the rules and the Blood mistakes that agents make most. Read the result before you send it, because you will be asked about it.

### Send it

Open a pull request. It does not have to be finished: a draft is a fine way to ask for help. The few rules are in [CONTRIBUTING.md](CONTRIBUTING.md).

**No idea yet?** Pick one from [packages people want](https://github.com/yuseferi/blood-contrib/issues?q=is%3Aissue+is%3Aopen+label%3A%22package+wanted%22), or [suggest one](https://github.com/yuseferi/blood-contrib/issues/new/choose).

## Packages elsewhere

Your own repository is just as good a home for a package. You can publish it on [blood.supply](https://blood.supply/registry/) and add it here:

| Package | What it does | By |
|---|---|---|
| [blood-brotli](https://github.com/arch-fan/blood-brotli) | Compresses with Brotli | @arch-fan |
| [blood-woff](https://github.com/adonm/blood-woff) | Decodes WOFF and WOFF2 web fonts | @adonm |
| [jxl.blood](https://github.com/jfalava/jxl.blood) | Reads and writes JPEG XL images | @jfalava |

These are not tested here.

## License

[MIT](LICENSE), unless a package's README says otherwise. Parts of this repository were written with AI assistance.
