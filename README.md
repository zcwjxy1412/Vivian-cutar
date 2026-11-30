# 芙芙（furina）

芙芙是 Windows 上的多账号游戏日常管家，支持《原神》《崩坏：星穹铁道》和《绝区零》。选好账号和任务后，可以从首页启动一轮日常，也可以在独立对话窗里问「今天哪些号没做完？」。芙芙负责账号、计划和运行记录，具体的游戏操作交给各自的开源引擎。

## 三款游戏如何分工

| 游戏 | 引擎 | 账号与任务 |
| --- | --- | --- |
| 原神 | [BetterGI](https://github.com/babalae/better-genshin-impact) | 将账号绑定到一条龙档案。芙芙核对账号，在登录大门把进场和日常交给 BetterGI。各账号战斗策略能否随切号正确切换，仍待双账号实测。 |
| 崩坏：星穹铁道 | [March7thAssistant](https://github.com/moesnow/March7thAssistant) | 按账号保存日常设置，依次切换已保存的账号并调用引擎。已有 Windows 双账号连续完成日常的验收记录。 |
| 绝区零 | [ZenlessZoneZero-OneDragon](https://github.com/OneDragon-Anything/ZenlessZoneZero-OneDragon) | 从登录列表截图识别账号，并绑定对应的 OneDragon 实例。任务和资源选项沿用该实例的设置；双账号连续运行仍待实机验收。 |

## 芙芙能帮你做什么

- **安排一轮日常。** 勾选账号、调整顺序并保存每个账号的任务。计划受理后可以关闭对话窗，稍后按计划查看进度、账号结果和清理状态。
- **查进度、处理异常。** 在对话窗查询账号和运行记录，或核对芙芙拟定的配置修改与跨游戏计划。首页会指出配置未保存、引擎未就绪等具体原因，并给出对应的处理入口。
- **安排长期任务。** 本机 P2 版已加入一次性、每日和每周委托，可按名称改时间、暂停、恢复或取消。例如「把晚间日常改到九点」会修改已有委托。任务默认绑定创建时选定的账号。
- **管理长期记忆。** 本机 P2 版支持保存、查询、修改和删除偏好、昵称与约定。清空聊天记录后，已经安排的长期任务仍然保留。

## 源码与版本

GitHub 上的三游集成源码位于 [`integration/furina-vnext`](https://github.com/zcwjxy1412/Vivian-cutar/tree/integration/furina-vnext)。`main` 保留早期模拟执行与引擎检查工程。11 月 30 日的本机开发版已推进到 P2，公开集成分支尚未同步这批实现。本轮只更新开发说明，当前安装版暂不提供下载。

QQ 联络、按账号重跑、长期任务和记忆各自的验证范围，以及仍需实机核对的场景，见[开发进度与验收记录](https://github.com/zcwjxy1412/Vivian-cutar/blob/integration/furina-vnext/docs/DEVELOPMENT_STATUS.md)。构建和维护入口见[文档导航](docs/README.md)。
