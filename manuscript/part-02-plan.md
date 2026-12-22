# 第二篇写作指南：PowerShell 语言核心

本篇帮助读者建立编写脚本所需的语言基础：处理对象和管道、使用变量与运算符、组织数据结构、控制执行流程，并完成基础文本处理。

每章统一采用“学习目标—正文与示例—常见问题—随堂练习—本章小结”的结构。示例应突出对象类型和数据变化，避免只展示终端文本。

## 第 4 章　理解对象与管道

### 学习目标

- 识别对象、属性、方法和对象类型。
- 使用管道连接多个命令。
- 筛选、选择、排序、分组和统计对象。
- 区分格式化输出与结构化数据导出。
- 理解按值和按属性名进行管道绑定。

### 核心示例

```powershell
Get-ChildItem -Path $HOME -File |
    Where-Object Length -GT 1MB |
    Sort-Object Length -Descending |
    Select-Object -First 10 Name, Length
```

使用 `Group-Object Extension` 统计文件类别，使用 `Measure-Object Length -Sum` 计算总大小，并比较 `Format-Table` 与 `Export-Csv` 的用途。

### 练习重点

- 使用 `Get-Member` 发现可用属性。
- 逐步添加管道命令并观察结果。
- 导出文件和进程报表。
- 根据帮助判断参数是否接受管道输入。

## 第 5 章　变量、数据类型与运算符

### 学习目标

- 创建、读取和修改变量。
- 使用字符串、数字、布尔值、日期和空值。
- 进行常见类型转换和比较。
- 使用算术、比较与逻辑运算符。
- 使用字符串插值、转义和多行字符串。

### 核心示例

```powershell
$name = 'Alice'
$count = 3
"欢迎 $name，已完成 $count 项练习"

[ValidateRange(1, 100)]
[int]$score = 85
$score -ge 60 -and $score -lt 90
```

比较单引号与双引号、`$null` 与空字符串、字符串数字与整数，并演示 `$()` 子表达式。

### 练习重点

- 生成包含变量和对象属性的文本。
- 将输入转换为数字后进行计算。
- 组合范围和集合包含判断。
- 检查隐式类型转换带来的差异。

## 第 6 章　数组、哈希表与自定义对象

### 学习目标

- 创建、访问和筛选数组。
- 使用哈希表保存配置和键值数据。
- 创建结构化自定义对象。
- 读取和修改嵌套数据。
- 根据任务选择合适的数据结构。

### 核心示例

```powershell
$config = [ordered]@{
    SourcePath = './input'
    Retries    = 3
    Enabled    = $true
}

$result = [PSCustomObject]@{
    Name    = 'demo.ps1'
    SizeKB  = 2
    Success = $true
}
```

创建服务器对象数组，按启用状态筛选，并将文件信息转换为报表对象。

### 练习重点

- 遍历并筛选数组。
- 管理有序配置。
- 创建包含嵌套路径和任务信息的对象。
- 将结构化对象导出为 CSV 或 JSON。

## 第 7 章　条件判断与循环

### 学习目标

- 使用 `if` 和 `switch` 选择执行路径。
- 使用 `foreach`、`for`、`while` 和 `do`。
- 在管道中使用 `ForEach-Object`。
- 使用 `break`、`continue` 和 `return`。
- 避免无限循环和不必要的重复处理。

### 核心示例

```powershell
foreach ($file in $files) {
    if ($file.Length -eq 0) {
        continue
    }

    "$($file.Name): $($file.Length)"
}
```

使用 `switch` 按扩展名分类，使用 `ForEach-Object` 的 `begin`、`process`、`end` 汇总数据。

### 练习重点

- 按文件大小和类型执行不同分支。
- 编写具有明确结束条件的重试循环。
- 跳过不需要处理的项目。
- 比较多层嵌套与提前退出方案的可读性。

## 第 8 章　脚本块与基础文本处理

### 学习目标

- 创建、传递和调用脚本块。
- 向脚本块传递参数。
- 使用字符串方法和文本运算符。
- 使用基础正则表达式匹配和提取信息。
- 判断何时应改用结构化数据解析器。

### 核心示例

```powershell
$formatName = {
    param($Name)
    "Hello $Name"
}
& $formatName -Name 'Alice'

Get-ChildItem -File |
    Select-Object Name, @{
        Name = 'SizeMB'
        Expression = { [math]::Round($_.Length / 1MB, 2) }
    }
```

从 `backup-2026-12-22.zip` 中提取日期，并比较 `Replace` 与 `-replace`。

### 练习重点

- 编写带参数的脚本块。
- 创建计算属性。
- 拆分、连接和清理文本。
- 使用命名捕获组提取信息。

## 第二篇综合实践：生成目录分析报告

读者编写 `Get-DirectoryReport.ps1`，完成：

- 接收目录参数并收集文件。
- 按扩展名分类和统计。
- 计算文件数量、总大小和平均大小。
- 找出最大的五个文件。
- 将结果组织为自定义对象。
- 输出摘要以及 CSV 文件明细。

要求：

1. 使用变量、数组、哈希表和自定义对象。
2. 至少使用一种条件判断和一种循环。
3. 对无文件、空文件和不存在的路径给出明确结果。
4. 使用完整命令名和清晰变量名。
5. 将显示输出与结构化数据分开。

## 第二篇完成标准

读者能够独立回答：

- 如何发现对象的属性并选择合适的管道命令？
- 何时需要显式类型转换？
- 数组、哈希表和自定义对象分别适合什么数据？
- 如何选择 `foreach`、`for` 或 `ForEach-Object`？
- 如何保证循环能够结束？
- 文本模式和结构化数据分别应该如何处理？

完成这些目标后，进入第三篇，将命令组织为参数化、可复用、可维护的脚本和模块。
