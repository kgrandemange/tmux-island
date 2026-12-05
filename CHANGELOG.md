# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.2.2] - 2026-12-05

### Added
- Crush, Qwen Code and GitHub Copilot CLI are now detected in tmux panes (by process, like the other non-Claude agents).

## [1.2.1] - 2026-12-05

### Fixed
- Closing the island with the keyboard shortcut no longer makes it disappear until the next hover (seen on an external display).

## [1.2.0] - 2026-12-01

### Changed
- Releases are now a universal binary (Apple Silicon and Intel). `scripts/package.sh` builds both architectures and
  checks that both are present. The Intel half has been run under Rosetta only, not on a real Intel Mac.

## [1.1.3] - 2026-11-26

### Fixed
- Closing the island with `Esc` (or `⌃⌥Space`) now gives the keyboard back to the window you were in, so you can type
  right away without clicking it again.

## [1.1.2] - 2026-11-26

### Fixed
- A dot that went from idle (grey) to working stayed still until the island was hovered. The animation now restarts
  whenever the agent's state changes, and the pulse speed follows the state.

### Added
- `⌃⌥J` with no agent to handle now brings back the last terminal you were in, instead of opening the island.
- `scripts/check-terminal-focus.sh`: checks that a click brings the right window (and tab, on iTerm2) to the front.
  Verified on iTerm2 and Terminal.app; the README now has a terminal compatibility table.
- `--jump-session` debug flag (with `--demo-server`) that runs the real jump code.

## [1.1.1] - 2026-11-21

### Fixed
- The "+N" counter of the compact island was cut by the edge of the island with 7 or more agents. It now always fits
  (up to six dots, then four dots and the counter).
- With many sessions, the bottom of the expanded island (the sessions and the shortcuts) was pushed out of its window.
  The list of sessions now scrolls after five rows.

### Added
- An "All agents" row in the expanded island when the compact island cannot show every agent: one dot per agent,
  with the agent's name on hover and a click to jump to it.

## [1.1.0] - 2026-11-21

### Added
- **English interface**: every text now exists in English and French and follows the system language (English is the
  fallback). Adding a language only needs a new `Localization/<code>.lproj` folder (see CONTRIBUTING.md).
- Keyboard first: agents are selected with `1`-`9` by physical key, so layouts that need Shift for digits (French
  AZERTY) work without it, keypad included.
- Demo GIFs, a "Keyboard first" section and the blue "in the background" state in the README and the website.

### Changed
- The macOS permission prompt for controlling iTerm2 / Terminal is localized too.
- Website and README screenshots are shown in the visitor's language.

## [1.0.0] - 2026-11-21

First stable release, and the source code is now open under the MIT license.

### Added
- Open source (MIT), contribution guide, security policy, issue templates, continuous integration, and releases built by
  GitHub Actions from the tagged commit.
- A calm **"in the background"** state (blue ring) for agents whose turn is over but whose background shells or
  sub-agents are still running, with no false "done" alert.
- A smoother open/close animation: the island morphs open with a soft bounce, and closes faster and calmer.
- A demo environment (`scripts/demo`) and a presentation video built from fictional data.

### Security
- Security review before opening the code. Hardened: out-of-range process ids and malformed Claude session files can no
  longer crash the app; session ids are validated before building transcript paths; tty names are validated and escaped
  before reaching AppleScript; the `--demo-server` name cannot escape tmux's socket directory; only sockets owned by
  you are used; the state directory is private (0700); the hook script validates every input it writes; the hook
  installer quotes paths and keeps the permissions of `settings.json`; the website has a content security policy.

### Changed
- Code comments are in English, large files were split and dead code removed (no behavior change).
- The Homebrew cask now downloads from this repository's releases; the website is served from `docs/` of this repository.


## [0.1.2] - 2026-11-21
- Smoother open/close animation.

## [0.1.1] - 2026-11-20
- Agents with background shells are shown as "in the background".

## [0.1.0] - 2026-11-20
- First public build: island around the notch, agent states from Claude Code's session status, hooks and screen
  detection, one-click jump to the right tmux pane, permission choices, pane preview, history, focus mode, multi-display,
  configurable global shortcuts, several tmux servers.
