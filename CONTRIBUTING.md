# Contributing to kadr

Thanks for helping. This covers every kadr repository that has no
CONTRIBUTING file of its own: kadr-ui, kadr-captions, kadr-photos, kadr-audio,
kadr-persistence, kadr-cli, kadr-skills and Kadr Studio. kadr itself has
[its own](https://github.com/SteliyanH/kadr/blob/main/CONTRIBUTING.md), with
more about the library's tooling.

## Before you start

- **Questions** go to [kadr's Discussions](https://github.com/SteliyanH/kadr/discussions).
- **A bug fix** can go straight to a pull request. An issue first helps if the
  fix isn't obvious.
- **A new feature** is easier to land if an issue or a discussion agreed on it
  first, so nobody spends a weekend on something that won't be merged.

## Making a change

1. Fork the repository and clone your fork.
2. Branch off `develop`, not `main`: `git checkout develop && git checkout -b fix/short-name`.
   `main` only moves on a release.
3. Make the change, with tests.
4. Run the tests. For the Swift packages that is `swift test`, with Xcode 26
   (Swift 6.2) or later. For Kadr Studio, run its test scheme in Xcode.
5. Add an entry under `[Unreleased]` in `CHANGELOG.md`.
6. Open a pull request **into `develop`**. The template asks for what changed
   and why.

Some repositories check that their docs match the code. If you change an
example in the README or a DocC article and the repository has
`Tools/readme-snippets.sh`, run it and commit what it writes; kadr-skills has
`Tools/snippets.py` for the same job. CI says which script to run when one is
out of date.

## Guidelines

- Keep a pull request to one fix or one feature.
- Public types are `Sendable`, and code builds in the Swift 6 language mode.
- Don't add a dependency without discussing it first.
- Follow the code around you for style and naming.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/):
  `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`, `ci:`.

## Licence and the CLA

Every kadr repository is released under the Apache License 2.0.

On your first pull request, a bot asks you to sign the
[Contributor License Agreement](https://github.com/SteliyanH/kadr/blob/main/CLA.md)
by replying with a comment. You sign it once, and it covers every kadr
repository and everything you contribute afterwards.

It doesn't transfer ownership: you keep the copyright in your work and can use
it anywhere else, including in your own commercial products. It grants the
right to offer your contribution under other licence terms in future, which
the Apache licence alone does not.

## Conduct

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
