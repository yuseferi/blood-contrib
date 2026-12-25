# dockerfile

Reads Dockerfiles into their instructions, with flags, arguments, heredocs, comments and line numbers.

Maintainer: @yuseferi

```sh
blood pkg add github:yuseferi/blood-contrib@v0.2.0 --path packages/dockerfile
```

```blood
let file = dockerfile.parse("FROM alpine:3\nRUN --network=none make\n")?
for i in file.instructions {
    std.sys.Stdio.write_out("${i.line}: ${i.name} ${std.text.join(i.args, " ")}\n")?
}
```

`parse` fails with `dockerfile.Error`, which has a line and a reason. `File` and what is in it can be written as JSON with `std.json.encode`: see [the example](../../examples/dockerfile-json/main.blood).

Quotes are kept in `ENV`, `LABEL`, `ARG` and `WORKDIR` values, because whether they matter depends on the variables in them. `dockerfile.unquote` removes them. Variables are not replaced.

## How it was tested

The results were compared with the parser of [BuildKit](https://github.com/moby/buildkit) 0.26.0, which Docker uses, on 709 Dockerfiles from GitHub and the files of BuildKit's own parser tests. They were the same for every file, apart from the differences below.

## Differences from BuildKit

- For instructions Docker does not know, `args` has the rest of the line. BuildKit drops it.
- The heredocs of an `ONBUILD RUN` are on the inner instruction.
- Comments that are indented lose their `#` too.
- Letters outside ASCII are kept in flags. BuildKit garbles them.
- The source has to be UTF-8, since it is a `str`.

The code follows BuildKit's parser, which has [its own license](LICENSE.buildkit) (Apache 2.0).

It only splits the file up. It does not tell you that `FROM` is missing or that a flag does not exist.
