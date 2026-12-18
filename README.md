# Anvil

[![CI](https://github.com/alliecatowo/anvil/actions/workflows/ci.yml/badge.svg)](https://github.com/alliecatowo/anvil/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Anvil is a macOS app built with SwiftUI and modular local Swift packages. This repo is app-first: the primary development entry point is [`Anvil.xcodeproj`](Anvil.xcodeproj), not the repo folder and not a root Swift package workspace.

## Roadmap and Status

- Canonical execution roadmap: [`ROADMAP_NATIVE_2026.md`](ROADMAP_NATIVE_2026.md)
- UI implementation governance: [`UI_IMPLEMENTATION_GOVERNANCE.md`](UI_IMPLEMENTATION_GOVERNANCE.md)
- Mac UI direction: [`MAC_UI_DIRECTION.md`](MAC_UI_DIRECTION.md)
- Shell vocabulary north star: [`ARCHITECTURE/SHELL_VOCABULARY.md`](ARCHITECTURE/SHELL_VOCABULARY.md)
- Shell standardization backlog: [`ARCHITECTURE/SHELL_STANDARDIZATION_TASKS.md`](ARCHITECTURE/SHELL_STANDARDIZATION_TASKS.md)
- Whole-app truth matrix: [`TRUTH_MATRIX.md`](TRUTH_MATRIX.md)
- Shell model: [`ARCHITECTURE/UX_SHELL.md`](ARCHITECTURE/UX_SHELL.md)
- Provider model: [`ARCHITECTURE/PROVIDER_MODEL.md`](ARCHITECTURE/PROVIDER_MODEL.md)
- Native UI PR checklist: [`docs/pr-checklists/native-ui.md`](docs/pr-checklists/native-ui.md)
- Feature completeness PR checklist: [`docs/pr-checklists/feature-completeness.md`](docs/pr-checklists/feature-completeness.md)
- Older audit/task docs are historical snapshots only and may contain stale completion claims.

## Quick Start

### First-time setup

```bash
xcode-select -p
xcodegen --version
cd anvil
./scripts/dev
```

That will:

1. Generate `Anvil.xcodeproj` from [`project.yml`](project.yml)
2. Open the project in Xcode

### Daily workflow

1. Open [`Anvil.xcodeproj`](Anvil.xcodeproj)
2. Select the `Anvil` scheme
3. Press `Cmd-R`

Do not open the repo root in Xcode. If Xcode opens the folder as a Swift package workspace, you are in the wrong entry point and app lifecycle behavior will be wrong.

## Why This Repo Is Structured This Way

- `project.yml` is the source of truth for the macOS app project.
- `Anvil.xcodeproj` is committed so `Cmd-R` works immediately for contributors.
- `Packages/*` contains the modular Swift packages used by the app.
- There is intentionally no root `Package.swift`, because a root package manifest causes Xcode to treat the repo like a package workspace when you open the folder.
- UI and feature work are governed by the docs above. The intent is that every visible control, shortcut, sidebar row, or command is listed in `TRUTH_MATRIX.md` before it ships; the matrix has no rows yet, so this is a goal rather than something enforced today.

## Common Commands

Generate or refresh the project:

```bash
./scripts/dev --generate-only
```

Open the project:

```bash
open Anvil.xcodeproj
```

Build the app from the command line:

```bash
xcodebuild -project Anvil.xcodeproj -scheme Anvil -derivedDataPath /tmp/anvil-derived build
```

Run deterministic UI-test scenarios and visual screenshots with:

```bash
ANVIL_UITEST_SCENARIO=review-diff xcodebuild -project Anvil.xcodeproj -scheme Anvil -derivedDataPath /tmp/anvil-derived build
```

Supported seed scenarios live in [`Packages/AnvilUI/Sources/App/UITestScenario.swift`](Packages/AnvilUI/Sources/App/UITestScenario.swift).

Run package tests across all local packages:

```bash
./scripts/test-packages
```

## Repo Layout

- `App/` macOS app target sources, assets, and plist
- `Packages/` local Swift packages
- `Tests/UITests/` macOS UI tests for the app target
- `project.yml` XcodeGen source for the app project
- `Anvil.xcodeproj` generated Xcode project committed for normal app development

## Tooling

- Xcode 16+
- Swift 6+
- XcodeGen 2.40+

If Xcode or Swift look outdated in Terminal, make sure the active developer directory points to full Xcode:

```bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
```

## License

[MIT](LICENSE)
