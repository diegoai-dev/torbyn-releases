# Torbyn

![Latest version](https://img.shields.io/github/v/release/diegoai-dev/torbyn-releases?sort=semver&label=version)

[English](#english) · [Español](#español)

## English

Torbyn is the trust layer for AI agents, starting with agents that write code.

**This repository** distributes the installers and signed updates of the
Windows app. It does not contain the source code. If you are looking for the
app, go to [torbyn.com](https://torbyn.com/en): it is in early access.

**What the app does today**

- Each agent can work in its own copy of the project (a git worktree).
- In Claude Code, Torbyn blocks file edits in paths reserved for another
  agent. This needs Git for Windows.
- In other tools (Codex, Gemini CLI, OpenCode, Droid) the reservation is an
  instruction, not a block.
- Shell commands are not covered.

**In development, not available yet**

- Deciding before an agent acts, shell commands included.
- Signed receipts that can be verified offline.

Torbyn includes no AI: each tool uses your own account.

### Install and verify

**Requirements:** 64-bit Windows 11 (Windows 10 not tested); the agent tools
you want to use, already installed and signed in; and Git for Windows.

1. [Request early access](https://torbyn.com/en/acceso-anticipado).
2. Check the installer before opening it. In PowerShell, from the folder where
   you saved it:

   ```powershell
   Get-FileHash .\Torbyn-Setup-X.Y.Z.exe -Algorithm SHA256
   ```

   The result (upper or lower case) must match that file's line in the
   `SHA256SUMS.txt` attached to that version in Releases. **If it doesn't
   match, don't open it.**
3. The installer isn't code-signed yet, so Windows SmartScreen may show
   “Windows protected your PC”. If the SHA-256 matches, choose “More info” and
   then “Run anyway”.

**Latest version:**
[Releases](https://github.com/diegoai-dev/torbyn-releases/releases/latest) ·
[Changelog](CHANGELOG.md)

**Links:** [torbyn.com](https://torbyn.com/en) ·
[Public repository](https://github.com/diegoai-dev/torbyn-app) ·
[Torbyn before 17 December 2026](https://github.com/diegoai-dev/torbyn-app/releases/tag/antes-del-giro-2026-12-17)

**Contact:** <hello@torbyn.com>. To report a vulnerability, follow
[SECURITY.md](SECURITY.md).

## Español

Torbyn es la capa de confianza para agentes de IA, empezando por los agentes
que escriben código.

**Este repositorio** distribuye los instaladores y las actualizaciones firmadas
de la app de Windows. No contiene el código fuente. Si buscas la app, ve a
[torbyn.com](https://torbyn.com): está en acceso anticipado.

**Lo que hace hoy la app**

- Cada agente puede trabajar en su propia copia del proyecto (un worktree de
  git).
- En Claude Code, Torbyn bloquea las ediciones de archivos en rutas reservadas
  para otro agente. Requiere Git para Windows.
- En otras herramientas (Codex, Gemini CLI, OpenCode, Droid) la reserva es una
  instrucción, no un bloqueo.
- Los comandos de shell no están cubiertos.

**En desarrollo, todavía no disponible**

- Decidir antes de que un agente actúe, comandos de shell incluidos.
- Recibos firmados y verificables sin conexión.

Torbyn no incluye IA: cada herramienta usa tu propia cuenta.

### Instalación y verificación

**Requisitos:** Windows 11 de 64 bits (Windows 10 sin probar); las herramientas
de agentes que quieras usar, ya instaladas y con la sesión iniciada; y Git
para Windows.

1. [Pide acceso anticipado](https://torbyn.com/acceso-anticipado).
2. Comprueba el instalador antes de abrirlo. En PowerShell, desde la carpeta
   donde lo guardaste:

   ```powershell
   Get-FileHash .\Torbyn-Setup-X.Y.Z.exe -Algorithm SHA256
   ```

   El resultado (en mayúsculas o minúsculas) tiene que coincidir con la línea
   de ese archivo en el `SHA256SUMS.txt` adjunto a esa versión en Releases.
   **Si no coincide, no lo abras.**
3. El instalador todavía no está firmado con código, así que Windows
   SmartScreen puede mostrar «Windows protegió su PC». Si el SHA-256 coincide,
   pulsa «Más información» y después «Ejecutar de todas formas».

**Última versión:**
[Releases](https://github.com/diegoai-dev/torbyn-releases/releases/latest) ·
[Registro de cambios](CHANGELOG.es.md)

**Enlaces:** [torbyn.com](https://torbyn.com) ·
[Repositorio público](https://github.com/diegoai-dev/torbyn-app) ·
[Torbyn antes del 17 de diciembre de 2026](https://github.com/diegoai-dev/torbyn-app/releases/tag/antes-del-giro-2026-12-17)

**Contacto:** <hello@torbyn.com>. Para reportar una vulnerabilidad, sigue
[SECURITY.md](SECURITY.md).

---

All rights reserved. Claude Code, Codex, Gemini CLI, OpenCode and Droid are
trademarks of their respective owners; Torbyn is not affiliated with them.
