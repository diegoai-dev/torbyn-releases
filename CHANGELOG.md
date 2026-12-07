# Changelog

The changes in Torbyn that you can see or use, newest version first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## [0.1.10] - 2026-12-06

### Added
- Creating an account asks you to accept the Terms and the Privacy Policy with two checkboxes.
- When the legal documents change, Torbyn asks you to accept the new version or sign out. If your account hasn't accepted the current version yet, it asks when you sign in with a connection.
- Links to the Terms, Privacy and Cookies pages on the sign-in screen.

### Changed
- Your plan shows as "Early access": there's no charge yet.
- The welcome screen has a new tagline.
- 0.1.9 can no longer create accounts: use 0.1.10 to create one. Signing in to an account you already have works the same.
- Security improvements.

## [0.1.9] - 2026-11-16

### Changed
- The sign-in screen, redesigned: a welcome screen with "Sign in" and "Create account", and a card with the brand on one side and the form on the other.
- Torbyn's tagline appears on the sign-in card and in "About".
- The installer takes one click, with no steps, carries Torbyn's brand and speaks the language of Windows (English or Spanish).

### Fixed
- A terminal opened in a narrow cell no longer keeps the wrong size.

## [0.1.8] - 2026-11-06

### Added
- The window speaks English and Spanish. The language is chosen in Settings (automatic from Windows, English or Spanish) and changes at once, without closing the terminals.
- A work contract per project: paths reserved for an agent, read-only paths and, if you want, the only paths an agent may write in. In Claude Code it is enforced; in the other tools it is delivered as an instruction. Each terminal shows the state of the contract.

### Changed
- First version connected to Torbyn's online service. Coming from 0.1.7, you have to sign in again.

### Fixed
- Torbyn recognises a broken worktree with git 2.56 too.

## [0.1.7] - 2026-10-21

### Added
- A Settings panel, with search: notices, account and "About".
- A "Terminal" page in Settings: text size and font, scrollback and cursor of the terminals.
- "Other model…": in Claude Code you can type the name of any model.
- Each agent chooses where it works: the project folder, its own worktree, a new folder or an existing one.
- "Don't show again" on the trust note.

### Changed
- In Claude Code, reserved paths are enforced live: a path assigned later is respected on the next edit, without restarting.
- The "Reserved paths" texts say exactly what they cover and what they don't.
- "Opening…" stays until the terminal shows something, and if it takes long it changes to "Still opening… your computer is slow".
- Terminals open one at a time, without freezing the window.

### Fixed
- The window appears at startup even if the system is slow to report that it's ready.
- In the sidebar, a project's name opens it and the arrow folds it.

## [0.1.6] - 2026-10-11

### Changed
- Torbyn carries its own icon and name on the executable, the installer, the shortcuts and the window.
- Launching agents is faster: Torbyn asks git only once per folder.
- A folder where git can't work is no longer treated as a folder without git, and Torbyn warns you if one of its files is left unexcluded in a repository.

## [0.1.5] - 2026-10-09

### Added
- Your session survives closing Torbyn and updates. Offline, you get in with the saved session and Torbyn tells you so.

## [0.1.4] - 2026-10-08

No visible changes for people using Torbyn.

## [0.1.3] - 2026-10-08

### Added
- "Restart to update": when a new version only changes the code, Torbyn updates in a few seconds. Otherwise it installs in full.

## [0.1.2] - 2026-10-04

No visible changes for people using Torbyn: it was released to test the automatic update.

## [0.1.1] - 2026-10-04

First released version.

### Added
- Sign in and sign up with email and password.
- The Code section: a grid of terminals that fills the window, and a launcher to open several agents at once (Claude Code, Codex, Gemini CLI, OpenCode, Droid or a plain terminal).
- Projects with a folder; each agent can work in its own git worktree.
- The context is written once and delivered to each tool with a verified rules file.
- Reserved paths per agent. In Claude Code, edits to them are blocked; in the other tools they are an instruction.
- Your Claude Code quota in the sidebar, and a system notification when an agent finishes.
- Automatic updates from the releases repository, with a verified signature.
