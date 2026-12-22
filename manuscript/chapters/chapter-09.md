# 第 9 章　从命令到脚本

把命令保存为 `.ps1` 文件，只是脚本化的第一步。可复用脚本还需要清晰的参数、可靠的路径处理、明确的输出和合理的错误行为。

## 学习目标

- 创建并调用 PowerShell 脚本。
- 为脚本定义类型化参数和默认值。
- 使用参数验证、必选参数和参数集。
- 理解脚本输出、退出码和变量作用域。
- 区分普通调用与点源引用。

## 9.1 创建和运行脚本

创建 `Get-SystemSummary.ps1`：

```powershell
[CmdletBinding()]
param()

$computerName = [Environment]::MachineName

[PSCustomObject]@{
    ComputerName = $computerName
    DateTime     = Get-Date
    PSVersion    = $PSVersionTable.PSVersion.ToString()
}
```

运行：

```powershell
./Get-SystemSummary.ps1
```

脚本输出一个自定义对象，因此可以继续处理：

```powershell
./Get-SystemSummary.ps1 | Format-List
```

`[CmdletBinding()]` 让脚本成为高级脚本，提供 `-Verbose`、`-ErrorAction` 等通用参数。`param` 即使暂时没有参数，也为后续扩展保留清晰入口。

## 9.2 调用运算符与点源引用

使用 `&` 调用脚本：

```powershell
& './Get-SystemSummary.ps1'
```

路径包含空格时：

```powershell
& "$HOME/PowerShell Learning/Get-SystemSummary.ps1"
```

脚本默认在自己的作用域中运行，脚本内变量不会直接覆盖调用者的同名变量。

点源引用：

```powershell
. './Get-SystemSummary.ps1'
```

点源引用在当前作用域执行脚本，常用于加载函数和配置。它也会把脚本中的变量、函数和其他效果带入当前会话，因此不应把普通任务脚本随意点源加载。

## 9.3 定义脚本参数

下面的脚本接收目录路径：

```powershell
[CmdletBinding()]
param(
    [Parameter(Mandatory)]
    [string]$Path,

    [int]$Top = 5
)

$resolvedPath = Resolve-Path -Path $Path -ErrorAction Stop

Get-ChildItem -Path $resolvedPath -File |
    Sort-Object Length -Descending |
    Select-Object -First $Top Name, Length
```

保存为 `Get-LargestFile.ps1` 后运行：

```powershell
./Get-LargestFile.ps1 -Path $HOME -Top 3
```

`[Parameter(Mandatory)]` 表示参数必须由调用者提供。高级脚本在缺少必选参数时会提示输入，但自动化调用应避免依赖交互提示，直接传入完整参数。

## 9.4 参数类型与默认值

常见参数类型：

```powershell
param(
    [string]$Name,
    [int]$Count,
    [datetime]$StartTime,
    [switch]$Force,
    [string[]]$ComputerName
)
```

开关参数适合布尔行为：

```powershell
param(
    [switch]$IncludeSubdirectories
)

if ($IncludeSubdirectories) {
    Get-ChildItem -Recurse
}
else {
    Get-ChildItem
}
```

默认值只在调用者没有提供参数时生效：

```powershell
[int]$Top = 10
[switch]$Force
```

开关参数默认不启用。不要给 `[switch]` 设置容易误解的字符串默认值。

## 9.5 参数验证

### 限制允许值

```powershell
[ValidateSet('csv', 'json')]
[string]$Format = 'csv'
```

调用时只能使用允许的格式。`ValidateSet` 默认不区分大小写。

### 限制数字范围

```powershell
[ValidateRange(1, 100)]
[int]$Top = 10
```

### 检查字符串不能为空

```powershell
[ValidateNotNullOrEmpty()]
[string]$Path
```

### 使用多个验证属性

```powershell
[Parameter(Mandatory)]
[ValidateNotNullOrEmpty()]
[string]$ComputerName
```

验证属性可以尽早拒绝无效输入，但不能替代全部业务检查。例如，`ValidateNotNullOrEmpty` 不能证明路径存在，路径存在也不能证明当前用户有权限访问。

## 9.6 参数集

参数集用于表达互斥的调用方式。例如，一个脚本可以按名称或 ID 查询进程：

```powershell
[CmdletBinding(DefaultParameterSetName = 'ByName')]
param(
    [Parameter(ParameterSetName = 'ByName', Mandatory)]
    [string]$Name,

    [Parameter(ParameterSetName = 'ById', Mandatory)]
    [int]$Id
)

if ($PSCmdlet.ParameterSetName -eq 'ByName') {
    Get-Process -Name $Name -ErrorAction Stop
}
else {
    Get-Process -Id $Id -ErrorAction Stop
}
```

按名称调用：

```powershell
./Get-ProcessInfo.ps1 -Name pwsh
```

按 ID 调用：

```powershell
./Get-ProcessInfo.ps1 -Id $PID
```

`$PSCmdlet.ParameterSetName` 表示实际使用的参数集。参数集过多会提高使用难度，只有调用方式确实互斥时才需要引入。

## 9.7 处理路径和输入

脚本运行时的工作目录可能不同于脚本所在目录。相对路径通常相对于当前工作目录解析。

获取脚本目录：

```powershell
$PSScriptRoot
```

例如读取脚本旁边的配置文件：

```powershell
$configPath = Join-Path -Path $PSScriptRoot -ChildPath 'config.json'
```

`$PSScriptRoot` 在脚本文件中可用，在交互式命令中通常为空。

解析用户提供的目录：

```powershell
$resolvedPath = Resolve-Path -Path $Path -ErrorAction Stop
Get-ChildItem -LiteralPath $resolvedPath
```

`-LiteralPath` 按字面处理路径，不解释方括号等通配符。使用用户提供的真实路径时通常更合适；需要通配符搜索时再使用 `-Path`。

## 9.8 脚本输出与退出码

PowerShell 命令的输出会进入成功输出流：

```powershell
$result = Get-Date
$result
```

函数或脚本中，没有被赋值、重定向或捕获的命令输出也可能成为脚本输出：

```powershell
Get-Date
'处理完成'
```

这段代码会输出日期和字符串。若调用者只期待日期，额外字符串可能破坏结果类型。

需要屏幕提示时使用 `Write-Host`、详细日志使用 `Write-Verbose`，业务数据使用结构化对象输出。

外部程序的退出码保存在：

```powershell
$LASTEXITCODE
```

脚本可通过 `exit` 设置进程退出码：

```powershell
if (-not (Test-Path -LiteralPath $Path)) {
    Write-Error '路径不存在'
    exit 1
}

exit 0
```

在交互式会话中直接运行包含 `exit` 的脚本可能结束当前宿主。可复用脚本通常优先抛出明确错误，由外层自动化决定进程退出码。

## 9.9 理解变量作用域

常见作用域包括：

- 全局作用域：整个 PowerShell 会话。
- 脚本作用域：脚本文件或模块内部。
- 本地作用域：当前函数、脚本块或脚本。

示例：

```powershell
$value = 'Outside'

function Show-Value {
    $value = 'Inside'
    $value
}

Show-Value
$value
```

函数内赋值默认创建局部变量，不会修改外部变量。

可以使用作用域修饰符：

```powershell
$global:Name = 'Global'
$script:Name = 'Script'
```

显式修改全局或脚本变量会增加耦合，应优先通过参数输入、对象输出传递数据。

## 9.10 执行策略回顾

Windows 上可查看：

```powershell
Get-ExecutionPolicy -List
```

执行策略控制脚本加载条件，不是完整的安全边界。运行脚本前仍应检查来源、内容和权限。

常见作用域包括 `Process`、`CurrentUser` 和 `LocalMachine`。组策略设置可能优先于手动设置。排错时应保留完整错误信息，不要直接复制来源不明的 `Set-ExecutionPolicy` 命令。

## 9.11 常见问题

### 为什么双击脚本没有按预期运行？

文件关联可能使用编辑器打开脚本，也可能启动新窗口后立即关闭。学习和排错时建议在 PowerShell 终端中运行并观察输出。

### 为什么脚本找不到同目录的配置文件？

相对路径通常相对于当前工作目录。脚本附带文件可基于 `$PSScriptRoot` 构造路径。

### 为什么脚本返回了多余数据？

检查未赋值的方法调用、命令输出和调试语句。业务结果应明确输出，其余信息使用合适的消息流。

### 必选参数为什么让定时任务停住？

缺少参数时可能出现交互提示。自动化调用应传入所有必选参数，并在非交互环境中测试。

### 什么时候使用参数集？

同一脚本存在互斥输入方式时使用。参数只是简单的可选项组合时，不必为每种组合建立参数集。

## 9.12 随堂练习

1. 将第 3 章的系统信息探索卡改为高级脚本。
2. 为文件查询脚本添加 `-Path` 和 `-Top` 参数。
3. 使用 `ValidateRange` 将 `-Top` 限制为 1 到 50。
4. 添加 `-Format` 参数，只允许 `csv` 和 `json`。
5. 使用 `$PSScriptRoot` 读取脚本同目录的配置文件。
6. 创建一个按名称或 ID 查询进程的参数集脚本。
7. 检查脚本是否产生预期之外的输出。

## 本章小结

- 高级脚本使用 `[CmdletBinding()]` 和 `param` 定义调用接口。
- 参数类型、默认值和验证属性能尽早发现无效输入。
- 参数集用于互斥的调用方式。
- 脚本附带文件应基于 `$PSScriptRoot` 定位。
- 输出流用于业务数据，消息流用于日志和提示。
- 普通调用与点源引用具有不同作用域效果。
