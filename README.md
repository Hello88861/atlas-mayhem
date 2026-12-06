# Atlas · 海斗数据

外服**海克斯大乱斗**（ARAM: Mayhem）的本机战绩工具：读取你这台电脑上已登录的英雄联盟客户端，看自己和同区玩家的海克斯大乱斗战绩、每局选了哪些海克斯，以及「海斗分（估算）」。

这个仓库只放安装包，源码不在这里。

## 下载与安装

1. 到右边的 **Releases**，下载最新版本里的 `Atlas-Setup-<版本>.exe`（只要这一个文件）。
2. 双击安装。装在你的用户目录下，不需要管理员权限；卸载时不删你的数据。
3. 安装包没有代码签名，Windows 可能提示「Windows 已保护你的电脑」：点「更多信息」→「仍要运行」。
4. 先登录英雄联盟客户端，再打开 Atlas。

以后有新版本时 Atlas 会提示你，选了才下载；对局进行中不会弹出来。

## 说明

- **只读**：只通过客户端在本机提供的接口读取数据。不读游戏内存、不改游戏文件、不模拟键盘鼠标、不替你做任何游戏内操作。
- **大区**：目前只在大洋洲服（OCE）实际测试过。其他大区能用，但海斗分只能用段位估算，也可能遇到没发现的问题。
- **海斗分（估算）** 是这个工具自己算的估计值，不是 Riot 的官方分数，也不是隐藏分。
- 遇到问题：把 `%LOCALAPPDATA%\MayhemData\logs\service.log` 发给给你这个链接的人。

---

**English** — Atlas is a local stats tool for ARAM: Mayhem on Riot-run servers. It reads the League client that is logged in on your own computer (read-only). Download `Atlas-Setup-<version>.exe` from **Releases**; the installer is unsigned, so Windows may ask you to click "More info → Run anyway". Tested on OCE only.

---

Atlas 是玩家自制的非官方工具，与 Riot Games 无关，未获 Riot Games 认可，也不代表 Riot Games 或任何官方参与制作、管理 Riot Games 产品的人士的观点或意见。Riot Games 及其所有相关产品均为 Riot Games, Inc. 的商标或注册商标。

Atlas isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
