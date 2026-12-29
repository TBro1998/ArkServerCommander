<p align="center"><img src="images/icon.png" width="96" alt="ARKFGF"></p>

<h1 align="center">arkfgf开服器</h1>

<p align="center">
  <a href="README.md">English</a> | 中文
</p>

<p align="center">
  在 Linux + Docker 上开生存进化（ASE）和生存飞升（ASA）服务器的 Web 管理端，免费、自托管。<br>
  <a href="https://arkfgf.com/commander"><b>介绍和安装</b></a> ·
  <a href="https://hub.docker.com/r/tbro98/arkservercommander">Docker Hub</a> ·
  <a href="https://github.com/TBro1998/ArkServerCommander/releases">更新记录</a> ·
  <a href="ROADMAP-zh.md">路线图</a>
</p>

> 这个仓库只用来发布版本和更新说明，不包含源码。

> ⚠️ 项目还在开发阶段，部分功能只在测试环境里验证过，建议先在测试服务器上使用。

登录后进入「服务器」。有「跨服在线玩家」卡片的版本直接列出各服玩家、所在地图、服务器和平台 ID。可按玩家、地图、服名或 ID 搜索，点击一行打开对应服务器的玩家管理。跨服连接逐条保留，单服人数显示在服务器卡片上。镜像、数据库和磁盘明细在「主机资源」。

点击「待维护」可筛出有游戏、Mod、镜像更新或配置待生效的服务器，每台只计一次。点击「异常服务器」可筛出异常服，再点当前选项恢复全部。支持批量启动已停止的服务器。集群 ID 默认打码，点击眼睛图标查看或隐藏。

展开「运营面板」查看今天、昨天和上周同日的同期峰值、历史最高在线、今日独立玩家、新玩家、回流玩家和人均在线时长。趋势可选全部服务器或单服最近 1 小时、24 小时、7 天。活跃度从升级后按平台 ID 跨服去重，每分钟采样估算时长。首次记录为新玩家，以前有记录的为回流玩家。

「维护日历」列出各维护任务的下一次执行时间。「稳定性」展示近 24 小时可用率和意外退出、重启记录。「备份健康」标出失败、没有备份或超过 24 小时未备份的服务器。「资源趋势」展示 CPU、内存和磁盘变化，采样满一天且磁盘占用增长时估算剩余天数。「大厅经营」汇总今日充值、点券消耗、商店成交和抽奖参与人数。

![旧版首页概览](images/home.png)

## 功能

**开服和运维**

- 每台服务器运行在独立的 Docker 容器里，创建时选择生存进化（ASE）或生存飞升（ASA），支持集群（跨服传输）
- 支持「共享服务端文件」的版本中新服默认复用本机同版本游戏镜像和相同组合的 ASE 工坊 Mod
- 一键启动 / 停止 / 重启，崩溃自动重启；运行阶段（下载进度、安装 Mod、加载中、可以连接）、在线人数、CPU / 内存 / 磁盘一目了然
- CPU 100% 相当于一个逻辑核。支持启动诊断的 ASE 镜像在容器日志 `[Performance]` 里显示准备和游戏启动用时、CPU 配额和 Wine 报告的同步方式。支持此功能的管理端为每台启用 ArkApi 的 ASE 服保留独立的 Proton 环境，重建容器时复用。
- 定时任务：重启、备份（按份数或天数清理）、更新、有更新时更新、删档、执行命令、启动 / 停止
- 停服倒计时：停服、重启、更新前在游戏里广播倒计时，可以自定义广播内容和原因，没人在线时直接执行，随时可以取消
- 一键更新服务端和 Mod，或者每次启动时自动更新；也可以定时检查 Steam 和创意工坊，有新版本时才倒计时、更新并重启；可以选择游戏版本（蜗牛海洋正式版（361） / 通配符原版（358））
- 实时日志（服务器输出、ShooterGame.log、插件日志），RCON 控制台：执行命令、广播、保存世界
- 玩家管理：在线玩家和存档里的玩家一起列出，可以私聊、改名、踢出、击杀、封禁和解封；编辑管理员、专属加入（白名单）和满员可进名单
- 存档备份：手动或定时备份，下载、上传、恢复
- 存档数据：从存档读出玩家、部落（成员和部落日志）、驯养的恐龙（等级、加点、印记）和建筑数量，在官方地图上标出位置
- 公网可达性检测：服务器启动后检查玩家能不能从公网连进来，连不上时列出可能的原因

**配置**

- GameUserSettings.ini、Game.ini、Engine.ini 和启动参数按用途分组统一编辑（倍率、繁殖、建筑、PvP、地图专属选项等），可以跨分组搜索，也可以直接改文本
- 玩家和恐龙的属性倍率用表格编辑；图纸、等级经验、按生物的伤害和抗性、生物替换和生成权重、按资源的采集量、制作材料、堆叠上限、补给箱内容、刷新点等覆盖项不用手写，从生物和物品列表里搜索选择。列表从这台服务器自己的游戏文件里读出，包括加载的 Mod；生存进化（ASE）有中英文名称，带 ASA 双语词表的版本按官方类名匹配生物和物品，未匹配的显示整理后的类名
- 欢迎消息和广播用颜色编辑器：选中文字点颜色，不用手写 RichColor 标记
- 配置可按文件或设置分组导入，也能一次复制给多台服务器。服务器之间可以选择名称、游戏版本（ASE）、管理员密码、启动参数、Mod 等。端口单独分配，导出的 JSON 不含管理员密码。
- 从 v0.4.19 起，停服后进入「插件 → ASA 物品与生物中英双语」，选择 GitHub 直连或加速站，点「下载并应用」。服务端只安装本服的文本补丁，下次启动生效，无需启用 AsaApi。默认使用简体中文，已有的 `-culture` 参数优先。更新和卸载也需停服。从 v0.4.20 起，插件页会显示本服的下载进度、已下载量、总大小和实时速度。玩家可在玩家工具 v0.4.15 或更高版本安装客户端汉化包和字体。
- 换机时在「插件」页点单个插件旁的「导出」，或勾选多个后点「导出所选」。ZIP 包含插件文件和配置，可能带数据库密码和授权码，请妥善保管。常见 SQLite 数据库、日志和临时文件会跳过。目标服使用相同游戏，停服后点「上传插件 zip」。新装恢复原配置和启停状态，同名更新保留目标服的 config.json 和启停状态。框架、授权和数据库需另行准备。
- 在「插件」页勾选插件后点「复制到其他服务器」。在目标服务器列表上方点「全选」即可选中所有可复制的服务器，再点一次取消全选。也可在「导入配置 → 从其他服务器」选择插件。来源服和目标服需为同一游戏，双方都可在运行中复制。新插件沿用配置和启停状态，目标服下次启动时加载已启用的新插件。同名插件默认跳过。选择「备份原配置，再仅覆盖 config.json」时，原文件按时间保存在目标服数据目录的 `plugin-config-backups/<插件名>/`。备份失败时保留目标配置。需要恢复时，将备份文件内容粘贴到目标插件的源码编辑器并保存。
- Mod 管理：生存进化（ASE）显示创意工坊名称和预览图，粘贴链接自动识别 ID，拖动调整加载顺序，检测并只更新有变化的 Mod，支持 Total Conversion Mod，可以清理不再使用的 Mod；填写自己的 Steam Web API Key 后能在管理端里浏览、搜索创意工坊；生存飞升（ASA）填 CurseForge 项目 ID。在提供「搜索 CurseForge」的版本中，将自己的 CURSEFORGE_API_KEY 传给管理端容器并重建管理端，打开 Mod 页搜索、查看封面和比较本地与最新文件 ID。启动或重启时，游戏更新全部已配置的 Mod
- 插件：生存进化（ASE）用 ArkApi（内置 3.56），生存飞升（ASA）用 AsaApi，按服务器单独启用；从插件目录一键安装和更新 ark-server-api.com 上的插件，也可以上传 zip；在线编辑 config.json
  - 插件可以随包提供 `config.form.json`。从 ark-server-api.com 插件目录安装的插件缺少随包表单时，打开配置会自动从商城获取匹配的表单并检查更新。表单页签显示版本，浏览器会缓存已下载的表单。支持 ArkShop 和 Permissions。
  - Commander 0.4.2 起，TBroShop 0.2 优先使用 `ArkShop/config.form.json`。旧安装缺少该文件时，开启在线目录并打开插件配置即可从商城获取表单。离线更新只需从 TBroShop 包中复制表单文件，保留现有 `config.json` 和玩家数据库。
  - 在「主机资源 → 数据库」点「部署数据库」。新部署 TBroShop 或 TBroTribeSync 推荐选择 PostgreSQL。仅支持 MySQL 协议的旧插件建议选择 MariaDB。在插件配置中选择对应的数据库连接。
  - **从 ASM 迁移插件数据**。在提供「导入 / 导出」的版本中，先备份旧库，让插件在新库建表，再停止两边的游戏服和其他写入。保持数据库运行。在目标库点「导入 / 导出 → 从 MySQL 导入」，填旧服的 MySQL 或 MariaDB 只读连接（Docker Desktop 访问宿主机可用 `host.docker.internal`），点「读取源表」，勾选所需表后导入。目标表须同名、为空且字段兼容，MySQL / MariaDB 目标表需使用 InnoDB。迁入 PostgreSQL 时确认插件支持它。旧 ArkShop 通过 latin1 连接存入 UTF-8 时，勾选对应选项并单独迁移这些表。开服前核对玩家数据和各地图的插件连接。
  - 「导出文件」可选择表下载 `.arkdb.gz`，在另一实例点「导入文件」恢复。文件只保存表名、列名和数据，上传上限为 2 GiB。请另存建表定义和插件配置，妥善保管玩家数据。
  - 在「插件」中打开 TBroTribeSync 0.7 的配置，可用表单填写授权码、设置部落同步选项、选择已部署的 PostgreSQL 或手动填写连接。每个集群共用一个独立数据库。保存后在 RCON 执行 `TribeSync.Reload` 和 `TribeSync.Status`。
  - ASE 停服后，打开「插件 → 浏览插件 → ArkFGF 商城」可直接安装免费插件。付费插件点「购买授权」进入商品页。在设置中绑定持有授权的 Steam 账号，刷新商城列表，找到标有「已授权」的插件，点「一键下载安装」。若显示「已购安装」，点它验证并安装。安装到同名目录会替换原插件，请先备份。按插件说明配置授权码。[我的授权](https://store.arkfgf.com/licenses)

**arkfgf.com**（需要用 Steam 登录绑定 [arkfgf.com](https://arkfgf.com) 账号）

- **发布到服务器列表**：一个开关把有公网 IP 的服务器放进 [arkfgf.com/ase/servers](https://arkfgf.com/ase/servers)
- **P2P 联机房**：没有公网 IP 也能开服，玩家在 [arkfgf.com/rooms](https://arkfgf.com/rooms) 用 [ARKFGF 玩家工具](https://github.com/TBro1998/ArkPlayerTools) 直连进服。一台服务器只能在「发布到服务器列表」和「P2P 联机房」中选一个
- **本服大厅**：给玩家看的网页，有公告、服务器状态和设置、服主写的规则和指南、ArkShop 商店，玩家用 Steam 登录后能看到自己的点数；玩家工具可以直接打开

**其他**

- 一键更新管理端，新版本起不来时自动恢复到原来的版本
- 内置 MCP 接口：Hermes、Openclaw、豆包、DeepSeek 等个人 Agent 可以直接管理服务器，令牌分完全控制和只读
- 中文 / 英文界面

## 安装

### 系统要求

- Linux + Docker，或 Windows 10 / 11 + Docker Desktop（见下面的「Windows 上安装」）；macOS 的 Docker Desktop 也能用，见常见问题
- 每台 ARK 服务器建议 8 GB 以上内存、20 GB 以上磁盘

第一次接触 Linux 或 Docker？看 [新手安装教程](https://arkfgf.com/commander/install)：从准备服务器、安装 Docker 到打开管理界面，每一步都有可以复制的命令，Linux 云服务器和 Windows 电脑两种方式都有。不熟悉 Docker 的话，也可以先装 [1Panel](https://1panel.cn/docs/v2/installation/online_installation/) 管理 Docker 环境。

### 一键安装

脚本先询问安装路径。输入完整路径，或按回车使用默认目录。Linux 默认用 `/opt/ark-commander`，Windows 默认用 `D:\ArkCommander`，没有本地 D 盘时用 `C:\ArkCommander`。重新部署请选择原目录。

一键脚本会自动安装运行环境（Linux 上是 Docker，Windows 上是 WSL 和 Docker Desktop），在国内网络下自动配置 Docker 镜像加速，然后启动开服器。Windows 重启后会沿用所选路径。按提示输入开服器的 HTTPS 端口，直接按回车使用 **8443**。安装结束后按脚本显示的地址访问。

在原安装目录重新部署时，脚本会再次询问端口，备份原配置为 `docker-compose.yml.bak.*`，再生成新配置、重建容器并复用 `data` 目录。手动添加的挂载和环境变量需从备份中合并。

Linux（用 root 或 sudo）：

```bash
curl -fsSL https://arkfgf.com/install/commander.sh | sudo bash
```

Windows（在普通 PowerShell 里粘贴，会弹出管理员权限窗口，点“是”）：

```powershell
iex ([Text.Encoding]::UTF8.GetString((iwr -UseBasicParsing https://arkfgf.com/install/commander.ps1).RawContentStream.ToArray()))
```

注意：

- Windows 上开启 WSL 后要重启一次电脑，重启并登录后脚本会自动继续，不用再粘贴命令。
- Windows Server 2022 / 2025 也能用脚本安装 Docker Desktop，但它不在 Docker 官方支持范围内；云服务器还要云厂商开启嵌套虚拟化。Windows Server 上更推荐直接用 Linux 云服务器。
- 默认安装在 `/opt/ark-commander`（Linux）或 `D:\ArkCommander`（Windows，没有 D 盘时用 `C:\ArkCommander`）。
- 脚本改不了云厂商控制台的安全组，云服务器需要自己放行端口，见 [新手安装教程](https://arkfgf.com/commander/install)。
- 推荐使用默认的 HTTPS 保护管理员密码和会话。请使用 Docker Compose 2.23.1 或更新版本。
- 脚本跑不通时，按下面的步骤手动安装。

### 启动

新建一个目录，放入 [docker-compose.yml](docker-compose.yml)：

```yml
services:
  ark-commander:
    image: tbro98/arkservercommander:latest
    container_name: ark-commander
    environment:
      - COOKIE_SECURE=true
      - DESK_AI_URL
      - DESK_AI_MODEL
      - DESK_AI_KEY
    volumes:
      - ./data:/data
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped
    mem_limit: 1024m
    privileged: true
  caddy:
    image: caddy:2-alpine
    container_name: ark-commander-caddy
    restart: unless-stopped
    ports:
      - "8443:8443"
    volumes:
      - caddy_data:/data
      - caddy_config:/config
    configs:
      - source: caddyfile
        target: /etc/caddy/Caddyfile
    depends_on:
      - ark-commander
volumes:
  caddy_data:
  caddy_config:
configs:
  caddyfile:
    content: |
      {
          https_port 8443
          default_sni localhost
          auto_https disable_redirects
      }

      localhost, :8443 {
          tls internal
          reverse_proxy ark-commander:8080
      }
```

在这个目录里执行：

```bash
sudo docker compose up -d
```

然后用浏览器打开 `https://<服务器 IP>:8443`。第一次打开会进入初始化页面，设置管理员账号和密码后登录，点「新建服务器」就能开服。

### Windows 上安装（Docker Desktop）

适合先试一试，或和朋友小范围联机；电脑要一直开着，服务器才在线。需要 Windows 10（22H2）或 Windows 11 64 位，建议 16 GB 以上内存、50 GB 以上剩余磁盘（最好是固态硬盘），并在 BIOS 里开启虚拟化（任务管理器 → 性能 → CPU 里「虚拟化」显示「已启用」）。

1. 在开始菜单搜索 PowerShell，右键「以管理员身份运行」，执行 `wsl --install`，完成后重启电脑。
2. 从 [Docker 官网](https://www.docker.com/products/docker-desktop/) 下载并安装 Docker Desktop，保留「Use WSL 2 instead of Hyper-V」的勾选。打开它并同意协议（要求登录时可以跳过），等左下角显示 Engine running。建议在 Settings → General 里勾选开机自动启动。
3. 打开普通的 PowerShell（不用管理员），把下面整段粘贴执行。它会在 `D:\ArkCommander` 写好 docker-compose.yml 并启动开服器（没有 D 盘就把两处 `D:\` 改成 `C:\`）：

```powershell
New-Item -ItemType Directory -Force -Path D:\ArkCommander | Out-Null
Set-Location D:\ArkCommander
@'
services:
  ark-commander:
    image: tbro98/arkservercommander:latest
    container_name: ark-commander
    environment:
      - COOKIE_SECURE=true
      - DESK_AI_URL
      - DESK_AI_MODEL
      - DESK_AI_KEY
    volumes:
      - ./data:/data
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped
    mem_limit: 1024m
    privileged: true
  caddy:
    image: caddy:2-alpine
    container_name: ark-commander-caddy
    restart: unless-stopped
    ports:
      - "8443:8443"
    volumes:
      - caddy_data:/data
      - caddy_config:/config
    configs:
      - source: caddyfile
        target: /etc/caddy/Caddyfile
    depends_on:
      - ark-commander
volumes:
  caddy_data:
  caddy_config:
configs:
  caddyfile:
    content: |
      {
          https_port 8443
          default_sni localhost
          auto_https disable_redirects
      }

      localhost, :8443 {
          tls internal
          reverse_proxy ark-commander:8080
      }
'@ | Set-Content -Encoding ascii docker-compose.yml
docker compose up -d
```

4. 浏览器打开 `https://localhost:8443`，设置管理员账号和密码后登录，点「新建服务器」。

注意：

- 开服期间 Docker Desktop 必须开着，电脑也不能睡眠；退出 Docker Desktop 会让开服器和 ARK 服务器一起停止。
- 第一次启动要下载约 20 GB 的服务端文件，在 Windows 上比 Linux 慢。管理端可使用 Docker 本地镜像共享游戏资源，独立文件可放在 Docker 卷里，存档、配置和备份在 `D:\ArkCommander\data`。
- 同一个局域网的朋友，在游戏控制台输入 `open <你的局域网 IP>:7777`（在 PowerShell 里执行 `ipconfig` 查看 IPv4 地址）；自己电脑上的游戏用 `open 127.0.0.1:7777`。不在同一个网络、又没有公网 IP 的话，用「P2P 联机房」，见下面的使用说明。
- WSL 默认最多只用一半内存，16 GB 的电脑开方舟服务器会比较紧：在 `%UserProfile%\.wslconfig` 里写入 `[wsl2]` 和 `memory=12GB` 两行，再在 PowerShell 里执行 `wsl --shutdown` 并重新打开 Docker Desktop。

### 可选的环境变量

写在 `docker-compose.yml` 的 `environment` 里，都不是必须的：

| 变量 | 说明 |
| --- | --- |
| `COOKIE_SECURE` | 通过 HTTPS 访问时设为 `true`，纯 HTTP 访问时不要设置，否则无法登录 |
| `DESK_AI_URL`、`DESK_AI_MODEL`、`DESK_AI_KEY` | 本服客服可选的 Chat Completions 完整请求地址、模型名和服务密钥。地址和模型名同时设置后启用 AI，密钥按服务商要求提供。 |
| `PUBLIC_HOST` | 玩家连接用的公网地址（IP 或域名）。不设置时自动探测公网 IP |
| `CONTAINER_TZ` | ARK 服务器容器的时区，默认 `Asia/Shanghai`，只对新建或重建的容器生效 |
| `BACKUP_DIR` | 存档备份目录，默认 `/data/backups` |
| `HOST_DATA_DIR` | `./data` 在宿主机上的绝对路径。一般会自动探测，启动时报错提示设置它时再填 |
| `SERVER_FILES_VOLUME` | `auto`（默认）/ `on` / `off`，是否把服务端文件放在 Docker 卷里，见常见问题 |
| `ASE_FORCE_LOG_FLUSH` | 默认 `1`。设为 `0` 可关闭新版 ASE 镜像自动追加的逐行日志刷新，日志显示可能延迟。重建管理端后从面板重新启动游戏服生效 |
| `ARKFGF_API` | 设为 `off` 时关闭 arkfgf.com 账号、发布、P2P 联机房和插件目录 |
| `JWT_SECRET` | 登录密钥，默认自动生成，一般不用设置 |
| `LOG_LEVEL` | 日志级别：`debug` / `info` / `warn` / `error` |

### HTTPS 和已有部署迁移

新安装由 Caddy 提供 HTTPS 入口。默认使用 TCP 8443。自定义端口时，Linux 将安装命令末尾改成 sudo WEB_PORT=9443 bash，Windows 在安装前执行 $env:ARK_WEB_PORT=9443。手动部署把 8443:8443 改成 9443:8443，放行 TCP 9443 后打开 https://服务器IP:9443。首次打开时，浏览器可能提示本地证书不受信任。Caddy 默认给 localhost 签发证书，使用 IP 访问时也会提示名称不匹配。请核对证书后再登录，长期公网访问推荐使用域名和受信任的证书。

手动迁移旧部署时，先备份 docker-compose.yml 和 data，在原目录合并上面的配置，保留自定义挂载和环境变量，移除管理端的 8080 公网映射，确认所选端口可用后运行 docker compose up -d。使用自己的反向代理时，可将 Linux 命令结尾改为 sudo HTTPS=0 bash，或在 Windows 安装前运行 $env:ARK_HTTPS=0。限制 HTTP 源站仅供代理访问，并设置 COOKIE_SECURE=true。

## 使用说明

### 下载代理

在支持下载代理的版本中，先到「主机资源 → 镜像管理」更新对应的游戏镜像。打开「设置 → 下载代理」，选择 SOCKS5 或 HTTP，填写容器能访问的 IPv4 地址或域名和端口。代理运行在宿主机上时可填 `host.docker.internal`，并允许 Docker 网络访问该端口。需要认证时同时填写用户名和密码。

勾选 ASE / ASA 服务端或 ASE 创意工坊 Mod，点击「测试连接」访问 Steam 下载节点，再保存设置。各服从下次下载起共用设置，包括共享文件安装。可选择在代理下载失败时直连重试。玩家连接、ASA 的 CurseForge Mod 和 Docker 镜像拉取各自使用原有网络。

### 发布到服务器列表

- 查询端口（UDP）要能从公网访问，网站会用它确认服务器
- 开服器只在服务器启动、可以连接后发布一次，不上报在线人数；在线状态和人数由网站自动获取

- Commander 0.4.21 起，ASE 的「投票领奖励」直接发到被投服的 ArkShop 或 TBroShop 账号。先用投票的 Steam 账号进服一次。已有商店账号且数据库可用时，停服也能发放。

### P2P 联机房

在服务器详情页打开「P2P 联机房」后，开服器会运行一个 EasyTier 节点，玩家用玩家工具加入房间后直连到这个节点，流量不经过中转。一个管理端的所有联机服务器在同一个房间里，玩家加入一次就能连任意一台；可以在管理端踢出和封禁房间里的玩家。

### 运营中心与玩家服务

在提供「运营中心」的版本中，请配套更新开服器和本服大厅。服主在顶部选择 ASE 或 ASA，按角色名或完整平台 ID 查档案、写内部备注、处理工单和发邮件。在「跨服处罚」选择单张地图或同游戏全部地图，支持警告、踢出、封禁和解封。限时封禁到期后由开服器发送解封指令，地图离线时等待恢复。「已发送」表示指令已发送，具体效果以游戏内为准。

- 玩家登录本服大厅，进入「玩家服务 → 工单与申请」提交问题、举报、申诉或白名单申请。ASA 需先在「我的」绑定 EOS ID。客服可接单、回复、写内部备注和结单。服主或游戏管理员批准白名单后写入该地图的「专属加入」名单，下次启动生效。服主可在网络设置里开启「只允许白名单玩家」。
- 在「邮件与补偿」填入一个或多个平台 ID。启用 ASE 增值授权后可附点券或复用活动奖励。玩家在「玩家服务 → 邮件」领取，游戏物品进入「我的物品」，在线后在目标地图领取。服主和财务可在「经济分析」查看点券流入流出、余额排行、充值及市场成交。
- 在「维护与事故」安排一次性任务、查看意外退出、发布通知。「活动与投票」支持限额报名和投票。服主可选择单张地图广播标题，或在投票到期且赞成多于反对时把该地图的游戏时间调至早上 8 点。提前结束会取消调时。
- 在「管理员」添加客服、游戏管理员、活动运营或财务子账号。子账号从开服器登录页进入对应工作区。服主可更新权限、停用账号，在「操作审计」查看管理端写入请求的操作人、时间、目标和结果。
- 在支持自定义权限的版本里，可逐项授权档案、工单与证据、白名单审批、处罚、活动和全局财务。地图留空代表全部。勾选地图后仅能操作指定地图，财务只支持全局授权。
- 「工单与申请」支持附一张 10 MB 以内的 PNG、JPEG 或 WebP 截图。先提问可查本服规则、公告、倍率和 Mod，点「转人工工单」后确认内容再提交。默认本地检索。启用 AI 后，玩家提出的问题和相关公开资料会发往服主配置的服务，服务不可用时回到本地检索。旧部署请在开服器的 `environment` 中逐行加入上表三个变量名，值由部署环境提供，运行 `docker compose up -d` 应用设置。
- 服主在「活动与投票」选择单张地图，发布经验、采集或驯服的限时倍率。活动至少持续 5 分钟，同一地图的时段需错开。切换倍率时，运行中的地图倒计时一分钟后重启，无人时可直接重启。取消倒计时会将这次变更延至下次启动。停服中的地图下次启动时按当前时段加载，活动结束后恢复最新基础配置。
- 「世界任务」按指定地图的累计在线人分钟计算。例如 5 人各在线 12 分钟，合计贡献 60 人分钟。达标后每位有贡献的玩家收到一封邮件。开启 ASE 增值授权后可设置每人奖励点券，提前结束或超时未达标则取消奖励。

### 本服大厅

在支持双大厅的版本中，开服器和本服大厅配套更新后，共用一次部署和 Steam 登录。选择 ASE 或 ASA 分别编辑站点信息、背景、公告、页面、指令集和排行榜。可复制另一边的站点信息和背景。「开放游戏」默认按可见服务器自动选择，也可以只开放一种。玩家可从 `/ase` 或 `/asa` 进入，聊天记录分别保存。开启跨游戏转发后，两边可以互看新发的全体文字消息。

开服器 0.4.24 搭配本服大厅 0.6.26 起，ASE 玩家用进服的 Steam 账号登录，在「我的 → 部落日志」查看最近 200 条跨图记录，可搜索来源服和事件，离线也能刷新。服主需启用 ArkApi 和 TBroTribeSync 0.7 或 0.8，开启 `SyncLogs`，确保开服器能读取插件配置的 PostgreSQL。新角色或换部落后，请等存档和部落成员同步完成。

ASA 玩家进入游戏后，在「我的」选择服务器、填写 EOS ID，再输入游戏私信中的验证码。服务端需要支持按 EOS ID 发送 RCON 私信。角色和部落地图需要等待存档同步。自动发放、点券商店、在线充值和 VIP 目前只支持 ASE。

**大厅背景**。需要 Commander 0.4.4 和本服大厅 0.6.17 或更高版本。在「本服大厅 → 大厅设置 → 大厅资料」点「上传图片」，选择 10 MB 以内的 JPG、PNG 或 WebP。预览后点「保存」或「保存并开启」。玩家网页会居中裁切图片并压暗显示，建议用主体居中的横图。点「更换图片」可替换，点「恢复默认」再保存可移除。背景随大厅配置一起迁移，导入没有背景的配置会恢复默认。

**换机迁移**。在旧机的「本服大厅」点「导出配置」下载 JSON，包含已保存的大厅资料、显示设置、公告、规则与指南、指令集、排行榜、商品、活动、兑换码、奖池和充值套餐。先在新机建好游戏服，点「导入配置」，核对摘要，按需勾选访问地址和端口，再点「覆盖并导入」。此操作会替换新机的大厅配置和页面。游戏版本相同且服名在两边均唯一时，自动匹配显示设置和 VIP 发放服。请核对其余服务器，按需重选 VIP 发放服。

大厅开关、授权和支付商户信息沿用新机设置。导入后请核对插件、授权和商户，再逐项开启增值功能。玩家余额、订单、领取记录、历史赛季和聊天记录需另行备份迁移。

本服大厅免费开放，无需绑定服主 Steam 账号或输入授权码。在顶部导航「本服大厅」里打开，访问地址留空时默认使用 HTTPS（TCP 8090），请放行实际设置的端口。推荐用 HTTPS 保护登录和聊天。将带 #tls-sha256= 的完整链接分享给玩家工具，浏览器首次打开时核对证书指纹。使用自己的反向代理时，填写对外 HTTPS 地址，代理通过 HTTP 连接大厅。在「大厅设置」搜索服务器，批量显示或隐藏匹配项。首次配置可点「保存并开启」，运行后点「复制链接」分享完整地址。公告和规则分别在「公告」和「规则与指南」发布。「排行榜和赛季」的奖励单独保存。本服大厅运行在单独的受限容器里，只能读取管理端为它生成的数据。

**在线角色**。Commander 0.4.13 搭配本服大厅 0.6.22 起，每 30 秒用原生 ListPlayers 刷新在线名单。离线或转服时可以继续使用原地图商店和聊天，确认新地图后自动切换。多张地图都有存档时，按角色最后在线时间定位。角色名、角色 ID、等级和部落来自对应地图的存档。活动、抽奖和领取到游戏需要在线。刚建角色或转服后可以先看聊天消息。若发送时提示「发言冷却中」，等当前地图存档同步并显示角色名后再发送。Commander 的「跨服在线玩家」和「玩家」支持按角色 ID 搜索，点「玩家」里的角色 ID 或平台 ID 可分别复制。

**社区聊天**。支持社区聊天的版本在「本服大厅 → 聊天记录」提供搜索、置顶、删除、禁言和解除禁言。展开「频道、通知与成员管理」可创建或归档频道、发布系统通知，在玩家发言旁可以任命聊天管理员。玩家消息和系统通知每条限一行，最多 100 个字符。Discord 和 KOOK 转入大厅的消息会合并成一行，超长时截断。管理员能在自己有权限的频道置顶。服主可查全体、部落、系统和自定义频道，私聊仅双方可在大厅查看。管理时请保持大厅在线。

消息和图片按日期保留 7 天，置顶同样会到期。首次升级到 SQLite 聊天存储时会清除旧版文件记录。需要保留旧记录时请在升级前自行备份。大厅独立收发社区消息，原生 ARK 聊天框仍可输入游戏指令。

**指令集**。在「本服大厅 → 指令集」点「添加指令」，填写本服已支持的聊天指令（如 `/home`）和可选说明，按需调整顺序后保存。指令以 `/` 或 `!` 开头，参数用空格分隔。所有地图共用这份清单，玩家可复制或用玩家工具填入游戏聊天框。实际权限由游戏和插件管理。删除全部指令并保存即可隐藏入口。

在开服器设置中绑定购买时的 Steam 账号，到「本服大厅 → 增值授权」激活授权。原在线充值授权继续有效。使用旧版界面时，授权管理和活动位于「增值功能」。

**发放物品和驯服恐龙**。在每台可领取的 ASE 服启用 ArkApi 和 RCON。停服后停用旧 ExtendedRcon，在「插件 → 浏览插件 → ArkFGF 商城」免费安装并启用 TBroExtendedRcon。两个插件注册同名命令，只启用一款。开服后在 ArkApi 日志确认加载成功。[插件使用说明](https://store.arkfgf.com/products/TBroExtendedRcon)

**编辑奖励**。在有「奖励类型」的版本中，抽奖奖池、活动奖励和点券商店共用 TBroShop 商品编辑界面。左侧添加或搜索，右侧编辑、复制或删除。选「游戏奖励」后填写显示名称，在「发放奖励」中组合物品、恐龙、命令、空投、印痕和经验。物品可设图纸、护甲、耐久和伤害，恐龙可设性别、绝育、鞍、直接生成、漫游者配件和加查产物。组合及特殊奖励需在领取服启用 TBroExtendedRcon 0.2 或更高版本，整份领取。奖池每一项按权重参与一次抽取，也可单独选金币或点券。

**活动和周期卡**。看到独立菜单的版本可分别开启签到、周期卡、兑换码、组合礼包、通行证、首充、累充、邀请和玩家市场。每项直接添加点券或游戏奖励。周期卡可自定天数，含购买日，续费顺延。旧周卡和月卡对应 7 天和 30 天。点券直接到账。活动、商店、市场和抽奖的物品与恐龙进入「我的物品」。玩家进入目标地图后点击「领取到游戏」，系统按角色此时所在地图发放。离线时保留待领记录。

**玩家管理与权限组管理**。Commander 0.4.21 起，开启本服大厅并激活增值授权，选择启用 ArkApi 的可见 ASE 服。按名字或 SteamID 搜索，点击「管理」查看权限、有效期和后台记录，可增减点券或调整游戏金币。扣回金币不计入累计消费。在「权限组管理」查看组员、编辑权限节点。Permissions 支持默认 SQLite 和 MySQL，修改需要运行中的关联服启用 RCON。

**VIP 会员**。在可见的 ASE 服启用 ArkApi、RCON 和 Permissions。在「VIP 会员」读取或创建自定义权限组，管理权限节点，再添加直购套餐、设置价格和天数并开启保存。权限组操作即时生效。共用数据库的地图选择一台发放服。开启在线充值后，玩家可直接支付，插件按 Steam 账号授予限时组，同组续购顺延。旧版点券会员保留原大厅权益。

**游戏内寄存**。使用 Commander 0.3.22 和本服大厅 0.6.9 或更高版本。各参与地图停服后从 ArkFGF 商城安装 TBroMarket，在「玩家市场」开启交易（旧版在福利中心）。输入 `/sellitem` 寄存快捷栏第一格整组物品，或卸鞍清空背包后对准符合条件的成年恐龙输入 `/selldino`。存档后在「我的物品」定价寄售，买家在启用 TBroMarket 和对应模组的地图领取。[安装与使用说明](https://store.arkfgf.com/products/TBroMarket)

**点券商店**。同一大厅的点券按 SteamID 跨地图通用。服主可查询余额和流水、增减点券，在可见的 ASE 服启用 TBroExtendedRcon，添加物品或驯服恐龙并标价。玩家用 Steam 登录，在点券商店购买后，在「我的购买记录」点「领取到游戏」。系统按领取时角色所在服发放。离线时保留待领商品。Commander 0.3.25 搭配本服大厅 0.6.12 支持分类、排序、冷却、每日和累计限购。每日限购按北京时间零点重置。组合发放物品、恐龙、命令、空投、印痕和经验，设置自定义属性或按权限组、等级和开服时间限制购买时，需在各参与地图更新 TBroExtendedRcon 至 0.2 或更高版本。权限组条件需启用 Permissions，开服时长从 Commander 创建该地图时算起。此类商品在线购买，由本人整单领取。

**ASE 恐龙服务**。Commander 0.4.17 搭配 [TBroShop 0.23](https://store.arkfgf.com/products/TBroShop) 支持遗传色和变性。各领取地图启用 Permissions 和 RCON。在商店商品或礼包中选择「恐龙服务」。在点券商品中选择「恐龙服务次数」，填写对应礼包编号、相同的服务类型和次数。玩家在线购买并领取后，对准自己的恐龙使用服内礼包命令，例如 `/kit paint 0 14` 或 `/kit sex 母`。TBroShop 直接发放这些次数，付费礼包和定期赠送礼包请使用不同编号。[TBroDinoName 0.1](https://store.arkfgf.com/products/TBroDinoName) 可独立为新生幼崽和首次驯服的恐龙按属性点命名。

**抽奖**。选择每抽消耗金币或点券。涉及金币时，按抽奖时角色所在的可见 ASE 服结算 ArkShop 或 TBroShop 积分。奖池独立于商店礼包，可添加金币、点券、物品和驯服的恐龙。物品和恐龙需要目标服安装并启用 TBroExtendedRcon。搜索游戏资源或粘贴完整蓝图路径，填写数量、品质或等级，设置各项权重，勾选「开放抽奖」并保存。权重为 3 和 1 的两项奖品对应 75% 和 25%。

TBroShop 推荐使用 PostgreSQL。Commander 0.4.7 起支持查询余额，0.4.8 起支持金币抽奖、点券抽中金币和金币抽中点券。沿用插件连接，商店账号需要读写玩家积分、在当前 schema 建表和读写抽奖记录的权限。默认 SQLite、MySQL 和 MariaDB（InnoDB）也支持抽奖。换机时同时备份 Commander 数据和商店数据库，包括玩家表、抽奖记录、领奖状态、奖池进度和转账记录。

看到「添加奖池」时，可分别设置各池名称、开关、消耗和奖品。原有奖品在默认奖池中。每日限抽和保底抽数填 0 即关闭。设置第 10 抽保底并勾选保底奖品后，前 9 抽未中，第 10 抽只在勾选项中按权重抽取，提前抽中也重新计数。每日次数在北京时间零点重置，保底进度跨日保留。各池单独计数，点券跨服共享进度，金币按商店库共享。开启「开放抽奖」和「启用此奖池」，点击「保存全部奖池」。

涉及金币时，玩家先进入目标服建立商店账号，用 Steam 登录大厅，在「抽奖」选择奖池，核对余额、消耗、剩余次数和下一抽概率，点击「抽一次」。中央指针停在中奖卡片上。金币和点券自动到账，物品和恐龙在中奖处或「我的奖品」点「领取到游戏」。离线时奖品保留，转服完成后刷新，即可在当前服领取。抽奖暂停后仍可领奖。

**金币写入权限**。后台调账、充值与投票奖励使用默认 SQLite、MySQL 或 MariaDB 的 InnoDB 表或 TBroShop PostgreSQL。请确认 Commander 可读写商店玩家表、建表并记录转账。迁移时一并备份开服器数据和商店库中的转账、调账记录。

**在线充值**。在「自定义易支付网关」中填写兼容易支付 MD5 协议的 `mapi.php` 和 `api.php` 所在的公网 HTTPS 目录，填入商户 ID 和密钥，勾选已开通的支付方式。保存后可发起 0.01 元测试支付，实际扣款，测试单不发点数。套餐可选大厅点券、游戏金币或已配置的 VIP。玩家在「在线充值」付款，Commander 0.4.21 起金币优先发到角色所在的可见 ASE 商店服。离线时若只有一份匹配的商店余额，停服也可到账。多份独立余额请进目标服。旧订单按原选服发放。超过 24 小时的待支付订单默认收起，服主可在「充值订单」勾选显示后查单。切换网关后，旧订单继续使用原商户查单。

ASE 玩家进服并用同一 Steam 账号登录后，在「商店」核对当前地图，点击「我的金币」旁的刷新按钮更新余额和礼包次数。商品详情也显示余额，「我的」还显示累计消费和礼包剩余次数。若暂时查不到余额，可在游戏聊天框输入商店页显示的查询命令（默认 `/points`）。

ArkShop 和 TBroShop 支持默认 SQLite 文件、MySQL 和 MariaDB。Commander 0.4.7 配合本服大厅 0.6.19 起，还能沿用 TBroShop 的 PostgreSQL 配置查询金币、累计消费和礼包次数。请确认 Commander 能连接数据库，插件账号有权读取玩家表。PostgreSQL 表名区分大小写，默认为 `ArkShopPlayers`。共用同一张玩家表的地图显示相同的余额。

### Agent 接入（MCP）

1. 打开「设置 → Agent 接入（MCP）」，填写令牌名称后点「创建」（只想让 Agent 查看时打开「只读」）。令牌只显示一次
2. 创建令牌后，弹窗里有一段现成的话，直接复制发给你的个人 Agent（Hermes、Openclaw、豆包、DeepSeek 等），它会自己把这个 MCP 服务加进去。也可以手动添加：地址是 `https://<主机>:8443/mcp`（Streamable HTTP），请求头带 `Authorization: Bearer <令牌>`，设置页还有可以复制的 JSON 配置
3. 在同一页面撤销令牌后立即失效

MCP 和网页用同一个端口。暴露在公网时请放在 HTTPS 反向代理后面，因为每次请求都带着令牌。

## 常见问题

**怎么更新管理端？** 点右上角的版本号或「新版本」提示，查看更新日志和发布时间，点「立即更新」开始升级。旧版可从「设置 → 关于」检查更新。期间页面大约一分钟打不开，完成后自动刷新；运行中的 ARK 服务器和 P2P 联机房不会停止，新版本没能正常启动时自动恢复到原来的版本。一键更新要求使用 `tbro98/arkservercommander:latest` 并挂载 `/var/run/docker.sock`；固定了版本号时，先修改镜像标签，再在 `docker-compose.yml` 所在目录执行 `docker compose pull && docker compose up -d`。

**怎么更新 ARK 服务器镜像？** 在「主机资源 → 镜像管理」（旧版在首页）里点「检查更新」，再点「更新」。可以只更新镜像（运行中的服务器下次启动时换新镜像），或者更新后马上重启运行中的服务器。存档和配置保存在卷里。共享模式换运行镜像后会重新准备游戏文件。

**ASA 的 3D 地图怎样读取地形？** 带 ASA 3D 地图的版本在「存档数据 → 3D 地图」中直接读取当前地图的游戏资源。首次打开时解析地表碰撞高度场，游戏资源更新后会重新生成缓存。玩家、基地、驯养恐龙和建筑的位置来自存档。洞穴和岩石等独立网格不在高度场内。找不到地形时，检查地图名和地图 Mod 是否已安装。

**多张地图怎样共用服务端文件？** 提供「共享服务端文件」开关的版本，新服默认开启。已有服停服后在「管理」开启，再启动迁移。首次需要额外空间下载和创建镜像。游戏、分支和运行镜像相同的服可以共用游戏层。更新单服时其他服仍使用原版本。相同组合的 ASE 工坊 Mod 也可共享，手动上传的 Mod 各服独立。支持 ASA Mod 去重时，每台服先下载安装，下次从面板启动时同服主、同文件系统上的共享服可复用同项目、同版本、内容一致的静态包。需支持硬链接和符号链接，关闭共享时需预留复制空间。迁移会删除内容相同的静态副本，自定义资源保留在原目录，需要使用时关闭共享并启动补齐游戏文件。「主机资源 → 磁盘占用」（旧版在首页）显示估算节省量。

**数据在哪里？怎么备份？** 共享资源位于本机 Docker 镜像中。默认情况下服务器的存档、配置、插件在 `data/servers/<编号>/`，备份在 `data/backups/<编号>/`。可以在服务器详情页的「备份」标签里备份、下载和恢复，也可以在「定时任务」里设置定时备份。删除服务器时默认保留数据。

**能在 Windows / macOS 的 Docker Desktop 上运行吗？** 可以，`docker-compose.yml` 不用改。Docker Desktop 读写 `./data` 要经过文件共享，下载约 20 GB 的服务端文件会非常慢，所以管理端会自动把独立文件放进 Docker 自己的卷里，存档、配置、插件和备份仍在 `./data`。执行 `docker compose down` 后再启动会换一个新卷，管理端会自动把服务端文件复制过去。不需要时设置 `SERVER_FILES_VOLUME=off`。

**用的是哪些镜像？** 管理端是 [`tbro98/arkservercommander`](https://hub.docker.com/r/tbro98/arkservercommander)。生存进化（ASE）服务器默认用原生 Linux 版服务端 `tbro98/ase-server:linux`，启用 ArkApi 时用 `tbro98/ase-server:proton`（GE-Proton 运行 Windows 版）；生存飞升（ASA）服务器用 `tbro98/asa-server:proton`。服务器用到的镜像还没下载时，启动时自动下载。

**怎么让服务器有更新时自动更新？** 在服务器详情页的「定时任务」里添加「有更新时更新」，例如每 30 分钟检查一次。没有新版本时什么都不做；有新版本时先在游戏里广播倒计时（可以设置没人在线时直接执行），再停服、只更新有变化的游戏本体或 Mod，然后重新启动。也可以在「管理」标签里手动「检查更新」。

**怎么设置管理员和白名单？** 在服务器详情页的「玩家」标签里编辑管理员、专属加入和满员可进三个名单。专属加入名单要在「编辑设置 → 网络 → 连接」里打开「只允许白名单玩家」才生效；管理员和专属加入名单重启后生效，满员可进名单立即生效。

**生存飞升（ASA）服务器怎么进？** 生存飞升（ASA）没有查询端口，也不在 Steam 的服务器列表里。玩家在游戏内的服务器列表里搜索名称，或者在控制台输入 `open IP:端口`。

## 界面截图

**服务器列表：卡片视图，启停和控制台、日志、设置入口**

![服务器列表](images/servers.png)

**列表视图：一行一台服务器，状态、玩家、资源和连接地址**

![列表视图](images/servers-list.png)

**服务器详情：连接信息、配置和 Mod 更新**

![服务器详情](images/server-detail.png)

**管理：更新游戏 / Mod、重建容器、配置导出导入和复制、删除服务器**

![管理](images/server-manage.png)

**定时任务：重启、备份、更新、有更新时更新，带倒计时广播**

![定时任务](images/server-schedules.png)

**编辑服务器：按用途分组，左侧导航，改过的项显示数量**

![编辑服务器](images/form-general.png)

**Mod 与集群：创意工坊 Mod 名称和加载顺序、跨服传输**

![Mod 与集群](images/form-mods.png)

**倍率：GameUserSettings.ini、Game.ini 和启动参数里的设置统一编辑**

![倍率](images/form-rates.png)

**搜索设置：按名称、键名或说明跨分组查找**

![搜索设置](images/form-search.png)

## 反馈

- 服主 QQ 群：953242676
- [加入服主 KOOK 群](https://kook.vip/uYuJOJ)（群 ID 44818276）
- 或者在本仓库提 [Issue](https://github.com/TBro1998/ArkServerCommander/issues)

ARK、方舟是 Studio Wildcard 的商标。arkfgf开服器是第三方工具，和 Studio Wildcard 没有关联。
