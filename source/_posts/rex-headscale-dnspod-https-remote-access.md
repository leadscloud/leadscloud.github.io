---
title: 用 Headscale 和 DNSPod 连接 Rex 手机端：内置 Tailscale 与 HTTPS 配置实战
date: 2026-12-08 17:00:00
tags:
  - Rex
  - Tailscale
  - Headscale
  - DNSPod
  - macOS
id: 20261208
categories:
  - Linux
---

Mac 和 iPhone 都加入了自己部署的 Headscale，想用手机上的 Rex 连接 Mac 上的 Rex Server。打开 Rex 内置 Tailscale 后，却遇到了下面的错误。

```text
tailscale: disabled
  error: The control server at https://headscale.example.com doesn't issue HTTPS certificates, which Rex needs to serve over the tailnet. On Headscale, turn on dns.certificates with a dns.challenge.provider, then turn Tailscale on again.
```

这次实际完成了 Headscale 升级、DNSPod 的证书验证配置和 Rex 手机端连接。手机无法方便地启用 MagicDNS 时，通过增加一条普通 DNS 记录，也顺利完成了连接。

<!-- more -->

## 环境与目标

实测环境为 Rex 1.0.1、Headscale v0.29.4、Linux amd64 服务器、Mac 和 iPhone。域名托管在 DNSPod，Headscale 前面已有 HTTPS 反向代理。

全文使用示例域名。操作时需要替换成自己的值，节点名称也要保持一致。

| 项目 | 本文示例 |
| --- | --- |
| Headscale 控制地址 | `https://headscale.example.com` |
| DNSPod 托管区域 | `example.com` |
| MagicDNS 基础域名 | `tail.example.com` |
| Rex 内置节点名 | `rex-macbook` |
| Rex 完整域名 | `rex-macbook.tail.example.com` |
| Rex 节点 IP | `100.64.0.8`，以实际分配结果为准 |

最终在手机 Rex 中填写的连接地址为 `https://rex-macbook.tail.example.com`，HTTPS 端口为 `443`。

## 为什么 Mac 已连接 Tailscale，Rex 还会创建一个节点

Rex 的内置 Tailscale 使用 tsnet，在 Rex Server 进程中运行一个独立的 Tailscale 节点。它有自己的节点身份、IP 和登录状态，所以 Headscale 的设备列表中会同时出现 Mac 的系统节点和 Rex 节点。

手机继续使用系统 Tailscale 连接同一个 Headscale，就可以访问 Rex 内置节点。本文让手机和 Rex 节点注册在同一个 Headscale 用户下，符合 Rex 默认的节点所有者访问限制。

Rex 通过 HTTPS 和 WebSocket 提供远程 API，因此内置模式需要为自己的节点域名获取证书。普通 Tailscale 设备之间的网络连接本身已加密，而 Rex 的应用层连接还使用 HTTPS。Headscale 控制站点的证书、Rex 节点的证书分别对应各自的域名，都需要单独配置。

## 操作前，先在 Mac 上打开 Rex 终端

**本文所有 `rex ...` 命令，都在 Mac 的 Rex 应用中打开本机终端执行。** 本次使用的 Mac 默认 Terminal 终端中，直接执行 `rex` 会遇到命令无法找到的情况。先启动 Rex，打开本机的终端标签页，再执行下面的帮助命令确认 CLI 可用。

```sh
rex --help
rex server tailscale --help
```

普通终端能否找到 `rex`，取决于 CLI 安装情况和 shell 的 `PATH`。本文采用实测可用的 Rex 应用内终端作为操作入口。进入 Rex 后，还应确认当前终端连接的是要开放远程访问的 Mac 本机。

教程涉及几个操作位置。

| 操作位置 | 需要执行的操作 |
| --- | --- |
| Mac 上的 Rex 本机终端 | 开关 Rex 内置 Tailscale、指定 Headscale、查看状态和配对 |
| Mac 的开发环境 | 编译 Linux 版 Headscale，再上传到服务器 |
| SSH 登录后的 Linux 服务器 | Headscale 版本检查、配置、备份和服务升级 |
| DNSPod 控制台 | 添加证书验证 CNAME 和连接用的 A 记录 |
| iPhone | 连接 Tailscale，然后在 Rex 中添加服务器 |

在 Mac 上通过 SSH 进入服务器后，后续的 `sudo`、`systemctl` 和服务器文件编辑命令都在该 SSH 会话中执行。

```sh
ssh root@YOUR_SERVER
```

## Rex 怎么开启 Tailscale，以及怎样指定自己的 Headscale

Rex 内置节点的设置入口是 `rex server tailscale`。先用下面的命令查看当前连接的是哪一个 Rex Server，以及 Tailscale 的状态。

```sh
rex server status
```

### 使用官方 Tailscale 控制服务

采用官方 Tailscale 账号时，可以执行下面的命令开启内置节点，再根据输出的链接登录。

```sh
rex server tailscale on --hostname rex-macbook
rex server tailscale login
rex server status
```

这里 `on` 省略 `--control-url` 时，会采用 Rex Server 启动时配置的控制地址。服务器启动时也没有自定义控制地址的情况下，使用官方 Tailscale 控制服务。本文实际部署选择了下方的自建 Headscale 配置。

### 使用自建 Headscale

**在 Mac 的 Rex 本机终端中，先关闭内置节点，再指定自己的控制地址开启。** 即使 Mac 系统 Tailscale 已经登录自己的 Headscale，Rex 内置节点仍需配置它自己的控制地址。

```sh
rex server tailscale off
rex server tailscale on \
  --control-url https://headscale.example.com \
  --hostname rex-macbook
rex server status
```

| 参数或命令 | 含义 |
| --- | --- |
| `off` | 停止当前内置节点的服务，便于下一次启动应用新控制地址 |
| `on` | 开启 Rex 内置 Tailscale 节点 |
| `--control-url` | 指定自建 Headscale 控制服务的完整 HTTPS 地址 |
| `--hostname` | 指定 Rex 节点名，后续证书和 DNS 配置围绕这个名字展开 |
| `login` | 为已开启的节点请求登录链接 |
| `server status` | 检查控制地址、登录状态、节点域名和 HTTPS 地址 |

`on` 对已经开启的节点重复调用时，会沿用当前运行的节点。切换控制服务前先执行 `off`，可以让下一次 `on` 使用新地址。每个控制服务保存各自的登录状态，第一次加入相应控制服务时需要完成注册。

如果状态显示 `needs login`，执行下面的命令获取登录地址，再按自己的 Headscale 注册流程操作。登录链接生成可能需要几秒，可以再次执行或查看状态。

```sh
rex server tailscale login
rex server status
```

本次排查中曾出现 `login.tailscale.com` 登录链接。打算使用自建 Headscale 时，应先核对状态中的 `control server` 是否为自己的地址，再继续注册。通过 `off`、带 `--control-url` 的 `on` 重新启动后，Rex 成功使用了自建控制服务。

首次注册也支持使用 Headscale 签发的预认证密钥。将密钥保存在本机受保护文件中，并通过 `--auth-key-file /path/to/auth-key` 传入 `on` 命令。具体参数可通过 `rex server tailscale on --help` 查看。

如果已经显示自己的控制地址，但出现本文开头的证书错误，接下来按第一步至第四步配置 Headscale 和 DNS，再回到第五步重新开启 Rex。

## 第一步，确认 Headscale 的节点证书能力

```sh
headscale version
```

截至本次实测，v0.29.4 和当时检查的 v0.29.8 稳定版都缺少这里需要的节点证书功能。相关实现已合入主分支，本次使用的固定提交为 `01eff91aa6b9c3a8baf070782e3c8b8891ddf15d`。

**本文升级到的是开发版本。** 它涉及配置结构调整，启动日志还提示开发构建会跳过数据库版本检查、保留原有数据库版本标记。执行前应备份程序、配置和完整状态目录。后续正式版本发布时，应根据对应版本文档重新核对兼容性。

功能实现和源码可在项目中查看。[节点证书功能 PR](https://github.com/juanfont/headscale/pull/3554) · [本次固定提交](https://github.com/juanfont/headscale/tree/01eff91aa6b9c3a8baf070782e3c8b8891ddf15d)

### 编译 Linux 程序

本次 Linux 服务器磁盘空间有限，因此在 Mac 上交叉编译，再上传到服务器。目标服务器为 Linux amd64，对应命令如下。

```sh
git clone https://github.com/juanfont/headscale.git headscale-rex
cd headscale-rex
git checkout 01eff91aa6b9c3a8baf070782e3c8b8891ddf15d

GOTOOLCHAIN=auto CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
  go build -trimpath -o headscale-linux-amd64 ./cmd/headscale

scp headscale-linux-amd64 root@YOUR_SERVER:/var/tmp/headscale-candidate
```

该提交的 `go.mod` 要求 Go 1.27.4。`GOTOOLCHAIN=auto` 可在已有 Go 支持工具链自动下载时获取对应版本，编译过程需要下载依赖。

## 第二步，为 Rex 节点准备 DNS-01 验证

本次固定提交的内置 DNS Provider 中没有 DNSPod，因此采用 acme-dns。Headscale 将 ACME 验证 TXT 值写入 acme-dns，DNSPod 中的 CNAME 将验证请求委派过去。

在服务器上注册一个 acme-dns 账号，并将返回结果保存在受保护的目录中。

```sh
sudo install -d -m 700 /var/backups/headscale-rex
sudo sh -c 'umask 077
curl --fail --silent --show-error \
  -X POST https://auth.acme-dns.io/register \
  -o /var/backups/headscale-rex/acmedns-registration.json'
```

返回内容包含 `username`、`password`、`subdomain` 和 `fulldomain`。账号密码用于更新验证记录，按凭据管理。本文使用公共服务 `auth.acme-dns.io`，后续证书签发和续期依赖该服务，也可以部署自己的 acme-dns 服务。

### 在 DNSPod 添加验证 CNAME

在 `example.com` 的 DNSPod 控制台中新增记录。

| 字段 | 填写内容 |
| --- | --- |
| 主机记录 | `_acme-challenge.rex-macbook.tail` |
| 记录类型 | `CNAME` |
| 线路 | 默认 |
| 记录值 | 注册响应中的完整 `fulldomain` |
| TTL | `600` |

`fulldomain` 的形式类似 `YOUR-REGISTRATION-ID.auth.acme-dns.io`。每个部署应使用自己注册得到的值。

### 创建 Headscale 使用的凭据文件

创建 `/etc/headscale/acmedns-rex.json`，填入刚才注册得到的值。

```json
{
  "rex-macbook.tail.example.com": {
    "username": "YOUR_ACMEDNS_USERNAME",
    "password": "YOUR_ACMEDNS_PASSWORD",
    "subdomain": "YOUR_ACMEDNS_SUBDOMAIN",
    "server_url": "https://auth.acme-dns.io"
  }
}
```

本例 Headscale 服务以 `headscale` 用户组运行，设置对应权限。

```sh
sudo chown root:headscale /etc/headscale/acmedns-rex.json
sudo chmod 640 /etc/headscale/acmedns-rex.json
```

JSON 的键要与 Rex 节点最终使用的完整域名一致。新增其他 Rex 节点时，需要为相应域名准备注册映射和验证 CNAME。

## 第三步，迁移 Headscale 配置

先复制现有配置，编辑候选文件。

```sh
sudo cp /etc/headscale/config.yaml /etc/headscale/config-rex-candidate.yaml
```

在候选配置已有的 `dns` 节点中合并下面的设置。

```yaml
dns:
  magic_dns: true
  base_domain: tail.example.com
  certificates:
    enabled: true
    zone: example.com
  challenge:
    provider:
      name: acmedns
      config: file:/etc/headscale/acmedns-rex.json
```

`zone` 是 DNSPod 上托管的公共 DNS 区域。本例 MagicDNS 使用它下面的 `tail.example.com`。

升级到本次固定提交时，还需要检查旧配置键。

| 旧配置 | 新版处理方式 |
| --- | --- |
| `grpc_listen_addr` | 移除该旧键 |
| `grpc_allow_insecure` | 移除该旧键 |
| `database.gorm.prepare_stmt` | 移除该旧键 |
| `tls_cert_path`、`tls_key_path` | 按需迁移到 `tls.cert_path`、`tls.key_path` |
| 顶层 ACME 配置 | 根据新版 `tls.acme` 结构迁移 |

本次环境由前置反向代理终止 Headscale 控制站点的 TLS，Headscale 在本机 HTTP 地址监听。这里启用的 `dns.certificates` 负责给节点提供证书能力，反向代理的证书配置继续由原有部署管理。

先使用新程序校验候选配置和引用文件。

```sh
sudo chmod 755 /var/tmp/headscale-candidate
sudo /var/tmp/headscale-candidate check all \
  /etc/headscale/config-rex-candidate.yaml
```

`check all` 会检查配置和相关文件路径，凭据内容还需要在实际启动和证书签发时验证。

## 第四步，备份并切换服务

以下命令适用于 systemd、程序路径 `/usr/local/bin/headscale` 和状态目录 `/var/lib/headscale` 的部署。服务名、路径和服务用户需要与实际环境一致。

```sh
sudo install -d -m 700 /var/backups/headscale-rex-upgrade
sudo cp -a /usr/local/bin/headscale \
  /var/backups/headscale-rex-upgrade/headscale-before-upgrade
sudo cp -a /etc/headscale \
  /var/backups/headscale-rex-upgrade/etc-headscale

sudo systemctl stop headscale
sudo cp -a /var/lib/headscale \
  /var/backups/headscale-rex-upgrade/state-before-upgrade

sudo install -m 755 /var/tmp/headscale-candidate /usr/local/bin/headscale
sudo install -o root -g headscale -m 640 \
  /etc/headscale/config-rex-candidate.yaml /etc/headscale/config.yaml

sudo systemctl start headscale
sudo systemctl is-active headscale
sudo journalctl -u headscale -n 50 --no-pager
```

停服务后备份整个 SQLite 状态目录，可以一起保存数据库及相关状态文件。服务恢复后，检查原有设备的重连情况和启动日志。本次升级后，已有节点成功恢复连接。

如果升级失败，先停服务，保留失败后的状态目录，再用备份恢复程序、配置和状态目录，最后启动旧服务。回滚数据库会回到备份时的状态，应将三者作为同一次备份进行恢复。

## 第五步，开启 Rex 内置 Tailscale

完成服务器升级和 DNS-01 配置后，回到 **Mac 的 Rex 本机终端** 执行以下命令。已经开启过的节点先关闭，再指定 Headscale 地址启动。

```sh
rex server tailscale off
rex server tailscale on \
  --control-url https://headscale.example.com \
  --hostname rex-macbook
```

首次注册根据 Rex 输出的登录地址，使用 Headscale 当前版本支持的注册流程，将 Rex 节点登记到手机所用的同一个用户下。已有注册身份时，Rex 会复用保存的登录状态。

查看状态。

```sh
rex server status
```

状态中如果出现 `endpoint: unix:///Users/.../rex/server.sock` 和 `listener: ... (unix, peer_credentials, primary)`，表示这次 CLI 通过本地 Unix socket 管理 Rex Server。`you: uid 501 over unix` 对应本机用户身份。继续查看下方的 `tailscale`、`control server` 和 `https` 字段，可以确认远程监听进度。

| Tailscale 状态 | 当前需要处理的事情 |
| --- | --- |
| `disabled` 且带证书错误 | 按本文配置 Headscale 的节点证书功能 |
| `needs login` | 获取登录链接并完成注册 |
| `starting` | 等待内置节点启动，再查看状态 |
| `running` 且 `https: pending` | 等待签发节点证书，必要时检查日志 |
| `running` 且有完整 HTTPS 地址 | 可以继续配置手机连接 |

第一次签发证书需要等待，期间会显示 `https: pending`。本次等待约一分钟后，状态变为下面的内容。

```text
tailscale: running · rex-macbook.tail.example.com
  control server: https://headscale.example.com
  https: https://rex-macbook.tail.example.com
```

`rex server tailscale on` 的启用设置持续到当前 Rex Server 进程停止。长期启动时，需要给原有服务器启动方式加入下面的参数。

本次实测只通过 CLI 启用了当前运行中的 Rex Server。Mac 应用的长期启动参数配置需要结合自己的启动方式落地，重启后可先在 Rex 本机终端重新执行上面的 `off` 和带 `--control-url` 的 `on` 命令。

```text
--tailscale
--tailscale-control-url https://headscale.example.com
--tailscale-hostname rex-macbook
```

例如手动以前台方式运行服务器时，可以使用以下命令。实际操作应接入现有启动流程，并安排好当前会话的保存和服务重启。

```sh
rex server run \
  --tailscale \
  --tailscale-control-url https://headscale.example.com \
  --tailscale-hostname rex-macbook
```

## 第六步，手机无法使用 MagicDNS 时添加普通 DNS 记录

本次手机端无法方便地开启 MagicDNS，于是在 DNSPod 增加了 Rex 节点的 A 记录。先在 Headscale 中确认 Rex 内置节点实际分配的 IP，本例为 `100.64.0.8`。

| 字段 | 填写内容 |
| --- | --- |
| 主机记录 | `rex-macbook.tail` |
| 记录类型 | `A` |
| 线路 | 默认 |
| 记录值 | `100.64.0.8` |
| TTL | `600` |

两条 DNS 记录各自承担一个环节。

| 完整记录名称 | 作用 |
| --- | --- |
| `_acme-challenge.rex-macbook.tail.example.com` | CNAME 委派证书签发和续期的 DNS 验证 |
| `rex-macbook.tail.example.com` | A 记录让普通 DNS 解析出 Rex 的 tailnet IP |

公共 DNS 会返回 `100.64.0.8`，实际访问仍需要手机的 Tailscale 提供对应网络路径。Rex 节点重新注册后如果 IP 发生变化，需要同步更新 A 记录。某些 DNS 解析器启用重绑定防护时，可能过滤这种解析结果，需要检查实际 DNS 响应。

验证公开解析。

```sh
dig +short rex-macbook.tail.example.com @1.1.1.1
```

预期返回已确认的节点 IP。

```text
100.64.0.8
```

## 第七步，在手机 Rex 中添加服务器

先让手机 Tailscale 连接到自己的 Headscale，再在 Rex 中添加远程服务器。

手机的 Tailscale 和 Rex 分别完成两个环节。Tailscale 使用自己的 Headscale 控制地址建立网络连接，Rex 中填写 Mac 的 Rex 节点 HTTPS 地址。手机系统 Tailscale 已连接自己的 Headscale 时，可以直接保留这条连接，再添加下面的 Rex 服务器地址。

```text
https://rex-macbook.tail.example.com
```

如果界面分开填写主机和端口，使用以下内容。

| 设置项 | 值 |
| --- | --- |
| 主机 | `rex-macbook.tail.example.com` |
| 端口 | `443` |
| HTTPS / TLS | 开启 |

也可以在 Mac 上显示配对二维码，再通过手机 Rex 扫描。

```sh
rex server tailscale pair
```

二维码包含的是服务器地址，扫描后手机仍需保持 Tailscale 网络连接，并满足节点访问权限。可在 Mac 的 Rex 本机终端中获取纯文本 JSON 地址。

```sh
rex server tailscale pair --json
```

本次手动填写 `100.64.0.8:7297` 时连接失败。内置模式生成的地址使用 HTTPS 443 端口，访问域名还需要匹配证书。补上 DNSPod A 记录，并改用完整的 HTTPS 域名后，手机连接成功。

## 常见问题排查

### Mac 默认终端提示找不到 rex 命令

打开 Mac 的 Rex 应用，在里面新建本机终端标签页，然后执行本文的 `rex ...` 命令。本次实测采用这一入口。如果希望在其他终端调用 CLI，需要根据 Rex 的安装方式配置命令入口和 `PATH`。

### 仍提示控制服务器无法签发证书

确认正在运行的 Headscale 程序包含节点证书功能，且已加载启用 `dns.certificates` 的配置。检查服务日志，然后重新执行 Rex 的 `off` 和 `on` 命令。

### HTTPS 一直停留在 pending

检查验证 CNAME、acme-dns 账号映射、文件权限和 Headscale 对 acme-dns 的访问能力。映射中的完整域名要与 `rex server status` 中的实际节点域名一致，并结合 Rex 日志查看签发错误。

### 域名解析失败

查询 DNSPod A 记录和实际使用的解析器。本次使用普通 DNS A 记录解决手机端的域名解析，刚添加记录时也要考虑已有的 DNS 缓存。

### 想单独验证网络和证书

在已加入同一个 Headscale 网络的设备上，可以临时指定节点 IP，同时使用正确域名进行 HTTPS 验证。

```sh
curl -I --connect-timeout 8 \
  --resolve rex-macbook.tail.example.com:443:100.64.0.8 \
  https://rex-macbook.tail.example.com
```

本次该请求通过证书校验，并返回根路径的 `HTTP/1.1 404 Not Found`。这表明 HTTPS 请求已到达服务，Rex 的实际连接还需通过客户端验证。

### 手机仍然连不上

依次核对手机 Tailscale 的连接状态、域名解析结果、Rex 节点是否在线，以及 Headscale ACL 是否允许手机访问 Rex 节点的 TCP 443。本文采用同一个 Headscale 用户连接，Rex 使用默认所有者访问限制。

### 重启 Rex 后远程访问消失

在 Mac 的 Rex 本机终端中运行 `rex server status`。如果内置 Tailscale 处于关闭状态，重新用自己的 `--control-url` 开启，并检查原有启动方式是否已配置 `--tailscale` 和对应控制地址。保存的节点身份可以供后续启动复用，启用状态则由当前进程及其启动参数决定。

## 参考资料

- [Rex 远程访问文档](https://www.superlogical.com/rex/docs/linux/remote-access)
- [Headscale 节点证书功能 PR](https://github.com/juanfont/headscale/pull/3554)
- [本文使用的 Headscale 源码版本](https://github.com/juanfont/headscale/tree/01eff91aa6b9c3a8baf070782e3c8b8891ddf15d)
- [acme-dns 项目](https://github.com/joohoi/acme-dns)
