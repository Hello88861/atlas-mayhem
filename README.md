# Atlas · Mayhem Data

A local Windows stats and helper tool for **ARAM: Mayhem** on Riot-run servers. Atlas reads the League of Legends client logged in on your own computer (read-only) to show match history, player lookups, estimated Mayhem scores, live lobby panels, patch comparisons, and an optional health relic timer.

> This repository hosts **installers, portable packages, and releases only**. The source code is not hosted here.

## Features

- **Match history & player lookup** — Review your own ARAM: Mayhem matches (including augments, builds, and damage) and look up other players on the same server by `GameName#TagLine`.
- **Mayhem score (estimate)** — Estimated rating calculated by Atlas from match data (not a Riot rating or hidden matchmaking score). Platforms with nightly v2.2 graph results (currently OCE) show v2.2 scores with a legacy v1.1 tab; other platforms use v1.1.
- **Live lobby panel** — Compare both teams' rosters and average scores during champ select and in game, view past encounter counts for visible opponents, add private notes/stars, and optionally enable enemy respawn timers.
- **Patch center & reference grades** — Compare two patches of CN normal-mode snapshots (`All players` / `Top 5%`), filter augments by English or Chinese name, and explore curated multi-card combinations.
- **Health relic timer** *(0.4.0 pre-release, untested in live matches)* — Starts and stops automatically with ARAM: Mayhem when Atlas is running. Supports borderless/windowed mode, left or right minimap, manual timers, and optional local Tab recognition of four calibrated regions (no screenshots saved or uploaded).
- **Bilingual UI** — Full English and Simplified Chinese interfaces. The desktop installer automatically matches your Windows display language; an English portable zip is also provided.

## Download

Go to [**Releases**](https://github.com/Hello88861/atlas-mayhem/releases):

1. **Windows Installer (recommended)** — Download `Atlas-Setup-<version>.exe` (single file).
   - Installs per user under `%LOCALAPPDATA%` (no admin rights required). Uninstalling keeps your data.
   - Automatically matches your Windows language (English on non-Chinese systems).
   - Checks for new stable releases and asks before downloading (never during a live game).
   - Note: `latest.yml` and `.blockmap` in each release are only used by the auto-updater.
2. **English Portable Zip** — Download `Atlas-<version>-win-x64-en.zip`.
   - Extract the entire zip first (right-click → **Extract All...**).
   - Double-click `Start-Atlas.cmd`. Atlas opens in your browser at `http://127.0.0.1:3200/en/me/`.
   - Close the black console window to quit.

### Windows Security Warning

Atlas builds are currently **unsigned**, so Windows may display *"Windows protected your PC"* or *"Open File - Security Warning"*.

- Click **More info → Run anyway** (installer) or **Run** (portable launcher).
- For the portable zip, you can also right-click the `.zip` before extracting → **Properties** → check **Unblock** → **OK**.

### Requirements & Notes

- **Windows 10 / 11 (64-bit)** and a logged-in League of Legends client.
- **Read-only local access** — Uses the League client's local interface (LCU) with read-only requests. Does not modify game files, inject into processes, read game memory, or automate gameplay inputs.
- **Server coverage** — Currently tested on **OCE (OC1)** only. Other Riot-run servers work with local match history and rank-based estimates, but may have untested issues.
- **Local data** — Stored in `%LOCALAPPDATA%\MayhemData`. Your matches are never uploaded. Logs for troubleshooting are in `%LOCALAPPDATA%\MayhemData\logs\service.log` (no client port, password, or player names).
- **Cloud score lookups** — Builds connected to Atlas's cloud send irreversible hashed player IDs (no names) to retrieve nightly Mayhem scores. You can turn this off in **Settings → "Take the Mayhem score from the cloud"**.
- **Risk notice** — Riot Games' developer documentation states that the client's local interface is unsupported for third-party applications and may stop working after game updates. Account risk for read-only tools is low, but not zero.
- **Pre-release notice (0.4.0)** — Reference grades and the integrated relic timer are provided for **non-commercial testing**. Relic timer recognition has not yet been verified in a live match.

## Data Sources & Licenses

- **AramHex Data** by czgreat — https://github.com/czgreat/aramhex-data  
  Licensed under [**CC BY-NC 4.0**](https://creativecommons.org/licenses/by-nc/4.0/) (**non-commercial use only**). CN normal-mode snapshots; Atlas converts counts into local S–D reference grades (all players and top 5%), excludes low samples, and selects item sets. No raw individual matches are included.
- **arammayhem.com** — https://arammayhem.com/data/  
  Licensed under [**CC BY 4.0**](https://creativecommons.org/licenses/by/4.0/). Atlas filters the editorial multi-card combo catalog, maps English names to IDs, and applies an optional one-step grade adjustment. No endorsement is implied.
- **Game content & patch notes** — Riot Games patch notes, Data Dragon, and CommunityDragon.
- Third-party software and font licenses are included in the `licenses` folder of each package.

---

## 中文简介

**Atlas（海斗数据）** 是面向 Riot 直营外服**海克斯大乱斗（ARAM: Mayhem）**的本机 Windows 战绩与辅助工具。只读接入本机已登录的游戏客户端，提供战绩查询、同区查人、海斗分（估算）、本局阵容与交手记录、国服参考档版本中心，以及可选的圣物计时器。

- **下载**：前往 [**Releases**](https://github.com/Hello88861/atlas-mayhem/releases)。安装包 `Atlas-Setup-<版本>.exe` 会自动跟随 Windows 系统语言；另有英文便携包 `Atlas-<版本>-win-x64-en.zip`（解压后双击 `Start-Atlas.cmd`，默认打开英文界面 `/en/me/`）。
- **未签名提示**：Windows 提示保护电脑时点「更多信息」→「仍要运行」。
- **范围与声明**：目前仅在 **OCE（OC1）** 实测；海斗分是 Atlas 估算值，不是 Riot 分数。参考档数据仅限非商业使用，详见上方 CC BY-NC 4.0 / CC BY 4.0 署名。问题排查日志位于 `%LOCALAPPDATA%\MayhemData\logs\service.log`。

---

## Disclaimer

Atlas isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

Atlas 是玩家自制的非官方工具，与 Riot Games 无关，未获 Riot Games 认可，也不代表 Riot Games 或任何官方参与制作、管理 Riot Games 产品的人士的观点或意见。Riot Games 及其所有相关产品均为 Riot Games, Inc. 的商标或注册商标。
