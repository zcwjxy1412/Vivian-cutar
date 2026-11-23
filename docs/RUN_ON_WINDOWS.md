# Windows 开发说明

本分支包含三游集成源码。普通开发构建使用模拟执行；真实游戏交接取决于构建类型、已配置的账号档案和对应引擎。

## 本地验证

在 Windows x64 安装 [`global.json`](../global.json) 指定的 .NET SDK，再从仓库根目录打开 PowerShell 7，运行：

```powershell
./scripts/Build.ps1 -SmokeTest
```

脚本执行依赖还原、编译、测试和 WPF 冒烟检查，本机输出位于 `artifacts/`。模拟队列可用于观察串行调度、结果判定和紧急停止。

集成测试构建的标志和数据目录见[构建脚本](../scripts/Build-M5_2Test.ps1)。验证真实账号前先按游戏查阅[验收记录](README.md)，核对源档案、账号及清理状态。
