# Contributing to Anvil

Thanks for your interest in Anvil! Contributions of all sizes are welcome.

## Before you start

- **Open an issue first** for anything bigger than a small fix, so we can agree on the approach before you put in the work.
- **Keep pull requests small and focused.** One change per PR is much easier to review.
- **Use [Conventional Commits](https://www.conventionalcommits.org/)** for commit messages and PR titles, e.g. `fix: handle empty input` or `feat: add export command`.
- **Be kind.** This project follows the [Code of Conduct](CODE_OF_CONDUCT.md).
- **Security issues:** please don't open a public issue. See [SECURITY.md](SECURITY.md).

## Development

Anvil is a macOS SwiftUI app. You need Xcode and [XcodeGen](https://github.com/yonaskolb/XcodeGen) (`brew install xcodegen`).

```sh
./scripts/dev                  # generate Anvil.xcodeproj from project.yml and open it
./scripts/dev --generate-only  # regenerate the project without opening it
xcodebuild -project Anvil.xcodeproj -scheme Anvil -derivedDataPath /tmp/anvil-derived build
./scripts/test-packages        # swift test for every package in Packages/
```

Open `Anvil.xcodeproj` (not the repo folder) and run the `Anvil` scheme. `project.yml` is the source of truth for the app project, so edit it rather than the generated project settings.

CI (`.github/workflows/ci.yml`) tests each package in `Packages/` on macOS: `swift test --package-path Packages/<name>`, or `xcodebuild test -scheme <name> -destination 'platform=macOS'` for `AnvilEditor` and `AnvilUI`. For UI work, please also follow the checklists in `docs/pr-checklists/`.

## License

By contributing, you agree that your contributions will be licensed under the MIT License, the same licence as the project (see [LICENSE](LICENSE)).
