# 第四篇写作指南：数据处理与系统管理

本篇帮助读者将脚本应用于实际管理任务：安全处理文件、交换结构化数据、收集操作系统信息，并执行远程、后台和定时任务。

示例应明确平台要求，优先在测试目录和受控计算机上运行。涉及删除、系统修改和远程操作时，应提供预览与错误处理。

## 第 13 章　管理文件与目录

### 学习目标

- 理解路径、驱动器和提供程序。
- 创建、复制、移动、重命名和删除项目。
- 批量查找、筛选和递归处理文件。
- 使用文件属性、时间和哈希。
- 为批量操作提供清单和预览。

### 核心示例

```powershell
Get-ChildItem -LiteralPath './Practice' -File -Recurse |
    Where-Object LastWriteTime -GE (Get-Date).AddDays(-7)

Get-FileHash -LiteralPath './Practice/result.txt' -Algorithm SHA256
```

比较 `-Path` 与 `-LiteralPath`，并使用 `Rename-Item -WhatIf` 预览批量重命名。

### 练习重点

- 构造与解析跨平台路径。
- 复制后验证哈希。
- 处理重名和权限失败。
- 为递归删除添加保护路径。

## 第 14 章　处理文本与结构化数据

### 学习目标

- 读取、写入和追加文本。
- 明确字符编码和大文件处理策略。
- 导入和导出 CSV。
- 转换、查询和保存 JSON。
- 处理 XML 并生成报表。

### 核心示例

```powershell
$config = Get-Content './config.json' -Raw -Encoding utf8 |
    ConvertFrom-Json

Get-Process |
    Select-Object Name, Id, CPU |
    Export-Csv './processes.csv' -NoTypeInformation -Encoding utf8
```

演示 JSON `-Depth`、CSV 导入类型转换和简单 HTML 报告。

### 练习重点

- 处理包含中文的 UTF-8 文件。
- 将导入的 CSV 数字转换为数值。
- 验证无效 JSON 配置。
- 将同一对象导出为多种格式。

## 第 15 章　管理操作系统

### 学习目标

- 获取系统、进程和环境信息。
- 管理 Windows 服务和注册表。
- 查询 Windows 事件日志。
- 使用 CIM 获取管理信息。
- 集中处理跨平台差异。

### 核心示例

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption, Version, LastBootUpTime

Get-WinEvent -LogName 'System' -MaxEvents 10
```

演示进程 PID 验证、环境变量作用域和 Windows 测试注册表键的创建与清理。

### 练习重点

- 生成系统信息对象。
- 模拟停止指定测试进程。
- 查询指定时间范围的事件。
- 使用 `$IsWindows` 等平台变量隔离专属功能。

## 第 16 章　远程管理与后台任务

### 学习目标

- 理解远程处理的服务、网络和权限要求。
- 执行一对一和一对多远程命令。
- 创建、复用和清理持久会话。
- 管理后台 Job 生命周期。
- 配置可靠的非交互计划任务。

### 核心示例

```powershell
Invoke-Command -ComputerName 'Server01' -ScriptBlock {
    Get-Process -Name $using:processName
}

$job = Start-Job -ScriptBlock { Get-Date }
$job | Wait-Job | Receive-Job
$job | Remove-Job
```

演示远程反序列化对象、单台失败记录和 Windows 计划任务。

### 练习重点

- 使用 `$using:` 传递本地值。
- 在 `finally` 中清理会话和 Job。
- 检查 Job 子状态与失败原因。
- 使用任务账户验证绝对路径和日志权限。

## 第四篇综合实践：系统信息采集与分发

读者创建一个受控环境可用的管理脚本，完成：

- 收集系统、磁盘、进程和服务信息。
- 将结果保存为 JSON 和 CSV。
- 计算报告文件哈希。
- 可选地在测试计算机上远程采集。
- 使用后台 Job 或计划任务执行。
- 为每个目标输出成功或失败状态。

要求：

1. 明确 Windows 专属功能。
2. 所有输出使用结构化对象。
3. 文件路径使用稳定绝对路径。
4. 远程和后台资源必须清理。
5. 单台失败不能掩盖其他目标结果。

## 第四篇完成标准

读者能够独立回答：

- 如何避免通配符和相对路径导致误操作？
- CSV、JSON 和 XML 分别适合什么场景？
- 如何识别平台专属管理命令？
- 为什么远程对象通常不能调用实时方法？
- 后台 Job 为什么必须接收结果并清理？
- 计划任务与交互会话有哪些环境差异？

完成这些目标后，进入第五篇，学习 API、安全、可靠性和工程化实践。
