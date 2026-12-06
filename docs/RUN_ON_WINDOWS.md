# Windows 开发说明

本分支包含三游集成源码。普通开发构建使用模拟执行；真实游戏交接取决于构建类型、已配置的账号档案和对应引擎。

## 本地验证

在 Windows x64 安装 [`global.json`](../global.json) 指定的 .NET SDK，再从仓库根目录打开 PowerShell 7，运行：

```powershell
./scripts/Build.ps1 -SmokeTest
```

脚本执行依赖还原、编译、测试和 WPF 冒烟检查，本机输出位于 `artifacts/`。模拟队列可用于观察串行调度、结果判定和紧急停止。

## 三游集成构建

在已准备好对应游戏、引擎和账号档案的 Windows 电脑上，从仓库根目录运行以下命令。输出目录须为新目录。

```powershell
./scripts/Build-M5_2Test.ps1 -UnifiedInstall -Target artifacts/furina-0.99
```

集成版启动时会校验已经准备好的用户数据库。首次从源码构建时，建议先用上面的普通构建完成模拟验证。已有整合档案的用户可按游戏核对登录绑定和任务配置。[档案准备和数据目录](parallel/unified-entry.md) · [各游戏验收记录](README.md)
