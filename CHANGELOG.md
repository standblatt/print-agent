# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.3] - 2026-12-31

### Changed
- The contract test runs against the latest Standblatt release, on every push and once a week, instead of a fixed version raised by Dependabot (by @HB9HIL)
- PDFium bindings (`go-pdfium`) 1.22.0 (by @HB9HIL)
- Desktop app on Wails 3.2.0, the first stable line instead of the beta (by @HB9HIL)
- Frontend packages updated; the Lingui plugins take the vite of the app through `overrides`, so Dependabot raises them again (by @HB9HIL)

## [0.2.2] - 2026-12-13

### Security
- Built with Go 1.27.5, which fixes GO-2026-6859 in `net/http` and GO-2026-6809 in `crypto/x509` (by @HB9HIL)

### Changed
- The contract test runs against Standblatt 0.28.7; Dependabot raises the server version after each server release, so the contract test of its pull request checks the protocol against the new server (by @HB9HIL)

## [0.2.1] - 2026-10-19

### Fixed
- After an in-app update Windows shows the new version under *Settings → Apps*: the installed app updates its entry at start (by @HB9HIL)

## [0.2.0] - 2026-10-19

### Added
- In-app updates on Windows and macOS: the app looks for a new release at start and every six hours, shows *Version X is available* with *Update now* in the window and the tray, and on a click downloads it, checks it against `SHA256SUMS` and restarts with it; releases carry the Mac app as `.app.zip` for it. Linux packages update through the package manager (by @HB9HIL)
- Windows installer `Standblatt-Print-Agent-Setup.exe` in English, German, French and Italian: installs per user without admin rights, with start menu and desktop shortcut and start with Windows, installs the WebView2 runtime if missing and over a running app; the uninstaller keeps the settings (by @HB9HIL)

## [0.1.0] - 2026-10-19

### Added
- Protocol client and run loop of the print agent, moved from the server repository; printing goes through a backend per operating system (by @HB9HIL)
- CUPS backend for Linux and macOS: printers and options from `lpstat` and `lpoptions`, printing with `lp`, all taken from `PATH`; the variables `STANDBLATT_LP`, `STANDBLATT_LPSTAT` and `STANDBLATT_LPOPTIONS` are gone (by @HB9HIL)
- Headless agent `standblatt-print-agent`, configured by `STANDBLATT_URL` and `STANDBLATT_AGENT_TOKEN` (by @HB9HIL)
- CI with gofmt, vet, staticcheck, govulncheck, doc comment check and tests; releases carry the Linux binaries (amd64, arm64) and `SHA256SUMS` (by @HB9HIL)
- Contract test in CI: the agent runs against a pinned Standblatt server image and must report its printers; a wrong token must be refused (by @HB9HIL)
- Makefile with `prepare`, `test` (Go tests and the contract test in Docker) and `clean` (by @HB9HIL)
- Windows backend (`internal/winspool`) for the desktop app: printers, trays and papers from the spooler, PDFs rendered with PDFium in WebAssembly (no CGO, no helper program) and printed through GDI; options `bin`, `paper`, `duplex`, `scale` (default `noscale`) and `color`; Windows CI job that prints through Microsoft Print to PDF (by @HB9HIL)
- Desktop app *Standblatt Print Agent* (`app/`, Wails 3, own Go module) for Windows: scaffold with a Svelte frontend in English, German, French and Italian, the exe builds without CGO; CI builds it and checks it on Windows (by @HB9HIL)
- The app's core: it pairs ranges by code, keeps their tokens in a settings file only the user can read, runs an agent per range on the Windows spooler (CUPS on macOS), prints a local test page and logs to a file it rotates at 1 MB (by @HB9HIL)
- The app's window: per range whether it prints (connected, printers missing, no connection, removed in Standblatt) with its last jobs, connecting a range by code with a button that opens Standblatt, the printers of the computer with a test page, and under *Advanced* start with the computer, the address of Standblatt and removing a range (by @HB9HIL)
- The app lives in the system tray (green when every range prints, red otherwise, with *Open* and *Quit*), closing the window only hides it, a second start shows the window of the first, and on its first start it turns on starting with the computer, in the tray (by @HB9HIL)
- CI builds the desktop app for every system on every push and releases it with the headless agent: Windows exe, macOS disk images for Apple silicon and Intel, Linux .deb and .rpm for amd64 and arm64 (built on Ubuntu 24.04, so they need its glibc 2.39 or newer), all in `SHA256SUMS`; `make app-dmg` and `make app-linux-packages` build the packages locally (by @HB9HIL)
- The CI log no longer shows Wails' Linux files as errors: the app's bindings are generated from its Windows build, which needs no CGO (by @HB9HIL)
- On macOS a click on the Dock icon shows the hidden window of the app (by @HB9HIL)
- Make targets for the builds: `app` (the desktop app for the system of this computer), `app-windows`, `app-mac` (a bundle signed ad hoc), `app-linux` and `app-headless` (the headless agent) (by @HB9HIL)
- `make dev` runs the desktop app on the developer's computer through `wails3 dev`, without turning on autostart (by @HB9HIL)
- The agent keeps a status for the desktop app: last contact, last error, the server's answer to hello and the last 20 jobs (by @HB9HIL)
- Pairing by code in the agent package (`Agent.Pair`, `Agent.WaitPaired`) for the desktop app: the agent asks the server for a code, waits until a member confirms it on `/connect` and gets its token once (by @HB9HIL)

### Changed
- The contract test runs against Standblatt 0.21.0, prints a test page and pairs through `Agent.Pair` and `Agent.WaitPaired` (by @HB9HIL)
- The agent reports its version and operating system with its printers and logs the club, the range and the printers of the printing setup it does not find; it needs Standblatt 0.21.0 (by @HB9HIL)
- The CUPS backend reports only the tray, paper size and media type options (`InputSlot`, `PageSize`, `MediaType`); other `lp` options remain free text in the printing setup (by @HB9HIL)

### Fixed
- A CUPS printer without options no longer makes the server refuse the whole printer report (by @HB9HIL)
