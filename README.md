<p align="center"><img src="assets/banner.svg" alt="Chessy — Play. Learn. Improve." width="100%"></p>

<p align="center">[English](README.md) | <a href="README.ru.md">Русский</a></p>
<p align="center"><img src="assets/logo.svg" width="64" alt="Chessy logo"></p>

<p align="center"><a href="../../actions/workflows/release.yml"><img src="https://img.shields.io/github/actions/workflow/status/ThatPawsAtYou/Chessy/release.yml?label=build" alt="Build"></a> <img src="https://img.shields.io/badge/Windows-Installer-0078D4?logo=windows"> <img src="https://img.shields.io/badge/Android-APK-3DDC84?logo=android"> <img src="https://img.shields.io/badge/License-MIT-blue"> <img src="https://img.shields.io/badge/Chess.js-rules-6366F1"></p>

**Chessy** is a dark, focused chess board for playing, exploring positions, and training tactics. The same React + TypeScript application can run in a browser, as a Windows desktop app, or inside an Android shell.

> This repository is an actively evolving starter release. The UI supports legal chess moves, local game setup, move history, board orientation, and puzzle positions. Deep Stockfish evaluation, cloud accounts, annotated PGN analysis and timed clocks are not yet wired up; the Engine panel explicitly indicates this.

## Features

| | Capability | Status |
|---|---|---|
| ♟ | Legal chess and check/checkmate/draw status (`chess.js`) | Available |
| ↔ | Board rotation, legal-move dots, move history, undo and reset | Available |
| ♙ | Local play against a basic computer opponent with configurable strength setting | Available (random legal move selection) |
| ✦ | Offline tactical puzzle positions | Starter set |
| ◉ | Dark responsive desktop and mobile layouts | Available |
| ⚙ | Native Windows packaging (Electron) and Android shell (Capacitor) | Build configured |
| 🧠 | Stockfish WASM, multi-PV, accuracy and evaluation chart | Planned; engine not bundled |

### Move classification legend

| Mark | Label | Color |
|:--:|---|---|
| !! | Brilliant | `#1BADA6` |
| ! | Great move | `#5C8BB0` |
| ★ | Best move | `#96BC4B` |
| ✓ | Excellent / Good | `#96AF8B` |
| 📖 | Book move | `#A88865` |
| ?! | Inaccuracy | `#F7C631` |
| ? | Mistake | `#E6912C` |
| ?? | Blunder | `#CA3431` |

Move tagging is a presentation legend only in this starter; automated centipawn-loss classification requires the planned engine integration.

## Preview

The app's responsive interface is designed to adapt from desktop analysis to touch-sized mobile play. Launch locally to view the live board; repository mockup assets are planned separately.

## Install

Download the latest release assets from **GitHub Releases**:

- **Windows:** `Chessy-Setup-x64.exe` (NSIS installer).
- **Android:** `Chessy-Android.apk` (debug-signed APK; allow installation from your chosen source).

Release builds are produced when a `v*` tag is pushed. Android output is currently a debug APK for easy testing, not a Play Store-signed production package. Configure signing secrets and a release build type before public distribution.

## Develop and build

Requirements: Node.js 20+, npm; for Android, Android Studio/SDK and Java 21; for Windows packaging, a Windows host (or the workflow).

```bash
npm ci
npm run dev                  # browser at http://localhost:5173
npm run build                # typecheck + production web build
npm run desktop:build        # Windows NSIS installer (run on Windows)
npx cap add android          # first Android setup only
npm run android:sync
# Open android/ in Android Studio, or: cd android && ./gradlew assembleDebug
```

## Architecture

- **UI/rules:** React, TypeScript, Vite, `chess.js`.
- **Windows:** Electron + electron-builder / NSIS.
- **Android:** Capacitor Android.
- **Brand:** `assets/logo.svg` and `assets/banner.svg`.

Contributions and issue reports are welcome. See [README.ru.md](README.ru.md) for Russian.