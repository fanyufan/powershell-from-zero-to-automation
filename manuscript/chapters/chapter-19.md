# 第 19 章　让自动化脚本稳定可维护

能运行一次的脚本，还需要经过配置、日志、重试、前置检查和帮助文档的完善，才能成为可长期使用的自动化工具。

## 学习目标

- 分离配置、逻辑和数据。
- 设计清晰的日志与结构化结果。
- 实现幂等操作和有限重试。
- 检查前置条件并处理超时。
- 编写脚本帮助和退出码约定。

## 19.1 分离配置、逻辑与数据

将环境相关值放入配置：

```json
{
  "sourcePath": "./data",
  "outputPath": "./output",
  "retries": 3,
  "timeoutSeconds": 30
}
```

读取：

```powershell
$config = Get-Content -LiteralPath './config.json' -Raw -Encoding utf8 |
    ConvertFrom-Json
```

验证：

```powershell
if ($config.retries -lt 0 -or $config.retries -gt 10) {
    throw 'retries 必须位于 0 到 10 之间'
}
```

代码中保留算法和流程，配置中保存路径、阈值和环境选项，秘密则由凭据库注入。

配置文件也应有版本、示例和字段说明，避免不同环境使用无法识别的配置结构。

## 19.2 设计日志与运行记录

简单文本日志：

```powershell
function Write-TaskLog {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [string]$Message,

        [ValidateSet('INFO', 'WARN', 'ERROR')]
        [string]$Level = 'INFO'
    )

    $line = '{0} [{1}] {2}' -f (Get-Date).ToString('o'), $Level, $Message
    Add-Content -LiteralPath './task.log' -Value $line -Encoding utf8
}
```

结构化结果：

```powershell
[PSCustomObject]@{
    Task      = 'Backup'
    Target    = $Target
    Status    = 'Succeeded'
    StartTime = $startTime
    EndTime   = Get-Date
    Message   = $null
}
```

文本日志便于人工阅读，JSON/CSV 结果便于统计。两者可以并存，但应避免重复记录大量敏感信息。

日志目录必须可写，并设置轮换或清理策略，防止任务长期运行后占满磁盘。

## 19.3 幂等性

幂等操作重复执行时，不应产生额外的不良影响。

创建目录：

```powershell
if (-not (Test-Path -LiteralPath $Path -PathType Container)) {
    New-Item -ItemType Directory -Path $Path
}
```

安装配置前比较内容，避免无意义覆盖：

```powershell
$newContent = 'setting=value'
$currentContent = if (Test-Path -LiteralPath $Path) {
    Get-Content -LiteralPath $Path -Raw
}

if ($currentContent -ne $newContent) {
    Set-Content -LiteralPath $Path -Value $newContent -Encoding utf8
}
```

幂等不等于永远跳过。目标状态发生变化时，应执行必要修正，并输出“已创建”“已更新”或“无需变更”等状态。

## 19.4 超时与有限重试

通用重试函数：

```powershell
function Invoke-WithRetry {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [scriptblock]$Operation,

        [ValidateRange(1, 10)]
        [int]$MaximumAttempts = 3
    )

    for ($attempt = 1; $attempt -le $MaximumAttempts; $attempt++) {
        try {
            return & $Operation
        }
        catch {
            if ($attempt -eq $MaximumAttempts) {
                throw
            }

            $delay = [math]::Pow(2, $attempt)
            Write-Warning "第 $attempt 次失败，$delay 秒后重试：$($_.Exception.Message)"
            Start-Sleep -Seconds $delay
        }
    }
}
```

调用：

```powershell
Invoke-WithRetry -MaximumAttempts 3 -Operation {
    Invoke-RestMethod -Uri $uri -TimeoutSec 30 -ErrorAction Stop
}
```

只有临时性失败适合重试。权限不足、参数错误和资源不存在通常需要修正输入。会重复创建订单、发送消息等操作，还需要服务端幂等键或去重机制。

## 19.5 检查前置条件

执行前检查：

```powershell
$requirements = @{
    SourceExists = Test-Path -LiteralPath $SourcePath -PathType Container
    OutputExists = Test-Path -LiteralPath $OutputPath -PathType Container
    CommandFound = $null -ne (Get-Command git -ErrorAction SilentlyContinue)
}

$failed = $requirements.GetEnumerator() | Where-Object Value -EQ $false
if ($failed) {
    throw "前置条件失败：$($failed.Name -join ', ')"
}
```

前置条件可以尽早发现问题，但不能保证执行期间环境不变化。实际修改命令仍需错误处理。

网络任务可检查目标名称解析、端口或 API 健康状态，但检查本身也可能失败，应纳入诊断信息。

## 19.6 失败恢复与部分成功

批处理脚本应区分：

- 全部成功。
- 部分成功。
- 全部失败。
- 前置条件失败。
- 结果被中断或未知。

每个目标生成结果：

```powershell
[PSCustomObject]@{
    Target  = $Target
    Status  = 'Failed'
    Message = $_.Exception.Message
}
```

关键步骤之间可设置检查点，记录已经完成的工作。恢复脚本应读取检查点并跳过已完成项目，而不是从头重复所有副作用。

需要多步原子性时，可使用临时目录、完成后替换、备份和回滚清单。PowerShell 文件操作并不会自动组成数据库式事务。

## 19.7 返回结构化结果与退出码

脚本顶层可以汇总：

```powershell
$failedCount = @($results | Where-Object Status -EQ 'Failed').Count

if ($failedCount -gt 0) {
    Write-Error "$failedCount 个目标处理失败"
    exit 2
}

exit 0
```

可以约定：

- `0`：成功。
- `1`：未分类或致命错误。
- `2`：部分目标失败。
- `3`：前置条件或参数失败。

退出码供计划任务和 CI 使用，详细原因仍需日志。可复用函数不应随意 `exit`，应抛出错误让顶层脚本决定。

## 19.8 编写注释型帮助

在脚本或函数开头添加：

```powershell
<#
.SYNOPSIS
生成文件大小报告。

.DESCRIPTION
扫描指定目录，输出文件名称、大小和修改时间。

.PARAMETER Path
要扫描的目录。

.EXAMPLE
./Get-FileReport.ps1 -Path ./data

.NOTES
只读取文件，不修改源目录。
#>
[CmdletBinding()]
param(
    [Parameter(Mandatory)]
    [string]$Path
)
```

查看：

```powershell
Get-Help ./Get-FileReport.ps1 -Full
```

帮助应描述调用接口、输入输出和副作用，不逐行复述代码。示例必须可理解，并与实际参数保持一致。

## 19.9 可维护性检查清单

- 配置与代码分离。
- 输入经过验证。
- 路径不依赖意外的工作目录。
- 修改操作支持预览。
- 临时失败有限重试。
- 每个目标都有结果状态。
- 日志不包含秘密。
- 退出码有明确约定。
- 帮助和示例与代码同步。
- 核心逻辑具有自动化测试。

## 19.10 常见问题

### 日志越多越好吗？

应记录决策和异常所需信息。过多日志会增加存储成本，也可能泄露敏感数据。

### 所有失败都应该重试吗？

只有临时且重试可能成功的失败适合。确定性错误应尽快报告。

### 幂等脚本为什么还会重复创建资源？

可能是检查键不稳定、检查与执行之间存在并发，或外部 API 缺少去重。需要使用唯一标识和服务端约束。

### 何时返回部分成功？

部分目标成功且结果对调用者有价值时。必须明确标记失败目标，不能只返回整体成功。

### 帮助注释和 README 有什么区别？

注释型帮助描述命令接口，README 可补充安装、架构和完整使用流程。两者都应随版本更新。

## 19.11 随堂练习

1. 将脚本中的路径和阈值提取到 JSON 配置。
2. 添加文本日志和结构化结果。
3. 将目录创建改为幂等操作。
4. 使用重试函数包装一个可失败的测试操作。
5. 为 Git、源目录和输出目录添加前置检查。
6. 设计批处理退出码，并模拟部分成功。
7. 为脚本添加注释型帮助并用 `Get-Help` 验证。

## 本章小结

- 配置、代码、数据和秘密应分别管理。
- 日志用于诊断，结构化结果用于后续处理。
- 幂等和检查点让重复执行与恢复更可控。
- 重试必须有限，并针对临时性失败。
- 前置检查不能替代运行时错误处理。
- 退出码、注释型帮助和维护清单让脚本适合长期自动化。
