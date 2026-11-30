# 开发文档

芙芙的三游集成源码位于 [`integration/furina-vnext`](https://github.com/zcwjxy1412/Vivian-cutar/tree/integration/furina-vnext)。这里按维护任务列出代码入口和验证记录。[项目介绍](../README.md)

本机 P0 至 P2 的功能、测试结果和待验收项见[开发进度与验收记录](DEVELOPMENT_STATUS.md)。

| 要处理的事情 | 从这里开始 |
| --- | --- |
| 首页、游戏管理与助手浮窗 | [主窗口](../src/VIvian.App/MainWindow.xaml)、[助手窗口](../src/VIvian.App/AssistantWindow.xaml) |
| 账号设置与引擎交接 | [BetterGI](../src/VIvian.Infrastructure/Engines/BetterGi)、[March7thAssistant 账号编排](../src/VIvian.Infrastructure/Accounts/MultiAccountOrchestrator.cs)、[OneDragon](../src/VIvian.Infrastructure/Engines/OneDragon) |
| 一键日常、持久计划与故障恢复 | [计划调度器](../src/VIvian.Infrastructure/Accounts/PersistentExecutionPlanCoordinator.cs)、[预检失败与处理入口](parallel/preflight-cause-and-navigation.md) |
| 模型连接、工具和确认卡 | [助手工具](../src/VIvian.Infrastructure/Assistant)、[跨游戏计划提案验证](parallel/furina-c-live-multigame-acceptance.md) |
| 本地构建与排查 | [Windows 开发说明](RUN_ON_WINDOWS.md)、[故障排查](TROUBLESHOOTING.md) |

## 实机与测试记录

- 星铁的 M5.2 记录包含两个保存账号依次完成日常的 Windows 实测，以及未覆盖的异常场景。[双账号验收](M5_2_ACCEPTANCE.md)
- 原神的记录说明 BetterGI 在登录大门的交接位置、如何绑定源档案，以及恢复后才能切号的条件。[原生调用审查](reviews/2026-11-10-bettergi-native.md)
- 绝区零的记录区分了真实登录截图识别、源实例绑定和需要实际游戏运行的验证。[OneDragon 接入记录](parallel/zzz-status.md)
- 三游混合计划有持久化、提案和模拟执行记录；实机测试需逐项核对账号身份、任务结果和清理状态。[持久计划验证](acceptance/furina-vnext/persistent-host-2026-11-13.md) · [实机场景](acceptance/furina-vnext/SCENARIOS.md)

## 历史资料

[M5.2 交接记录](PROJECT_HANDOFF.md)、[M3 阶段任务表](M3_TASK_BOARD.md)、[设计决策](DECISIONS.md)、[历史发布说明](RELEASE_NOTES/)和[历次评审](reviews/)保留各自当时的版本、结论与限制。历史材料中的本机安装路径和构建编号仅适用于对应记录。
