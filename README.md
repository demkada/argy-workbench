# Argy Workbench

**One desktop interface for Argy Code and your coding agents.**

Argy Workbench is the Argy desktop app for developers and engineering teams, as well as for every IT department profile. It brings running agents, files, terminals, diffs and a built-in browser together in one window, with [Argy Code](https://github.com/demkada/argy-code) as the default provider. Argy Code is governed by the [Argy LLM Gateway](https://argy.cloud/en/llm-gateway) (quotas, filters, audit).

[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-blue)](https://github.com/demkada/argy-workbench/releases)
[![Docs](https://img.shields.io/badge/docs-argy.cloud-informational)](https://argy.cloud/docs)

> **Status:** no release has been published in this repository yet. The [Releases page](https://github.com/demkada/argy-workbench/releases) will list the installers and the `SHA256SUMS` file once the first release is out.

> This repository distributes **binaries only**. The source code is not public and is not hosted here.

---

## What it does

- **Parallel agents** — start several agents at once and follow each one's timeline from the interface.
- **Argy Code by default** — offered first, with no manual provider setup. Other agent providers (Claude, Codex, Copilot, OpenCode, Junie) come from a closed list and assume the matching agent is installed and signed in on the machine.
- **Agents for every role** — Jabber for direct exchange, Writer for `.pptx`, `.docx`, `.xlsx` and `.pdf` documents, Researcher for multi-source studies.
- **Development workflow** — projects, branches, one git worktree per task, terminals, change review (diff, commits, pull requests).
- **Dictation and voice mode**, notifications, nine interface languages, themes and keyboard shortcuts, plugins.

See the full description in the [Argy Workbench documentation](https://argy.cloud/en/docs/argy-workbench).

---

## Installation

Argy Workbench is built for macOS, Windows and Linux. Installers are published on the [Releases page](https://github.com/demkada/argy-workbench/releases) of this repository, once a first release exists. Until then, contact your Argy administrator or your Argy contact to get the package that fits your workstation.

Download the installer that matches your operating system and verify it (see [Verify integrity](#verify-integrity)) before running it.

### macOS

Download the macOS installer from the latest release, verify its checksum, then open it and follow the instructions.

### Windows

Download the Windows installer from the latest release, verify its checksum, then run it.

### Linux

Download the Linux package from the latest release, verify its checksum, then install it with your distribution's usual tooling.

### Prerequisites

1. **[Argy Code](https://argy.cloud/en/docs/argy-code-installation) installed** on the machine that runs the app.
2. **An open Argy Code session** on that same machine:

   ```bash
   argy auth login
   argy auth status
   ```

[Get a free account](https://portal.argy.cloud) — no credit card required.

---

## Verify integrity

Every release is meant to ship a `SHA256SUMS` file listing the SHA-256 digest of each installer. Download it next to the installer, then compare. In the commands below, replace `<installer-file>` with the exact name of the file you downloaded.

### macOS

```bash
grep " <installer-file>$" SHA256SUMS | shasum -a 256 -c -
```

### Linux

```bash
grep " <installer-file>$" SHA256SUMS | sha256sum -c -
```

### Windows (PowerShell)

```powershell
(Get-FileHash -Algorithm SHA256 .\<installer-file>).Hash.ToLower()
Select-String -Path .\SHA256SUMS -Pattern "<installer-file>"
```

The two values must match. If they do not, do not run the installer.

---

## Updates

Updates are handled by the application once releases are published. Release notes and installers appear on the [Releases page](https://github.com/demkada/argy-workbench/releases).

---

## Security

- Agents and terminals run on your machine with the rights of your session. Review the modifications they make before you validate them.
- Plugins run with access to the machine: install trusted code only.
- Tool authorization rules are those of Argy Code.

---

## Links

- [Website](https://argy.cloud/argy-workbench)
- [Argy Workbench documentation](https://argy.cloud/en/docs/argy-workbench)
- [Documentation](https://argy.cloud/docs)
- [Argy Code](https://github.com/demkada/argy-code)
- [Argy Portal](https://portal.argy.cloud) — free account
- [LLM Gateway](https://argy.cloud/en/llm-gateway)

## Support

For questions about the app, installation or your account, use the documentation above and the [Argy Portal](https://portal.argy.cloud), or contact your Argy administrator or Argy contact. Issues on this repository are enabled for distribution problems (installers, checksums, releases).

---

_Argy Workbench is a proprietary product offered by Demkada under a proprietary commercial licence. This repository distributes binaries only; the source code is not public. Third-party components keep their own licences._
