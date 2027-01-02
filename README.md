<p align="center"><img src="images/icon.png" width="96" alt="ARKFGF"></p>

<h1 align="center">ARK Server Commander</h1>

<p align="center">
  English | <a href="README-zh.md">中文</a>
</p>

<p align="center">
  A free, self-hosted web manager for ARK: Survival Evolved (ASE) and ARK: Survival Ascended (ASA) dedicated servers on Linux + Docker.<br>
  <a href="https://arkfgf.com/en/commander"><b>About and install</b></a> ·
  <a href="https://hub.docker.com/r/tbro98/arkservercommander">Docker Hub</a> ·
  <a href="https://github.com/TBro1998/ArkServerCommander/releases">Release notes</a> ·
  <a href="ROADMAP.md">Roadmap</a>
</p>

> This repository only publishes releases and release notes. The source code is not public.

> ⚠️ The project is still in development and some features have only been verified in test environments. Try it on a test server first.

Open Servers after signing in. Where available, Players across servers lists each connection with its current map, server and platform ID. Search by player, map, server or ID. Select a row to open player management on that server. Each server card shows its player count. Open Host resources for images, databases and disk usage.

Starting with v0.4.49, ASE and ASA server cards, list rows and details use the online roster in Players. The roster refreshes every 30 seconds. An empty server shows 0. A ready server shows “—” when its roster is unavailable. If that persists, run `ListPlayers` in the server’s Console to check the response.

Select Maintenance to find servers with game, mod or image updates or pending settings. Each server counts once. Select Servers with issues to review problems. Select the active filter again to see all servers. You can start multiple stopped servers together. Cluster IDs are masked by default. Use the eye icon to show or hide an ID.

Expand Operations to compare hourly peaks today, yesterday and a week ago. Check the all-time peak, unique players, new and returning accounts and average play time. Select one server or all servers for the last hour, 24 hours or 7 days. Activity tracking starts after upgrading. Minute samples count a platform ID once across maps. Accounts seen for the first time today count as new, and accounts seen on an earlier day count as returning.

Maintenance calendar lists the next run of each maintenance task. Stability shows availability, unexpected exits and restarts over 24 hours. Backups flags failures, missing backups and backups older than 24 hours. Resources charts CPU, memory and disk space and estimates days left after at least one day of growth. Commerce shows today’s paid top-ups, credit spending, shop orders and draw participants.

![Home in earlier versions](images/home.png)

## Features

**Hosting and operations**

- Each server runs in its own Docker container. Choose ASE or ASA when you create it; clusters (cross-server transfers) are supported
- Versions with Share server files reuse matching local game builds and ASE Workshop sets by default for new servers
- One-click start / stop / restart and automatic restart on crash. See the current stage (downloading, installing mods, loading, joinable), online players and CPU / memory / disk at a glance
- 100% CPU represents one logical CPU. On supported ASE images, look for `[Performance]` in container logs for setup and game startup times, CPU quota and the sync backend reported by Wine. Supported Commander builds keep a separate Proton prefix for each ASE server with ArkApi and reuse it across container recreation.
- Scheduled tasks: restart, backup (keep a number of copies or a number of days), update, update when available, wipe, command, start / stop
- Shutdown countdowns: broadcast a countdown in game before stopping, restarting or updating, with your own messages and reason; run right away when nobody is online; cancel at any time
- One-click server and mod updates, or update on every start; or check Steam and the Workshop on a schedule and only count down, update and restart when something is new; choose the game version (Snail Aquatica (361) / Wildcard Original (358))
- Follow server output, game logs and plugin logs in Logs. Each start saves server output and the game log separately. Select, view or delete earlier runs even after the container is recreated. Clean up old logs keeps the newest file in the selected tab. The RCON console supports commands, broadcasts and world saves.
- Player management: online players and players from the save in one list; message, rename, kick, kill, ban and unban; edit the admin, exclusive-join (whitelist) and join-when-full lists
- Save backups: manual or scheduled, download, upload, restore
- Save data: players, tribes (members and tribe log), tamed creatures (level, stat points, imprint) and structure counts read from the save files, shown on the official map
- Reachability check: after a server starts, Commander checks whether players can reach it from the internet and lists likely causes when they can't

**Configuration**

- GameUserSettings.ini, Game.ini, Engine.ini and launch arguments in one editor grouped by purpose (rates, breeding, structures, PvP, map-specific options and more), with search across groups and a raw text view
- In **Advanced → Config files**, select a GameUserSettings.ini section to edit it or choose **Add custom section** to paste multiple lines of mod settings. Choose **Show full config file** to edit the entire file
- In **Overrides → Levels & XP**, enable player or dino levels and choose **Calculate XP**. Enter total XP at level 2 and the maximum level. Commander distributes the difference evenly across the levels, and you can adjust individual values before saving
- Player and dino stat multipliers in a table; overrides such as engrams, level XP, per-creature damage and resistance, creature replacements and spawn weights, per-resource harvest amounts, crafting costs, stack sizes, supply crate contents and spawn containers are edited in forms, picking creatures and items from a searchable list instead of writing them by hand. The list is read from the server's own game files, so it includes the mods it loads; on ASE it has English and Chinese names, builds with the ASA dictionary match official creature and item names by class and fall back to class labels
- Welcome message and broadcasts in a color editor: select text and pick a color instead of writing RichColor tags
- Import by file or settings group, or copy to several servers at once. Between servers you can select the name, game branch (ASE), admin password, launch arguments, mods and more. Each server has its own ports. Exported JSON omits the admin password.
- From v0.4.19, stop the ASA server, open **Plugins → ASA bilingual items and creatures**, choose GitHub or a mirror and click **Download and apply**. The text-only patch loads for this server on its next start, independently of AsaApi. An explicit -culture setting takes precedence over Simplified Chinese. Stop the server before updating or uninstalling. From v0.4.20, the Plugins tab shows the percentage, downloaded amount, total and speed for each server. Players can install the client patch and fonts in Player Tools v0.4.15 or later.
- On the Plugins tab, click Export beside a plugin or select several and click Export selected. Keep the ZIP private. It includes files and settings that may contain database passwords or license codes. Common SQLite files, logs and temporary files are skipped. Stop the target server and use Upload plugin zip for the same game. New installs restore the settings and enabled state. Updates keep the target's config.json and enabled state. Set up the framework, licenses and databases separately.
- Select plugins on the Plugins tab and choose Copy to other servers. Click Select all above the target list to select every eligible server. Click again to clear the selection. You can also select plugins in Import config → From another server. Both servers must run the same game. The source can stay online. New plugins keep their settings and enabled state. The target loads enabled new plugins on its next start.
- Starting with v0.4.54, copying an existing plugin replaces its files, version and `config.json` by default and keeps the target’s enabled state. Stop the target before replacing plugin files. To sync settings while the target is online, clear **Replace plugin files and version**. To keep the target settings, clear **Back up and replace the target settings**. Clear both to skip existing plugins.
- Before replacing settings, Commander saves a timestamped backup under `plugin-config-backups/<plugin>/` in the target server’s data directory. A failed backup stops the copy for that plugin. If the source has no `config.json`, the target keeps its settings. To restore, paste the backup into the target plugin’s source editor and save.
- Mods: Workshop names and previews for ASE, paste a link to add a mod, drag to reorder, detect and update only the changed mods, total conversion mods, clean up mods that are no longer used; with your own Steam Web API key, browse and search the Workshop in Commander; CurseForge project IDs for ASA. In builds with Search CurseForge, set CURSEFORGE_API_KEY on the Commander container and recreate it. Open Mods to search, preview and compare local and latest file IDs. The game updates configured mods at startup
- Plugins: ArkApi for ASE (3.56 built in) and AsaApi for ASA, enabled per server. Install and update plugins from ark-server-api.com through the plugin catalog or upload a zip; edit config.json in the browser
  - In v0.4.46 and later, search **Server plugins** by name, description or dependency. Filter by enabled state, updates or missing files and dependencies. The Chinese interface shows original names next to translations. Select a name for details. **Select all** applies to current results. Bulk actions include previous selections across filters. On narrow screens, select plugins and open **Bulk actions**. Expand **Manual install** for ZIP files and URLs or **Versions & settings** for framework versions and ASE plugin machine ID settings.
  - Starting with v0.4.39, each ASE server with ArkApi keeps a fixed network adapter address so plugins using the game's device ID can retain their licenses across restarts and container rebuilds. **If your license works, leave the game server running while updating Commander** so it can try to save the current address. Then restart the game server from Commander and check the plugin log. If the server was stopped or its machine ID already changed, contact the plugin author about rebinding. Use Docker Engine 25 or later if the server also uses Commander's database network.
  - Starting with v0.4.40, Windows setup saves the first host network adapter’s MAC address locally. All ASE maps with ArkApi use it by default. This requires Docker Engine 25 or later. For older installations, copy the command from **Plugins → ASE plugin machine ID**, run it once in PowerShell on the host and refresh the page. If a map is licensed to its dedicated address, stop that map and turn off **Use the Windows host MAC address** before starting it again.
  - In v0.4.40 and later, **Browse plugins** and the **Plugins** tab show bytes downloaded, download speed, and verification and installation status for plugins and frameworks. A percentage appears when the file size is known.
  - In v0.4.41 and later, return to the same server’s **Plugins** tab after reloading the page to follow an active install. During a store update, **Browse plugins** reopens the ArkFGF Store. If the request times out, you can still browse recent listings from this tab. Select **Refresh catalog** to update versions and license status.
  - In v0.4.51 and later, choose a **Store download route** under **Plugins → Browse plugins → ArkFGF Store** on ASE. **Auto (China first)** uses the store if the mainland package is unavailable or fails to download or verify. You can also select **Mainland China (HTTP)** or **Store (HTTPS)**. Your browser remembers the choice for installs and updates. Commander checks the file size and SHA-256 on both routes.
  - Plugins can include `config.form.json`. For plugins installed from the ark-server-api.com catalog without a bundled form, opening the configuration checks the store for a matching form and updates. The Form tab shows the revision. Your browser caches downloaded forms. ArkShop and Permissions are supported.
  - Commander 0.4.2 reads the TBroShop 0.2 form from `ArkShop/config.form.json`. If it is missing, enable the online catalog and open the configuration to fetch it from the store. For an offline update, copy just the form from the TBroShop package and keep your existing `config.json` and player database.
  - Open Host resources → Databases and select Deploy a database. We recommend PostgreSQL for new TBroShop and TBroTribeSync installations and MariaDB for older plugins that only support the MySQL protocol. Select the connection in the plugin settings.
  - In builds with a **Database version** selector, choose MySQL or MariaDB, then select MySQL 8.0.20 or MariaDB 11.3.2 if your plugin requires it. The defaults are MySQL 26.10 and MariaDB 13.1. Rebuilds reuse the selected image tag.
  - For legacy plugins with SSL compatibility issues, builds with **Disable SSL for legacy plugins** offer this switch when deploying MySQL or MariaDB. For an existing Commander deployment, select Edit, save the setting and restart the database (start it if stopped). The rebuild keeps the original data volume. All traffic on this port becomes unencrypted. Use only on trusted networks. Turn the switch off and rebuild to restore the defaults.
  - **Migrating plugin data from ASM**. In builds with Import / export, back up the old database, let the plugin create its target tables, then stop game servers and other writers on both sides. Keep both databases running. On the target, select Import / export → From MySQL. Enter a read-only MySQL or MariaDB connection (use `host.docker.internal` for the host on Docker Desktop), load source tables and select the ones to import. Target tables must be empty with matching names and compatible columns. MySQL and MariaDB targets require InnoDB. For PostgreSQL, check plugin support first. For old ArkShop data written as UTF-8 over latin1, use the legacy option and migrate those tables separately. Verify player data and each map’s plugin connection before reopening.
  - Export file downloads selected tables as an `.arkdb.gz` file for Import file on another instance. It contains table names, column names and rows only. Uploads are limited to 2 GiB. Save schema definitions and plugin settings separately and keep player data private.
  - In builds with **Reset database**, stop all game servers and other writers sharing the instance and back up first. Under Host resources → Databases, select Reset database on a Commander-deployed instance and type its container name to confirm. **This permanently deletes every database, table, row and extra account on that instance.** Commander starts an empty database using the saved connection details. Wait for initialization to finish before starting plugins to recreate their tables.
  - Open the TBroTribeSync 0.7 configuration under Plugins to enter your license key, choose what to sync and select a deployed PostgreSQL database or enter connection details. Use a separate shared database for each cluster. Save, then run `TribeSync.Reload` and `TribeSync.Status` in RCON.
  - Stop the ASE server and open Plugins → Browse plugins → ArkFGF Store. Install free plugins directly or select Buy license to open the product page. Link the Steam account holding the license in Settings, refresh the list, and select Download and install for a plugin marked Licensed. If you see Install purchased, select it to verify and install. Back up first if an existing plugin uses the same folder. Configure the license code as instructed. [My licenses](https://store.arkfgf.com/licenses)

**arkfgf.com** (sign in with Steam to link an [arkfgf.com](https://arkfgf.com/en) account)

- **Publish to the server list**: one switch puts a server with a public IP on [arkfgf.com/ase/servers](https://arkfgf.com/en/ase/servers)
- **P2P rooms**: host without a public IP; players join from [arkfgf.com/rooms](https://arkfgf.com/en/rooms) with [ARKFGF Player Tools](https://github.com/TBro1998/ArkPlayerTools). A server uses either the server list or a P2P room, not both
- **Player portal**: a web page for your players with announcements, server status and settings, your rules and guides and the ArkShop store; players who sign in with Steam see their points. Player Tools can open it directly

**Also**

- Update Commander itself with one click; if the new version fails to start, the previous one is restored automatically
- Built-in MCP endpoint so personal agents such as Hermes, Openclaw, Doubao and DeepSeek can manage servers, with full-control or read-only tokens
- Chinese / English interface

## Install

### Requirements

- Linux + Docker, or Windows 10 / 11 + Docker Desktop (see "Install on Windows" below); Docker Desktop on macOS also works, see the FAQ
- 8 GB+ memory and 20 GB+ disk per ARK server recommended

New to Linux or Docker? Follow the [beginner install guide](https://arkfgf.com/en/commander/install): it walks through getting a server, installing Docker and opening the web panel, with copy-ready commands for both a Linux server and a Windows PC.

### One-click install

Setup first asks for the installation path. Enter a full path or press Enter for the default. Linux uses `/opt/ark-commander`. Windows uses `D:\ArkCommander` or `C:\ArkCommander` without a local D: drive. Choose the original folder when redeploying.

The one-click script installs Docker on Linux or WSL and Docker Desktop on Windows, sets up a registry mirror when needed and starts Commander. Windows setup remembers the folder across restarts. Enter the Commander HTTPS port when prompted or press Enter for **8443**. Open the address printed by setup.

Running setup again in the same installation directory prompts for the port again, backs up the old configuration as `docker-compose.yml.bak.*` and generates a new file. It recreates the containers and reuses the `data` folder. Merge any custom mounts and environment variables from the backup.

Linux (as root or with sudo):

```bash
curl -fsSL https://arkfgf.com/install/commander.sh | sudo bash
```

Windows (paste into a normal PowerShell window; click Yes in the administrator permission pop-up):

```powershell
iex ([Text.Encoding]::UTF8.GetString((iwr -UseBasicParsing https://arkfgf.com/install/commander.ps1).RawContentStream.ToArray()))
```

Notes:

- On Windows the PC has to restart once after WSL is turned on. After you restart and sign in, the script continues by itself; there is no need to paste the command again.
- The script also installs Docker Desktop on Windows Server 2022 / 2025, though Docker does not officially support it there; on a cloud server the provider must also enable nested virtualization. A Linux cloud server is usually the better choice.
- The default install folder is `/opt/ark-commander` on Linux and `D:\ArkCommander` on Windows (`C:\ArkCommander` if there is no D: drive).
- The script cannot change your hosting provider's security group, so on a cloud server you still need to open the ports yourself; see the [beginner install guide](https://arkfgf.com/en/commander/install).
- Use the default HTTPS setup to protect admin credentials and sessions. Use Docker Compose 2.23.1 or later.
- If the script fails, install manually with the steps below.

### Start

Create a folder containing [docker-compose.yml](docker-compose.yml):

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

Then run in that folder:

```bash
sudo docker compose up -d
```

Open `https://<server IP>:8443` in a browser. The first visit takes you to the setup page; create the admin account, sign in and click "New server".

### Install on Windows (Docker Desktop)

Good for trying Commander out or playing with a few friends; the servers are only online while your PC is on. You need 64-bit Windows 10 (22H2) or Windows 11, ideally 16 GB+ RAM and 50 GB+ free disk (an SSD is best), with virtualization enabled in the BIOS (Task Manager → Performance → CPU should show Virtualization: Enabled).

1. Search the Start menu for PowerShell, right-click it, choose "Run as administrator", run `wsl --install`, then restart the PC.
2. Download and install Docker Desktop from the [Docker website](https://www.docker.com/products/docker-desktop/), keeping "Use WSL 2 instead of Hyper-V" checked. Open it, accept the agreement (you can skip signing in), and wait until the bottom-left corner shows Engine running. Turning on "Start Docker Desktop when you sign in" under Settings → General is recommended.
3. Open a normal PowerShell window (not administrator) and paste the whole block below. It writes docker-compose.yml to `D:\ArkCommander` and starts Commander (without a D: drive, change both `D:\` to `C:\`):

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
if ($LASTEXITCODE -eq 0) {
  iex ([Text.Encoding]::UTF8.GetString((iwr -UseBasicParsing https://arkfgf.com/install/ase-host-mac.ps1).RawContentStream.ToArray()))
}
```

4. Open `https://localhost:8443` in a browser, create the admin account, sign in and click "New server".

Notes:

- Docker Desktop must stay running while you host, and the PC must not sleep; quitting Docker Desktop stops Commander and the ARK servers.
- The first start downloads about 20 GB of server files, slower on Windows than on Linux. Commander can share game resources through Docker images and store private files in a Docker volume; saves, settings and backups live in `D:\ArkCommander\data`.
- **ASE** — In Steam, go to View → Game Servers → Favorites and add `IP:query port` (for example, `127.0.0.1:27015` on the same PC). In game, select Join ARK → Favorites to join.
- **ASA** — Type `open IP:game port` in the game console (for example, `open 127.0.0.1:7777` on the same PC).
- Use the ports assigned to your server in Commander. Friends on the same network replace `127.0.0.1` with the host PC’s IPv4 address. Run `ipconfig` in PowerShell to find it. For friends elsewhere when you have no public IP, use a P2P room as described in Usage notes below.
- WSL uses at most half of your RAM by default, which is tight for ARK on a 16 GB PC: put `[wsl2]` and `memory=12GB` on two lines in `%UserProfile%\.wslconfig`, run `wsl --shutdown` in PowerShell, then reopen Docker Desktop.

### Optional environment variables

Add them under `environment` in `docker-compose.yml`; none are required:

| Variable | Description |
| --- | --- |
| `COOKIE_SECURE` | Set to `true` when you use HTTPS. Leave it unset for plain HTTP, otherwise you can't sign in |
| `DESK_AI_URL`, `DESK_AI_MODEL`, `DESK_AI_KEY` | Full Chat Completions endpoint, model name and optional provider key for the portal assistant. Set both the URL and model to enable AI. |
| `PUBLIC_HOST` | The public address (IP or domain) players connect to. Detected automatically when unset |
| `CONTAINER_TZ` | Time zone of the ARK server containers, `Asia/Shanghai` by default; applies to new or recreated containers |
| `BACKUP_DIR` | Backup folder, `/data/backups` by default |
| `HOST_DATA_DIR` | Absolute host path of `./data`. Usually detected automatically; set it only if startup asks you to |
| `SERVER_FILES_VOLUME` | `auto` (default) / `on` / `off`: keep server files in a Docker volume, see the FAQ |
| `ASE_FORCE_LOG_FLUSH` | Defaults to `1`. Set to `0` to disable automatic per-line log flushing on supported ASE images. Recreate Commander and restart the server from the panel. Log output may be delayed |
| `ARKFGF_API` | Set to `off` to turn off the arkfgf.com account, publishing, P2P rooms and the plugin catalog |
| `JWT_SECRET` | Login secret, generated automatically; normally leave it unset |
| `LOG_LEVEL` | Log level: `debug` / `info` / `warn` / `error` |

### HTTPS and migration

New installs use Caddy. The default port is TCP 8443. For a custom port, end the Linux command with sudo WEB_PORT=9443 bash or run $env:ARK_WEB_PORT=9443 before Windows setup. For manual setup change 8443:8443 to 9443:8443 and allow TCP 9443. Caddy issues a local certificate for localhost. Browsers may report an unknown issuer and a name mismatch when connecting by IP. Verify the certificate before signing in. For public access use a domain with a trusted certificate.

For manual migration, back up docker-compose.yml and data, merge the example in the original directory, keep your custom mounts and settings, remove the public 8080 mapping, check the selected port and run docker compose up -d. For your own proxy, end the Linux install command with sudo HTTPS=0 bash or run $env:ARK_HTTPS=0 before Windows setup. Restrict the HTTP origin to the proxy and set COOKIE_SECURE=true.

## Usage notes

### Download proxy

On versions with Download proxy, update the corresponding game image under Host resources → Image management. Open Settings → Download proxy, choose SOCKS5 or HTTP and enter an IPv4 address or hostname and port reachable from Docker. For a proxy on the Docker host, use `host.docker.internal` and allow access from the Docker network. Enter both username and password if authentication is required.

Select ASE / ASA server downloads or ASE Workshop mods, test the connection to the Steam CDN and save. The settings apply to the next download across all servers, including shared files. Direct retry is optional. Player traffic, ASA CurseForge mods and Docker image pulls use their own connections.

### Publishing to the server list

- The query port (UDP) must be reachable from the internet; the website uses it to confirm the server
- Commander publishes the server once after it starts and becomes joinable, and does not report player counts; the website picks up the online status and player count by itself

- From Commander 0.4.21, ASE vote rewards go directly to the ArkShop or TBroShop account on the server receiving the vote. Join once with the Steam account used to vote. Existing accounts can receive rewards while the server is stopped if the shop database is available.

### P2P rooms

Turn on "P2P room" on a server's page and Commander runs an EasyTier node. Players who join the room with Player Tools connect directly to that node; traffic is not relayed. All P2P servers of one Commander share one room, so players join once and can reach any of them. You can kick and ban room members from Commander.

### Operations and player services

On versions with **Operations**, update Commander and the Player Portal together. Choose ASE or ASA, look up a character or platform ID, add private notes, handle requests and send mail. Under Moderation, select a single map or all maps for the game. You can warn, kick, ban or unban a player. Timed bans queue an unban at expiry. Offline maps wait until the server returns. Sent indicates command delivery. Check the effect in game.

- Sign in to **Player services → Requests** to ask for help, report a player, appeal or apply for the allowlist. ASA players link their EOS ID first. Support staff can take requests, reply, leave internal notes and close tickets. Approval by the owner or a moderator adds the player to the map's exclusive join list on next server start. Enable exclusive joining in the server's network settings to restrict entry.
- Owners can send mail to multiple platform IDs. ASE premium supports credit attachments and existing event rewards. Claim attachments under **Player services → Mail**. Collect game items from Inventory while online on the target map. Owners and finance staff can review credit flows, balances, payments and market sales under Economy.
- Use Maintenance to schedule one-time tasks, review unexpected exits and publish notices. Events supports limited signups and polls. Owners can broadcast titles on a selected map or set its game clock to 8 AM if yes wins at expiry. Closing early cancels the time change.
- Add support, moderator, operator or finance accounts under Staff. They use the regular sign-in page. Owners can reassign or disable accounts. Audit shows who performed each action, when, which server, player or ticket it affected and the result. For actions marked “Accepted”, check the server or task for progress.
- In versions with custom permissions, grant profiles, tickets and evidence, allowlist decisions, moderation, events or global finance separately. Leaving maps empty grants all maps. Choosing specific maps limits access to those maps. Finance requires global access.
- Under Requests, attach one PNG, JPEG or WebP screenshot up to 10 MB. Ask about rules, announcements, rates and mods, or choose Continue with staff to review and submit a ticket. Search runs locally by default. With AI enabled, the selected provider receives the question and public excerpts. Local search takes over if the provider is unavailable. For existing installations, list the three variable names above under Commander’s `environment`, supply values through the deployment environment and run `docker compose up -d`.
- In Events, owners can schedule XP, harvesting or taming rates for one map. Allow at least five minutes and avoid overlaps on the same map. Running maps restart after a one-minute countdown to apply and restore rates. Empty maps can restart immediately. Cancelling the countdown defers that change until the next start. Stopped maps use the applicable rate at startup. The latest base settings apply after the event.
- World objectives add up online player minutes on the chosen map. Five players online for 12 minutes each contribute 60 minutes. Once the goal is reached, each contributor receives one mail. ASE premium supports a credit reward per contributor. Closing early or missing the goal cancels rewards.

### Player portal

Starting with Commander 0.4.57 and Player Portal 0.6.47, sign in to Commander and open **Player Portal** to manage your site. You can still edit site settings when the public portal is off. The admin and player pages run in separate containers. Commander checks for portal updates every hour. See the portal version in **Player Portal** and image downloads in **Host resources**.

Back up the full Commander data directory before upgrading. The upgrade migrates portal settings, orders, balances and unclaimed rewards automatically. Include the `portal-admin` directory in future backups. Rolling back directly to 0.4.56 or earlier will show balances and orders from before the migration.

With matching versions of Commander and the portal, hosts can run ASE and ASA at `/ase` and `/asa` with one deployment and Steam sign-in. Choose a game to edit its site information, background, news, pages, commands and rankings. Copy site details and the background from the other game if needed. Publish games automatically based on visible servers or select one. Chat histories are separate. Hosts can relay new public text messages between games.

With Commander 0.4.24 and Player Portal 0.6.26 or later, ASE players can sign in with their in-game Steam account and open **Me → Tribe log**. Search the latest 200 synced events by source server or text and refresh even while offline. Hosts need ArkApi, TBroTribeSync 0.7 or 0.8 with `SyncLogs` enabled, and a PostgreSQL connection accessible to Commander. After creating a survivor or changing tribes, wait for the save and tribe membership to sync.

ASA players join a server, select it in their profile, enter their EOS ID and confirm the private code sent in game. This requires RCON private messaging by EOS ID. Survivor and tribe maps use the latest saved data. Automatic delivery, the credit shop, top-ups and VIP currently require ASE.

**Portal background.** Requires Commander 0.4.4 and Player Portal 0.6.17 or later. In Player Portal → Settings → Site profile, click Upload image and choose a JPG, PNG or WebP up to 10 MB. Check the preview and click Save or Save and enable. The portal centers, crops and darkens the image to fill each player's screen. Use a landscape image with the subject near the center. Choose Replace image or Restore default and save to change or remove it. Portal exports include the saved image. Importing a configuration without one restores the default.

**Move to a new machine.** Click Export config in the old portal to download a JSON file with saved site details, server visibility, news, guides, chat commands, rankings, products, activities, redemption codes, prize pools and top-up plans. Create the game servers on the new machine, select Import, review the summary and optionally include the address and port. Replace and import overwrites the target portal settings and pages. Visibility follows unique server names within each game. Check local database connections and VIP groups after import.

The target keeps its portal on/off state, license and payment merchant settings. Check plugins, licenses and merchant details before re-enabling premium features individually. Back up and move player balances, orders, claims, season history and chat separately.

The player portal is free. You can use it without linking a Steam account or entering a license key. Turn it on under "Player portal" in the top navigation. Leave the address blank for HTTPS on TCP 8090. Allow the configured port and share the full #tls-sha256= link with Player Tools. Verify the certificate fingerprint in your browser. For a custom proxy enter the public HTTPS URL and forward to the portal over HTTP. In Settings, search by server name and show or hide all matches. Choose Save and enable to start the portal, then Copy link to share its full address. Use Announcements for news and Pages for rules and guides. Save rewards separately under Season rankings. The portal runs in its own restricted container and can only read the data Commander prepares for it.

**Online survivors.** With Commander 0.4.13 and Player Portal 0.6.22, Commander refreshes the native ListPlayers roster every 30 seconds. Shops and chat stay on the last known map while you are offline or transferring. The portal switches once it detects the new map. When several saves match, the most recent survivor activity determines the map. Join the game for events and in-game delivery. Search by character ID in Commander’s online overview or Players tab. Click either ID in Players to copy it.

Starting with Commander 0.4.58, transfers within a cluster keep your confirmed survivor name in the online roster and let you post in General before the new map saves your survivor. The new map’s save determines your character ID, level and tribe. If you see a chat cooldown, check that both maps share a cluster ID and that the original map is visible in the portal. For a new survivor or conflicting records, wait for your name to appear after the new map saves, then send again.

**Community chat.** On supported versions, open Player portal → Chat history to search, pin, remove, mute or unmute. Expand the management section to create or archive channels and post updates. Player messages and system updates are limited to one line and 100 characters. Incoming Discord and KOOK messages are flattened to one line and truncated to fit. Appoint a chat admin next to a player's message. Admins can pin messages in channels they can access. Hosts can review general, tribe, system and custom channels. Direct messages are visible in the portal only to the two participants. Keep the portal online for management.

Messages and photos, including pins, are kept for seven days by date. The first upgrade to SQLite clears old file-based chat logs. Back up any logs you need before upgrading. Portal chat runs independently of ARK chat. Use ARK chat for game commands.

**Chat commands.** Under Player portal → Chat commands, select Add command. Enter a game chat command your server supports, such as `/home`, add an optional description, arrange the list and save. Start each command with `/` or `!` and separate arguments with spaces. Players on all maps can copy the commands or fill in game chat using Player Tools. The game and plugins control permissions. Clear the list and save to hide the menu entry.

Link the purchasing Steam account in Settings and activate the key under Player Portal → Premium license. Existing top-up keys remain valid. Older versions group these settings under Premium.

**Item and creature delivery**. Enable ArkApi and RCON on each participating ASE server. Stop the server, disable the old ExtendedRcon plugin, then install and enable the free TBroExtendedRcon plugin in Plugins → Browse plugins → ArkFGF Store. Both plugins register the same commands, so enable only one. Check the ArkApi log after startup. [Installation guide](https://store.arkfgf.com/products/TBroExtendedRcon)

**Editing rewards**. On versions with Reward type, prize pools, activities and the credit shop share the TBroShop product editor. Add or search on the left, then edit, duplicate or remove on the right. Choose Game rewards and enter a display name. Combine items, creatures, commands, beacons, engrams and experience. Items support blueprint-only delivery, armor, durability and damage. Creatures support gender, neutering, saddles, direct spawning, Stryder attachments and Gacha resources. Claim bundles and custom rewards together on a server running TBroExtendedRcon 0.2 or later. Each entry counts as one weighted prize in a draw. You can also select coins or credits as individual prizes.

**Custom creature stats**. In Commander 0.4.53 or later, expand **Creatures** and enable **Custom stat points**. Keep **Fixed level** on to distribute points across health, stamina, oxygen, food, weight, melee damage and movement speed. Enter 0–255 per stat. Blank fields count as zero. A level 150 creature has 149 points, for example 80 health and 69 melee. Turn **Fixed level** off to calculate the level as the total plus one. Points shop items and kits require TBroShop 0.26 with form v6. Credit shop items, draws and activities require TBroExtendedRcon 0.22 on each claim map. These portal rewards use cryopods by default. Select **Spawn directly** to deliver a creature next to the player.

**Activities and reward cards**. On versions with individual menu entries, enable each activity separately and add credits or game rewards directly. Cards accept custom durations including the purchase day. Renewals extend the term. Existing weekly and monthly cards keep their 7 and 30 day terms. Credits arrive automatically. Items and creatures from activities, purchases, trades and draws appear in My items. Join the target map and select Claim in game. Offline rewards stay available.

**Databases**. With Commander 0.4.25 and Player Portal 0.6.27 or later, open Player Portal → Databases and import connection details from Commander or enter them manually. Check the database, table names and character set, test the connection and save. Permissions and VIP use MySQL. ASE and ASA shops each support MySQL and PostgreSQL. Point the corresponding plugins across clusters at the same tables. Before upgrading, back up and migrate existing SQLite or per-map data separately, including draws, claims and transfers. Configure connections again after moving machines.

**Players and permission groups**. Enable the portal and premium license. Search Players by name or SteamID and select Manage to grant, renew or remove membership, inspect history and adjust balances. Deducting coins leaves total spent intact. Create groups and manage nodes in Permission groups. You can make changes with all maps offline. In-game updates follow ClusterSyncTime in Permissions.

**VIP plans**. Create a custom group under Permission groups. Open VIP plans, click Add plan and choose the group. Enter a name, price and duration, enable the plan and save. Enable payments for direct purchases. Renewals extend the same timed group. Check expiry before retrying a payment marked for review.

With Commander 0.4.50 and Player Portal 0.6.42 or later, set **Bonus coins** and **Free draws** per plan. Enable draws and the pools you want to include. On versions that support multiple pools per plan, click **Add pool** next to **Free draws**. Choose one pool per row and enter its draw count, such as 5 for the daily pool and 2 for the event pool. Use **Remove** to drop a row, then save the plan. If you only see one **Prize pool** selector, update Commander and Player Portal together.

Each successful purchase or renewal grants the bonuses once. Players need to join an ASE server first to create a shop account for coins or coin pool draws. Free draws accumulate separately for each pool. Single and multiple draws use that pool’s free draws first and count toward daily limits and pity progress. Pausing any linked pool pauses sales of the whole plan. Check unused draws before changing currencies. Switching back restores access to those draws.

**Selling from inventory**. Use versions of Commander and Player Portal with Game inventory. Stop each participating ASE server, install TBroMarket 1.3 from the ArkFGF Store and enable Player market. Dismount and put away equipment. In My items → Game inventory → Sell from inventory, select items and confirm the quantity and total price for each stack. Cryopod creatures before selling. Buyers claim items and filled pods on a map running TBroMarket and the required mods. [Installation guide](https://store.arkfgf.com/products/TBroMarket)

**Cross-map Element transfers**. Install TBroMarket 1.3 on each participating ASE map. Enable the market and shared wallet under Player Portal → Player market. Dismount, close game chat, select an amount in Player Tools and click Deposit in game. You can also type `/deposit 100` in chat to store 100 vanilla Element. Check game chat for the result. The portal refreshes your balance automatically. After checking your balance, join another map managed by the same Commander with the same Steam account and choose Withdraw in game. Transfers are free. Sellers can list items for credits or Element and pay the listing fee on completed sales.

**Credit shop**. Portal credits follow your Steam account across maps. Hosts can look up balances and recent transactions, adjust credits and price individual items or tamed creatures. Enable TBroExtendedRcon on visible ASE servers. Players sign in with Steam and select Claim in game under My purchases. Delivery goes to the server where the character is online at claim time. Purchases stay available while offline. Commander 0.3.25 and Player Portal 0.6.12 support categories, sort order, cooldowns and daily or lifetime limits. Daily limits reset at midnight UTC+8. For bundles, custom stats, commands, beacons, engrams, experience or eligibility by group, level or server age, update TBroExtendedRcon to 0.2 or later on each map. Group rules require Permissions. Server age starts at map creation in Commander. Buy these products online and claim the entire order on the purchasing account.

**Timed ASE skins (beta)**. Use Commander 0.4.45, Player Portal 0.6.39 and TBroSkins 0.26. Stop the maps, back up and keep the plugin settings, update the plugin on each map and restart. Under **Player Portal → Skins**, enter or import the same MySQL or PostgreSQL connection, test it and save it. Keep the original database to retain grants. A single grant covers every map sharing the database. Install any required mods on each map.

Search the player dropdown by character name, Steam name or SteamID64. You can also enter a 17-digit SteamID64 directly for an offline player. Filter by type or search by skin name to see designs, time remaining and expiry dates.

With Commander 0.4.47 and Player Portal 0.6.40 or later, players can sign in to the ASE Player Portal and open **My skins** in the navigation to see the active skins on their Steam account. This includes RCON grants, even when the character is offline or the credit shop is closed.

Choose **Timed skin** in **Credit shop**, then set the price, duration, skin type and skin blueprint. Purchases and prizes bind to the Steam account and cover all compatible mounts or items. With TBroSkins 0.27, Commander 0.4.48 and Player Portal 0.6.41, ride a mount or equip an item, then refresh **My skins** after a few seconds. If several designs fit, choose one for each species or item type. A single compatible design applies automatically. Equipped physical skins take priority. Time runs offline and repeat grants extend the term. After the upgrade, the plugin ignores old target settings and keeps the latest expiry for duplicate grants of the same skin.

For standalone RCON grants, use `TBroSkins.Grant <SteamID> <skin ID> <days>`. Remove the trailing request ID from older scripts. Each successful grant adds time, so check `TBroSkins.Status <SteamID> [page]` before retrying. Check both the wearer’s and a nearby player’s views on a test server before selling a skin. [TBroSkins installation guide](https://store.arkfgf.com/products/TBroSkins)

**ASE dino services**. Commander 0.4.17 and [TBroShop 0.23](https://store.arkfgf.com/products/TBroShop) support inherited color and sex changes. Enable Permissions and RCON on every participating map. In TBroShop, choose Dino service for a product or kit. In the credit shop, choose Dino service uses and enter the kit ID, matching service type and number of uses. Players buy and claim online, then aim at their tame and use the server’s kit command, for example `/kit paint 0 14` or `/kit sex female`. TBroShop delivers these uses directly. Keep paid kits separate from recurring rewards. [TBroDinoName 0.1](https://store.arkfgf.com/products/TBroDinoName) can independently name newborns and newly tamed creatures by their stat points.

**Prize draw**. Choose the cost in game coins or portal credits. Coins come from the shared ASE shop account, even when offline. Configure rewards independently of shop kits. Add coins, credits, items, tamed creatures or timed ASE skins. For skins, choose the skin type, skin blueprint and a duration of 1–3650 days. You can include them in guaranteed draws. Items and creatures require TBroExtendedRcon on the receiving server. Search game assets or paste full blueprint paths, set amounts, quality or levels, enter weights, enable the draw and save. Weights of 3 and 1 give odds of 75% and 25%.

We recommend PostgreSQL for TBroShop. Commander supports balance queries from 0.4.7 and coin draws from 0.4.8. Players can spend coins and win credits or spend credits and win coins. The plugin account needs permission to read and update player balances, create tables in the current schema and read and write draw records. Use InnoDB for MySQL. When moving servers, back up Commander data and the shop database, including the player table, draw history, claims, pool progress and transfers.

When Add pool is available, each pool has its own name, switch, cost and rewards. Existing prizes appear in the default pool. Set either the daily limit or guarantee to 0 to disable it. For a guarantee of 10, mark featured rewards. After nine misses, the tenth draw uses only their weights. Any featured win resets the count. Daily limits reset at midnight UTC+8 and guarantee progress carries over. Each pool tracks progress per wallet, shared across maps for credits and per shop database for coins. Turn on Enable prize draw and Enable pool, then select Save all pools.

When both Commander and the portal support draw colors, open the prize draw settings and choose a pool. Use **Pool background color** to tint the landscape. Select a prize and use **Prize card color** to customize its card. Pick a color or enter a hex value such as `#FF8800`, then select **Save all pools**. To restore a default, select **Reset** beside that color and save again.

When available, turn on **Iridescent overlay** to add a rainbow edge and a diagonal highlight over the selected prize's card color. The switch defaults to off for both regular and featured prizes. Select **Save all pools** to apply the change.

For coins, join the server first. Sign in with Steam and open Prize draw. Pick a pool to check your balance, cost, remaining draws and next draw odds. Select Draw once. The pointer stops on the winning card. Coins and credits are added automatically. For items and creatures select Claim in game on the result or in My rewards. If you are offline, your prize stays available until you join a supported server and claim it. Refresh after changing maps. Claims remain available when draws are paused.

If you are online and cannot claim a prize, check that you use the same Steam account in game and in the portal, your character is alive and you have free inventory slots. Hosts can check that ArkApi loaded TBroExtendedRcon on the current map and run `ListPlayers` and `GetPlayerPos <SteamID>` in RCON. Retry pending prizes after resolving the issue. For prizes marked for review, check the inventory and delivery logs before issuing a replacement.

**Shop database access**. Adjustments and top-ups use the shared shop. Vote rewards use the voted server’s configuration. Commander needs access to read and update player balances, create tables and record transfers. Back up Commander data and the shop database including transfers and adjustments together.

**Online top-ups**. Enter the public HTTPS directory containing `mapi.php` and `api.php` for an MD5-compatible Epay gateway, your merchant ID and key. Select the payment methods enabled on your account. Save the settings to try a real CNY 0.01 payment. Test payments award no points. Players can purchase portal credits, coins or configured VIP plans under Online top-ups. Coins go to the shared shop account even while offline. Join once to establish the account. The Awaiting payment section starts collapsed for players and hosts. Hosts can expand it under Orders to check a payment. Commander automatically deletes unpaid orders older than 7 days, including orders created before the upgrade. Retained orders use their original merchant after a gateway change.

Under **Player Portal → Online top-ups → Payment product names**, enter the names sent to your payment gateway for portal credits, game coins, VIP membership and test payments. Each name supports up to 127 UTF-8 bytes and applies to all plans of that type. Select **Save** to apply the names to new orders. Clear a field and save to restore its default.

ASE players can join a server, sign in with the same Steam account, check the current map in **Store** and use the refresh button next to **My coins** to update their balance and kit uses. Item details also show the balance. With matching versions that support portal database connections, sign in and open your profile to see your shared balance, total spent and remaining kit uses while offline. ASA players need to link their EOS account first. If the balance is unavailable, enter the command shown in the store in game chat (default `/points`).

Check that Commander can reach the shop configured in the portal and read its player table. PostgreSQL table names are case-sensitive and default to `ArkShopPlayers`. Maps that share a player table show the same balance.

### Agent access (MCP)

1. Open "Settings → Agent access (MCP)", enter a token name and click "Create" (turn on "Read-only" for an agent that should only look). The token is shown only once
2. When the token is created, the dialog shows a ready-made message. Copy it and send it to your personal agent (Hermes, Openclaw, Doubao, DeepSeek, etc.) and the agent adds the MCP server itself. You can also add it by hand: URL `https://<host>:8443/mcp` (Streamable HTTP) with an `Authorization: Bearer <token>` header; the settings page also has a ready-to-copy JSON config
3. Revoke a token on the same page and it stops working immediately

MCP uses the same port as the web UI. If it is reachable from the internet, put it behind an HTTPS reverse proxy, because the token is sent with every request.

## FAQ

**How do I update Commander?** Click the version or update notice in the upper right to read the release notes and see the release date. Click "Update now" to start. On older versions, check for updates in Settings → About. The page is unavailable for about a minute and reloads when done; running ARK servers and P2P rooms keep running, and if the new version doesn't start properly the previous one is restored. One-click update requires `tbro98/arkservercommander:latest` with `/var/run/docker.sock` mounted. If you pinned a version, change the image tag first, then run `docker compose pull && docker compose up -d` in the folder with `docker-compose.yml`.

**How do I update the ARK server images?** In Image management under Host resources (Home on earlier versions), click "Check for updates", then "Update". Either update the image only (running servers switch on their next start) or restart running servers right away. Saves and settings live in volumes. Shared servers prepare a new game image when the runtime changes.

**How does the ASA 3D map read terrain?** In builds with ASA support, open Save Data → 3D Map. Commander extracts the landscape collision heightfield directly from the current map’s game assets and refreshes its cache on resource updates. Saves supply player, base, tame and structure positions. Separate meshes such as caves and rocks are omitted. If terrain is unavailable, check the map name and installation of the map mod.

**Can multiple maps share game files?** In versions with Share server files, new servers use it by default. Stop existing servers, enable it under Manage and start them again. Allow temporary storage for a full download and image creation. Matching games, branches and runtimes reuse builds. Updating one server leaves the others on their current builds. Matching ASE Workshop sets share layers. Manual uploads stay private. Builds with ASA sharing deduplicate identical packages by project, file ID and contents on the next panel start after each instance installs its mods. This requires the same owner and filesystem with hard link and symlink support. Allow space for private copies when disabling sharing. Migration removes identical static copies. Custom resources stay in the original folder. Disable sharing and start the server to restore missing files and use those edits. Host resources (Home on earlier versions) shows estimated disk savings.

**Where is my data, and how do I back it up?** Shared files live in local Docker images. By default, each server keeps saves, configs and plugins in `data/servers/<id>/`, backups in `data/backups/<id>/`. Back up, download and restore from the "Backups" tab of a server, or add a scheduled backup under "Schedules". Data is kept when you delete a server unless you choose otherwise.

**Does it run on Docker Desktop (Windows / macOS)?** Yes, without changing `docker-compose.yml`. Docker Desktop reaches `./data` through file sharing, which makes downloading ~20 GB of server files very slow, so Commander keeps private files in a Docker volume while saves, configs, plugins and backups stay in `./data`. After `docker compose down` the next start gets a new volume and Commander copies the server files over automatically. Set `SERVER_FILES_VOLUME=off` to turn this off.

**Which images are used?** Commander itself is [`tbro98/arkservercommander`](https://hub.docker.com/r/tbro98/arkservercommander). ASE servers use the native Linux server `tbro98/ase-server:linux` by default and `tbro98/ase-server:proton` (Windows server under GE-Proton) when ArkApi is enabled; ASA servers use `tbro98/asa-server:proton`. Missing images are downloaded when a server needs them.

**How do I update automatically when there is an update?** Add an "Update when available" task under Schedules on the server page, e.g. every 30 minutes. It does nothing when nothing is new; otherwise it broadcasts a countdown in game (optionally running right away when nobody is online), stops the server, updates only the game or the mods that changed and starts it again. You can also click "Check for updates" on the Manage tab.

**How do I set admins and a whitelist?** Edit the admin, exclusive-join and join-when-full lists on the Players tab of the server page. The exclusive-join list only applies after turning on "Whitelisted players only" under Settings → Network → Connections. The admin and exclusive-join lists apply after a restart; the join-when-full list applies immediately.

**How do players join an ASA server?** ASA has no query port and isn't listed on Steam. Players search for the server name in the in-game browser, or type `open IP:port` in the console.

## Screenshots

**Server list: cards with start/stop and shortcuts to console, logs and settings**

![Server list](images/servers.png)

**List view: one server per row with status, players, resources and address**

![List view](images/servers-list.png)

**Server details: connection info, configuration and mod updates**

![Server details](images/server-detail.png)

**Manage: update game/mods, recreate the container, export, import and copy configs, delete the server**

![Manage](images/server-manage.png)

**Scheduled tasks: restart, backup, update and update when available, with countdown broadcasts**

![Scheduled tasks](images/server-schedules.png)

**Edit server: settings grouped by purpose, side navigation with counts of changed items**

![Edit server](images/form-general.png)

**Mods and clusters: Workshop mod names and load order, cross-server transfers**

![Mods and clusters](images/form-mods.png)

**Rates: settings from GameUserSettings.ini, Game.ini and launch arguments in one place**

![Rates](images/form-rates.png)

**Search: find settings by name, key or description across all groups**

![Search](images/form-search.png)

## Feedback

[Join the server owners’ group on KOOK](https://kook.vip/uYuJOJ) (group ID 44818276).

Open an [issue](https://github.com/TBro1998/ArkServerCommander/issues) in this repository.

ARK is a trademark of Studio Wildcard. ARK Server Commander is a third-party tool and is not affiliated with Studio Wildcard.
