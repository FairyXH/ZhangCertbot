# ZhangCertbot — API Reference

- CLI entry: `main.py` → `src/zhangcertbot/cli.py:main`
- GUI entry: `gui.py` → `src/zhangcertbot/gui.py:main`
- Config root: the repo root for source runs; the EXE directory for frozen (PyInstaller) runs

---

## 1. CLI Subcommands

```text
python main.py <subcommand> [options]
```

| Subcommand | Options | Description |
|---|---|---|
| `add-server` | interactive | Add a server, written to `data/servers/*.ini` |
| `add-domain` | interactive | Add a domain, written to `data/domains/*.ini` |
| `list-servers` | — | List servers |
| `list-domains` | — | List domains |
| `issue` | — | Issue certificates |
| `check` | — | Check Certbot certificates |
| `renew` | `--force` | Renew; `--force` asks for confirmation |
| `deploy` | — | Deploy exported certificates |
| `version` | — | Show version |
| (no args) | — | Chinese interactive menu |

`main(argv: list[str] | None = None) -> int` returns the process exit code.

---

## 2. `ConfigManager`

File: `src/zhangcertbot/config_manager.py`

| Method | Signature | Returns | Description |
|---|---|---|---|
| `__init__` | `(root: Path)` | — | Config root |
| `ensure_dirs` | `() -> None` | `None` | Create required directories |
| `list_servers` | `() -> list[ServerConfig]` | list | All servers |
| `list_domains` | `() -> list[DomainConfig]` | list | All domains |
| `load_server` | `(path: Path) -> ServerConfig` | config | One server |
| `load_domain` | `(path: Path) -> DomainConfig` | config | One domain |
| `write_server` | `(values: dict) -> Path` | path | Write server INI |
| `write_domain` | `(values: dict) -> Path` | path | Write domain INI |
| `delete_server` | `(path: Path) -> None` | `None` | Delete server |
| `delete_domain` | `(path: Path) -> None` | `None` | Delete domain |
| `credentials_path` | `(domain: DomainConfig) -> Path` | path | Cloudflare credentials file path |

Module functions: `resolve_path(value, root)`, `split_csv(value)`, `validate_domains(domains) -> list[str]`, `mask_secret(value) -> str`.

### `ServerConfig`

```python
@dataclass
class ServerConfig:
    file: Path
    name: str
    host: str
    port: int
    username: str
    ssh_enabled: bool
    private_key: str
    certificate_path: str
    private_key_path: str
    reload_nginx: bool
    reload_command: str
    domains: list[str] = []
    password: str = ""
```

### `DomainConfig`

```python
@dataclass
class DomainConfig:
    file: Path
    name: str
    domains: list[str]
    wildcard: bool
    environment: str
    email: str
    cert_name: str
    api_token: str
    zone: str
    output_dir: Path
    deploy: bool
    server_file: str
    certbot_extra: list[str] = []
    bindings: dict[str, DeploymentBinding] = {}
```

Properties/methods:

| Member | Description |
|---|---|
| `base_name` | Strips the `*.` prefix |
| `binding_for(server_file)` | Returns that server's `DeploymentBinding`, or an empty one |

### `DeploymentBinding`

```python
@dataclass
class DeploymentBinding:
    certificate_path: str = ""
    private_key_path: str = ""
    reload_nginx: bool = True
    reload_command: str = "systemctl reload nginx"
```

---

## 3. `CertbotRunner`

File: `src/zhangcertbot/certbot_runner.py`

| Method | Signature | Returns | Description |
|---|---|---|---|
| `__init__` | `(root: Path, executable: str = "")` | — | `root` is the Certbot working dir |
| `version` | `() -> CertbotResult` | result | `certbot --version` |
| `run` | `(arguments: list[str], on_output=None) -> CertbotResult` | result | Generic subprocess |
| `issue` | `(domain: DomainConfig, on_output=None) -> CertbotResult` | result | Issue |
| `renew` | `(dry_run: bool = False, force: bool = False, cert_name: str = "", on_output=None) -> CertbotResult` | result | Renew |
| `certificates` | `() -> CertbotResult` | result | List certificates |
| `live_paths` | `(domain: DomainConfig) -> tuple[Path, Path]` | `(fullchain, privkey)` | Local paths |
| `account_for` | `(domain: DomainConfig) -> str` | account | Account mapping |
| `server_url` | `(domain: DomainConfig) -> str` | URL | Production/Staging endpoint |

`CertbotResult.ok` is a property based on the exit code.

---

## 4. `CertificateManager`

File: `src/zhangcertbot/certificate_manager.py`

| Method | Signature | Returns | Description |
|---|---|---|---|
| `__init__` | `(runner: CertbotRunner)` | — | Requires a runner |
| `adopt_existing` | `(domain: DomainConfig) -> bool` | `bool` | Adopt an existing Certbot cert |
| `export` | `(domain: DomainConfig) -> bool` | `bool` | Export `fullchain.pem` / `privkey.pem` |
| `restore_from_archive` | `(domain: DomainConfig) -> bool` | `bool` | Restore from `archive/` |
| `status` | `(domain: DomainConfig) -> str` | status text | Certificate status |

---

## 5. `DeployManager`

File: `src/zhangcertbot/deploy_manager.py`

| Method | Signature | Returns | Description |
|---|---|---|---|
| `__init__` | `(config: ConfigManager, certificates: CertificateManager, ssh: SSHManager \| None = None)` | — | Dependency injection |
| `deploy` | `(domain: DomainConfig) -> str` | result text | Export → upload → verify → reload |

---

## 6. `SSHManager`

File: `src/zhangcertbot/ssh_manager.py`

| Method | Signature | Returns | Description |
|---|---|---|---|
| `__init__` | `(connect_timeout=20.0, banner_timeout=60.0, ...)` | — | Timeouts |
| `connect` | `(server: ServerConfig)` | client | Open SSH |
| `open_shell` | `(server: ServerConfig)` | interactive shell | — |
| `deploy` | `(server, fullchain: Path, private_key: Path, binding: DeploymentBinding \| None = None) -> None` | `None` | Atomic upload + `nginx -t && reload` |
| `remote_directory` | `@staticmethod (remote: str) -> str` | directory | Remote dir of a path |
| `shell_quote` | `@staticmethod (value: str) -> str` | quoted string | Shell escaping |

`deploy` behavior: `mkdir -p` when needed, upload temp copies of both files, move them into place, then run `nginx -t && <reload_command>`; a non-zero exit raises `RuntimeError` and **skips reload**.

---

## 7. `BatchProcessor`

File: `src/zhangcertbot/batch_manager.py`

| Method | Signature | Returns | Description |
|---|---|---|---|
| `__init__` | `(manager: ConfigManager, runner: CertbotRunner \| None = None, ...)` | — | — |
| `issue` | `(domains: Iterable[DomainConfig], settings: BatchSettings, callback=...)` | results | Batch issue |
| `renew` | `(domains, settings, callback=...)` | results | Batch renew |
| `deploy` | `(domains, settings, callback=...)` | results | Batch deploy |

```python
@dataclass
class BatchSettings:
    parallel: bool = False
    max_workers: int = 4
    max_retries: int = 2
    retry_delay: float = 1.0

    @property
    def attempts(self) -> int: ...     # max(1, max_retries + 1)
    def workers(self, count: int) -> int: ...
```

`BatchItemResult` records a single item's outcome.

---

## 8. `ProxyManager` / `ProxyConfig`

File: `src/zhangcertbot/proxy_manager.py`

| Member | Signature | Description |
|---|---|---|
| `ProxyManager.__init__` | `(root: Path)` | — |
| `load` | `() -> ProxyConfig` | Read `data/runtime/proxy.ini` |
| `save` | `(config: ProxyConfig) -> None` | Write |
| `ProxyConfig.url` | property | Proxy URL |
| `ProxyConfig.check` | `(timeout: float = 1.5) -> tuple[bool, str]` | Connectivity check |
| `ProxyConfig.environment` | `(base: dict[str,str] \| None = None) -> dict[str,str]` | Child-process env injection |

---

## 9. `CertbotImportManager`

File: `src/zhangcertbot/certbot_import_manager.py`

| Method | Signature | Returns | Description |
|---|---|---|---|
| `__init__` | `(project_root: Path)` | — | — |
| `paths` | `() -> list[Path]` | list | Registered legacy roots |
| `save_paths` | `(paths: list[Path]) -> None` | `None` | Persist |
| `add_path` | `(path: Path) -> bool` | `bool` | Add |
| `remove_path` | `(index: int) -> None` | `None` | Remove |
| `sync` | `() -> list[str]` | report lines | Scan `renewal/`, `archive/`, import |
| `parse_renewal` | `@staticmethod (path: Path) -> dict[str, str]` | fields | Parse renewal config |

---

## 10. Configuration

| Item | Type | Default | Description |
|---|---|---|---|
| `environment` | str | `production` | `production` / `staging` |
| `reload_command` | str | `systemctl reload nginx` | Remote reload command |
| `BatchSettings.parallel` | bool | `False` | Concurrency |
| `BatchSettings.max_workers` | int | `4` | Concurrency cap |
| `BatchSettings.max_retries` | int | `2` | Retries |
| `BatchSettings.retry_delay` | float | `1.0` | Retry delay (s) |
| `Connect timeout` | float | `20.0` | SSH connect timeout |
| `Banner timeout` | float | `60.0` | SSH banner timeout |
