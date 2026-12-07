# Torbyn: released versions

**The trust layer for your AI workspace.**

![Latest version](https://img.shields.io/github/v/release/diegoai-dev/torbyn-releases?sort=semver&label=version)

[Español](README.es.md) · [Website](https://torbyn.com/en) · [Request early access](https://torbyn.com/en/acceso-anticipado) · [Changelog](CHANGELOG.md)

## What it is and who it's for

Torbyn is a Windows desktop app that opens your coding agents in real
terminals, all in one window and with the same project context. It is for
people who work with several agents at once and already use those tools with
their own account. This repository only publishes Torbyn's installers and
updates; it does not contain its source code. The full presentation is in
[`diegoai-dev/torbyn-app`](https://github.com/diegoai-dev/torbyn-app).

## What it does

- **The context, once:** you write it and Torbyn delivers it in each tool's
  rules file (Claude Code, Codex, Gemini CLI, OpenCode and Droid).
- **A folder per agent:** the project folder, its own worktree, a new folder
  or an existing one.
- **Reserved paths and work contract:** **in Claude Code they are enforced**
  (edits to another agent's path are blocked); **in the other tools they are
  an instruction**, and Torbyn warns you if an agent steps out. What an agent
  changes with terminal commands (Bash) is not stopped.
- **Each agent's changes**, file by file, and your Claude Code quota.

Torbyn includes no AI: each tool uses your own account.

## Installation

**Requirements:** 64-bit Windows 11 (Windows 10 not yet tested); the tools
you want to use, installed and signed in with your account; and Git for
Windows, for the worktrees and for reserved paths to be enforced in Claude
Code.

1. **Request early access** at <https://torbyn.com/en/acceso-anticipado>. The
   download isn't public: we send you the installer,
   `Torbyn-Setup-X.Y.Z.exe`, together with its `SHA256SUMS.txt`.
2. **Check its SHA-256** before opening it. In PowerShell, from the folder
   where you saved it:

   ```powershell
   Get-FileHash .\Torbyn-Setup-X.Y.Z.exe -Algorithm SHA256
   ```

   The result must match that file's line in the `SHA256SUMS.txt` you
   received with the installer. If it doesn't match, don't open it and
   write to us.
3. **Open it.** The installer isn't code-signed yet, so Windows SmartScreen
   may show “Windows protected your PC”. If the SHA-256 matches, choose “More
   info” and then “Run anyway”.
4. **Installing takes one click** and is for your user only. When it
   finishes, Torbyn opens: sign in, or create your account with your email
   and a password.

## Updates

Torbyn updates itself from this repository. Before installing an update, it
checks its integrity and its signature; if either check fails, it doesn’t
install it.

What changes in each version: [changelog](CHANGELOG.md).

## Early access and contact

Torbyn is onboarding its first users. Request early access at
<https://torbyn.com/en/acceso-anticipado> and we'll send you the installer.

Contact: <hello@torbyn.com> · <https://torbyn.com/en>

## Security

If you find a vulnerability, don't post it in an issue: follow
[SECURITY.md](SECURITY.md).

## Trademarks and legal notices

Torbyn and the files in this repository: all rights reserved.

Claude Code, Codex, Gemini CLI, OpenCode and Droid are trademarks of their
respective owners. Torbyn is an independent product: it is not affiliated
with, endorsed by, or sponsored by them. Names are used only to identify the
tools it works with.
