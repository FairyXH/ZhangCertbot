# ZhangCertbot — API 参考

- CLI 入口：`main.py` → `src/zhangcertbot/cli.py:main`
- GUI 入口：`gui.py` → `src/zhangcertbot/gui.py:main`
- 配置根目录：源码运行为仓库根，冻结（PyInstaller）运行为 EXE 所在目录

---

## 1. CLI 子命令

```text
python main.py <subcommand> [options]
```

| 子命令 | 参数 | 说明 |
|---|---|---|
| `add-server` | 交互式 | 添加服务器配置，写入 `data/servers/*.ini` |
| `add-domain` | 交互式 | 添加域名配置，写入 `data/domains/*.ini` |
| `list-servers` | — | 查看服务器 |
| `list-domains` | — | 查看域名 |
| `issue` | — | 申请证书 |
| `check` | — | 检查 Certbot 证书 |
| `renew` | `--force` | 续期；`--force` 会二次确认 |
| `deploy` | — | 部署本地导出证书 |
| `version` | — | 显示版本 |
| （无参数） | — | 进入中文交互菜单 |

`main(argv: list[str] | None = None) -> int` 返回进程退出码。

---

## 2. `ConfigManager`

文件：`src/zhangcertbot/config_manager.py`

| 方法 | 签名 | 返回 | 说明 |
|---|---|---|---|
| `__init__` | `(root: Path)` | — | 配置根目录 |
| `ensure_dirs` | `() -> None` | `None` | 创建所需目录 |
| `list_servers` | `() -> list[ServerConfig]` | 列表 | 读取全部服务器 |
| `list_domains` | `() -> list[DomainConfig]` | 列表 | 读取全部域名 |
| `load_server` | `(path: Path) -> ServerConfig` | 配置 | 单服务器 |
| `load_domain` | `(path: Path) -> DomainConfig` | 配置 | 单域名 |
| `write_server` | `(values: dict) -> Path` | 路径 | 写入服务器 INI |
| `write_domain` | `(values: dict) -> Path` | 路径 | 写入域名 INI |
| `delete_server` | `(path: Path) -> None` | `None` | 删除服务器 |
| `delete_domain` | `(path: Path) -> None` | `None` | 删除域名 |
| `credentials_path` | `(domain: DomainConfig) -> Path` | 路径 | Cloudflare credentials 文件路径 |

模块函数：`resolve_path(value, root)`、`split_csv(value)`、`validate_domains(domains) -> list[str]`、`mask_secret(value) -> str`。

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

属性/方法：

| 成员 | 说明 |
|---|---|
| `base_name` | 去掉 `*.` 前缀 |
| `binding_for(server_file)` | 返回该服务器对应的 `DeploymentBinding`，缺省用空绑定 |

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

文件：`src/zhangcertbot/certbot_runner.py`

| 方法 | 签名 | 返回 | 说明 |
|---|---|---|---|
| `__init__` | `(root: Path, executable: str = "")` | — | `root` 为 Certbot 工作目录 |
| `version` | `() -> CertbotResult` | 结果 | `certbot --version` |
| `run` | `(arguments: list[str], on_output=None) -> CertbotResult` | 结果 | 通用子进程执行 |
| `issue` | `(domain: DomainConfig, on_output=None) -> CertbotResult` | 结果 | 申请 |
| `renew` | `(dry_run: bool = False, force: bool = False, cert_name: str = "", on_output=None) -> CertbotResult` | 结果 | 续期 |
| `certificates` | `() -> CertbotResult` | 结果 | 列出证书 |
| `live_paths` | `(domain: DomainConfig) -> tuple[Path, Path]` | `(fullchain, privkey)` | 本地路径 |
| `account_for` | `(domain: DomainConfig) -> str` | 账户名 | 账户映射 |
| `server_url` | `(domain: DomainConfig) -> str` | URL | Production/Staging 端点 |

`CertbotResult.ok` 为属性，基于退出码判断。

---

## 4. `CertificateManager`

文件：`src/zhangcertbot/certificate_manager.py`

| 方法 | 签名 | 返回 | 说明 |
|---|---|---|---|
| `__init__` | `(runner: CertbotRunner)` | — | 依赖 runner |
| `adopt_existing` | `(domain: DomainConfig) -> bool` | `bool` | 接管已存在的 Certbot 证书 |
| `export` | `(domain: DomainConfig) -> bool` | `bool` | 导出 `fullchain.pem` / `privkey.pem` |
| `restore_from_archive` | `(domain: DomainConfig) -> bool` | `bool` | 从 `archive/` 恢复 |
| `status` | `(domain: DomainConfig) -> str` | 状态文本 | 证书状态 |

---

## 5. `DeployManager`

文件：`src/zhangcertbot/deploy_manager.py`

| 方法 | 签名 | 返回 | 说明 |
|---|---|---|---|
| `__init__` | `(config: ConfigManager, certificates: CertificateManager, ssh: SSHManager \| None = None)` | — | 依赖注入 |
| `deploy` | `(domain: DomainConfig) -> str` | 结果文本 | 导出 → 上传 → 校验 → reload |

---

## 6. `SSHManager`

文件：`src/zhangcertbot/ssh_manager.py`

| 方法 | 签名 | 返回 | 说明 |
|---|---|---|---|
| `__init__` | `(connect_timeout=20.0, banner_timeout=60.0, ...)` | — | 超时配置 |
| `connect` | `(server: ServerConfig)` | 客户端 | 建立 SSH |
| `open_shell` | `(server: ServerConfig)` | 交互 shell | — |
| `deploy` | `(server, fullchain: Path, private_key: Path, binding: DeploymentBinding \| None = None) -> None` | `None` | 原子上传 + `nginx -t && reload` |
| `remote_directory` | `@staticmethod (remote: str) -> str` | 目录 | 取远端目录 |
| `shell_quote` | `@staticmethod (value: str) -> str` | 引号字符串 | shell 转义 |

`deploy` 行为：必要时 `mkdir -p`，上传两个文件的临时副本，搬运到目标路径，然后执行 `nginx -t && <reload_command>`；退出码非 0 抛 `RuntimeError`，**不 reload**。

---

## 7. `BatchProcessor`

文件：`src/zhangcertbot/batch_manager.py`

| 方法 | 签名 | 返回 | 说明 |
|---|---|---|---|
| `__init__` | `(manager: ConfigManager, runner: CertbotRunner \| None = None, ...)` | — | — |
| `issue` | `(domains: Iterable[DomainConfig], settings: BatchSettings, callback=...)` | 结果迭代 | 批量申请 |
| `renew` | `(domains, settings, callback=...)` | 结果迭代 | 批量续期 |
| `deploy` | `(domains, settings, callback=...)` | 结果迭代 | 批量部署 |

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

`BatchItemResult` 记录单条结果。

---

## 8. `ProxyManager` / `ProxyConfig`

文件：`src/zhangcertbot/proxy_manager.py`

| 成员 | 签名 | 说明 |
|---|---|---|
| `ProxyManager.__init__` | `(root: Path)` | — |
| `load` | `() -> ProxyConfig` | 读取 `data/runtime/proxy.ini` |
| `save` | `(config: ProxyConfig) -> None` | 写入 |
| `ProxyConfig.url` | property | 代理 URL |
| `ProxyConfig.check` | `(timeout: float = 1.5) -> tuple[bool, str]` | 连通性检查 |
| `ProxyConfig.environment` | `(base: dict[str,str] \| None = None) -> dict[str,str]` | 注入子进程环境变量 |

---

## 9. `CertbotImportManager`

文件：`src/zhangcertbot/certbot_import_manager.py`

| 方法 | 签名 | 返回 | 说明 |
|---|---|---|---|
| `__init__` | `(project_root: Path)` | — | — |
| `paths` | `() -> list[Path]` | 列表 | 已登记的旧根目录 |
| `save_paths` | `(paths: list[Path]) -> None` | `None` | 保存 |
| `add_path` | `(path: Path) -> bool` | `bool` | 新增 |
| `remove_path` | `(index: int) -> None` | `None` | 移除 |
| `sync` | `() -> list[str]` | 报告行 | 扫描 `renewal/`、`archive/` 并导入 |
| `parse_renewal` | `@staticmethod (path: Path) -> dict[str, str]` | 字段 | 解析 renewal 配置 |

---

## 10. 配置项

| 项 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `environment` | str | `production` | `production` / `staging` |
| `reload_command` | str | `systemctl reload nginx` | 远端 reload 命令 |
| `BatchSettings.parallel` | bool | `False` | 并发 |
| `BatchSettings.max_workers` | int | `4` | 并发上限 |
| `BatchSettings.max_retries` | int | `2` | 重试次数 |
| `BatchSettings.retry_delay` | float | `1.0` | 重试间隔秒 |
| `Connect timeout` | float | `20.0` | SSH 连接超时 |
| `Banner timeout` | float | `60.0` | SSH banner 超时 |
