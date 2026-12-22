# 第 8 章　脚本块与基础文本处理

脚本块是一段可以保存、传递和重复调用的 PowerShell 代码。文本处理则用于解析命令输出、清理用户输入和提取所需信息。两者都是后续函数与数据处理的重要基础。

## 学习目标

- 创建并调用脚本块。
- 向脚本块传递参数。
- 在 `ForEach-Object` 等命令中使用脚本块。
- 使用字符串方法和运算符处理文本。
- 使用基础正则表达式匹配和提取信息。

## 8.1 创建脚本块

使用花括号定义脚本块：

```powershell
$greeting = {
    'Hello PowerShell'
}
```

定义时，脚本块中的代码不会立即执行。使用调用运算符 `&` 执行：

```powershell
& $greeting
```

查看类型：

```powershell
$greeting.GetType()
```

脚本块的类型是 `ScriptBlock`。它可以作为参数传给接受脚本块的命令。

## 8.2 脚本块参数

使用 `param` 定义参数：

```powershell
$formatName = {
    param($Name)

    "Hello $Name"
}

& $formatName -Name 'Alice'
```

多个参数：

```powershell
$add = {
    param(
        $Left,
        $Right
    )

    $Left + $Right
}

& $add -Left 10 -Right 20
```

也可以按位置传递：

```powershell
& $add 10 20
```

脚本块和函数中的参数设计很相似。需要参数验证、管道输入和帮助文档时，通常应进一步封装为函数。

## 8.3 在管道命令中使用脚本块

```powershell
1..5 | ForEach-Object {
    $_ * 2
}
```

筛选脚本块：

```powershell
Get-ChildItem -File | Where-Object {
    $_.Length -gt 1KB -and $_.Extension -eq '.ps1'
}
```

创建计算属性：

```powershell
Get-ChildItem -File |
    Select-Object Name, @{
        Name       = 'SizeKB'
        Expression = { [math]::Round($_.Length / 1KB, 2) }
    }
```

计算属性使用哈希表定义：

- `Name`：新属性名称。
- `Expression`：计算属性值的脚本块。

这样可以在保留结构化对象的同时，生成更适合报表的数据。

## 8.4 延迟执行与作用域预览

把代码放入脚本块，意味着代码在调用时才运行：

```powershell
$script = {
    Get-Date
}

Start-Sleep -Seconds 1
& $script
```

脚本块中的变量解析与定义位置、调用位置和作用域有关：

```powershell
$name = 'Outer'

$showName = {
    $name
}

& $showName
```

在函数、模块和远程处理等场景中，作用域规则会变得更复杂。不要在可复用代码中过度依赖外部变量，优先通过参数显式传入数据。

## 8.5 字符串常用操作

### 拼接与格式化

```powershell
$name = 'report'
$extension = '.csv'

"$name$extension"
```

使用格式化运算符：

```powershell
'{0}-{1:yyyyMMdd}.csv' -f 'report', (Get-Date)
```

`{0}` 和 `{1}` 是位置占位符，日期部分使用格式说明。

### 大小写转换

```powershell
$text = 'PowerShell'
$text.ToUpper()
$text.ToLower()
```

用于文件扩展名比较时，也可以直接使用默认不区分大小写的 `-eq`。

### 去除首尾空白

```powershell
$text = '  PowerShell  '
$text.Trim()
$text.TrimStart()
$text.TrimEnd()
```

`Trim` 不会删除字符串中间的空白。

### 查找与替换

```powershell
$text = 'logs/app.log'
$text.Contains('app')
$text.StartsWith('logs')
$text.EndsWith('.log')
$text.Replace('app', 'system')
```

`Replace` 是字符串字面替换；`-replace` 运算符使用正则表达式：

```powershell
'report-2026.txt' -replace '\d{4}', 'YYYY'
```

### 拆分与连接

```powershell
$parts = 'one,two,three' -split ','
$parts[0]
```

连接数组：

```powershell
$parts -join ';'
```

`-split` 默认使用正则表达式。分隔符包含正则特殊字符时，可以使用字符串方法或进行转义。

### 截取字符串

```powershell
$text = 'PowerShell'
$text.Substring(0, 5)
```

索引从 0 开始，第二个参数是长度。截取前应检查字符串长度，避免越界错误。

## 8.6 正则表达式基础

正则表达式用于描述文本模式。

常用规则：

| 表达式 | 含义 |
| --- | --- |
| `.` | 除换行外的任意字符 |
| `\d` | 数字 |
| `\w` | 单词字符 |
| `\s` | 空白字符 |
| `^` | 字符串开头 |
| `$` | 字符串结尾 |
| `*` | 前一项零次或多次 |
| `+` | 前一项一次或多次 |
| `?` | 前一项零次或一次 |
| `{4}` | 前一项恰好四次 |
| `[0-9]` | 指定字符范围 |

测试是否匹配：

```powershell
'Server01' -match '^Server\d{2}$'
'Server1' -match '^Server\d{2}$'
```

匹配成功后，自动变量 `$Matches` 保存匹配信息：

```powershell
if ('Server01' -match '^Server(?<Number>\d{2})$') {
    $Matches.Number
}
```

`(?<Number>...)` 是命名捕获组，可以通过 `$Matches.Number` 读取。

## 8.7 提取和替换文本

从版本文本中提取数字：

```powershell
$text = 'PowerShell 7.5.1'

if ($text -match '\d+\.\d+\.\d+') {
    $Matches[0]
}
```

替换日期：

```powershell
'report-2026-12-22.csv' -replace '\d{4}-\d{2}-\d{2}', 'DATE'
```

使用 `Select-String` 在文件中搜索：

```powershell
Select-String -Path './script.ps1' -Pattern 'Get-Process'
```

默认情况下，`Select-String` 的模式使用正则表达式。进行字面搜索时：

```powershell
Select-String -Path './script.ps1' -Pattern '$HOME' -SimpleMatch
```

处理大量文本时，先确认编码和匹配规则，再编写替换命令。

## 8.8 安全处理文本

正则表达式适合结构相对明确的文本，但不适合凭感觉解析所有复杂格式：

- CSV 使用 `Import-Csv`。
- JSON 使用 `ConvertFrom-Json`。
- XML 使用 XML 类型和命令。
- 文件路径使用路径相关命令和 .NET 路径 API。

不要通过拼接未经验证的外部文本来构造高风险命令。用户输入应进行格式、长度、范围和允许值验证。

## 8.9 常见问题

### 脚本块定义后为什么没有执行？

花括号只创建脚本块，需要使用 `&` 调用，或把它交给会执行该脚本块的命令。

### `Replace` 和 `-replace` 有什么区别？

字符串方法 `Replace` 使用字面文本，`-replace` 使用正则表达式。替换特殊字符前应确认使用的是哪一种。

### 为什么正则表达式匹配范围过大？

`.*` 等模式可能匹配过多内容。应尽量使用更具体的字符范围、边界和数量限制，并测试异常输入。

### `$Matches` 为什么保留了旧结果？

新的成功匹配会更新它，但复杂脚本中不应长期依赖这个全局状态。匹配后立即读取所需内容。

### 什么时候不该使用正则表达式？

数据已有可靠的 CSV、JSON 或 XML 解析器时，应优先使用解析器。正则表达式适合文本模式，不是通用结构化数据解析器。

## 8.10 随堂练习

1. 创建接收姓名的脚本块，并返回欢迎信息。
2. 创建接收两个数字的脚本块，返回相乘结果。
3. 使用计算属性将文件大小转换为 MB，并保留两位小数。
4. 将 `server01,server02,server03` 拆分为数组，再用分号连接。
5. 编写正则表达式匹配 `Server01` 到 `Server99` 形式的名称。
6. 从 `backup-2026-12-22.zip` 中提取日期。
7. 使用 `Select-String` 在自己的脚本中搜索 `Get-ChildItem`。

## 本章小结

- 脚本块保存可重复调用的代码，使用 `&` 执行。
- `param` 可以为脚本块定义参数。
- `Where-Object`、`ForEach-Object` 和计算属性广泛使用脚本块。
- 字符串方法适合字面操作，`-replace` 和 `-split` 使用正则表达式。
- 正则表达式可以匹配、提取和替换文本模式。
- 结构化数据应优先使用对应解析器。
