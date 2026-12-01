<div align="center">
  <h1>ZhangCertbot</h1>
  <p>A Chinese Certbot GUI/CLI manager: issue and renew on Windows, deploy atomically to Linux Nginx</p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white"> <img alt="Certbot" src="https://img.shields.io/badge/Certbot-ACME-003A70"> <img alt="Cloudflare" src="https://img.shields.io/badge/DNS--01-Cloudflare-F38020?logo=cloudflare&logoColor=white"> <img alt="GUI" src="https://img.shields.io/badge/GUI-Tkinter-4B8BBE">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | <a href="./README.en.md">English</a>
</p>

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [API Reference](#api-reference)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

## Introduction

ZhangCertbot is a Chinese GUI and CLI manager for Certbot, covering issuance, renewal, export on Windows, and deployment to Linux Nginx.

It **does not reimplement ACME**:

- **Certbot** owns the certificate lifecycle;
- **`certbot-dns-cloudflare`** handles Cloudflare DNS-01;
- **Paramiko** handles SSH/SFTP.

Workflow:

```text
GUI/CLI -> INI config -> Certbot + Cloudflare DNS-01 -> local certificate export
        -> optional: SFTP temp upload -> verify -> atomic replace -> nginx -t -> reload
```

Certbot's exit code is the primary result signal. When renewal succeeds but the certificate is not near expiry, the unchanged certificate is not re-uploaded.

> [!WARNING]
> Use this only for domains, servers, and certificates you are authorized to manage. Validate configuration against **Staging** before production issuance.

## Features

| Feature | Description |
|---|---|
| Shared GUI/CLI logic | The Tkinter UI and the Chinese CLI share one config and business layer |
| Multi-server/multi-domain | Standalone domains and per-domain deployment paths |
| Wildcards | Entering `*.example.com` yields two SANs: `example.com` and `*.example.com` |
| Two environments | Let's Encrypt Production / Staging |
| Token safety | The Cloudflare token goes into a credentials file, never into Certbot argv |
| Full pipeline | Issue, renew, check, export, SSH/SFTP upload, Nginx reload |
| Atomic deploy | Temp file + remote verification + atomic replace; no reload if `nginx -t` fails |
| Batch and retry | Live log, retry on failure, worker count, max attempts |
| Certificate viewer | Open the certificate and copy it to the clipboard from the GUI |
| Proxy | SOCKS5 affecting only the Certbot child process, not the system proxy |
| Legacy import | Scans an old Certbot `renewal/` and `archive/` and migrates |
| Single-file EXE | `build_gui.bat` produces `dist\ZhangCertbot.exe` |

## Requirements

- Windows 10/11, or a Linux environment able to run Python/Tkinter
- Python 3.10+
- Certbot and `certbot-dns-cloudflare` (as an external program or module in the current Python env)
- Linux target: SSH/SFTP + Nginx; the deploy account needs write access to target dirs and permission to reload

### Dependency Version Constraints (Important)

`requirements.txt`:

```text
certbot
certbot-dns-cloudflare
paramiko
httpx[socks]
cryptography
# cryptography>=50 dropped OpenSSL binding constants such as GEN_EMAIL;
# pyOpenSSL<26 crashes at import time
pyOpenSSL>=26.4.0
```

Key points:

- `cryptography` has no upper pin here, but **≥50 removed OpenSSL binding constants such as `GEN_EMAIL`**.
- Therefore **`pyOpenSSL>=26.4.0`** is mandatory; older pyOpenSSL **crashes at import time**, not at runtime.
- If your environment pins an old `cryptography` (<50), still keep pyOpenSSL ABI-compatible; upgrade both together.

## Installation

<details>
<summary>Windows</summary>

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

</details>

<details>
<summary>Linux</summary>

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
```

</details>

The tool looks up `certbot` on `PATH` and falls back to the Certbot module in the current Python environment.

## Quick Start

```powershell
python main.py --help
python main.py version
python main.py add-server
python main.py add-domain
python main.py issue
python main.py check
python main.py renew
python main.py deploy
```

GUI:

```powershell
python gui.py
# or
run.bat gui
```

`renew --force` asks for confirmation because forced renewal can hit CA rate limits. Running the CLI with no arguments opens the Chinese menu.

## Usage

### GUI Flow

1. Choose "New standalone domain" or "New server deployment domain".
2. Fill in domain, Cloudflare token, email, environment; deployment mode also needs SSH and remote certificate paths.
3. Save, then use "Issue current", "Renew current", or batch actions.
4. Follow the live log for every Certbot, export, SFTP, and Nginx step.
5. "Refresh" lists certificate files; open and copy their content.

Standalone domains only issue, renew, and export locally — no SSH upload or Nginx reload.

### Deployment Pipeline

1. Read the Certbot result.
2. Export to the local directory.
3. Upload a remote temp file.
4. Verify the file.
5. Atomic replace.
6. Run `nginx -t`.
7. Reload per configuration (default `systemctl reload nginx`).

SSH or Nginx check failures **never delete local certificates**; standalone domains never enter deployment.

### Data Directory

```text
data/
├── servers/                 # Server INI configs
├── domains/                 # Domain INI configs
├── certificates/            # Exported fullchain.pem / privkey.pem
├── runtime/
│   ├── cloudflare/          # Certbot credentials files
│   ├── proxy.ini            # Optional SOCKS5 config
│   └── certbot-imports.json # Legacy Certbot root list
└── certbot/                 # Certbot working directory used by this project
logs/                        # Run logs
```

A domain's `[deploy:<server-config>]` section stores remote paths and the reload policy for that server, so different domains on one server can use different directories.

### Legacy Certbot Import

The GUI "Import certificates" dialog manages multiple legacy roots. Sync scans `renewal/` and `archive/`, copies account and certificate data, exports certificates, and creates missing domain configs. Imported domains default to standalone and **never touch remote servers automatically**.

### Scheduled Renewal

Windows Task Scheduler can run `run.bat renew` daily from the project directory with "Start in" set to the repo root.

On Linux, use the bundled `deploy/systemd/` `zhangcertbot.service` and `zhangcertbot.timer`.

### Building the EXE

```powershell
.\build_gui.bat
```

Produces `dist\ZhangCertbot.exe` (`--onefile --windowed`). The target machine needs no Python, but Certbot must still be available as an external program. Layout:

```text
ZhangCertbot.exe
 data\
```

Frozen runs resolve the data root to the EXE directory; source runs use the repo root. The build excludes tokens, private keys, certificates, `data/runtime`, and logs.

## API Reference

Full CLI and class interfaces are in [`docs/API.en.md`](docs/API.en.md). CLI subcommands:

| Subcommand | Description |
|---|---|
| `add-server` | Add a server |
| `add-domain` | Add a domain |
| `list-servers` | List servers |
| `list-domains` | List domains |
| `issue` | Issue certificates |
| `check` | Check Certbot certificates |
| `renew [--force]` | Renew |
| `deploy` | Deploy exported certificates |
| `version` | Show version |
| (no args) | Chinese interactive menu |

Core classes:

| Name | Responsibility |
|---|---|
| `ConfigManager` | INI model, persistence, directory creation |
| `CertbotRunner` | Locate/invoke Certbot: `issue` / `renew` / `certificates` |
| `CertificateManager` | Certificate export and `archive` recovery |
| `DeployManager` | Deployment orchestration (export → upload → verify → reload) |
| `SSHManager` | Connect, atomic SFTP upload, remote commands |
| `BatchProcessor` | Batch jobs, concurrency, retries |
| `ProxyManager` | SOCKS5 configuration |
| `CertbotImportManager` | Legacy Certbot import |

## Configuration

### Server Fields (`ServerConfig`)

| Field | Type | Description |
|---|---|---|
| `name` | str | Display name |
| `host` / `port` | str / int | SSH address and port |
| `username` | str | Login user |
| `ssh_enabled` | bool | Enable SSH deployment |
| `private_key` | str | Private key path |
| `password` | str | Optional password |
| `certificate_path` | str | Remote certificate path |
| `private_key_path` | str | Remote key path |
| `reload_nginx` | bool | Whether to reload |
| `reload_command` | str | Default `systemctl reload nginx` |

### Domain Fields (`DomainConfig`)

| Field | Type | Description |
|---|---|---|
| `name` | str | Domain (may include `*.`) |
| `domains` | list[str] | SAN list |
| `wildcard` | bool | Wildcard flag |
| `environment` | str | `production` / `staging` |
| `email` | str | ACME account email |
| `cert_name` | str | Certbot certificate name |
| `api_token` | str | Cloudflare token (written to a credentials file) |
| `zone` | str | Cloudflare zone |
| `output_dir` | Path | Local export directory |
| `deploy` | bool | Whether to deploy |
| `server_file` | str | Bound server config |
| `certbot_extra` | list[str] | Extra Certbot arguments |

### `config.toml`

The repo-root `config.toml` is a legacy-format example (`[acme]` / `[certificate]` / `[dns]` / `[renew]` / `[deploy]`). Runtime uses `data/servers/*.ini` and `data/domains/*.ini`.

> [!WARNING]
> The committed `config.toml` **contains a real-format Cloudflare API token and an email address**. This is a serious leak: revoke the token in the Cloudflare dashboard immediately, replace it with `<YOUR_CLOUDFLARE_TOKEN>`, and purge Git history. This README does not reproduce the token.

### Proxy

Enabling SOCKS5 in the GUI writes `data/runtime/proxy.ini` and only affects the Certbot child process. If `socksio` is missing:

```powershell
python -m pip install "httpx[socks]"
```

## Project Structure

```text
main.py                         # CLI entry
gui.py                          # GUI entry
build_gui.bat                   # Single-file EXE build
run.bat                         # Run wrapper (gui / renew, etc.)
ZhangCertbot.spec               # PyInstaller spec
src/zhangcertbot/
├── gui.py                      # Tkinter UI
├── cli.py                      # CLI and interactive wizard
├── config_manager.py           # INI model and persistence
├── certbot_runner.py           # Certbot subprocess
├── certificate_manager.py      # Export and archive recovery
├── deploy_manager.py           # Deployment orchestration
├── ssh_manager.py              # SSH/SFTP
├── batch_manager.py            # Batch jobs and retries
├── proxy_manager.py            # SOCKS5 config
├── certbot_import_manager.py   # Legacy import
└── logger.py                   # Logging
tests/                          # Unit tests (all mocked)
deploy/systemd/                 # systemd service + timer
```

## FAQ

- **Certbot not found**: confirm `python -m certbot --version` works, or `certbot` is on `PATH`.
- **Import-time crash about `GEN_EMAIL`**: `cryptography>=50` removed the constant; upgrade to `pyOpenSSL>=26.4.0`.
- **DNS challenge fails**: check token permissions (`Zone:Read` + `DNS:Edit`), zone, DNS delegation, propagation; try Staging first.
- **Missing `socksio`**: `python -m pip install "httpx[socks]"`, in the same Python environment running the GUI.
- **SSH connection fails**: verify host, port, user, key path, and firewall.
- **Upload fails**: check remote write permissions; local exports are preserved.
- **`nginx -t` fails**: fix the remote config or certificate paths; the tool will not reload.
- **Certificate not found**: ensure `cert-name`, Certbot root, and domain config agree; run `check` or refresh the GUI.
- **EXE reads the wrong data directory**: put `data` next to `ZhangCertbot.exe`; do not rely on the temporary extraction dir.
- **Forced renewal is rate-limited**: `renew --force` asks for confirmation; use sparingly in production.

## Contributing

- Every external command invocation must keep observable exit codes and logs.
- Deployment changes must keep "no replace on verification failure, no reload when `nginx -t` fails".
- Tests are fully mocked; never issue real certificates against the Production CA.
- Before submitting: `python -m pytest -q`, `python -m compileall main.py gui.py src tests`.

## License

The repository **declares no standalone license**. Add a LICENSE before publishing or redistributing, and confirm the license obligations of Certbot, plugins, and other dependencies.
