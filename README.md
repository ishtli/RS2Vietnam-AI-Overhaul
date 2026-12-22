# RS2Vietnam AI overhaul (compatible with BO)

Play solo against bots on your PC. Choose a map, set the bot count and difficulty, then select **Start solo match** on the Play tab.

An unofficial Windows mod for Rising Storm 2: Vietnam. In **1.3.2-beta1**, the core AI design for Vietnam **Territories (TE)** is largely settled. We now focus on how bots use each map and coordinate attacks. Try **VNTE-HueCity** first. Attackers keep trying to reach D after taking E, though the defenders can still hold them off.

**Playtest coverage**

Only **VNTE-HueCity**, **VNTE-CuChi** and **VNTE-Hill937** have completed full-match reviews so far. In 1.3.1-beta6, we let 48 bots fight on both sides until each round ended naturally. In 1.3.2-beta1 we repeated stage checks with 48 bots on all three maps and took a closer look at D and E on HueCity. We did not repeat the full matches or retest BO maps. We plan to tune more maps individually.

[Download on GitHub](https://github.com/ishtli/RS2Vietnam-AI-Overhaul/releases/latest) · [Report an issue or suggest a change](https://github.com/ishtli/RS2Vietnam-AI-Overhaul/issues/new) · [Black Orchestra 1.3 Full on ModDB](https://www.moddb.com/mods/black-orchestra37-54/downloads/bo-beta-release-13-full)

| Choose the file ending in | How to start |
| --- | --- |
| `player-windows.zip` | Extract outside the Steam game folder. Open `RS2Launcher.exe` → **Install / Repair**. Select **Vietnam AI** for stock RS2. No BO or GOM4 needed. For WWII maps, choose **BO + Tactical AI** and supply the BO 1.3 archive. |

**Already installed? Save time by updating in place.** Close the game and the old launcher. Open the new player ZIP and copy its **four files** directly into the old launcher folder, replacing matching names. Keep `Runtime`, `launcher-settings.json`, profiles, backups and logs. Run the new `RS2Launcher.exe` once. The default installation checks the runtime and installed AI automatically and reuses verified BO files. If your old shortcut opens `BOLauncher.exe`, point it to the new EXE.

**Repair** · For a custom folder or a retry, check the paths under **Install / Repair**, click **Check setup**, then **Upgrade and verify**. Look for **AI verified** on enhanced installs. Only supply the BO 1.3 source again if BO files need repair. To repair a BO-only install, choose **BO only** again. Open **Setup guide** on the install page or read `readme.txt` (English) or `安装前推荐阅读.txt` (Chinese).

Only the player ZIP and its SHA-256 checksum are available here. Older in-app and bundled download instructions may be out of date. GitHub’s automatic Source code archives contain only this page.

### Help and feedback

- Open **About / FAQ** in the player launcher for progress, downloads and feedback. Add the developer on QQ at **550966973** for mod details and game group invitations.
- New player profiles record performance, bot details and your own movement by default. Check your settings before play.
- Logged sessions are compressed on exit. Keep the local ZIP private. It contains the full log, which may include personal data, and a diagnostic summary. Log management supports manual deletion. Quick cleanup covers ordinary archives older than seven days and keeps the newest three, flagged and abnormal sessions.
- Use **Desktop ZIP** to select a session. Solo players can omit their own route. Check the ZIP before attaching it to a public GitHub issue. Include the map, objective, team, bot count, aim, approximate time and your suggestion. The launcher never uploads reports automatically.

## 中文说明

在本机与 Bot 进行单人对局。选择地图、人数和难度后，在「开局」页点击「开始单机对局」。

这是《风起云涌 2：越南》的非官方 Windows 模组。**1.3.2-beta1** 的越南**领土模式（TE）** AI 基础设计已基本定型，后续重点改善各张地图的地形利用和攻防配合。建议先试 **VNTE-HueCity（顺化）**。美军拿下 E 后会继续增援 D 点的进攻，越军仍有机会守住。

**测试范围**

目前只有 **VNTE-HueCity（顺化）**、**VNTE-CuChi（古芝）** 和 **VNTE-Hill937（高地 937）** 完成了整局测试和复盘。1.3.1-beta6 中，每张图都由 48 个 Bot 分成两队，自然打到结算。1.3.2-beta1 对这三张图做了 48 个 Bot 的分阶段复测，重点观察顺化 D、E 点。本版没有重跑三张图的完整自然局，也没有复测 BO 地图。后续将逐步适配更多地图。

[在 GitHub 下载](https://github.com/ishtli/RS2Vietnam-AI-Overhaul/releases/latest) · [反馈问题或提出建议](https://github.com/ishtli/RS2Vietnam-AI-Overhaul/issues/new) · [在 ModDB 获取 Black Orchestra 1.3 完整包](https://www.moddb.com/mods/black-orchestra37-54/downloads/bo-beta-release-13-full)

| 选择以此结尾的附件 | 安装方式 |
| --- | --- |
| `player-windows.zip` | 解压到 Steam 游戏目录以外。打开 `RS2Launcher.exe`，进入「安装 / 修复」。越南增强 AI 只需原版 RS2，无需 BO 或 GOM4。玩二战地图时选「BO + 战术扩展」，再指定 BO 1.3 安装包。 |

**已安装旧版？覆盖旧目录可以节省大量时间。** 退出游戏和旧启动器。将新版玩家包里的**四个文件**直接复制到原来的启动器目录，覆盖同名文件。保留 `Runtime`、`launcher-settings.json`、配置、备份和日志。运行一次新的 `RS2Launcher.exe`，等待默认目录的自动升级校验结束。完好的 BO 文件会直接复用，不用重新解压。旧快捷方式如果指向 `BOLauncher.exe`，请改指新版。

**修复**　使用自定义目录或需要重试时，在「安装 / 修复」确认路径，点「检查环境」再点「升级并校验」。增强版应显示「AI 与启动器一致」。BO 有缺件或损坏时才需再次提供 BO 1.3 来源。修复 BO 资源时可沿用「仅安装 BO」。安装页有「安装与升级说明」按钮，随包附中文 `安装前推荐阅读.txt` 和英文 `readme.txt`。

本页只提供玩家包和同名 SHA-256 校验文件。旧版启动器或随包说明中的下载提示如有出入，请以此页为准。GitHub 自动生成的 Source code 压缩包只含本页说明。

### 帮助和反馈

- 在玩家版「关于 / FAQ」查看开发进度、获取下载和反馈入口。想了解更多模组信息或加入游戏群，可加作者个人 QQ **550966973**。
- 玩家版新配置默认记录性能、Bot 详细行为和个人路线，开局前可调整。
- 启用记录后，退出游戏时会压缩日志。本机 ZIP 含诊断摘要和可能带有个人信息的完整日志，请勿公开。日志管理支持手动删除。一键清理只处理 7 天前的普通归档，会保留最近 3 场、已标记和异常记录。
- 点击「打包到桌面…」选择场次，单人玩家可取消附带自己的路线。GitHub Issues 公开可见，请先检查 ZIP 再自行附上。反馈时请写清地图、点位、阵营、Bot 数、枪法、发生时间和修改建议。启动器不会自动上传。
