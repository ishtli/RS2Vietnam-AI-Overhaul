# RS2Vietnam AI overhaul (compatible with BO)

An unofficial Windows add-on for Rising Storm 2: Vietnam. Play on Vietnam maps with the stock game, or add Black Orchestra 1.3 for WWII maps. The bots can reinforce objectives, look for detours after losses, watch for threats while moving and use terrain for cover.

**[Download the latest release](https://github.com/ishtli/RS2Vietnam-AI-Overhaul/releases/latest)** · [Black Orchestra 1.3 Full on ModDB](https://www.moddb.com/mods/black-orchestra37-54/downloads/bo-beta-release-13-full)

| Package | When to use it |
| --- | --- |
| `player-windows.zip` | Local play. Extract outside the Steam game folder, run `BOLauncher.exe` and open **Install / Repair**. Select **Vietnam AI** for RS2 alone or **BO + Tactical AI** with your BO archive. |
| `server-windows.zip` | Local dedicated server for Vietnam maps. Install the RS2 dedicated server separately (SteamCMD 418480). Open `RS2ServerManager.exe`, select that folder and run **Local test**. |

**Updating a player installation** · Close the game and launcher. Copy the contents of the new player folder over the files beside the old `BOLauncher.exe`. Keep your Runtime folder and settings. In **Install / Repair**, repair the tactical extension once. The launcher checks the installed AI before a local match. No new BO download is needed.

**Dedicated server** · Local test runs eight bots and stops automatically. To play, choose **Start server** and connect from a stock Steam client's main menu using the console command shown in the manager. Joining this Vietnam server requires no BO, GOM4 or player package. The server is unranked and bound to loopback for gameplay.

**Movement data** · Solo path recording and dedicated player routes are separate and off by default. Enabling server routes sends automatic chat notices. The server stores per-round paths locally with temporary numbers and no names, voice or chat in the route files. Treat them as private. Ordinary engine logs can contain identifying information.

Choose the release asset ending in the package name above. Each ZIP has a matching SHA-256 file. GitHub’s automatic source archives contain only this distribution page. The game and BO assets are obtained separately.

## 中文说明

这是《风起云涌 2：越南》的非官方 Windows 模组。Bot 会在据点告急时回防，尝试绕过减员集中的路段，移动中保持警戒，并利用墙角和反斜面等掩体。

**[下载最新版本](https://github.com/ishtli/RS2Vietnam-AI-Overhaul/releases/latest)** · [在 ModDB 获取 Black Orchestra 1.3 完整包](https://www.moddb.com/mods/black-orchestra37-54/downloads/bo-beta-release-13-full)

- **本地游玩**请选择文件名以 `player-windows.zip` 结尾的附件。解压到 Steam 游戏目录以外，运行 `BOLauncher.exe`，打开「安装 / 修复」。只玩越南增强 Bot 无需 BO 或 GOM4。要玩二战地图，选择「BO + 战术扩展」并指定 BO 1.3 安装包。
- **玩家版更新**时，先关闭游戏和启动器。把新版玩家文件夹里的内容覆盖到旧版 `BOLauncher.exe` 所在目录，保留 Runtime、设置和自定义标记。打开「安装 / 修复」，点一次「安装 / 修复战术扩展」。启动器会检查 AI 版本，无需重新下载 BO。
- **独立专服**请选择以 `server-windows.zip` 结尾的附件。另装 RS2 专服（SteamCMD 418480）。打开 `RS2ServerManager.exe`，选专服根目录，检测后点「本机自测」。8 个 Bot 分队开局后会自动停服。自己加入请用「启动专服」，再在 Steam 原版主菜单的控制台输入面板显示的命令。仅本机越南地图，非排名，加入无需玩家包、BO 或 GOM4。
- **路线数据**分为单机个人采样和专服按人记录，默认均关闭。专服开启后强制发送聊天区公告，路线文件按回合临时编号，本地保存，不含姓名、语音或聊天。请妥善保管，普通引擎日志可能包含身份信息。
- 两个附件均附有 SHA-256 校验值。GitHub 自动生成的 Source code 压缩包只含本页说明。游戏和 BO 本体需自行取得。
