# Windows 开发说明

本页适用于默认分支的 0.4.0-dev 源码。它支持引擎目录检查、任务计划和模拟队列。三游、多账号及助手功能见[集成分支开发说明](https://github.com/zcwjxy1412/Vivian-cutar/blob/integration/furina-vnext/docs/RUN_ON_WINDOWS.md)。

## 本地验证

在 Windows x64 安装 [`global.json`](../global.json) 指定的 .NET SDK，再从仓库根目录打开 PowerShell 7，运行：

```powershell
./scripts/Build.ps1 -SmokeTest
```

脚本执行依赖还原、编译、测试和 WPF 冒烟检查，本机输出位于 `artifacts/`。模拟队列可用于观察串行调度、结果判定和紧急停止。

查看早期各项检查的具体操作，可查阅[0.4.0-dev 原始操作手册](https://github.com/zcwjxy1412/Vivian-cutar/blob/aa0db832736d827d2ce335bffcd3e138ba9b81b4/docs/RUN_ON_WINDOWS.md)。
