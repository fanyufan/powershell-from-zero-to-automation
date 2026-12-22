# 第 22 章　项目二：计算机巡检报告

本项目收集 Windows 计算机的系统、磁盘、进程和服务信息，输出统一对象，并生成 CSV、JSON 和 HTML 报告。

## 学习目标

- 设计统一的巡检数据结构。
- 使用 CIM 和系统命令采集信息。
- 处理远程查询和部分失败。
- 根据阈值标记异常并生成报告。

## 22.1 需求与结构

巡检内容：

- 主机名、操作系统和启动时间。
- 逻辑磁盘容量、可用空间和可用百分比。
- 累计处理器时间较高的进程。
- 异常停止且启动类型为自动的服务。

项目结构：

```text
SystemInspection/
├── Get-SystemInspection.ps1
├── Export-InspectionReport.ps1
├── config.json
└── output/
```

阈值配置：

```json
{
  "diskFreeWarningPercent": 15,
  "processTop": 10,
  "outputDirectory": "./output"
}
```

## 22.2 采集本地信息

```powershell
function Get-SystemInspection {
    [CmdletBinding()]
    param(
        [ValidateRange(1, 100)]
        [int]$ProcessTop = 10,

        [ValidateRange(1, 99)]
        [int]$DiskFreeWarningPercent = 15
    )

    $os = Get-CimInstance Win32_OperatingSystem -ErrorAction Stop
    $computer = Get-CimInstance Win32_ComputerSystem -ErrorAction Stop

    $disks = Get-CimInstance Win32_LogicalDisk -Filter 'DriveType=3' | ForEach-Object {
        $freePercent = if ($_.Size -gt 0) {
            [math]::Round(($_.FreeSpace / $_.Size) * 100, 2)
        }
        else {
            $null
        }

        [PSCustomObject]@{
            DeviceID         = $_.DeviceID
            SizeGB           = [math]::Round($_.Size / 1GB, 2)
            FreeGB           = [math]::Round($_.FreeSpace / 1GB, 2)
            FreePercent      = $freePercent
            Status           = if ($freePercent -lt $DiskFreeWarningPercent) { 'Warning' } else { 'OK' }
        }
    }

    $processes = Get-Process |
        Sort-Object CPU -Descending |
        Select-Object -First $ProcessTop Name, Id, CPU

    $services = Get-Service |
        Where-Object { $_.Status -ne 'Running' -and $_.StartType -eq 'Automatic' } |
        Select-Object Name, DisplayName, Status, StartType

    [PSCustomObject]@{
        ComputerName   = $env:COMPUTERNAME
        CollectedAt    = (Get-Date).ToString('o')
        OSCaption      = $os.Caption
        OSVersion      = $os.Version
        LastBootUpTime = $os.LastBootUpTime
        MemoryGB       = [math]::Round($computer.TotalPhysicalMemory / 1GB, 2)
        Disks          = @($disks)
        Processes      = @($processes)
        StoppedServices = @($services)
    }
}
```

“自动启动但未运行”不一定代表故障，部分服务具有触发启动或业务依赖。报告应将其作为待检查项目，由实际服务基线判断。

## 22.3 支持远程计算机

在已配置远程处理的环境中，可以传入脚本块：

```powershell
$computers = 'Server01', 'Server02'
$script = {
    param($top)

    $os = Get-CimInstance Win32_OperatingSystem -ErrorAction Stop
    [PSCustomObject]@{
        CollectedAt = (Get-Date).ToString('o')
        OSCaption   = $os.Caption
        Processes   = @(
            Get-Process |
                Sort-Object CPU -Descending |
                Select-Object -First $top Name, Id, CPU
        )
    }
}

$results = foreach ($computer in $computers) {
    try {
        $data = Invoke-Command `
            -ComputerName $computer `
            -ScriptBlock $script `
            -ArgumentList 10 `
            -ErrorAction Stop

        [PSCustomObject]@{
            ComputerName = $computer
            Status       = 'Succeeded'
            Data         = $data
            Message      = $null
        }
    }
    catch {
        [PSCustomObject]@{
            ComputerName = $computer
            Status       = 'Failed'
            Data         = $null
            Message      = $_.Exception.Message
        }
    }
}
```

实际项目可将采集脚本放到远端可访问路径，或把函数定义包含在远程脚本块中。不要把本地函数名直接当作远端已经存在的命令。

## 22.4 导出 CSV、JSON 和 HTML

保存完整层次数据：

```powershell
$inspection = Get-SystemInspection
$timestamp = Get-Date -Format 'yyyyMMdd-HHmmss'
$output = './output'
New-Item -ItemType Directory -Path $output -Force | Out-Null

$inspection | ConvertTo-Json -Depth 6 |
    Set-Content "$output/inspection-$timestamp.json" -Encoding utf8
```

磁盘是扁平表格，适合 CSV：

```powershell
$inspection.Disks |
    Select-Object @{n='ComputerName';e={$inspection.ComputerName}}, * |
    Export-Csv "$output/disks-$timestamp.csv" -NoTypeInformation -Encoding utf8
```

HTML 摘要：

```powershell
$diskRows = $inspection.Disks |
    ConvertTo-Html -Fragment

$body = @"
<h1>System Inspection</h1>
<p>Computer: $($inspection.ComputerName)</p>
<p>Collected: $($inspection.CollectedAt)</p>
<h2>Disks</h2>
$diskRows
"@

ConvertTo-Html -Title 'System Inspection' -Body $body |
    Set-Content "$output/inspection-$timestamp.html" -Encoding utf8
```

如果主机名、服务名或其他文本来自不可信来源，应在 HTML 输出前进行编码，避免把输入当作标记或脚本。

## 22.5 顶层错误处理

```powershell
try {
    $inspection = Get-SystemInspection -ErrorAction Stop
    # 导出报告
    $exitCode = 0
}
catch {
    Write-Error "巡检失败：$($_.Exception.Message)"
    $exitCode = 1
}

exit $exitCode
```

远程巡检应保留每台计算机的状态。一台失败时，其他结果仍可导出，但顶层退出码应提示存在部分失败。

## 22.6 测试与验收

- 使用 Mock 提供固定 CIM、进程和服务数据。
- 测试磁盘容量为零时不会除零。
- 测试阈值边界，例如可用百分比恰好为 15%。
- 测试远程计算机失败时仍生成失败记录。
- 检查 JSON 中磁盘和进程数组没有因深度被截断。
- 检查 HTML 特殊字符和敏感信息。
- 在计划任务账户下验证输出目录权限。

## 22.7 扩展方向

- 添加 CPU、内存和网络适配器信息。
- 使用可信服务基线减少误报。
- 保存历史数据并比较趋势。
- 按计算机拆分报告。
- 超过阈值时发送通知。
- 使用 Pester 和 Windows CI 验证采集逻辑。

## 本章小结

本项目通过统一对象连接 CIM、进程、服务、远程处理和报告导出。可靠巡检需要区分采集失败、指标异常和仅待确认的状态，并保留每台计算机的完整结果。
