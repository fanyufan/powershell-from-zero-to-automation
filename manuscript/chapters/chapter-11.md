# 第 11 章　错误处理与调试

自动化脚本经常面对路径不存在、权限不足、网络失败和无效输入。可靠的脚本应能识别失败、提供清晰上下文，并在必要时停止或恢复。

## 学习目标

- 区分终止错误与非终止错误。
- 使用 `$Error`、`$?` 和 `$LASTEXITCODE` 检查失败。
- 使用 `try`、`catch`、`finally`。
- 使用 `ErrorAction` 控制错误行为。
- 抛出有意义的错误并使用 VS Code 调试。

## 11.1 终止错误与非终止错误

非终止错误通常报告问题后允许命令继续：

```powershell
Get-ChildItem -Path './not-found'
```

某些批量命令处理多个项目时，一个项目失败并不必然阻止其他项目。

终止错误会中断当前语句、函数或脚本的执行路径，例如部分类型转换错误和显式抛出的异常：

```powershell
throw '无法继续执行'
```

不能仅根据屏幕是否显示红色文字判断错误类型。应结合命令是否继续以及 `$?` 等状态检查。

## 11.2 理解 `$Error` 与 `$?`

`$Error` 保存当前会话中的错误记录，最新错误通常位于索引 0：

```powershell
$Error[0]
```

查看详细信息：

```powershell
$Error[0] | Format-List * -Force
```

`$?` 表示上一条命令或操作是否成功：

```powershell
Get-Item './not-found' -ErrorAction SilentlyContinue
$?
```

它会随后续命令立即变化，因此需要时应马上保存：

```powershell
Some-Command
$isSuccess = $?
```

`$Error` 是历史集合，不应仅通过“集合不为空”判断本次操作是否成功。

## 11.3 外部程序的退出码

运行原生可执行程序后，检查：

```powershell
$LASTEXITCODE
```

通常 `0` 表示成功，非零表示失败，但具体含义由该程序定义。

示例模式：

```powershell
git status
if ($LASTEXITCODE -ne 0) {
    throw "git status 执行失败，退出码：$LASTEXITCODE"
}
```

PowerShell 的 `$?` 与外部程序退出码相关，但在复杂管道和不同版本中应结合实际命令验证。调用关键外部程序时，显式检查 `$LASTEXITCODE` 更清晰。

## 11.4 使用 `try`、`catch` 和 `finally`

基本结构：

```powershell
try {
    $content = Get-Content -LiteralPath './config.json' -ErrorAction Stop
}
catch {
    Write-Error "读取配置失败：$($_.Exception.Message)"
}
finally {
    Write-Verbose '配置读取阶段结束'
}
```

- `try` 放置可能失败的代码。
- `catch` 处理终止错误。
- `finally` 无论成功或失败都执行，适合清理资源。

在 `catch` 中，`$_` 和 `$PSItem` 表示当前错误记录。错误消息应包含正在执行的操作和相关目标，同时避免泄露密码、Token 等敏感信息。

## 11.5 使用 `ErrorAction`

许多 Cmdlet 支持 `-ErrorAction`：

```powershell
Get-Item './not-found' -ErrorAction Stop
```

常见取值：

- `Continue`：报告非终止错误并继续。
- `Stop`：将非终止错误转为终止错误，便于 `catch` 捕获。
- `SilentlyContinue`：不显示非终止错误并继续。
- `Ignore`：忽略错误，适用场景更少。
- `Inquire`：询问如何处理。

在 `try` 中捕获原本属于非终止错误的 Cmdlet 错误时，通常需要 `-ErrorAction Stop`：

```powershell
try {
    Get-Content './missing.txt' -ErrorAction Stop
}
catch {
    "捕获到错误：$($_.Exception.Message)"
}
```

不要为了“让脚本看起来没有错误”而统一使用 `SilentlyContinue`。这会隐藏真正需要处理的问题。

## 11.6 捕获特定异常

可以根据异常类型分别处理：

```powershell
try {
    $item = Get-Item './missing.txt' -ErrorAction Stop
}
catch [System.Management.Automation.ItemNotFoundException] {
    Write-Warning '指定项目不存在'
}
catch {
    Write-Error "其他读取错误：$($_.Exception.Message)"
}
```

具体异常应放在通用 `catch` 之前。异常类型可能因命令和操作阶段而不同，可通过错误记录检查：

```powershell
$Error[0].Exception.GetType()
```

只有确实需要不同处理逻辑时才细分异常类型。

## 11.7 抛出清晰的错误

使用 `throw`：

```powershell
function Test-Config {
    param($Config)

    if (-not $Config.ContainsKey('OutputPath')) {
        throw '配置缺少 OutputPath'
    }

    if ([string]::IsNullOrWhiteSpace($Config.OutputPath)) {
        throw 'OutputPath 不能为空'
    }

    $true
}
```

错误消息应说明：

- 哪个条件不满足。
- 哪个输入导致问题。
- 调用者可以如何修正。

`Write-Error` 默认产生非终止错误：

```powershell
Write-Error '无法处理该项目'
```

需要立即停止当前流程时使用 `throw`，或设置合适的 `ErrorAction`。

## 11.8 清理资源

`finally` 适合释放已经打开的资源：

```powershell
$stream = $null

try {
    $stream = [System.IO.File]::OpenRead('./data.txt')
    # 使用 $stream
}
finally {
    if ($null -ne $stream) {
        $stream.Dispose()
    }
}
```

清理代码应检查资源是否真正创建。网络会话、数据库连接和临时文件也需要相应的清理策略。

## 11.9 使用 VS Code 调试

VS Code PowerShell 扩展支持：

- 设置断点。
- 继续、单步跳过、单步进入和单步跳出。
- 查看变量。
- 查看调用堆栈。
- 使用调试控制台计算表达式。

调试流程：

1. 打开脚本并确认扩展使用的 PowerShell 版本。
2. 在可能出错的行设置断点。
3. 按 `F5` 启动调试。
4. 观察变量值和类型。
5. 单步执行，找到实际行为与预期不同的位置。
6. 修改后重复验证。

也可以设置条件断点，只在特定变量值或计数条件下暂停，适合排查长循环。

## 11.10 使用严格模式和断点命令

严格模式可以发现部分未初始化变量等问题：

```powershell
Set-StrictMode -Version Latest
```

它可能暴露旧脚本依赖的宽松行为，因此应在测试环境中使用，并修复具体问题。

命令行断点：

```powershell
Set-PSBreakpoint -Script './script.ps1' -Line 20
```

查看和移除：

```powershell
Get-PSBreakpoint
Get-PSBreakpoint | Remove-PSBreakpoint
```

日常脚本开发优先使用 VS Code 图形调试，命令行断点适合无图形界面或自动化排错场景。

## 11.11 常见问题

### 为什么 `try` 没有捕获 `Get-Content` 的错误？

该错误可能默认是非终止错误。为命令添加 `-ErrorAction Stop`。

### 为什么 `$?` 显示成功，但任务其实失败？

在检查之前可能又执行了其他命令，或者外部程序返回了非零退出码。立即保存 `$?`，并检查 `$LASTEXITCODE`。

### 捕获后应该继续还是停止？

取决于任务是否仍能满足结果要求。缺少可选数据可以降级，关键配置失败通常应停止。不要无差别继续。

### 是否应该捕获所有异常再输出一条消息？

可以统一记录顶层错误，但底层函数应保留足够上下文。只输出“发生错误”会降低可诊断性。

### 调试打印和断点如何选择？

简单问题可以添加 `Write-Verbose`，复杂状态变化使用断点更容易观察。完成后保留有价值的日志，删除临时打印。

## 11.12 随堂练习

1. 使用 `Get-Content` 读取不存在的文件，观察默认错误行为。
2. 添加 `-ErrorAction Stop` 并用 `catch` 捕获。
3. 在 `finally` 中输出清理信息，分别测试成功和失败路径。
4. 编写配置验证函数，对缺少键和空路径抛出不同错误。
5. 运行一个外部命令并检查 `$LASTEXITCODE`。
6. 在 VS Code 中为循环设置条件断点。
7. 使用 `Set-StrictMode -Version Latest` 检查自己的练习脚本。

## 本章小结

- 非终止错误与终止错误具有不同控制流行为。
- `$Error` 保存历史，`$?` 表示最近状态，`$LASTEXITCODE` 表示外部程序退出码。
- `try`、`catch`、`finally` 用于处理终止错误和清理资源。
- `ErrorAction Stop` 可将 Cmdlet 非终止错误转换为可捕获错误。
- 错误消息应包含操作和上下文，敏感信息不能写入日志。
- VS Code 断点和变量观察比盲目添加打印更适合复杂调试。
