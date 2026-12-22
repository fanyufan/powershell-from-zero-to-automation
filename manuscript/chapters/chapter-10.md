# 第 10 章　编写可复用函数

函数把一段逻辑封装为有名称、有参数、有输出的命令。良好的函数可以独立测试，也能通过管道与其他命令组合。

## 学习目标

- 创建和调用基础函数。
- 使用类型化参数和结构化输出。
- 编写支持管道的高级函数。
- 使用 `begin`、`process` 和 `end`。
- 使用 `ShouldProcess` 支持 `-WhatIf`。
- 设计职责清晰、易组合的函数。

## 10.1 创建基础函数

```powershell
function Get-Greeting {
    param(
        [string]$Name = 'PowerShell'
    )

    "Hello $Name"
}
```

调用：

```powershell
Get-Greeting
Get-Greeting -Name 'Alice'
```

函数名同样建议使用“动词—名词”格式。可用动词通过 `Get-Verb` 查询。

查看当前会话中的函数：

```powershell
Get-Command Get-Greeting
Get-Command -CommandType Function
```

## 10.2 输入与输出

下面的函数将字节转换为 MB：

```powershell
function ConvertTo-Megabyte {
    param(
        [Parameter(Mandatory)]
        [double]$Bytes
    )

    [math]::Round($Bytes / 1MB, 2)
}
```

```powershell
ConvertTo-Megabyte -Bytes 1048576
```

函数应输出数据，而不是把数据提前格式化为主机文本：

```powershell
function Get-FileReport {
    param(
        [Parameter(Mandatory)]
        [string]$Path
    )

    Get-ChildItem -LiteralPath $Path -File | ForEach-Object {
        [PSCustomObject]@{
            Name   = $_.Name
            SizeMB = [math]::Round($_.Length / 1MB, 2)
        }
    }
}
```

调用者可以自行决定显示或导出：

```powershell
Get-FileReport -Path $HOME | Sort-Object SizeMB -Descending
Get-FileReport -Path $HOME | Export-Csv './files.csv' -NoTypeInformation
```

## 10.3 编写高级函数

在函数中添加 `[CmdletBinding()]`：

```powershell
function Get-WordCount {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [string]$Text
    )

    $words = $Text -split '\s+' | Where-Object { $_ }

    [PSCustomObject]@{
        Text  = $Text
        Count = @($words).Count
    }
}
```

高级函数自动支持通用参数：

```powershell
Get-WordCount -Text 'PowerShell automation' -Verbose
```

`-Verbose` 是否显示额外信息，还取决于函数是否调用 `Write-Verbose`。

## 10.4 支持管道输入

使用 `ValueFromPipeline`：

```powershell
function ConvertTo-Megabyte {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory, ValueFromPipeline)]
        [double]$Bytes
    )

    process {
        [math]::Round($Bytes / 1MB, 2)
    }
}
```

现在可以逐项处理管道输入：

```powershell
1024, 1048576, 1073741824 |
    ConvertTo-Megabyte
```

`process` 对每个输入对象执行一次。没有 `process` 块的高级函数通常不能按预期逐项处理所有管道输入。

## 10.5 `begin`、`process` 与 `end`

下面的函数统计输入数字：

```powershell
function Measure-Number {
    [CmdletBinding()]
    param(
        [Parameter(ValueFromPipeline)]
        [double]$Number
    )

    begin {
        $count = 0
        $sum = 0
    }

    process {
        $count++
        $sum += $Number
    }

    end {
        [PSCustomObject]@{
            Count   = $count
            Sum     = $sum
            Average = if ($count -gt 0) { $sum / $count } else { $null }
        }
    }
}
```

```powershell
1..10 | Measure-Number
```

三个阶段分别用于初始化、逐项处理和汇总。文件处理、网络请求和批量任务都可以采用这种模式。

## 10.6 按属性名接收管道输入

```powershell
function Get-NameLength {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory, ValueFromPipelineByPropertyName)]
        [string]$Name
    )

    process {
        [PSCustomObject]@{
            Name   = $Name
            Length = $Name.Length
        }
    }
}
```

包含 `Name` 属性的对象可以绑定到该参数：

```powershell
Get-ChildItem -File |
    Get-NameLength
```

实际设计函数时，应检查参数类型是否与上游属性匹配，并通过 `Get-Help` 和简单数据验证绑定行为。

## 10.7 使用 `Write-Verbose` 添加详细信息

```powershell
function Get-FileReport {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [string]$Path
    )

    Write-Verbose "正在读取：$Path"

    Get-ChildItem -LiteralPath $Path -File
}
```

默认运行时通常不显示详细消息：

```powershell
Get-FileReport -Path $HOME
```

启用：

```powershell
Get-FileReport -Path $HOME -Verbose
```

详细日志与业务输出分离后，日志不会污染函数返回的对象。

## 10.8 使用 `ShouldProcess` 支持模拟执行

会修改系统状态的函数应支持 `-WhatIf`：

```powershell
function Remove-DataFile {
    [CmdletBinding(SupportsShouldProcess)]
    param(
        [Parameter(Mandatory)]
        [ValidateNotNullOrEmpty()]
        [string]$LiteralPath
    )

    process {
        if ($PSCmdlet.ShouldProcess($LiteralPath, '删除文件')) {
            Remove-Item -LiteralPath $LiteralPath
        }
    }
}
```

模拟执行：

```powershell
Remove-DataFile -LiteralPath './old-data.tmp' -WhatIf
```

`ShouldProcess` 返回是否应真正执行操作。`SupportsShouldProcess` 还提供 `-Confirm` 支持。

涉及删除、停止、覆盖和远程修改的函数，应把操作目标写入 `ShouldProcess`，让模拟输出清楚说明影响对象。

## 10.9 设计单一职责函数

一个函数最好围绕一个明确任务：

```text
Get-Config          读取配置
Test-Config         验证配置
Get-BackupFile      查找备份文件
Invoke-Backup       执行备份
Write-BackupLog     记录结果
```

函数过大的常见信号：

- 同时读取配置、请求网络、修改文件和生成报表。
- 参数集过多且互相影响。
- 需要大量注释才能解释执行路径。
- 无法在不访问真实系统的情况下测试核心逻辑。

拆分时，应让每个函数具有清晰输入和输出。函数并非越短越好，关键是职责和抽象层次一致。

## 10.10 避免意外输出

```powershell
function Get-Value {
    $list = [System.Collections.Generic.List[int]]::new()
    $list.Add(1)
    42
}
```

当前示例中 `List<T>.Add` 返回 `void`，但其他 .NET 方法可能返回状态值或新对象。若不把它们作为业务结果，应捕获或丢弃：

```powershell
$null = Some-Operation
```

也可以重定向到空值：

```powershell
Some-Operation > $null
```

不要机械地丢弃所有输出，否则可能隐藏重要结果。应明确每条命令为什么产生输出。

## 10.11 常见问题

### 函数为什么只处理最后一个管道对象？

高级函数需要 `process` 块才能逐项处理输入。检查参数是否标记 `ValueFromPipeline`，以及逻辑是否位于 `process` 中。

### `Write-Host` 和对象输出如何选择？

`Write-Host` 用于给人看的提示，对象输出用于数据。需要排序、筛选和导出时，应输出对象。

### 什么时候使用 `return`？

需要提前结束函数时很有用。普通末尾输出可以省略 `return`。注意 `return` 不会自动清除之前已经进入输出流的数据。

### 所有函数都需要 `SupportsShouldProcess` 吗？

只读函数通常不需要。会创建、修改、删除或停止资源的函数应考虑支持。

### 函数名可以自定义动词吗？

技术上可以，但导入模块时可能产生未批准动词警告。优先使用 `Get-Verb` 中的约定动词。

## 10.12 随堂练习

1. 编写 `ConvertTo-Gigabyte`，接收字节数并返回 GB。
2. 让它支持多个管道输入。
3. 编写返回文件名称、大小和修改时间的函数。
4. 使用 `begin`、`process`、`end` 汇总文件数量和大小。
5. 为文件处理函数添加 `Write-Verbose`。
6. 编写只在测试目录中创建文件的函数，并支持 `-WhatIf`。
7. 检查函数输出是否可以继续排序和导出。

## 本章小结

- 函数使用“动词—名词”命名，并通过参数接收输入。
- 结构化对象输出让函数可以继续参与管道处理。
- 高级函数通过 `[CmdletBinding()]` 获得通用参数能力。
- `begin`、`process`、`end` 分别处理初始化、逐项输入和汇总。
- `Write-Verbose` 提供可开关的详细消息。
- `ShouldProcess` 为修改操作提供 `-WhatIf` 和 `-Confirm`。
- 单一职责和明确输出是函数可复用、可测试的基础。
