# API reference

This repository does not expose an HTTP server or a library API. Its public
interface is the two installer entry points below. While running, they use the
documented GitHub release operations in this reference to obtain the CLI
archive.

## `install.sh` — macOS and Linux installer

**Invocation**

```bash
curl -fsSL https://raw.githubusercontent.com/Artiikk/Kanban-installer/main/install.sh | bash
```

**Inputs**

- A supported operating system (`darwin` or `linux`) and architecture (`amd64`
  or `arm64`). Other values stop the installer before downloading.
- GitHub authentication, supplied either by an authenticated `gh` CLI or by
  `VIBE_TOKEN`, `GITHUB_TOKEN`, or `GH_TOKEN`. The token-based path also
  requires `jq`.
- Optional `VIBE_REPO`, which defaults to `Artiikk/Kanban-installer`.
- Optional `VIBE_INSTALL_DIR`; otherwise the installer uses writable
  `/usr/local/bin` or `~/.local/bin`.

**Successful response**

The installer selects a release archive named
`bcc-vibe-cli-*-<os>-<arch>.tar.gz`, falling back to
`bcc_vibe_<os>_<arch>.tar.gz`. It downloads and extracts `bcc-vibe`, installs
it in the selected directory, and prints its location. On macOS it attempts an
ad-hoc code signature after installation.

**Authentication and error behavior**

Unauthenticated execution fails with an explanation of how to authenticate. A
missing platform archive, failed release lookup or download, invalid archive,
or missing extracted binary fails the installation. If a release contains
`checksums.txt`, the selected archive must have a matching SHA-256 entry and
digest; otherwise the installer fails. A release without `checksums.txt` is
installed with a warning.

## `install.ps1` — Windows installer

**Invocation**

```powershell
irm https://raw.githubusercontent.com/Artiikk/Kanban-installer/main/install.ps1 | iex
```

**Inputs**

- Windows architecture, inferred as `arm64` when `PROCESSOR_ARCHITECTURE` is
  `ARM64`, otherwise `amd64`.
- A GitHub token in `VIBE_TOKEN`, `GITHUB_TOKEN`, or `GH_TOKEN`. Unlike the
  shell installer, this entry point does not use `gh` authentication.
- Optional `VIBE_REPO`, defaulting to `Artiikk/Kanban-installer`.
- Optional `VIBE_INSTALL_DIR`, defaulting to `%LOCALAPPDATA%\\Programs\\Vibe`.

**Successful response**

The installer selects `bcc-vibe-cli-*-windows-<arch>.zip`, falling back to
`bcc_vibe_windows_<arch>.zip`, extracts `bcc-vibe.exe`, installs it in the
selected directory, and adds that directory to the user `Path` when absent.

**Authentication and error behavior**

Missing authentication, an unavailable platform archive, failed download,
missing archive contents, or checksum mismatch throws an installer error. If
`checksums.txt` is present, the archive SHA-256 must match; if absent, the
installer continues after printing a warning.

## GitHub release operations used by the installers

These are outbound operations performed by the scripts; they are not endpoints
served by this repository.

### Get latest release metadata

**Operation and path**

`GET https://api.github.com/repos/{VIBE_REPO}/releases/latest`

**Inputs**

- `{VIBE_REPO}` is the `owner/repository` value from `VIBE_REPO` or its default.
- The request sends `Authorization: Bearer <token>` and
  `Accept: application/vnd.github+json` on token-based paths.

**Successful response consumed**

The installers consume `assets`, specifically each asset's `name` and `url`.
Those names determine the platform archive and whether `checksums.txt` is
available; the URL identifies the asset download operation below.

**Authentication and error behavior**

The caller needs GitHub access to the release repository. The shell installer
reports an error when the request cannot read the latest release; the Windows
installer stops because PowerShell is configured to treat errors as terminating.

### Download a release asset through the REST API

**Operation and path**

`GET {assets[].url}`

**Inputs**

- An asset API URL returned by the latest-release operation.
- `Authorization: Bearer <token>` and
  `Accept: application/octet-stream` request headers.

**Successful response consumed**

The response body is written as the selected archive or `checksums.txt`. The
asset request may redirect to GitHub's storage backend; the shell installer
follows that redirect.

**Authentication and error behavior**

Download failures terminate the installation. If the downloaded file is
`checksums.txt`, its entry is used to verify the selected archive as described
for each installer above.

### GitHub CLI release operations (shell installer)

**Operations and invocation**

```bash
gh release view --repo "$VIBE_REPO" --json assets --jq '.assets[].name'
gh release download --repo "$VIBE_REPO" --pattern '<asset name>' --output '<destination>' --clobber
```

**Inputs**

- An authenticated `gh` CLI session.
- The repository value and selected asset name described above.

**Successful response consumed**

`gh release view` emits release asset names. `gh release download` writes the
requested archive or `checksums.txt` to the supplied destination.

**Authentication and error behavior**

The shell installer uses these operations only when `gh auth status` succeeds.
A failed CLI download is reported as an installation error; no unauthenticated
fallback is attempted unless a token was supplied before the backend is chosen.
