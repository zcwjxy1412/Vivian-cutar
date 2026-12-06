# 芙宁娜（Furina）0.99

芙宁娜是 Windows 上的多账号游戏日常助手。你可以为每个账号选好任务，在首页排定顺序，一次启动。芙宁娜负责切号和记录进度，具体的游戏操作交给对应引擎。运行中可以关掉助手对话窗，稍后按计划查看每个账号的结果。

## 支持的游戏

| 游戏 | 执行引擎 | 账号交接与实测进度 |
| --- | --- | --- |
| 原神 | BetterGI | 每个账号绑定自己的一条龙档案。芙宁娜核对登录账号，在登录大门交给 BetterGI 进场。两个账号连续运行时的战斗策略切换仍待实机确认。 |
| 崩坏：星穹铁道 | March7thAssistant | 按顺序切换已保存的账号并载入对应任务。已有一轮 Windows 实测记录，两个账号连续完成日常，中途无需人工操作。[双账号验收](https://github.com/zcwjxy1412/Vivian-cutar/blob/987b30281eda952370afb61e181f57a1399a69d5/docs/M5_2_ACCEPTANCE.md) |
| 绝区零 | ZenlessZoneZero-OneDragon | 从登录截图识别账号，分别绑定 OneDragon 实例和应用组。已有识别与绑定记录，双账号连续执行仍待实测。[接入记录](https://github.com/zcwjxy1412/Vivian-cutar/blob/987b30281eda952370afb61e181f57a1399a69d5/docs/parallel/zzz-status.md) |

## 运行一轮日常

1. 在「引擎与环境」配置游戏和引擎路径，再到「账号管理」登记账号。
2. 进入「游戏管理」，为各账号保存任务和引擎档案。在首页选择本轮账号、调整顺序，启动计划。
3. 在首页或助手对话窗查看进度。例如，可以问「今天哪些号没做完？」。若任务在启动前被拦下，可查看具体账号和原因。若上一账号的桌面清理或配置恢复仍待确认，先按首页提示处理，再继续切号。

## 获取 0.99 源码

0.99 采用公开分支 `integration/furina-vnext` 的三游集成源码。仓库默认分支 `main` 保留早期模拟工程。要构建本页介绍的版本，请下载下方的 0.99 源码。QQ 联络、长期委托和长期记忆的本机开发进度另有记录。[本版说明](https://github.com/zcwjxy1412/Vivian-cutar/blob/987b30281eda952370afb61e181f57a1399a69d5/docs/RELEASE_NOTES/v0.99.md) · [开发进度与验收范围](https://github.com/zcwjxy1412/Vivian-cutar/blob/987b30281eda952370afb61e181f57a1399a69d5/docs/DEVELOPMENT_STATUS.md)

[下载 0.99 源码（ZIP）](https://github.com/zcwjxy1412/Vivian-cutar/archive/987b30281eda952370afb61e181f57a1399a69d5.zip) · [浏览 0.99 源码](https://github.com/zcwjxy1412/Vivian-cutar/tree/987b30281eda952370afb61e181f57a1399a69d5)

在 Windows x64 安装 .NET SDK **10.0.403** 和 PowerShell 7，在源码根目录运行以下命令，可编译程序、运行测试并检查 WPF 窗口能否启动。普通构建使用模拟引擎，适合先熟悉界面和队列。

```powershell
./scripts/Build.ps1 -SmokeTest
```

需要接入已安装的游戏引擎时，请查看集成构建参数、账号档案准备和数据目录要求。[Windows 构建说明](https://github.com/zcwjxy1412/Vivian-cutar/blob/987b30281eda952370afb61e181f57a1399a69d5/docs/RUN_ON_WINDOWS.md) · [三游集成入口](https://github.com/zcwjxy1412/Vivian-cutar/blob/987b30281eda952370afb61e181f57a1399a69d5/docs/parallel/unified-entry.md) · [第三方组件](https://github.com/zcwjxy1412/Vivian-cutar/blob/987b30281eda952370afb61e181f57a1399a69d5/THIRD-PARTY-NOTICES.md)
