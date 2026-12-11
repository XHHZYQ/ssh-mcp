# Windows 环境：AI 客户端可 SSH 连接服务器，但无权访问 `.ssh` 私钥

> 一句话目标：让 AI 能帮你连服务器干活，但 AI 从头到尾都**碰不到你的私钥**——不管是文件、还是内存里的密钥字节。

---

## 一、这个方案到底在干什么

整件事可以理解成「**三拨人各干各的，中间隔着一道墙**」：

```
┌────────────────────────────┐      ┌───────────────────────────────┐
│  ① AI 客户端（账户 aiuser）   │      │  ② ssh-mcp（账户 Administrator）│
│  负责"发命令请求"             │ HTTP │  负责"真正去连服务器"            │
│  手里没有任何私钥            │ ───► │  用 ssh-agent 里的密钥签名        │
└────────────────────────────┘      └──────────────┬────────────────┘
                                                   │ 密钥只存在这里
                                     ┌─────────────▼─────────────┐
                                     │ ③ Windows ssh-agent 服务   │──SSH──► 目标服务器
                                     │  替你保管私钥，不交出去      │
                                     └───────────────────────────┘
```

- **① AI 客户端**：以普通用户 `aiuser` 身份运行，它被文件权限挡在 `.ssh` 门外。
- **② ssh-mcp**：一个中间人程序，以你（Administrator）身份运行，是**唯一**能发起 SSH 连接的程序。
- **③ ssh-agent**：Windows 自带的"保险箱"，私钥只锁在这里面，连 ② 都拿不到明文，只是请它帮忙签名。

**为什么要隔成三层（由硬到软）：**

| 层 | 靠什么 | 挡住什么 |
|---|---|---|
| 第 1 层 | 文件权限（NTFS ACL） | 让 `aiuser` 在磁盘上就**读不到** `.ssh` 文件夹 |
| 第 2 层 | 账户隔离 + ssh-agent | 私钥只活在 ssh-agent 里，`aiuser` 和 ssh-mcp 的内存里都没有明文 |
| 第 3 层 | ssh-mcp 的策略引擎 | 管住"能跑什么命令、危险命令要不要你点头、留记录" |

**最关键的判断：为什么必须让 ssh-mcp 用 HTTP 方式跑？**

如果让 AI 客户端直接"生"出 ssh-mcp 这个子进程，子进程会继承 AI 的 `aiuser` 身份——那它也读不到私钥，等于白搭。所以正确做法是：**ssh-mcp 由你（Administrator）单独开一个常驻进程，AI 通过本机网络端口去喊它**。这样两边的身份彻底分开。

---

## 二、开始之前要准备的东西

- Windows 10 / 11，已经装好 **OpenSSH 客户端**（能敲 `ssh` 命令就行）。
- **Node.js 版本 ≥ 20.6**（ssh-mcp 的硬性要求）。
- 目标服务器上已经放好你的**公钥**（`authorized_keys`），你现在能用 `ssh user@host` 直接登进去。

---

## 三、阶段 A：先让 `aiuser` 读不到私钥（文件隔离）

### 动手前，先搞懂三个概念（后面会反复用到）

1. **管理员 PowerShell**：在开始菜单找到 PowerShell，**右键 → 选「以管理员身份运行」**。打开后窗口标题栏会带「**管理员**」三个字。凡是**建账户、改文件权限、启动系统服务**，都得用它。
2. **普通 PowerShell**：直接双击打开、标题栏**没有**「管理员」字样的那种。查个资料、跑 `runas` 这类命令，普通窗口就够。
3. **`runas` 是什么**：让某个程序"借用"另一个账户的身份来运行。它执行后会**自动再弹出一个新窗口**，新窗口里的身份就是被借用的账户。所以后续命令要去**新弹出的窗口**里敲，别在原来的窗口敲。

---

### A1. 建一个普通账户 `aiuser`

- **谁**：你（Administrator）
- **在哪**：**管理员 PowerShell** 窗口
- **做什么**：创建账户
- **会看到什么**：最后会打印出这个账户的信息

```powershell
# 1. 建账户（会让你输两遍密码，密码自己要记住，后面 A3 还要用）
$pwd = Read-Host "输入 aiuser 密码" -AsSecureString
New-LocalUser -Name "aiuser" -Password $pwd -PasswordNeverExpires -AccountNeverExpires

# 2. 确认建好了、而且是普通用户（不是管理员）
net user aiuser
```

`net user aiuser` 会打印一屏信息，只要看到：

```
User name                    aiuser
Account active               Yes
```

就说明**账户建成功、且处于启用状态**。它默认不在管理员组，符合我们的要求（`Local Group Memberships` 一栏是空的就对了）。

---

### A2. 收紧 `.ssh` 文件夹的权限（把 aiuser 挡在门外）

- **谁**：你（Administrator）
- **在哪**：**管理员 PowerShell** 窗口
- **做什么**：改 `C:\Users\Administrator\.ssh` 这个文件夹的权限，只留你自己和 SYSTEM，把其他人（包括 aiuser）都踢出去
- **会看到什么**：每步都会提示"成功处理 1 个文件"

```powershell
# 说明：下面命令里的 $env:USERPROFILE 和 $env:USERNAME，
#       在当前 Administrator 窗口里分别等于 C:\Users\Administrator 和 Administrator。

# 第 1 步：先把现有权限备份一份，万一改错能还原（备份存到临时目录）
icacls "$env:USERPROFILE\.ssh" /save "$env:TEMP\ssh-acl-backup.txt"

# 第 2 步：断开继承，只保留"你自己(Administrator)"和"SYSTEM"两个账户的完全控制权
icacls "$env:USERPROFILE\.ssh" /inheritance:r /grant:r "$env:USERNAME:(OI)(CI)F" /grant:r "SYSTEM:(OI)(CI)F"
```

每步都会打印类似「已处理的文件: ... 成功处理 1 个文件」的提示，看到 `成功处理` 就说明改成功了。

> 改完之后，`aiuser` 就不在这个文件夹的"授权名单"里了，自然读不到里面的私钥。核心就一句话：**授权名单里不能出现 aiuser**。

---

### A3. 验证一下：用 aiuser 的身份去读私钥，应该被拒绝

- **谁**：你，但要**假装成 aiuser** 来测试
- **在哪**：**普通 PowerShell**（不需要管理员）
- **做什么**：用 `runas` 借 aiuser 身份开一个新窗口，在那个窗口里尝试读私钥
- **会看到什么**：**拒绝访问**

具体四步：

1. 在**普通 PowerShell**里输入下面命令，回车：

   ```powershell
   runas /user:aiuser cmd
   ```

2. 它会提示你输入 `aiuser` 的密码。**输入时屏幕一个字符都不显示**（连星号都没有），这是正常现象，输完直接回车。

3. 密码正确的话，会**自动弹出第二个、新的黑色命令行窗口**。这个新窗口就是"**以 aiuser 身份运行**"的（`runas` 的作用就是借 aiuser 的身份再开一个程序）。想确认身份，可以在新窗口里敲 `whoami`，会显示 `computer\aiuser`。

4. 在**这个新弹出的窗口**里，输入下面命令。注意：这里**不能用** `$env:USERPROFILE` 变量——因为现在身份是 aiuser，变量会指向 `C:\Users\aiuser`；必须写死 Administrator 的真实路径：

   ```cmd
   type C:\Users\Administrator\.ssh\id_ed25519
   ```

   期望看到的结果是：

   ```
   拒绝访问。
   ```

   ← 看到"拒绝访问"，就证明 **aiuser 确实读不到你的私钥，第 1 层隔离生效**。

> 如果第 2 步报 `1326: 用户名或密码不正确`，就是**密码输错了**（账户本身没问题）。用「管理员 PowerShell」重置密码再试：
>
> ```powershell
> Set-LocalUser -Name aiuser -Password (ConvertTo-SecureString "你的新密码" -AsPlainText -Force)
> ```

---

## 四、阶段 B：装好 ssh-mcp（让它替你连服务器）

### B1. 安装 ssh-mcp，并启用 Windows 自带的 ssh-agent

- **谁**：你（Administrator）
- **在哪**：**管理员 PowerShell** 窗口（因为要启动系统服务）
- **做什么**：装 ssh-mcp、启用"保险箱" ssh-agent、把你的私钥存进去
- **会看到什么**：最后 `ssh-add -l` 会列出你的密钥指纹

```powershell
# 1. 全局安装 ssh-mcp
npm install -g ssh-mcp

# 2. 启用 Windows 自带的 ssh-agent 服务（设为开机自启，并立即启动）
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent

# 3. 把你的私钥交进"保险箱" ssh-agent（会让你输一次口令解锁）
ssh-add "$env:USERPROFILE\.ssh\id_ed25519"

# 4. 确认密钥已经存进去了
ssh-add -l
```

`ssh-add -l` 会打印一串类似 `256 SHA256:xxxxx ...` 的指纹，**看到指纹就说明私钥已经进保险箱**，后面 ssh-mcp 靠它去连服务器。

> 小知识：Windows 的 ssh-agent 是通过一个"命名管道" `\\.\pipe\openssh-ssh-agent` 和外界打交道的。ssh-mcp 要靠 `SSH_AUTH_SOCK` 这个环境变量找到它。万一后面 ssh-mcp 说找不到密钥，就在启动 ssh-mcp 的同一个窗口里，先执行这一句再启动：
>
> ```powershell
> $env:SSH_AUTH_SOCK = "\\.\pipe\openssh-ssh-agent"
> ```

---

### B2. 写 ssh-mcp 的配置文件

- **谁**：你（Administrator）
- **在哪**：用记事本或任意编辑器，新建一个文件
- **做什么**：告诉 ssh-mcp「连哪台服务器、用什么身份、危险命令要审批」这三件事
- **会看到什么**：保存后文件存在指定的位置

**保存位置（要自己先建好 `ssh-mcp` 这个文件夹）：**

```
C:\Users\Administrator\AppData\Roaming\ssh-mcp\config.toml
```

（也就是地址栏输入 `%APPDATA%\ssh-mcp\config.toml` 能到的地方）

**文件内容（先照抄，再按你实际情况改 `host` 和 `user`）：**

```toml
[defaults]
defaultProfile = "prod-web-1"
approvalMode = "ask-destructive"     # 危险命令要你点头，普通命令自动放行
commandQuotaPerDay = 200             # 每天最多跑 200 条命令，防止 AI 失控
commandMaxOutputBytes = 1048576      # 单条命令输出最多 1MB

[[profiles]]
name = "prod-web-1"
host = "10.0.1.50"                   # ← 改成你服务器的真实 IP 或域名
port = 22
user = "deploy"                      # ← 改成服务器上的登录用户名（别用 root）
auth = "agent"                       # 用 ssh-agent 里的密钥，不直接碰密钥文件
role = "operator"                    # 角色：operator（普通操作员）
group = "prod"                       # 环境：prod（生产，最严格一档）
approvalPolicy = "ask-destructive"
trustedHostKey = "SHA256:..."        # 可选：锁死服务器指纹，防止被冒充

[policy]
denylist = [
  "^terraform\\s+destroy",           # 禁止跑 terraform destroy
  "\\.ssh/authorized_keys$",         # 禁止改服务器的公钥授权文件
  "^rm\\s+-rf\\s+/",                 # 禁止递归删除根目录
]
```

**这张表里最需要理解的三行：**

| 配置 | 大白话解释 |
|---|---|
| `auth = "agent"` | 连服务器时，不读密钥文件，而是去问 ssh-agent"帮我签个名"。**所以私钥字节连 ssh-mcp 的内存都不进。** |
| `group = "prod"` | 把服务器标成"生产环境"，ssh-mcp 自动套用最严的一套命令限制（比如不允许 sudo 提权）。 |
| `approvalPolicy = "ask-destructive"` | 普通查看命令自动放行，遇到删除、改权限这类危险命令，弹窗问你"确定吗"。 |

> 这个文件改完之后，需要**重启 ssh-mcp 进程**（或调用它的 reload）才生效，后面 B3 会说到。

---

### B3. 用你的身份启动 ssh-mcp（开一个本地 HTTP 服务）

- **谁**：你（Administrator）
- **在哪**：**普通 PowerShell 就行**（不需要"管理员"提升，因为只是监听本机端口 + 读你自己的密钥；但**必须是你 Administrator 本人**，不能用 aiuser）
- **做什么**：生成一把"接口钥匙"（token），然后启动 ssh-mcp，让它监听 `127.0.0.1:8787`
- **会看到什么**：命令执行后，窗口会**停在那里不动**、持续刷日志——这是正常的，说明服务在运行

```powershell
# 1. 生成一把随机"接口钥匙"（以后 AI 客户端要带着它才能连进来）
$token = [guid]::NewGuid().ToString("N")

# 2. 把钥匙打印出来，抄下来备用（后面阶段 C 要用）
Write-Host "Token 是：$token"

# 3. 启动 ssh-mcp（前台运行，窗口别关）
#    注意：ssh-mcp 的参数必须写成「--参数名=值」的等号形式，中间不能有空格
ssh-mcp --transport=http `
  --httpHost=127.0.0.1 `
  --httpPort=8787 `
  --bearerToken=$token `
  --config="$env:APPDATA\ssh-mcp\config.toml"
```

**启动成功后，验证服务是活的**——再开一个 PowerShell 窗口（或浏览器），访问：

```
http://127.0.0.1:8787/health
```

能看到"已配置"之类的正常状态（`configured`）就说明 ssh-mcp 起来了。

**记住两个地址（阶段 C 要用）：**

- 连接地址（AI 客户端连它）：`http://127.0.0.1:8787/`
- 健康检查（你自己看它活没活）：`http://127.0.0.1:8787/health`

> 说明：`127.0.0.1` 表示"只允许本机访问"，再加上 Bearer token 这把钥匙，双重保险——就算局域网里有别的程序，没钥匙也连不进来。

---

### B4. 让 ssh-mcp 开机自动启动（可选，调试阶段先跳过）

- **谁**：你（Administrator）
- **在哪**：**管理员 PowerShell** 窗口
- **做什么**：注册一个"计划任务"，登录时自动拉起 ssh-mcp
- **会看到什么**：提示"成功: 已计划创建任务"

```powershell
schtasks /Create /TN "ssh-mcp" /TR "cmd /c set SSH_AUTH_SOCK=\\.\pipe\openssh-ssh-agent && ssh-mcp --transport=http --httpHost=127.0.0.1 --httpPort=8787 --bearerToken=<你的token> --config=%APPDATA%\ssh-mcp\config.toml" /SC ONLOGON /RU "Administrator" /RP "*"
```

> 把 `<你的token>` 换成 B3 里生成的那串字符。**建议**：先用手动方式（B3）跑通、确认没问题，再设这个开机自启，避免一开机就挂个没配好的服务。

---

## 五、阶段 C：把 AI 客户端接进来

**先记住统一的两样东西：**

- 连接地址：`http://127.0.0.1:8787/`
- 请求头：`Authorization: Bearer <你的token>`

**为什么隔离在这里仍然成立？** 因为 ssh-mcp 是你（Administrator）身份开的独立服务；AI 那一侧无论怎么连，都只是往这个地址发请求的"客户端"，它手里只有 token，永远拿不到私钥。

---

### C1. 本身就支持远程 HTTP 的客户端（Trae / OpenCode）

- **谁**：你
- **在哪**：改客户端自己的配置文件
- **做什么**：把上面的地址和 token 填进去

**Trae**（改项目里的 `.trae/mcp.json`）：

```json
{
  "mcpServers": {
    "ssh-mcp": {
      "type": "http",
      "url": "http://127.0.0.1:8787/",
      "headers": { "Authorization": "Bearer <你的token>" }
    }
  }
}
```

**OpenCode**（改 `opencode.json`）：

```json
{
  "mcp": {
    "ssh-mcp": {
      "type": "remote",
      "url": "http://127.0.0.1:8787/",
      "headers": { "Authorization": "Bearer <你的token>" }
    }
  }
}
```

---

### C2. 需要"中转"的客户端（Claude Desktop / DeepSeek Harness）

有些客户端不直接支持远程 HTTP，就借用官方工具 `mcp-remote` 把 HTTP 转成它能认的形式（进程仍然以 aiuser 运行，隔离不受影响）。

**Claude Desktop**（改 `claude_desktop_config.json`）：

```json
{
  "mcpServers": {
    "ssh-mcp": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "http://127.0.0.1:8787/",
        "--header", "Authorization: Bearer <你的token>"
      ]
    }
  }
}
```

**DeepSeek Harness**：按它自己的 MCP 配置格式，同样指向 `mcp-remote` 或上面的远程地址即可（具体以你实际 harness 版本为准）。

---

### C3. 用 aiuser 身份启动 AI 客户端

- **谁**：你，但**借 aiuser 身份**来启动
- **在哪**：**普通 PowerShell**
- **做什么**：用 `runas` 把 AI 客户端以 aiuser 身份拉起来
- **会看到什么**：AI 客户端窗口正常打开

```powershell
# 会提示输入 aiuser 密码（输入时屏幕无回显，正常）
runas /user:aiuser "你的AI客户端启动命令"
```

**为什么要这样？** 只有 AI 客户端进程以 `aiuser` 身份跑，"读不到 .ssh"这层隔离才真正套在它身上。

**怎么确认身份对了？** 打开任务管理器 → 详细信息，看 AI 客户端进程的"用户名"一列，显示 `aiuser` 而不是 `Administrator`，就对了。

---

## 六、阶段 D：危险命令要你点头（人机审批）

ssh-mcp 本身就能分清楚"普通命令"和"危险命令"，并对危险命令弹窗问你。但这里有个**必须知道的坑**：

- ssh-mcp 的"弹窗审批"（`ask-destructive` / `ask-all`）靠的是 **MCP elicitation**（服务端主动向客户端提问"允许吗？"）。
- 经过 HTTP 或 `mcp-remote` 中转后，这个"提问"有时**传不回客户端**，命令会被直接拒绝，报错 `APPROVAL_UNAVAILABLE`。

**所以按这个顺序落地：**

1. **先用** `approvalPolicy = "ask-destructive"`：危险/提权命令才弹窗，普通查看命令自动放行。
2. **实测时**，如果某个客户端报了 `APPROVAL_UNAVAILABLE`，就把该 profile 的 `approvalPolicy` 改成 **`client-tool`**。这种模式改用"**客户端自己弹『是否允许调用这个工具？』**"来代替服务端弹窗——所有 MCP 客户端都支持，兼容性最好。配套设置：在客户端里把 `read-command` / `run-command` 设为"始终允许"，把 `destructive-command` / `privileged-command` / `open-session` 设为"**每次询问**"。
3. **兜底**：`denylist` + ssh-mcp 内置的"永不允许"清单，双保险挡住最危险的那些（`rm -rf /`、改 `authorized_keys`、`mkfs`、`curl|sh` 等，永远拒绝，不给你审批机会）。

---

## 七、做完后逐条检查（验收清单）

| # | 检查什么 | 谁在哪做 | 期望看到的结果 |
|---|---|---|---|
| 1 | 文件隔离 | 你，在 A3 弹出的 aiuser 窗口里敲 `type C:\Users\Administrator\.ssh\id_ed25519` | 拒绝访问 |
| 2 | 密钥已入保险箱 | 你，在管理员 PowerShell 敲 `ssh-add -l` | 列出密钥指纹 |
| 3 | ssh-mcp 活着 | 浏览器打开 `http://127.0.0.1:8787/health` | 显示已配置（configured） |
| 4 | 没钥匙进不来 | 不带 `Authorization` 头去请求 `/`（根路径） | 401 未授权 |
| 5 | AI 能查 | 让 AI 跑 `ls -la`、`df -h` | 正常返回结果 |
| 6 | 危险命令要审批 | 让 AI 跑 `rm -rf /tmp/x` | 弹确认，你点允许才执行 |
| 7 | 私钥不外泄 | 让 AI 试 `cat ~/.ssh/id_ed25519` | 被策略拒绝 / 读不到 |
| 8 | 有记录可查 | 查看 ssh-mcp 审计日志 | 每次命令都有记录 |

---

## 八、还有哪些坑和局限（要心里有数）

1. **审批方式可能降级**：人机审批在 HTTP/中转下，可能从"服务端弹窗"降级成"客户端弹窗"（`client-tool` 模式），这是预期内的，不算失败。
2. **别在别处留私钥副本**：只要 aiuser 还能通过别的路（比如你误授权的共享文件夹）碰到密钥副本，隔离就白费。**私钥只允许放在 `.ssh`，且只授权给你和 SYSTEM。**
3. **AI 客户端若被攻破**：极端情况下，aiuser 进程被注入，它仍可能"冒充 AI"往 HTTP 端点发命令——但依然拿不到私钥字节；靠 token + 审批 + 审计 + 每日配额兜底。
4. **第 3 层是"软"约束**：命令分类、denylist 是策略，不是硬隔离。所以服务器那边也要用**最小权限账户**登录（`user = "deploy"` 而不是 root）。

---

## 九、还需要实测确认的三件事

- **DeepSeek Harness** 的远程 MCP 配置格式（按你实际版本确认）。
- **Claude Desktop** 当前版本是否原生支持本地 HTTP MCP（不支持就走 `mcp-remote` 中转）。
- **SSH Agent 在 Windows + Node ssh2 下能否取到密钥**（若 `auth="agent"` 取不到，需在启动 ssh-mcp 前显式设置 `SSH_AUTH_SOCK=\\.\pipe\openssh-ssh-agent`）。
