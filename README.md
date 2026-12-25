# blood-contrib

Community packages for [Blood](https://github.com/anomalyco/blood). Pull requests are welcome.

Blood itself does not take outside pull requests. If you wrote something useful for it, or want to, it can live here with tests, CI and releases already set up.

This is a community project. It is not part of Blood, and the Blood team does not run or endorse it.

## Packages

| Package | What it does | Maintainer |
|---|---|---|
| [dockerfile](packages/dockerfile) | Reads Dockerfiles into their instructions | @yuseferi |

To use one:

```sh
blood pkg add github:yuseferi/blood-contrib@v0.1.0 --path packages/dockerfile
```

Blood is pre-alpha and changes often. This repository is tested with Blood 0.0.23.

## Add yours

You need [Blood](https://github.com/anomalyco/blood#get-started) 0.0.23. Fork and clone this repository, then:

```sh
./new my_package "What it does." your-github-name   # makes the files, with a test that passes
./check my_package                                  # runs what CI runs
```

Add a row to the table above and open a pull request. It does not have to be finished: a draft is a fine way to ask for help. The few rules are in [CONTRIBUTING.md](CONTRIBUTING.md).

No idea yet? Pick one from [packages people want](https://github.com/yuseferi/blood-contrib/issues?q=is%3Aissue+is%3Aopen+label%3A%22package+wanted%22), or [suggest one](https://github.com/yuseferi/blood-contrib/issues/new/choose).

Would you rather keep your package in your own repository? That works just as well. Publish it on [blood.supply](https://blood.supply/registry/), which anyone can do.

## License

[MIT](LICENSE), unless a package's README says otherwise. Parts of this repository were written with AI assistance.
