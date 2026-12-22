# 第 15 章　管理操作系统

PowerShell 可以收集系统信息、管理进程和服务，并访问平台专属管理接口。本章先介绍跨平台基础，再演示 Windows 管理场景。

## 学习目标

- 获取系统、进程和环境信息。
- 管理 Windows 服务与注册表。
- 查询 Windows 事件日志。
- 使用 CIM 获取系统管理信息。
- 区分核心命令与平台专属功能。

## 15.1 获取系统与环境信息

```powershell
$PSVersionTable
[Environment]::MachineName
[Environment]::UserName
[Environment]::OSVersion
```

跨平台脚本可使用：

```powershell
$IsWindows
$IsMacOS
$IsLinux
```

这些自动变量主要用于 PowerShell 7。在 Windows PowerShell 5.1 中不能依赖它们进行同样的平台分支。

获取当前进程：

```powershell
Get-Process -Id $PID
```

环境信息可能包含用户名、域、路径和内部主机名。公开分享巡检报告前应检查敏感信息。

## 15.2 管理进程

查询：

```powershell
Get-Process
Get-Process -Name pwsh
Get-Process -Id $PID
```

按名称筛选并选择属性：

```powershell
Get-Process |
    Where-Object Name -Like 'pwsh*' |
    Select-Object Name, Id, CPU, StartTime
```

启动程序：

```powershell
Start-Process -FilePath 'pwsh' -ArgumentList '-NoProfile', '-Command', 'Get-Date'
```

启动外部命令时，参数数组的解析和引号可能因程序而异。复杂调用应先用无修改操作验证。

停止自己启动的测试进程：

```powershell
$process = Start-Process -FilePath 'pwsh' -ArgumentList '-NoExit' -PassThru
Stop-Process -Id $process.Id -WhatIf
```

不要仅凭进程名批量停止进程，因为可能匹配其他用户或关键工作负载。应记录 PID、启动时间和预期归属。

## 15.3 管理 Windows 服务

以下命令适用于 Windows：

```powershell
Get-Service
Get-Service -Name Spooler
Get-Service | Where-Object Status -EQ 'Running'
```

启动、停止和重启前应预览：

```powershell
Get-Service -Name Spooler | Stop-Service -WhatIf
Get-Service -Name Spooler | Restart-Service -WhatIf
```

某些服务操作需要管理员权限，且依赖服务可能受到影响。生产环境应确认服务用途、依赖关系、启动类型和恢复策略。

查询后生成报告：

```powershell
Get-Service |
    Select-Object Name, DisplayName, Status, StartType |
    Export-Csv './services.csv' -NoTypeInformation -Encoding utf8
```

`StartType` 的可用性和值取决于 PowerShell 与操作系统版本。

## 15.4 使用环境变量

读取：

```powershell
$env:PATH
$env:TEMP
```

列出环境变量：

```powershell
Get-ChildItem Env:
```

为当前进程设置：

```powershell
$env:APP_MODE = 'Development'
```

这种设置通常只影响当前进程及继承它的子进程，不等于永久修改系统环境变量。

永久设置用户或系统环境变量可使用 .NET 方法：

```powershell
[Environment]::SetEnvironmentVariable('APP_MODE', 'Development', 'User')
```

目标还可为 `Process`、`Machine`。`Machine` 通常需要管理员权限。永久修改前应读取原值并确认影响范围。

不要把密码和 Token 长期放入环境变量或提交到脚本仓库。

## 15.5 操作 Windows 注册表

查看注册表提供程序：

```powershell
Get-PSDrive -PSProvider Registry
```

读取当前用户卸载信息示例：

```powershell
$path = 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall'
Get-ChildItem -LiteralPath $path -ErrorAction SilentlyContinue |
    Get-ItemProperty |
    Select-Object DisplayName, DisplayVersion
```

创建测试键：

```powershell
$testPath = 'HKCU:\Software\PowerShellBook'
New-Item -Path $testPath -Force
New-ItemProperty -Path $testPath -Name 'Mode' -Value 'Test' -PropertyType String
```

删除测试键前先预览：

```powershell
Remove-Item -LiteralPath $testPath -Recurse -WhatIf
```

注册表修改可能影响系统和应用程序。操作前应限定到测试键，备份需要保留的配置，并验证完整路径。

## 15.6 查询 Windows 事件日志

`Get-WinEvent` 是现代 Windows 事件日志查询命令：

```powershell
Get-WinEvent -LogName 'System' -MaxEvents 10
```

按时间筛选最近一小时的系统错误：

```powershell
$startTime = (Get-Date).AddHours(-1)
Get-WinEvent -FilterHashtable @{
    LogName   = 'System'
    Level     = 2
    StartTime = $startTime
} -ErrorAction Stop
```

常用筛选键包括 `LogName`、`Id`、`Level`、`StartTime` 和 `EndTime`。筛选条件越明确，查询范围越可控。

无匹配事件时，某些查询会报告“找不到事件”类错误。自动化脚本应把无数据与权限不足、日志不存在区分开。

## 15.7 使用 CIM/WMI 获取管理信息

CIM Cmdlet 常用于 Windows 管理：

```powershell
Get-CimInstance -ClassName Win32_OperatingSystem |
    Select-Object Caption, Version, LastBootUpTime
```

处理器信息：

```powershell
Get-CimInstance -ClassName Win32_Processor |
    Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

逻辑磁盘：

```powershell
Get-CimInstance -ClassName Win32_LogicalDisk -Filter "DriveType=3" |
    Select-Object DeviceID, Size, FreeSpace
```

CIM 类、属性和权限取决于目标系统。查询远程计算机时还需要网络、防火墙和身份验证配置，第 16 章会介绍远程会话。

WMI 是 Windows 管理基础设施，CIM Cmdlet 是推荐的现代访问方式。旧脚本中的 `Get-WmiObject` 在 PowerShell 7 中不可用，应考虑迁移到 `Get-CimInstance`。

## 15.8 构建跨平台分支

```powershell
if ($IsWindows) {
    Get-Service | Select-Object -First 5
}
elseif ($IsLinux) {
    Get-Process | Select-Object -First 5
}
elseif ($IsMacOS) {
    Get-Process | Select-Object -First 5
}
```

平台分支应隔离在系统适配函数中，核心报表逻辑尽量处理统一对象，避免整个脚本散布大量平台条件。

## 15.9 常见问题

### 为什么 `Get-Service` 在 Linux 上不可用？

它属于 Windows 服务管理场景。跨平台脚本应使用平台分支或调用对应系统工具。

### 为什么查询进程属性为空？

可能受到平台、权限和进程退出状态影响。对象属性存在不代表每个实例都能读取值。

### `Get-WinEvent` 没有返回事件怎么办？

检查时间范围、日志名和级别，并区分无匹配事件与其他错误。

### 为什么要从 WMI 迁移到 CIM？

`Get-WmiObject` 不属于 PowerShell 7 的可用命令，CIM Cmdlet 支持现代管理协议和新脚本维护。

### 环境变量设置后为什么其他窗口看不到？

进程作用域不会影响已有窗口。即使永久设置，已运行进程也可能不会自动刷新环境。

## 15.10 随堂练习

1. 生成包含主机名、用户、PowerShell 版本和操作系统的对象。
2. 启动一个测试 `pwsh` 进程，记录 PID 并模拟停止。
3. Windows 用户导出服务名称、状态和启动类型。
4. 设置一个仅当前进程有效的环境变量并验证。
5. Windows 用户在 `HKCU` 创建并清理测试注册表键。
6. 查询系统日志最近十条记录。
7. 使用 CIM 获取操作系统、处理器和逻辑磁盘信息。

## 本章小结

- 核心进程命令与平台专属系统管理命令应分开理解。
- 进程和服务修改操作要确认目标、权限和影响范围。
- 环境变量具有进程、用户和系统等不同作用范围。
- 注册表和事件日志属于 Windows 管理场景。
- CIM 用于获取 Windows 管理信息，可替代旧 WMI Cmdlet。
- 跨平台脚本应集中处理平台差异。
