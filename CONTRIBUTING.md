# Contributing

Small pull requests are easiest to review. You can always open an issue or a draft first.

## A new package

`./new` makes a folder in `packages/` and adds it to the README. `./check NAME` tells you what is missing. To be merged, a package needs:

1. **A use beyond one program.** It should also not be something [Blood already has](https://github.com/anomalyco/blood/blob/dev/pkg/README.md).
2. **Tests.** If a well-known tool or specification does the same thing, compare with it and say how in the README. Use made-up or public files, never private ones.
3. **A short README** with an example, what it cannot do and a `Maintainer: @you` line.
4. **Only the access it needs.** Most packages can keep `caps: []`. If yours needs files or the network, say why.
5. **A license that allows it.** What you add is under the MIT license. If you follow someone else's code, name the project and include its license.

AI help is fine. You should still understand the code, because you will be asked about it. Agents find their instructions in [AGENTS.md](AGENTS.md).

Please leave `version` out of `package.blood`. All packages share the version of this repository.

### If your package needs another one

Run `blood pkg add NAME` in the folder of your package, and commit the `package.lock` it writes at the top of the repository.

## A change to a package

Its maintainer is named in its README and gets the first say. Add a test that fails without your change.

## Being a maintainer

You look at the issues and pull requests for your package when you have time. If you stop, say so and someone else can take over. If a new version of Blood breaks a package and nobody can fix it, it is taken out of the next release. Older tags keep working with the Blood version they were made for.

## Releases

Everything is released together with a tag such as `v0.2.0`. Until 1.0, a new middle number can break code that uses a package, and the release notes say how.
