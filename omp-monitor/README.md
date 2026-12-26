# omp 监工与救援

查看会话、监工状态与裁判统计。无参只打开控制页；后台执行与 Windows 登录自启相互独立。

## 构建与启动

从仓库根目录执行：

```powershell
.\omp-monitor\build.cmd .\omp-monitor\bin\OmpMonitor.exe
```

首次使用只在不存在时复制试运行示例（不会覆盖现有设置）：

```powershell
if (!(Test-Path .\omp-monitor\config.json)) { Copy-Item .\omp-monitor\config.example.json .\omp-monitor\config.json }
```

核对依赖与本机配置后，在仓库根目录启动：

```powershell
.\omp-monitor\bin\OmpMonitor.exe
```

## 使用前请确认

需要系统 Node.js（C:\Program Files\nodejs）、本项目 `helpers/` 中的 Win32 读屏/输入助手和裁判统计，以及实际安装的 OMP。可选 Orca 集成需要对应 CLI 和扩展。示例配置为试运行，关闭自动救援与远端裁判。空白屏幕仅观察，不根据一条旧错误反复补发。保持 EXE 与同名 `.config` 一起部署。Orca 扩展和监工共用 `OMP_MONITOR_STATE_DIR`（两端使用同一个目录）。

## 离线回归

从仓库根目录运行：

```powershell
.\omp-monitor\run-tests.cmd
```

脚本包含合成样例与隔离控制台测试；不要把这些示例 PID 或状态文件与正在运行的监工目录混用。
