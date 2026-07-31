# Kanban CLI installer

This repository is the public distribution point for the Kanban / `bcc-vibe`
CLI installer. It is for developers and other authorized users who need to
install a release of the CLI from GitHub. The repository contains no CLI source
code or credentials: the installers download release archives at install time.

## Repository structure

- [`install.sh`](install.sh) installs `bcc-vibe` on macOS and Linux.
- [`install.ps1`](install.ps1) installs `bcc-vibe.exe` on Windows.
- This README documents installation and local validation of those scripts.

The installers select an archive for the current operating system and CPU
architecture, download the latest release from `VIBE_REPO`, and verify it using
`checksums.txt` when that release provides one.

## Prerequisites

### macOS and Linux

- Bash, `curl`, `tar`, and a SHA-256 utility (`sha256sum` or `shasum`).
- GitHub access to the release repository, supplied by either:
  - an authenticated GitHub CLI (`gh auth login`, preferred); or
  - `VIBE_TOKEN`, `GITHUB_TOKEN`, or `GH_TOKEN` containing a GitHub personal
    access token with repository read access.
- `jq` only when using a token instead of an authenticated `gh` CLI.

### Windows

- PowerShell with `Invoke-RestMethod`, `Invoke-WebRequest`, and
  `Expand-Archive` available.
- A GitHub personal access token with repository read access in `VIBE_TOKEN`,
  `GITHUB_TOKEN`, or `GH_TOKEN`.

## Install and run

Set the optional variables before running an installer when you need a
different release repository or installation directory:

- `VIBE_REPO` defaults to `Artiikk/Kanban-installer`.
- `VIBE_INSTALL_DIR` defaults to `/usr/local/bin` when writable, otherwise
  `~/.local/bin` on macOS/Linux; it defaults to
  `%LOCALAPPDATA%\\Programs\\Vibe` on Windows.

### macOS / Linux

Authenticate once, then run the public installer:

```bash
gh auth login
curl -fsSL https://raw.githubusercontent.com/Artiikk/Kanban-installer/main/install.sh | bash
```

To run a checked-out copy locally, make the desired install location explicit:

```bash
VIBE_INSTALL_DIR="$PWD/bin" ./install.sh
```

### Windows (PowerShell)

Set a token in the current session, then invoke the public installer:

```powershell
$env:VIBE_TOKEN = "<github-personal-access-token>"
irm https://raw.githubusercontent.com/Artiikk/Kanban-installer/main/install.ps1 | iex
```

After either installation, start the CLI with:

```text
bcc-vibe setup
```

Ensure the installation directory is on `PATH` if the installer reports that it
was not already present.

## Local validation

There is no application build or automated test suite in this installer-only
repository. Validate shell changes with Bash's syntax checker and ensure that
the working tree has no whitespace errors:

```bash
bash -n install.sh
git diff --check
```

On Windows, parse the PowerShell installer without executing it:

```powershell
[scriptblock]::Create((Get-Content -Raw .\install.ps1))
```

## Further documentation

The API layer is not part of this repository. API documentation is the next
documentation area and should be maintained with the main application, alongside
the canonical installer sources in `frontend/scripts/`; keep this public mirror
in sync when those scripts change.
