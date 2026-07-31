# Kanban CLI installer

This repository contains the cross-platform installers for the `bcc-vibe` CLI.
It does not contain the CLI source or a conventional application build. The
shell and PowerShell scripts select a release archive for the current platform,
verify it when a `checksums.txt` release asset is available, and install the
`bcc-vibe` executable.

## Repository layout

- `install.sh` is the installer for macOS and Linux.
- `install.ps1` is the installer for Windows PowerShell.

Keep the two scripts aligned where their platform-specific behavior overlaps:
both use the same release repository override, archive naming fallback, checksum
handling, and installation override.

## Prerequisites

To work on the repository, clone it and use the shell appropriate to the script
you are changing:

- macOS or Linux: Bash. The installer itself requires standard platform tools
  including `curl`, `tar`, and either `sha256sum` or `shasum` when checksums are
  present.
- Windows: Windows PowerShell or PowerShell.
- To run an installation: authenticate to GitHub either with an already logged
  in `gh` CLI (macOS/Linux) or with `VIBE_TOKEN`; `GITHUB_TOKEN` and `GH_TOKEN`
  are accepted alternatives. The token-based macOS/Linux path also requires
  `jq`.

No package installation or project build is required for local documentation
and script maintenance.

## Local setup

```bash
git clone https://github.com/Artiikk/Kanban-installer.git
cd Kanban-installer
```

Review the script for the platform you intend to change. Installer settings are
environment variables, not repository configuration files:

- `VIBE_REPO` selects the release repository. Its default is
  `Artiikk/Kanban-installer`.
- `VIBE_INSTALL_DIR` selects the installation directory.
- `VIBE_TOKEN`, `GITHUB_TOKEN`, or `GH_TOKEN` supply GitHub authentication when
  applicable. Do not add token values to the repository.

## Install the CLI

### macOS / Linux

Authenticate once with the GitHub CLI, then run the installer:

```bash
gh auth login
curl -fsSL https://raw.githubusercontent.com/Artiikk/Kanban-installer/main/install.sh | bash
```

Alternatively, export one of the supported token variables before running the
command. The installer reports the selected installation directory and then
suggests running `bcc-vibe setup`.

### Windows

Set a supported token variable and invoke the PowerShell installer:

```powershell
$env:VIBE_TOKEN = "<github-token>"
irm https://raw.githubusercontent.com/Artiikk/Kanban-installer/main/install.ps1 | iex
```

The Windows installer adds its installation directory to the user `Path` when
needed; open a new shell before using the command if it changed the path.

## Development and validation

There is no application build or automated test suite in this repository.
Validate the syntax of every script you modify before opening a change:

```bash
bash -n install.sh
```

From PowerShell, validate the Windows script without executing it:

```powershell
[void][scriptblock]::Create((Get-Content -Raw ./install.ps1))
```

Also review both scripts when changing shared behavior, and keep credentials out
of commits. Do not run an installer as a routine validation step: installation
downloads a release asset and writes an executable to the configured install
directory.
