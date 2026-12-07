# 芙宁娜（Furina）0.99

芙宁娜是一款 Windows 桌面助手，给同时玩《原神》《崩坏：星穹铁道》和《绝区零》、需要轮换多个账号的玩家使用。你可以在同一个窗口决定今天跑哪些号、每个号做什么、按什么顺序开始。芙宁娜负责核对账号、载入对应配置、切号和记录结果。进入游戏后的日常操作由各游戏的源项目执行。

[获取 0.99 源码](https://github.com/zcwjxy1412/Vivian-cutar/releases/tag/v0.99) · [Windows 构建说明](https://github.com/zcwjxy1412/Vivian-cutar/blob/v0.99/docs/RUN_ON_WINDOWS.md) · [源项目与致谢](#源项目与致谢)

## 从两个账号开始

假设你有两个星铁账号，今天想先跑 A，再跑 B。首次使用时，在「引擎与环境」指定游戏和引擎路径，到「账号管理」登记已有登录记录的账号，然后在「游戏管理」分别保存两个号的任务。回到首页，勾选 A、B，排好顺序并启动。

轮到 A 时，芙宁娜切到 A 并载入它的任务，由三月七助手执行。交接完成后再轮到 B，使用 B 自己的配置。稍后可以在首页按计划查看两个号各自的结果，也可以打开助手问「今天哪些号没做完？」。项目已有一次两个星铁账号在 Windows 上连续完成日常的[实测记录](https://github.com/zcwjxy1412/Vivian-cutar/blob/v0.99/docs/M5_2_ACCEPTANCE.md)。

## 三款游戏如何接入

| 游戏 | 每个账号怎样配置 | 芙宁娜与引擎怎样交接 |
| --- | --- | --- |
| 原神 | 绑定该账号的 BetterGI「一条龙」档案，在任务页读回已接入的设置。 | 核对登录账号和游戏大门后，由 BetterGI 进场，按原档案的任务顺序执行。两个账号连续运行时的战斗策略切换仍待实机确认。[接入说明](https://github.com/zcwjxy1412/Vivian-cutar/blob/v0.99/docs/reviews/2026-11-10-bettergi-native.md) |
| 崩坏：星穹铁道 | 为已保存的登录账号分别选择任务，在首页排列运行顺序。 | 芙宁娜负责切号并准备本轮配置，三月七助手执行星铁日常。运行结果和交接情况按账号记录。 |
| 绝区零 | 可从登录截图识别脱敏账号标识，分别绑定绝区零一条龙的实例和应用组。 | 在登录确认卡片核对目标账号，再交给对应实例执行。已有账号识别和配置绑定记录，双账号连续执行仍待实测。[接入记录](https://github.com/zcwjxy1412/Vivian-cutar/blob/v0.99/docs/parallel/zzz-status.md) |

## 运行中能看到什么

- **启动前检查。** 如果某个账号的档案缺失或配置已变更，预检会指出对应账号和原因，方便回到该账号的配置页处理。
- **逐号查看进度。** 首页和助手使用同一份持久化计划。关闭助手对话窗后，已受理的计划由桌面程序继续执行，重新打开即可查回各账号的结果。
- **停止与恢复。** 运行中可用 F10 请求停止。若上一账号留下的游戏进程、引擎或临时配置仍待清理，队列会暂停切号。首页的「核对桌面交接」用于处理这类情况。
- **用对话查询或准备任务。** 助手可以查询游戏、账号和批次，也可以根据要求生成配置或执行提案。QQ 联络、定时委托和长期记忆的本机开发与实测进度见[开发记录](https://github.com/zcwjxy1412/Vivian-cutar/blob/v0.99/docs/DEVELOPMENT_STATUS.md)。

## 源项目与致谢

感谢以下项目的作者、维护者和贡献者持续开发游戏自动化工具，也感谢他们公开代码和使用文档。芙宁娜能够在一份多账号计划里调用三款游戏的日常流程，依靠的是这三个社区各自维护的执行引擎。

| 源项目 | 在芙宁娜中的作用 | 项目地址 |
| --- | --- | --- |
| BetterGI（更好的原神） | 提供原神「一条龙」和任务脚本，按账号档案进场执行。 | [babalae/better-genshin-impact](https://github.com/babalae/better-genshin-impact) |
| March7thAssistant（三月七助手） | 提供星铁日常执行流程，接收当前账号的任务配置。 | [moesnow/March7thAssistant](https://github.com/moesnow/March7thAssistant) |
| ZenlessZoneZero-OneDragon（绝区零一条龙） | 提供绝区零的实例、应用组与日常执行流程。 | [OneDragon-Anything/ZenlessZoneZero-OneDragon](https://github.com/OneDragon-Anything/ZenlessZoneZero-OneDragon) |

安装引擎、查阅任务说明或向原作者反馈问题，可从上表进入对应仓库。芙宁娜桌面端使用的 .NET / WPF、SQLite 和日志等基础组件另见[第三方组件清单](https://github.com/zcwjxy1412/Vivian-cutar/blob/v0.99/THIRD-PARTY-NOTICES.md)。

## 获取 0.99 源码

0.99 采用公开分支 `integration/furina-vnext` 的三游集成源码。仓库默认分支 `main` 保留早期模拟工程。要构建本页介绍的版本，请下载下方的 0.99 源码。[本版说明](https://github.com/zcwjxy1412/Vivian-cutar/blob/v0.99/docs/RELEASE_NOTES/v0.99.md) · [开发进度与验收范围](https://github.com/zcwjxy1412/Vivian-cutar/blob/v0.99/docs/DEVELOPMENT_STATUS.md)

[0.99 发布页](https://github.com/zcwjxy1412/Vivian-cutar/releases/tag/v0.99) · [下载 0.99 源码（ZIP）](https://github.com/zcwjxy1412/Vivian-cutar/archive/refs/tags/v0.99.zip) · [浏览 0.99 源码](https://github.com/zcwjxy1412/Vivian-cutar/tree/v0.99)

在 Windows x64 安装 .NET SDK **10.0.403** 和 PowerShell 7，在源码根目录运行以下命令，可编译程序、运行测试并检查 WPF 窗口能否启动。普通构建使用模拟引擎，适合先熟悉界面和队列。

```powershell
./scripts/Build.ps1 -SmokeTest
```

需要接入已安装的游戏引擎时，请查看集成构建参数、账号档案准备和数据目录要求。[Windows 构建说明](https://github.com/zcwjxy1412/Vivian-cutar/blob/v0.99/docs/RUN_ON_WINDOWS.md) · [三游集成入口](https://github.com/zcwjxy1412/Vivian-cutar/blob/v0.99/docs/parallel/unified-entry.md)
