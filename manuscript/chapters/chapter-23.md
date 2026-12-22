# 第 23 章　项目三：网站与服务监控

本项目定时检查网站或 API，保存运行历史，在连续失败达到阈值后发送通知，并通过计划任务运行。

## 学习目标

- 设计可配置的网站检查。
- 处理超时、重试和响应时间。
- 保存连续失败状态并避免重复告警。
- 配置通知和非交互定时执行。

## 23.1 配置与状态设计

`targets.json`：

```json
{
  "maximumAttempts": 3,
  "timeoutSeconds": 15,
  "alertAfterFailures": 2,
  "targets": [
    {
      "name": "Example",
      "uri": "https://example.com",
      "expectedStatus": 200
    }
  ]
}
```

每次检查输出：

```text
名称、URI、时间、状态码、耗时、成功状态、连续失败次数、错误摘要
```

状态文件用于保存每个目标的连续失败次数和上次告警状态。状态文件写入失败不能导致监控结果被误判为网站失败。

## 23.2 实现单次检查

```powershell
function Test-Website {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)][string]$Name,
        [Parameter(Mandatory)][string]$Uri,
        [int]$ExpectedStatus = 200,
        [ValidateRange(1, 300)][int]$TimeoutSeconds = 15,
        [ValidateRange(1, 5)][int]$MaximumAttempts = 3
    )

    $lastError = $null

    for ($attempt = 1; $attempt -le $MaximumAttempts; $attempt++) {
        $stopwatch = [System.Diagnostics.Stopwatch]::StartNew()

        try {
            $response = Invoke-WebRequest `
                -Uri $Uri `
                -Method Get `
                -TimeoutSec $TimeoutSeconds `
                -SkipHttpErrorCheck `
                -ErrorAction Stop

            $stopwatch.Stop()
            $success = $response.StatusCode -eq $ExpectedStatus

            return [PSCustomObject]@{
                Name          = $Name
                Uri           = $Uri
                CheckedAt     = (Get-Date).ToString('o')
                StatusCode    = $response.StatusCode
                ElapsedMs     = $stopwatch.ElapsedMilliseconds
                Success       = $success
                Attempts      = $attempt
                Message       = if ($success) { $null } else { '状态码不符合预期' }
            }
        }
        catch {
            $stopwatch.Stop()
            $lastError = $_.Exception.Message

            if ($attempt -lt $MaximumAttempts) {
                Start-Sleep -Seconds ([math]::Pow(2, $attempt))
            }
        }
    }

    [PSCustomObject]@{
        Name       = $Name
        Uri        = $Uri
        CheckedAt  = (Get-Date).ToString('o')
        StatusCode = $null
        ElapsedMs  = $null
        Success    = $false
        Attempts   = $MaximumAttempts
        Message    = $lastError
    }
}
```

`-SkipHttpErrorCheck` 用于 PowerShell 7，让脚本统一判断非预期状态码。使用 Windows PowerShell 5.1 时需要通过异常响应读取状态码并调整实现。

## 23.3 更新连续失败状态

可以用哈希表保存状态，并写入 JSON：

```powershell
$statePath = './monitor-state.json'
$state = if (Test-Path -LiteralPath $statePath) {
    Get-Content -LiteralPath $statePath -Raw -Encoding utf8 | ConvertFrom-Json -AsHashtable
}
else {
    @{}
}

foreach ($result in $results) {
    if (-not $state.ContainsKey($result.Name)) {
        $state[$result.Name] = @{ Failures = 0; Alerted = $false }
    }

    if ($result.Success) {
        $state[$result.Name].Failures = 0
        $state[$result.Name].Alerted = $false
    }
    else {
        $state[$result.Name].Failures++
    }
}

$state | ConvertTo-Json -Depth 5 |
    Set-Content -LiteralPath $statePath -Encoding utf8
```

`ConvertFrom-Json -AsHashtable` 适用于支持该参数的 PowerShell 版本。若使用旧版本，可改用自定义对象属性访问。

只有达到阈值且尚未告警时发送“故障”通知；恢复时可发送一次“恢复”通知并重置状态。

## 23.4 发送 Webhook 通知

通用 JSON Webhook 示例：

```powershell
function Send-MonitorAlert {
    [CmdletBinding(SupportsShouldProcess)]
    param(
        [Parameter(Mandatory)][string]$WebhookUri,
        [Parameter(Mandatory)][object]$Result
    )

    $body = @{
        text = "监控失败：$($Result.Name)，连续失败 $($Result.Failures) 次。$($Result.Message)"
    } | ConvertTo-Json

    if ($PSCmdlet.ShouldProcess($Result.Name, '发送监控告警')) {
        Invoke-RestMethod `
            -Method Post `
            -Uri $WebhookUri `
            -ContentType 'application/json' `
            -Body $body `
            -TimeoutSec 15 `
            -ErrorAction Stop
    }
}
```

Webhook 地址通常包含秘密，应从受保护配置或密钥库注入，不写入仓库和日志。不同平台的字段格式不同，需要按文档调整。

通知失败不应覆盖原始监控结果，应单独记录并决定是否需要备用通道。

## 23.5 主脚本流程

```powershell
$config = Get-Content './targets.json' -Raw -Encoding utf8 | ConvertFrom-Json

$results = foreach ($target in $config.targets) {
    Test-Website `
        -Name $target.name `
        -Uri $target.uri `
        -ExpectedStatus $target.expectedStatus `
        -TimeoutSeconds $config.timeoutSeconds `
        -MaximumAttempts $config.maximumAttempts
}

$timestamp = Get-Date -Format 'yyyyMMdd-HHmmss'
$results | Export-Csv "./history-$timestamp.csv" -NoTypeInformation -Encoding utf8
$results
```

实际项目应把配置、状态和历史路径设为脚本参数，并基于 `$PSScriptRoot` 提供稳定默认值。历史文件需要按日期归档和清理，避免无限增长。

## 23.6 配置计划任务

Windows 可使用 `ScheduledTasks` 模块创建定时触发器：

```powershell
$action = New-ScheduledTaskAction `
    -Execute 'pwsh.exe' `
    -Argument '-NoProfile -File "C:\Monitoring\Invoke-Monitor.ps1"'

$trigger = New-ScheduledTaskTrigger -Once -At (Get-Date) `
    -RepetitionInterval (New-TimeSpan -Minutes 5)

Register-ScheduledTask `
    -TaskName 'PowerShellBook-WebsiteMonitor' `
    -Action $action `
    -Trigger $trigger `
    -Description 'Website monitoring practice'
```

不同系统版本对重复触发器持续时间的默认行为可能不同，应通过任务计划程序确认实际配置。生产任务还需指定运行账户和日志目录。

## 23.7 测试与验收

- Mock 成功响应、非预期状态码和超时。
- 验证重试次数和最终 `Attempts`。
- 验证第一次失败不告警，达到阈值才告警。
- 验证持续失败不会每次重复告警。
- 验证恢复后状态清零。
- 验证状态文件损坏和通知失败有明确错误。
- 使用非交互账户测试路径和权限。

## 23.8 扩展方向

- 检查响应体关键字和证书到期时间。
- 使用 JSON Lines 保存追加历史。
- 增加故障与恢复通知。
- 支持多个通知渠道。
- 生成可用率和响应时间趋势报告。
- 对并行检查设置并发限制。

## 本章小结

本项目将 HTTP、重试、状态管理、通知和计划任务组合为监控工具。核心是把网站状态、通知状态和任务自身错误分别处理，避免重复告警和状态丢失。
