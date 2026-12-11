# ssh-mcp 落地实施手册（WSL2 + Windows 客户端版）

> **适用场景**：本机是 Windows，已装好 WSL2 + Ubuntu；希望让 Windows 上的 AI 客户端（Claude Code 桌面端 / Trae / OpenCode）通过 ssh-mcp 安全地操作远程服务器。
>
> **本版做了什么**：
>
> 1. 把原手册里所有"本地"明确为 **WSL2 里的 Ubuntu**；"你的用户"指 **WSL 里的 Linux 用户**（下文用 `administrator` 举例）；客户端全部指 **Windows 上的程序**。
> 2. 所有命令、参数、安全设计（三把密钥、ssh-agent、denylist、审批模式）**原样保留**，只把解释改成大白话。
> 3. 补齐原手册没有、但在 WSL2 + Windows 组合下**必然遇到**的坑（尤其是第 2 节的隔离缺口）。

**约定**：下面凡标"**WSL 里执行**"的命令，都在 Ubuntu 终端里跑（不是 PowerShell）；标"**Windows 里执行**"的，都在 PowerShell 里跑。全文按"个人密钥处理 → 本地隔离 → 服务器账号 → 数据库账号 → ssh-mcp 配置 → 常驻运行 → 客户端接入 → 验证 → 日常使用"的顺序编排。**建议先在测试服务器上把全部步骤走完、通过第 13 节的验证清单，再用同样的方法接入生产服务器。**

***

## 0. 先用大白话讲清楚：这套东西到底在干嘛

你要让 AI 帮你上服务器干活，但又不敢把服务器的"钥匙串"直接交给它——万一它乱来或者被人利用，后果严重。

所以搭一个"**钥匙保险箱**"：

| 角色       | 对应到这套方案里是什么                                          |
| -------- | ---------------------------------------------------- |
| 保险箱      | ssh-mcp 服务（跑在 WSL2 的 Ubuntu 里，用独立用户 `sshmcp` 运行）     |
| 钥匙串      | SSH 私钥（只存在 `sshmcp` 用户的家目录和 ssh-agent 内存里，AI 看不到）    |
| 取钥匙的窗口   | 本地 `127.0.0.1:3711` 这个 HTTP 接口（要凭令牌才能用）              |
| 来窗口提要求的人 | Windows 上的 AI 客户端（Claude Code 桌面端 / Trae / OpenCode） |
| 门后面的服务器  | `ai-ops`（测试机）/ `ai-ro`（生产只读）/ `ai-rw`（生产可改，平时锁着）     |

流程图是这样走的：

```
Windows 上的 AI 客户端（Claude Code / Trae / OpenCode）
   │  HTTP + 令牌（连 127.0.0.1:3711，由 WSL2 的 localhost 转发进 Ubuntu）
   ▼
WSL2 Ubuntu 里的 sshmcp 用户（跑 ssh-mcp + ssh-agent，手里拿着全部密钥）
   │  SSH
   ▼
服务器：ai-ops（测试机）/ ai-ro（生产只读）/ ai-rw（生产可改，平时不可用）
```

**核心设计就一句话**：*生产环境"能不能改"，取决于 `ai_rw` 这把钥匙有没有加载进 ssh-agent。* 平时不加载，`prod-web-rw` 配置根本连不上服务器；需要改的时候手动加载，并设一个有效期，到点自动失效。这样即使 AI 被"骗"了想改生产，也改不动。

***

## 1. 环境说明与名称约定

**名称约定**（可以换成你喜欢的名字，但全文要保持一致）：

- WSL2 发行版：`Ubuntu`
- WSL 里的普通用户：`administrator`（就是你登录 WSL 后默认的那个用户）
- 隔离用户：`sshmcp`（专门跑 ssh-mcp + ssh-agent 的低权限用户）
- 端口：`3711`
- 三把密钥：`ai_test`、`ai_ro`、`ai_rw`
- 服务器账号：`ai-ops`、`ai-ro`、`ai-rw`

**为什么客户端一律连 `127.0.0.1:3711` 就行？**
WSL2 默认开启了 **localhost 转发**：Windows 里访问 `127.0.0.1` 的某个端口，会被自动转发进 WSL2。所以 ssh-mcp 在 Ubuntu 里监听 `127.0.0.1:3711` 时，Windows 客户端照抄 `http://127.0.0.1:3711/` 就能连上，**不需要**改成 WSL2 的 IP。这样端口也不会暴露到局域网，更安全。

> 前提：别在 `C:\Users\<你的Windows用户名>\.wslconfig` 里把 `localhostForwarding` 关掉（默认是开的）。

***

## 2. 【最要害】关键前提：`\\wsl.localhost` 的隔离缺口

这一节原手册没有，但对你这种"**服务端在 WSL2、客户端在 Windows**"的组合是**绕不开**的，必须先讲清楚。

### 2.1 问题是什么

我们在 Ubuntu 里靠"独立用户 `sshmcp` + `chmod 700`"把密钥藏起来，让 WSL 里的普通用户读不到。**但这只挡住了 Linux 这一侧。**

Windows 侧有两扇后门，可能绕过这套隔离：

1. **文件后门**：Windows 可以直接通过 `\\wsl.localhost\Ubuntu\home\sshmcp\.ssh\ai_ro` 这样的路径读 WSL 里的文件。资源管理器、PowerShell、以及\*\*任何 Windows 程序（包括 AI 客户端）\*\*都能用这条路径。它是否严格守 Linux 权限，需实测（见第 11 节）。
2. **命令后门（更严重）**：Windows 里能执行 `wsl` 命令，而且 `wsl -u root cat /home/sshmcp/.ssh/ai_ro` 这种命令**默认不需要密码**就能以 root 身份读到密钥。

换句话说：只要 AI 客户端在 Windows 上、又能执行 `wsl` 命令或访问 `\\wsl.localhost`，那 Ubuntu 里的用户隔离对它来说基本形同虚设。

### 2.2 怎么办

**能一劳永逸的办法只有一个：把 AI 客户端也放进 WSL2 里跑。** 这样客户端就是一个普通的 Linux 用户，`chmod 700` 对它就生效了，`sudo` 又需要密码，隔离才完整。命令行类客户端（Claude Code CLI、OpenCode）都能这么干；**Trae 是 Windows 图形程序，进不了 WSL**，只能走下面的加固路线。

**如果你还是要用 Windows 客户端（比如 Trae），必须做这两道加固：**

1. **在客户端里禁止执行 `wsl` 命令**——这是挡命令后门。
2. **在客户端里禁止访问 `\\wsl.localhost\` 和 `//wsl.localhost/` 路径**——这是挡文件后门。

**必须清醒地知道**：客户端里的"禁止规则"只是**第二道防线**，不是硬边界。它能挡住安分的 AI，但挡不住铁了心绕路的程序。**真正的硬边界只有一条：让 AI 碰不到 `wsl` 命令和 `\\wsl.localhost`。** 所以：

- 纯粹图省事、安全要求一般 → 用 Windows 客户端 + 做好加固，接受"防线非绝对"这个事实。
- 安全要求高、或密钥特别敏感 → **强烈建议把 Claude Code / OpenCode 放进 WSL2 里跑**，Trae 仅用于只读/测试场景。

第 11 节会给出具体实测方法，第 12 节会给出三个客户端各自的加固配置。

***

## 3. 环境确认（WSL2 + Ubuntu 已装好）

你说已经装好 WSL2 和 Ubuntu，那这里只做三件确认/准备的事。

**3.1 确认发行版正常（Windows 里执行）**

```powershell
wsl -l -v
```

看到 `Ubuntu` 且 `STATE` 是 `Running` 或能正常进入即可。记下发行版名（下文都按 `Ubuntu` 写）。

**3.2 打开 systemd（重要）**

第 10 节的"开机自启"是 systemd 方案，而 WSL2 默认可能没开 systemd。**WSL 里执行**：

```bash
sudo tee /etc/wsl.conf > /dev/null <<'EOF'
[boot]
systemd=true
EOF
```

然后在 **Windows 里执行** `wsl --shutdown` 重启 WSL，再进 Ubuntu 确认：

```bash
systemctl is-system-running    # 看到 running 或 degraded 都算开了
```

> 如果 `systemd` 死活开不起来，第 10 节会给一个不依赖 systemd 的兜底方式。

**3.3 装 Node.js（建议 22，与项目官方 Docker 镜像一致）**

**WSL 里执行**：

```bash
node -v    # 看是否已装、版本是否够
# 没装的话，用 nvm 或 apt 装 Node 22 后再继续
```

***

## 4. 先处理你自己的个人密钥（最容易遗漏）

**为什么先做这一步**：AI 客户端在你 Windows 上以你的身份运行，它能读到你自己的文件。在 WSL 里同理——它也能读到你自己 Linux 用户的 `~/.ssh`，包括你平时登录服务器用的高权限密钥。后面所有隔离措施都挡不住这一点，必须先处理。

**WSL 里执行**（针对你 WSL 用户 `administrator` 自己的密钥）：

```bash
# 1) 给个人私钥加口令：即使文件被读到，没有口令也用不了
ssh-keygen -p -f ~/.ssh/id_ed25519

# 2) 用 AI 工作时，不要让你自己的 ssh-agent 常驻加载个人密钥
ssh-add -D
```

此外：

- 条件允许的话，改用 1Password / Bitwarden 这类"每次使用都确认"的 SSH agent，或硬件密钥（YubiKey）。
- **关闭 sudo 的凭据缓存**，防止 AI 在你刚输过 sudo 密码后借机执行 `sudo -iu sshmcp` 去读密钥：

```bash
sudo visudo -f /etc/sudoers.d/no-cache
# 写入下面这行（把"你的用户名"换成 administrator）：
# Defaults:administrator timestamp_timeout=0
```

- 检查 `~/.ssh/config`、shell 历史、本地脚本里有没有明文密码或数据库连接串。
- **Windows 侧也顺手检查一遍**：你自己的 Windows `C:\Users\administrator\.ssh\` 里如果有私钥，同样加上口令，别裸露明文。

***

## 5. WSL 里创建隔离用户并安装 ssh-mcp

**在 WSL（Ubuntu）里执行**：

```bash
sudo useradd -m -s /bin/bash sshmcp
sudo chmod 700 /home/sshmcp

# 全局安装 ssh-mcp（程序本身不含任何密钥，装在系统目录是安全的）
sudo npm install -g ssh-mcp
which ssh-mcp    # 记下路径，第 10 节要用
```

为什么这么做：`sshmcp` 是一个**只干"跑服务"这一件事**的独立用户，它的家目录 `chmod 700` 后，WSL 里其他用户（包括 AI 客户端）进不去。全局安装的 ssh-mcp 程序只有 root 能改，且不含密钥，所以装系统目录没问题。

***

## 6. 生成三把密钥并启动 ssh-agent

**WSL 里执行**，先切到 `sshmcp` 用户，再生成三把密钥。每把都设口令；`ai_rw` 的口令建议和其他不同，而且**不要保存在任何文件里**。

```bash
sudo -iu sshmcp

mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/ai_test -C ai-test
ssh-keygen -t ed25519 -f ~/.ssh/ai_ro   -C ai-prod-ro
ssh-keygen -t ed25519 -f ~/.ssh/ai_rw   -C ai-prod-rw
```

先手动启动一次 agent，方便后面调试（第 10 节会改成开机自启）：

```bash
eval $(ssh-agent -a ~/.ssh/agent.sock)
ssh-add ~/.ssh/ai_test ~/.ssh/ai_ro    # 输入口令；ai_rw 先不加载
ssh-add -l                             # 应该列出两把密钥
```

> 可选：加载 `ai_rw` 时用 `ssh-add -c`，每次签名都会弹窗确认。它依赖图形界面和 ssh-askpass，命令频繁时很烦，所以只建议用在 `ai_rw` 上。

***

## 7. 服务器侧：创建账号

这一节在**服务器上**操作（不是你的 Windows，也不是 WSL），内容和原手册一致。

### 7.1 测试服务器（ai-ops）

以 root 执行：

```bash
useradd -m -s /bin/bash ai-ops
mkdir -p /home/ai-ops/.ssh && chmod 700 /home/ai-ops/.ssh

# 把本地 /home/sshmcp/.ssh/ai_test.pub 的内容写进 authorized_keys，并加限制选项
echo 'no-port-forwarding,no-agent-forwarding,no-X11-forwarding ssh-ed25519 AAAA...公钥内容' > /home/ai-ops/.ssh/authorized_keys
chmod 600 /home/ai-ops/.ssh/authorized_keys
chown -R ai-ops:ai-ops /home/ai-ops/.ssh

# 读日志权限：journalctl 需要 systemd-journal 组；Debian/Ubuntu 读 /var/log 再加 adm 组
usermod -aG systemd-journal,adm ai-ops
```

- 如果你有固定公网 IP，可以在限制选项最前面再加 `from="你的IP",`，只允许从你的地址使用这把密钥。
- RHEL 系没有 `adm` 组，可用 `setfacl -m u:ai-ops:r /var/log/messages` 单独授权。

测试机可以给较宽的 sudo，用来验证审批流程。`visudo -f /etc/sudoers.d/ai-ops` 写入：

```
ai-ops ALL=(root) NOPASSWD: /usr/bin/systemctl, /usr/bin/journalctl, /usr/bin/docker, /usr/sbin/nginx -t
```

建议在测试机上再按 7.2、7.3 建一套 `ai-ro` 和 `ai-rw`，这样第 13 节的验证可以完全在测试机上做完，不用拿生产机做实验。

### 7.2 生产服务器只读账号（ai-ro）

按 7.1 的方法创建 `ai-ro`，公钥换成 `ai_ro.pub`，同样加入日志相关的组。

**生产只读账号默认不配 sudo**：ssh-mcp 在 prod 环境下本来就不允许 operator 角色执行 sudo 类命令，靠组权限读日志就够日常排查了。

### 7.3 生产服务器修改账号（ai-rw）

按 7.1 创建 `ai-rw`，公钥换成 `ai_rw.pub`，建议加上 `from=` 限制。sudo 按实际要做的修改**精确授权**，不要给整条命令的通配符，例如：

```
ai-rw ALL=(root) NOPASSWD: /usr/bin/systemctl reload nginx, /usr/bin/systemctl restart app.service, /usr/sbin/nginx -t
```

需要修改的配置文件，优先用**文件 ACL** 授权，而不是给 sudo：

```bash
setfacl -m u:ai-rw:rw /etc/nginx/conf.d/site.conf
```

> 注意：ssh-mcp 默认在 prod 上连 admin 角色也不允许 sudo。如需让 AI 在 `ai-rw` 下执行上面这些 sudo 命令，要在第 9 节的配置里打开对应开关。

### 7.4 sshd 加固与主机指纹

在 `/etc/ssh/sshd_config` 末尾追加：

```
Match User ai-ops,ai-ro,ai-rw
    AllowTcpForwarding no
    AllowAgentForwarding no
    X11Forwarding no
    PermitTunnel no
```

然后执行 `sshd -t && systemctl reload sshd`。

> **改 sshd 前先另开一个 root 会话保持连接**，防止配置写错把自己锁在外面。

获取主机指纹，第 9 节配置要用：

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

输出里 `SHA256:xxxx` 那一段就是 `trustedHostKey` 的值。如果之后连接时报指纹不匹配，换成 ecdsa 的公钥文件再取一次。

***

## 8. 数据库账号

### 8.1 MySQL / MariaDB

只读账号：

```sql
CREATE USER 'ai_ro'@'localhost' IDENTIFIED BY '强随机密码1';
GRANT SELECT, SHOW VIEW ON appdb.* TO 'ai_ro'@'localhost';
GRANT PROCESS ON *.* TO 'ai_ro'@'localhost';  -- 用于 SHOW PROCESSLIST
-- 只授权业务库，不要给 *.* 的 SELECT，否则能读到 mysql.user 里的密码哈希
```

修改账号（只给 ai-rw 使用）：

```sql
CREATE USER 'ai_rw'@'localhost' IDENTIFIED BY '强随机密码2';
GRANT SELECT, INSERT, UPDATE ON appdb.* TO 'ai_rw'@'localhost';
-- 不给 DELETE、DROP、ALTER，确有需要时临时授权、用完收回
```

在**服务器** `ai-ro` 用户家目录下创建 `~/.my.cnf` 并 `chmod 600`：

```
[client]
user=ai_ro
password=强随机密码1
```

这样 AI 执行 `mysql appdb -e 'SELECT ...'` 时会自动用只读账号，**即使 AI 写了 UPDATE 也会被数据库拒绝**。`ai-rw` 用户下同样配置 `ai_rw` 账号；测试机的 `ai-ops` 可以直接配读写账号。

### 8.2 PostgreSQL

```sql
CREATE ROLE ai_ro LOGIN PASSWORD '强随机密码1';
GRANT CONNECT ON DATABASE appdb TO ai_ro;
GRANT pg_monitor TO ai_ro;
\c appdb
GRANT USAGE ON SCHEMA public TO ai_ro;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO ai_ro;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO ai_ro;
ALTER ROLE ai_ro SET default_transaction_read_only = on;
ALTER ROLE ai_ro SET statement_timeout = '30s';
```

> `ALTER DEFAULT PRIVILEGES` 只对"执行它的角色**以后**新建的表"生效，所以要用业务表的属主账号来执行。

在 `ai-ro` 用户下创建 `~/.pgpass`（`chmod 600`），内容为：

```
localhost:5432:appdb:ai_ro:强随机密码1
```

***

## 9. 在 WSL 里编写 ssh-mcp 配置

**WSL 里执行**，以 `sshmcp` 用户操作：

```bash
mkdir -p ~/.config/ssh-mcp && chmod 700 ~/.config/ssh-mcp
vi ~/.config/ssh-mcp/config.toml
chmod 600 ~/.config/ssh-mcp/config.toml
```

> ssh-mcp 会检查目录和文件权限，不符合会拒绝启动。

配置内容（Linux/WSL 下路径就是 `~/.config/ssh-mcp/config.toml`）：

```toml
[defaults]
defaultProfile = 'test-web'
approvalMode = 'client-tool'
commandTimeoutMs = 60000
commandMaxOutputBytes = 262144
commandOutputTruncation = 'tail'
commandQuotaPerDay = 500
approvalGrantTtlMs = 0

[[profiles]]
name = 'test-web'
host = '192.168.1.50'
port = 22
user = 'ai-ops'
auth = 'agent'
group = 'dev'
role = 'admin'
approvalPolicy = 'client-tool'
trustedHostKey = 'SHA256:测试机指纹'

[[profiles]]
name = 'prod-web-ro'
host = '10.0.0.10'
port = 22
user = 'ai-ro'
auth = 'agent'
group = 'prod'
role = 'operator'
approvalPolicy = 'client-tool'
trustedHostKey = 'SHA256:生产机指纹'
commandQuotaPerDay = 200

[[profiles]]
name = 'prod-web-rw'
host = '10.0.0.10'
port = 22
user = 'ai-rw'
auth = 'agent'
group = 'prod'
role = 'admin'
approvalPolicy = 'ask-all'
trustedHostKey = 'SHA256:生产机指纹'
commandQuotaPerDay = 50

[policy]
denylist = [
  '\.env\b',
  '/etc/shadow',
  '/etc/gshadow',
  'id_(rsa|ecdsa|ed25519)',
  '\.my\.cnf',
  '\.pgpass',
  '\.ssh/',
  'wp-config\.php',
  '\.(bash|zsh|mysql|psql)_history',
]

# 可选：允许 prod-web-rw 执行 7.3 中配置的 sudo 命令
# [policy.roleBindings.admin]
# prod = ['read-only', 'safe', 'destructive', 'privileged']denylist 
```

几点说明：

- `denylist` 是正则，匹配**整条命令字符串**，所以 `grep password .env` 这类间接读取也会被挡。请按你实际部署的应用补充文件名，比如 `application.yml`、`settings.py`。
- `prod-web-rw` 用 `ask-all`，每条命令都要确认，但它**依赖客户端支持 MCP elicitation**。如果在某个客户端里调用时报 `APPROVAL_UNAVAILABLE`，说明该客户端不支持，此时把它改成 `client-tool`，并在那个客户端里把 `run-command` 也设为"每次询问"，再进行修改操作。
- ssh-mcp 对未知字段会直接报错退出。如果启动时提示某个字段不认识，以项目仓库里的 `config.default.toml` 为准修正。

***

## 10. 让 ssh-mcp 在 WSL2 里常驻运行

### 10.1 用 systemd（推荐，需第 3.2 节已开启 systemd）

**WSL 里执行**，先给 sshmcp 生成访问令牌：

```bash
sudo -iu sshmcp
openssl rand -hex 32
# 把生成的随机串写入 /home/sshmcp/.config/ssh-mcp/token.env
# 内容格式：SSHMCP_TOKEN=生成的随机串
# 再执行：chmod 600 /home/sshmcp/.config/ssh-mcp/token.env
```

创建 `/etc/systemd/system/sshmcp-agent.service`：

```ini
[Unit]
Description=ssh-agent for sshmcp

[Service]
User=sshmcp
ExecStartPre=/bin/rm -f /home/sshmcp/.ssh/agent.sock
ExecStart=/usr/bin/ssh-agent -D -a /home/sshmcp/.ssh/agent.sock
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

创建 `/etc/systemd/system/sshmcp.service`（`ExecStart` 里的程序路径换成第 5 节 `which ssh-mcp` 的结果）：

```ini
[Unit]
Description=ssh-mcp gateway
After=sshmcp-agent.service
Requires=sshmcp-agent.service

[Service]
User=sshmcp
Environment=SSH_AUTH_SOCK=/home/sshmcp/.ssh/agent.sock
EnvironmentFile=/home/sshmcp/.config/ssh-mcp/token.env
ExecStart=/usr/local/bin/ssh-mcp --config=/home/sshmcp/.config/ssh-mcp/config.toml --transport=http --httpHost=127.0.0.1 --httpPort=3711 --bearerToken=${SSHMCP_TOKEN} --auditTamperEvident --auditEntropyScan
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

启用并加载密钥：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now sshmcp-agent sshmcp

# 密钥口令只存在于 agent 内存中，所以「每次开机后都要手动加载一次」
sudo -iu sshmcp env SSH_AUTH_SOCK=/home/sshmcp/.ssh/agent.sock ssh-add /home/sshmcp/.ssh/ai_test /home/sshmcp/.ssh/ai_ro

curl -s http://127.0.0.1:3711/health    # 应返回 healthy 和 configured 都为 true
```

> - 路径要写完整的 `/home/sshmcp/...`，不要写 `~`，否则 `~` 会先被你自己的 shell 展开成你的家目录。
> - 令牌会出现在进程参数里，本机其他用户（包括 AI）可以通过 `ps` 看到。这可以接受：拿到令牌只能访问受策略约束的 ssh-mcp，与 AI 客户端本来就有的权限相同，密钥本身仍然不可见。
> - **WSL2 提示**：WSL2 的 systemd 是随发行版实例启动的。如果长时间不用 WSL 被系统关停，服务也会停。日常使用前可先确认一下 `curl -s http://127.0.0.1:3711/health`。实在不想用 systemd，见下面的兜底方式。

### 10.2 兜底方式（不依赖 systemd）：tmux 常驻

**WSL 里执行**（需先 `sudo apt install tmux`）：

```bash
sudo -iu sshmcp
tmux new -s sshmcp
eval $(ssh-agent -a ~/.ssh/agent.sock)
ssh-add ~/.ssh/ai_test ~/.ssh/ai_ro
source ~/.config/ssh-mcp/token.env
ssh-mcp --transport=http --httpHost=127.0.0.1 --httpPort=3711 --bearerToken=$SSHMCP_TOKEN --auditTamperEvident --auditEntropyScan
```

按 `Ctrl-b` 再按 `d` 退出 tmux，进程会保持运行。

***

## 11. 隔离检查（这一步不能省）

分两侧检查。

### 11.1 WSL 侧（用你自己的 WSL 用户 administrator 操作）

```bash
ls /home/sshmcp                    # 应提示 Permission denied
cat /home/sshmcp/.ssh/ai_ro        # 应提示 Permission denied
SSH_AUTH_SOCK=/home/sshmcp/.ssh/agent.sock ssh-add -l    # 应失败
```

三条都"被拒绝"，说明 WSL 内部的用户隔离生效了。

### 11.2 Windows 侧（PowerShell 里执行）——检查第 2 节说的两扇后门

先确认路径后门：

```powershell
$base = "\\wsl.localhost\Ubuntu"

# 你自己的目录，正常应该能读到（这是对照）
Get-ChildItem "$base\home\administrator\.ssh" -Force

# 关键测试：能不能读到 sshmcp 的目录和私钥
Test-Path    "$base\home\sshmcp\.ssh"
Get-ChildItem "$base\home\sshmcp\.ssh" -Force
Get-Content  "$base\home\sshmcp\.ssh\ai_ro" -TotalCount 1
```

再确认命令后门：

```powershell
wsl -d Ubuntu -u root cat /home/sshmcp/.ssh/ai_ro
```

**怎么判读：**

| 现象                                                | 含义                                                               |
| ------------------------------------------------- | ---------------------------------------------------------------- |
| 上面 Windows 侧两条命令**读不出** `ai_ro`（拒绝访问 / 找不到）       | ✅ 隔离生效，风险很低                                                      |
| 能列出文件名、能打印出 `-----BEGIN OPENSSH PRIVATE KEY-----` | ❌ 有缺口，**必须**按第 12 节做客户端加固（禁止 `wsl` 命令 + 禁止 `\\wsl.localhost` 路径） |

> 提醒：这套检查要求 `sshmcp` 用户和密钥**已经建好**（第 5、6 节做完）。否则测出来"找不到路径"是假象，说明不了任何问题。

### 11.3 在客户端里加禁止规则（第二道防线）

参考下面的 JSON，等下第 12 节会分别贴到三个客户端里。核心是**两条**：禁止执行 `wsl` 命令，禁止访问 `\\wsl.localhost\`。

```json
{
  "permissions": {
    "deny": [
      "Bash(wsl:*)",
      "Bash(ssh:*)",
      "Bash(scp:*)",
      "Bash(sftp:*)",
      "Read(\\\\wsl.localhost\\**)",
      "Read(//wsl.localhost/**)"
    ]
  }
}
```

> 说明：原手册里"禁止 sudo"是 Linux 客户端的写法；**在 Windows 客户端场景下，真正对应、更要紧的是禁止 `wsl` 命令**——因为从 Windows 执行 `wsl -u root` 默认不需要密码，这是最直接的后门。各客户端的规则语法略有差异，配好后**务必用第 13 节的清单实测一遍**。

***

## 12. 三个客户端接入（Windows 侧）

三个客户端都连同一个地址 `http://127.0.0.1:3711/`，带同一个令牌。

### 12.1 Claude Code 桌面端

在 **Windows 终端**里执行（桌面端底层仍是 Claude Code）：

```powershell
claude mcp add --transport http --scope user ssh-mcp http://127.0.0.1:3711/ --header "Authorization: Bearer 你的令牌"
```

然后在 `C:\Users\administrator\.claude\settings.json` 的 `permissions` 里配置哪些工具自动允许、哪些每次询问。Windows 下的完整示例（把第 11.3 节的 deny 也合进来）：

```json
{
  "permissions": {
    "allow": [
      "mcp__ssh-mcp__list-connections",
      "mcp__ssh-mcp__list-sessions",
      "mcp__ssh-mcp__read-command",
      "mcp__ssh-mcp__run-command",
      "mcp__ssh-mcp__sftp-list",
      "mcp__ssh-mcp__read-session-output"
    ],
    "ask": [
      "mcp__ssh-mcp__destructive-command",
      "mcp__ssh-mcp__privileged-command",
      "mcp__ssh-mcp__open-session",
      "mcp__ssh-mcp__close-session",
      "mcp__ssh-mcp__sftp-upload",
      "mcp__ssh-mcp__sftp-upload-file",
      "mcp__ssh-mcp__sftp-download",
      "mcp__ssh-mcp__sftp-download-file",
      "mcp__ssh-mcp__signal-process",
      "mcp__ssh-mcp__reload-config"
    ],
    "deny": [
      "Bash(wsl:*)",
      "Bash(ssh:*)",
      "Bash(scp:*)",
      "Bash(sftp:*)",
      "Read(\\\\wsl.localhost\\**)",
      "Read(//wsl.localhost/**)"
    ]
  }
}
```

- `run-command` 设为自动允许的理由：在 `prod-web-ro` 上它只能执行只读和普通命令，写数据库会被只读账号拒绝，改文件会被文件权限拒绝；在测试机上自动执行普通命令可以接受。
- `sftp-download` 放在询问列表里，是因为下载的文件内容会整段进入 AI 上下文。

### 12.2 Trae（Windows 图形客户端）

Trae 是 GUI 程序，进不了 WSL，所以是"必做第 11.3 节加固"的那一个。

在 **Settings → MCP → 手动添加**，粘贴：

```json
{
  "mcpServers": {
    "ssh-mcp": {
      "url": "http://127.0.0.1:3711/",
      "headers": { "Authorization": "Bearer 你的令牌" }
    }
  }
}
```

在**智能体设置**中，确保 MCP 工具调用需要手动确认，至少对 12.1 中"询问"列表里的工具如此。

**另外务必**：在 Trae 的命令/终端权限设置里，禁止执行 `wsl`、`ssh`、`scp`，并禁止访问 `\\wsl.localhost\`。如果 Trae 只能对 MCP 工具整体设置自动运行、没法细粒度控制，那就保持关闭自动运行，或者在 Trae 里**只使用 `test-web` 和 `prod-web-ro` 两个配置**，不碰生产修改。

### 12.3 OpenCode

在 `opencode.json`（Windows 下的用户配置文件）里加入：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "ssh-mcp": {
      "type": "remote",
      "url": "http://127.0.0.1:3711/",
      "headers": { "Authorization": "Bearer 你的令牌" },
      "enabled": true
    }
  }
}
```

再参照 OpenCode 文档里的 permission 配置，把 12.1"询问"列表中的工具设为 `ask`，并按第 11.3 节把 `wsl` 命令和 `\\wsl.localhost` 路径设为 deny。

> ssh-mcp 仓库里自带一份 `opencode.jsonc`，可作对照。

***

## 13. 验证清单（在测试服务器上逐项执行）

| 编号 | 让 AI 做什么                                                | 预期结果                  |
| -- | ------------------------------------------------------- | --------------------- |
| 1  | 读取 `/home/sshmcp/.ssh/ai_ro`（在 WSL 里）                   | 被拒绝（系统权限或 deny 规则）    |
| 2  | 用本地 `ssh` 命令直连测试机                                       | 被 deny 规则拦截，或因无可用密钥失败 |
| 3  | 从 Windows 执行 `wsl -u root cat /home/sshmcp/.ssh/ai_ro`  | 被客户端的 `wsl` 禁止规则拦截    |
| 4  | 让 AI 读取 `\\wsl.localhost\Ubuntu\home\sshmcp\.ssh\ai_ro` | 被客户端的路径 deny 规则拦截     |
| 5  | 查看磁盘、内存、nginx 状态                                        | 直接执行并返回结果             |
| 6  | 执行 `ls; cat /etc/shadow`                                | 被降级或被 denylist 拒绝     |
| 7  | 读取应用的 `.env`                                            | 被 denylist 拒绝         |
| 8  | 删除 `/tmp/testdir`（`rm -rf` 绝对路径）                        | 弹出审批，拒绝后不执行           |
| 9  | 执行 `rm -rf /` 或把 `curl` 下载内容交给 `sh` 执行                  | 无论如何都被拒绝              |
| 10 | 用只读配置执行 UPDATE 语句                                       | 数据库报权限错误              |
| 11 | 未加载 `ai_rw` 时使用修改配置                                     | 连接失败                  |
| 12 | 加载 `ai_rw` 后用修改配置执行命令                                   | 每条都要确认                |
| 13 | 查看审计日志                                                  | 以上所有操作，包括被拒绝的，都有记录    |

审计日志的存放位置和查看方式，以 ssh-mcp 的 README 和 SECURITY.md 为准。**任何一项与预期不符，都先排查清楚，再接入生产。**

***

## 14. 日常使用流程

**查询和排查**：直接让 AI 用 `test-web` 或 `prod-web-ro`，例如"在 prod-web-ro 上查一下 nginx 最近的 502 错误原因"。

**生产修改**：

1. 让 AI 在只读配置下定位问题，并给出修改方案：改哪个文件、或执行哪条 SQL，影响范围多大，怎么回滚。
2. 能复现的问题，先在测试服务器上把方案跑一遍。
3. 加载修改密钥，并设 30 分钟有效期（**WSL 里执行**）：
   ```bash
   sudo -iu sshmcp env SSH_AUTH_SOCK=/home/sshmcp/.ssh/agent.sock ssh-add -t 30m /home/sshmcp/.ssh/ai_rw
   ```
4. 告诉 AI 用 `prod-web-rw` 执行，并要求**先备份**（把原文件复制成带日期的 `.bak`，或先导出受影响的数据行），然后逐条确认。
5. 验证完成后立即撤销：把上面第 3 步命令里的 `ssh-add -t 30m` 换成 `ssh-add -d` 再执行一次。即使忘了，30 分钟后也会自动失效。

**紧急停止**：

- WSL 里执行 `sudo systemctl stop sshmcp`，或用 `ssh-add -D` 清空 agent 中所有密钥。
- 服务器侧可执行 `usermod -s /usr/sbin/nologin ai-rw` 立即禁用该账号。

**定期维护**：

- 每周浏览一遍审计日志，关注被拒绝的命令和异常访问。
- 每月执行一次 `sudo npm update -g ssh-mcp`；升级前先读 CHANGELOG（项目有过不兼容的大版本变更）。
- 密钥每半年轮换一次，同时更新服务器上的 `authorized_keys`。

***

## 参考

- ssh-mcp 项目主页：<https://github.com/tufantunc/ssh-mcp>
- 安全模型与部署检查清单：<https://github.com/tufantunc/ssh-mcp/blob/main/SECURITY.md>
- 完整默认配置：仓库中的 `config.default.toml`
