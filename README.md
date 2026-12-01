<div align="center">
  <h1>ZhangCertbot</h1>
  <p>中文 Certbot 图形化/命令行管理工具：Windows 申请与续期，Linux Nginx 原子部署</p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white"> <img alt="Certbot" src="https://img.shields.io/badge/Certbot-ACME-003A70"> <img alt="Cloudflare" src="https://img.shields.io/badge/DNS--01-Cloudflare-F38020?logo=cloudflare&logoColor=white"> <img alt="GUI" src="https://img.shields.io/badge/GUI-Tkinter-4B8BBE">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | <a href="./README.en.md">English</a>
</p>

## 目录

- [简介](#简介)
- [特性](#特性)
- [环境要求](#环境要求)
- [安装](#安装)
- [快速开始](#快速开始)
- [使用说明](#使用说明)
- [API 参考](#api-参考)
- [配置](#配置)
- [项目结构](#项目结构)
- [常见问题](#常见问题)
- [贡献](#贡献)
- [许可证](#许可证)

## 简介

ZhangCertbot 是一个中文 Certbot 图形化与命令行管理工具，面向 Windows 上的证书申请、续期、导出和 Linux Nginx 部署。

它**不重新实现 ACME**：

- **Certbot** 负责证书生命周期；
- **`certbot-dns-cloudflare`** 负责 Cloudflare DNS-01；
- **Paramiko** 负责 SSH/SFTP。

工作流：

```text
GUI/CLI -> INI 配置 -> Certbot + Cloudflare DNS-01 -> 本地证书导出
       -> 可选：SFTP 临时上传 -> 校验 -> 原子替换 -> nginx -t -> reload
```

Certbot 退出码是申请/续期结果的主要依据；续期成功但证书尚未到期时，不会重复上传旧证书。

> [!WARNING]
> 仅在你拥有管理权限的域名、服务器和证书环境中使用。生产申请前先用 **Staging** 验证配置。

## 特性

| 特性 | 说明 |
|---|---|
| GUI + CLI 共用逻辑 | Tkinter 界面与中文 CLI 共享同一套配置与业务层 |
| 多服务器/多域名 | 支持孤立域名、每域名独立部署路径 |
| 泛域名 | 输入 `*.example.com` 会生成 `example.com` 与 `*.example.com` 两个 SAN |
| 双环境 | Let's Encrypt Production / Staging |
| Token 安全 | Cloudflare Token 写入 credentials 文件，不放进 Certbot 命令行参数 |
| 完整链路 | 申请、续期、检查、导出、SSH/SFTP 上传、Nginx reload |
| 原子部署 | 临时文件 + 远端校验 + 原子替换；`nginx -t` 失败不 reload |
| 批量与重试 | GUI 支持实时日志、失败重试、并发线程数、最大重试次数 |
| 证书查看 | GUI 可打开证书内容并复制到剪贴板 |
| 代理 | SOCKS5，仅影响 Certbot 子进程，不改系统全局代理 |
| 旧数据导入 | 扫描旧 Certbot 的 `renewal/` 与 `archive/` 并迁移 |
| 单文件 EXE | `build_gui.bat` 生成 `dist\ZhangCertbot.exe` |

## 环境要求

- Windows 10/11，或可运行 Python/Tkinter 的 Linux 环境
- Python 3.10+
- Certbot 与 `certbot-dns-cloudflare`（作为外部程序或当前 Python 环境模块）
- Linux 目标机：SSH/SFTP + Nginx；部署账号需目标目录写权限与 reload 权限

### 依赖版本约束（重要）

`requirements.txt`：

```text
certbot
certbot-dns-cloudflare
paramiko
httpx[socks]
cryptography
# cryptography>=50 移除了 GEN_EMAIL 等 OpenSSL 绑定常量，pyOpenSSL<26 会在导入期崩溃
pyOpenSSL>=26.4.0
```

关键点：

- `cryptography` 未固定上限，但 **≥50 移除了 `GEN_EMAIL` 等 OpenSSL 绑定常量**。
- 因此必须搭配 **`pyOpenSSL>=26.4.0`**；低于 26 的 pyOpenSSL 会在**导入期直接崩溃**，不是运行时才报错。
- 若你的环境锁定了旧版 `cryptography`（<50），仍需保证 pyOpenSSL 与 cryptography 的 ABI 兼容；升级 cryptography 时同步升级 pyOpenSSL。

## 安装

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

程序从 `PATH` 查找 `certbot`，找不到时回退到当前 Python 环境的 Certbot 模块。

## 快速开始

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

GUI：

```powershell
python gui.py
# 或
run.bat gui
```

`renew --force` 会二次确认，因为强制续期可能触发 CA 速率限制。CLI 无参数时进入中文菜单。

## 使用说明

### GUI 流程

1. 选择「新建孤立域名」或「新建服务器部署域名」。
2. 填写域名、Cloudflare Token、邮箱、环境；部署模式另填 SSH 与远程证书路径。
3. 保存后用「申请当前」「续期当前」或批量操作。
4. 在实时日志确认 Certbot、导出、SFTP、Nginx 每一步结果。
5. 「刷新」查看证书文件；可打开内容并复制。

孤立域名只在本地申请、续期、导出，不执行 SSH 上传或 Nginx reload。

### 部署链路

1. 读取 Certbot 结果。
2. 导出到本地目录。
3. 上传远端临时文件。
4. 校验文件。
5. 原子替换。
6. 执行 `nginx -t`。
7. 按配置 reload（默认 `systemctl reload nginx`）。

SSH 或 Nginx 检查失败**不会删除本地证书**；孤立域名不进入部署流程。

### 数据目录

```text
data/
├── servers/                 # 服务器 INI 配置
├── domains/                 # 域名 INI 配置
├── certificates/            # 导出的 fullchain.pem / privkey.pem
├── runtime/
│   ├── cloudflare/          # Certbot credentials 文件
│   ├── proxy.ini            # 可选 SOCKS5 配置
│   └── certbot-imports.json # 旧 Certbot 根目录列表
└── certbot/                 # 项目使用的 Certbot 工作目录
logs/                        # 运行日志
```

域名的 `[deploy:<server-config>]` 段保存该域名在指定服务器上的远程路径与 reload 策略，所以同一服务器上不同域名可用不同目录。

### 旧 Certbot 数据导入

GUI「导入证书」可维护多个旧 Certbot 根目录。同步时扫描 `renewal/` 与 `archive/`，复制账户与证书数据，导出证书并创建尚不存在的域名配置。导入域名默认是孤立域名，**不会自动连接或修改远程服务器**。

### 定时续期

Windows 任务计划程序每天在项目目录执行 `run.bat renew`，并把「起始于」设为项目根目录。

Linux 可用仓库内 `deploy/systemd/` 的 `zhangcertbot.service` 与 `zhangcertbot.timer`。

### 打包 EXE

```powershell
.\build_gui.bat
```

生成 `dist\ZhangCertbot.exe`（`--onefile --windowed`）。目标机无需 Python，但 Certbot 仍需作为外部程序可用。运行目录：

```text
ZhangCertbot.exe
 data\
```

冻结运行时数据根目录定位到 EXE 所在目录；源码运行使用仓库根目录。打包脚本不会把 Token、私钥、证书、`data/runtime` 或日志打入 EXE。

## API 参考

完整 CLI 与类接口见 [`docs/API.md`](docs/API.md)。CLI 子命令：

| 子命令 | 说明 |
|---|---|
| `add-server` | 添加服务器 |
| `add-domain` | 添加域名 |
| `list-servers` | 查看服务器 |
| `list-domains` | 查看域名 |
| `issue` | 申请证书 |
| `check` | 检查 Certbot 证书 |
| `renew [--force]` | 自动续期 |
| `deploy` | 部署本地导出证书 |
| `version` | 显示版本 |
| （无参数） | 中文交互菜单 |

核心类：

| 名称 | 职责 |
|---|---|
| `ConfigManager` | INI 模型与持久化、目录创建 |
| `CertbotRunner` | 定位/调用 Certbot，`issue` / `renew` / `certificates` |
| `CertificateManager` | 证书导出与 `archive` 恢复 |
| `DeployManager` | 部署编排（导出 → 上传 → 校验 → reload） |
| `SSHManager` | 连接、SFTP 原子上传、远端命令 |
| `BatchProcessor` | 批量任务、并发与重试 |
| `ProxyManager` | SOCKS5 配置 |
| `CertbotImportManager` | 旧 Certbot 目录导入 |

## 配置

### 服务器配置字段（`ServerConfig`）

| 字段 | 类型 | 说明 |
|---|---|---|
| `name` | str | 服务器显示名 |
| `host` / `port` | str / int | SSH 地址与端口 |
| `username` | str | 登录用户 |
| `ssh_enabled` | bool | 是否启用 SSH 部署 |
| `private_key` | str | 私钥路径 |
| `password` | str | 密码（可选） |
| `certificate_path` | str | 远端证书路径 |
| `private_key_path` | str | 远端私钥路径 |
| `reload_nginx` | bool | 是否 reload |
| `reload_command` | str | 默认 `systemctl reload nginx` |

### 域名配置字段（`DomainConfig`）

| 字段 | 类型 | 说明 |
|---|---|---|
| `name` | str | 域名（可含 `*.`） |
| `domains` | list[str] | SAN 列表 |
| `wildcard` | bool | 是否泛域名 |
| `environment` | str | `production` / `staging` |
| `email` | str | ACME 账户邮箱 |
| `cert_name` | str | Certbot 证书名 |
| `api_token` | str | Cloudflare Token（写入 credentials 文件） |
| `zone` | str | Cloudflare Zone |
| `output_dir` | Path | 本地导出目录 |
| `deploy` | bool | 是否参与部署 |
| `server_file` | str | 绑定服务器配置 |
| `certbot_extra` | list[str] | 额外 Certbot 参数 |

### `config.toml`

仓库根目录的 `config.toml` 是旧格式示例（`[acme]` / `[certificate]` / `[dns]` / `[renew]` / `[deploy]`）。实际运行以 `data/servers/*.ini` 与 `data/domains/*.ini` 为准。

> [!WARNING]
> 仓库中的 `config.toml` **包含一个真实格式的 Cloudflare API Token 与邮箱**。这是严重泄露：请立即在 Cloudflare 后台吊销该 Token，改用占位符 `<YOUR_CLOUDFLARE_TOKEN>`，并清理 Git 历史。本 README 不复述该 Token。

### 代理

GUI「代理」窗口启用 SOCKS5 后写入 `data/runtime/proxy.ini`，仅影响 Certbot 子进程。若提示缺少 `socksio`：

```powershell
python -m pip install "httpx[socks]"
```

## 项目结构

```text
main.py                         # CLI 入口
gui.py                          # GUI 入口
build_gui.bat                   # 单文件 EXE 构建
run.bat                         # 运行封装（gui / renew 等）
ZhangCertbot.spec               # PyInstaller spec
src/zhangcertbot/
├── gui.py                      # Tkinter 界面
├── cli.py                      # CLI 与交互向导
├── config_manager.py           # INI 模型与持久化
├── certbot_runner.py           # Certbot 子进程
├── certificate_manager.py      # 证书导出与 archive 恢复
├── deploy_manager.py           # 部署编排
├── ssh_manager.py              # SSH/SFTP
├── batch_manager.py            # 批量任务与重试
├── proxy_manager.py            # SOCKS5 配置
├── certbot_import_manager.py   # 旧目录导入
└── logger.py                   # 日志
tests/                          # 单元测试（全部 mock）
deploy/systemd/                 # systemd service + timer
```

## 常见问题

- **未找到 Certbot**：确认 `python -m certbot --version` 可运行，或 `certbot` 在 `PATH`。
- **导入期崩溃，报 `GEN_EMAIL` 不存在**：`cryptography>=50` 移除了该常量，必须升级到 `pyOpenSSL>=26.4.0`。
- **DNS Challenge 失败**：检查 Token 权限（`Zone:Read` + `DNS:Edit`）、Zone、DNS 委托与传播；先用 Staging。
- **缺少 `socksio`**：`python -m pip install "httpx[socks]"`，且要装在运行 GUI 的同一个 Python 环境。
- **SSH 连接失败**：检查主机、端口、用户、私钥路径与防火墙。
- **上传失败**：检查远端目录写权限；程序会保留本地导出文件。
- **`nginx -t` 失败**：先修远端配置或证书路径；程序不会 reload。
- **找不到证书**：确认 `cert-name`、Certbot 根目录与域名配置一致；先 `check` 或刷新 GUI。
- **EXE 数据位置不对**：把 `data` 放在 `ZhangCertbot.exe` 同级，不要依赖临时解包目录。
- **强制续期被限流**：`renew --force` 会确认；生产环境慎用。

## 贡献

- 所有外部命令调用必须保留可观测的退出码与日志。
- 部署链路修改后必须保持「校验失败不替换、`nginx -t` 失败不 reload」。
- 测试全部使用 mock，不要向 Production CA 发真实申请。
- 提交前：`python -m pytest -q`、`python -m compileall main.py gui.py src tests`。

## 许可证

仓库当前**未声明独立许可证**。发布或再分发前请补充 LICENSE，并确认 Certbot、插件及其他依赖的许可证义务。
