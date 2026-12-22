# 第 4 章　理解对象与管道

对象和管道是 PowerShell 的核心。掌握它们之后，你就可以把多个简单命令组合成数据处理流程，而不必先解析屏幕上的文本。

## 学习目标

- 识别对象、属性、方法和对象类型。
- 使用管道连接多个命令。
- 筛选、选择、排序、分组和统计对象。
- 区分格式化显示与导出数据。
- 理解按值和按属性名进行管道绑定的基本概念。

## 4.1 一切皆对象

运行：

```powershell
Get-Date
```

终端会显示日期文本，但命令实际返回 `System.DateTime` 对象。查看类型：

```powershell
Get-Date | Get-Member
```

将对象保存到变量后，可以读取属性：

```powershell
$date = Get-Date
$date.Year
$date.Month
$date.DayOfWeek
```

属性描述对象的信息，方法描述对象可以执行的操作。例如：

```powershell
$date.ToString('yyyy-MM-dd')
$date.AddDays(7)
```

`ToString` 将日期转换为指定格式的字符串，`AddDays` 返回增加指定天数后的新日期。调用方法时通常需要括号。

文件、目录、进程和服务也都可表示为对象：

```powershell
Get-Item $PROFILE | Get-Member
Get-Process | Get-Member
```

同一类型的对象通常具有相同的主要成员，但每个对象的属性值不同。

## 4.2 管道如何传递对象

管道符 `|` 将左侧命令的输出作为右侧命令的输入：

```powershell
Get-Process | Sort-Object Id
```

这条命令不是让 `Sort-Object` 分析一段表格文本，而是把进程对象交给它排序。

管道可以拆成多行：

```powershell
Get-ChildItem -Path $HOME -File |
    Sort-Object Length -Descending |
    Select-Object -First 10
```

处理流程是：

```text
获取文件 → 按大小降序排列 → 选择前十个
```

并非所有命令都必须配合管道。先单独运行左侧命令，确认它返回预期结果，再逐步添加后续命令，是排查管道问题的好方法。

## 4.3 使用 `Where-Object` 筛选对象

`Where-Object` 保留满足条件的对象。

找出扩展名为 `.ps1` 的文件：

```powershell
Get-ChildItem -Path $HOME -File |
    Where-Object Extension -EQ '.ps1'
```

这是简化语法：

```text
Where-Object 属性名 比较运算符 比较值
```

找出大于 1 MB 的文件：

```powershell
Get-ChildItem -Path $HOME -File |
    Where-Object Length -GT 1MB
```

也可以使用脚本块：

```powershell
Get-ChildItem -Path $HOME -File |
    Where-Object { $_.Length -gt 1MB }
```

`$_` 和 `$PSItem` 都表示当前管道对象。以下写法等价：

```powershell
Where-Object { $PSItem.Length -gt 1MB }
```

脚本块适合表达复合条件：

```powershell
Get-ChildItem -Path $HOME -File |
    Where-Object {
        $_.Extension -eq '.ps1' -and $_.Length -gt 1KB
    }
```

`-and` 表示两个条件都成立。比较运算符将在第 5 章详细介绍。

## 4.4 使用 `Select-Object` 选择对象和属性

只显示指定属性：

```powershell
Get-Process |
    Select-Object Name, Id, CPU
```

选择前五个对象：

```powershell
Get-Process |
    Select-Object -First 5
```

选择最后五个：

```powershell
Get-Process |
    Select-Object -Last 5
```

跳过前五个，再选择五个：

```powershell
Get-Process |
    Sort-Object Name |
    Select-Object -Skip 5 -First 5
```

选择属性与选择数量可以组合：

```powershell
Get-ChildItem -File |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 5 Name, LastWriteTime
```

`Select-Object` 选择属性后，后续命令看到的是选择后的对象。需要原始对象的全部成员时，应先保存原始结果，或在使用 `Select-Object` 之前调用 `Get-Member`。

## 4.5 使用 `Sort-Object` 排序

按名称排序：

```powershell
Get-Process | Sort-Object Name
```

按累计处理器时间降序排列：

```powershell
Get-Process | Sort-Object CPU -Descending
```

按多个属性排序：

```powershell
Get-ChildItem |
    Sort-Object Extension, Name
```

先按扩展名排序，扩展名相同时再按名称排序。

文件没有 `Length` 属性值、进程信息受到权限限制时，排序结果中可能出现空值。应结合原始数据判断结果是否合理。

## 4.6 使用 `Group-Object` 分组

按扩展名对文件分组：

```powershell
Get-ChildItem -Path $HOME -File |
    Group-Object Extension
```

结果通常包含：

- `Name`：分组值。
- `Count`：组内对象数量。
- `Group`：组内原始对象。

查看每个组中的文件：

```powershell
$groups = Get-ChildItem -Path $HOME -File |
    Group-Object Extension

$groups | Select-Object -First 1 |
    Select-Object -ExpandProperty Group
```

`-ExpandProperty` 展开指定属性。例如，只取得名称字符串而不是带有 `Name` 属性的对象：

```powershell
Get-Process |
    Select-Object -ExpandProperty Name -Unique
```

## 4.7 使用 `Measure-Object` 统计

统计文件数量：

```powershell
Get-ChildItem -Path $HOME -File |
    Measure-Object
```

计算文件大小总和、平均值、最大值和最小值：

```powershell
Get-ChildItem -Path $HOME -File |
    Measure-Object -Property Length -Sum -Average -Maximum -Minimum
```

保存统计结果：

```powershell
$measurement = Get-ChildItem -Path $HOME -File |
    Measure-Object -Property Length -Sum

$measurement.Count
$measurement.Sum
```

`Measure-Object` 返回统计对象。若没有匹配文件，总和等属性可能为空，应在脚本中检查 `Count`。

统计文本行、单词和字符：

```powershell
Get-Content $PROFILE |
    Measure-Object -Line -Word -Character
```

如果 Profile 不存在，这条命令会报错。实际使用时可先通过 `Test-Path` 检查。

## 4.8 格式化输出与导出数据

`Format-Table` 和 `Format-List` 用于控制终端显示：

```powershell
Get-Process |
    Select-Object Name, Id, CPU |
    Format-Table -AutoSize
```

```powershell
Get-Process |
    Select-Object -First 1 |
    Format-List *
```

格式化命令输出的是格式化指令对象，主要供显示系统使用。需要继续处理数据时，应先完成筛选、选择和排序，最后才格式化。

推荐顺序：

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 5 Name, Id, CPU |
    Format-Table -AutoSize
```

导出 CSV 则使用：

```powershell
Get-Process |
    Select-Object Name, Id, CPU |
    Export-Csv -Path './processes.csv' -NoTypeInformation
```

导出命令面向数据交换，格式化命令面向阅读。第 14 章会详细介绍 CSV、JSON 和文本编码。

## 4.9 管道绑定基础

命令能够通过管道接收对象，是因为 PowerShell 会将输入绑定到合适的参数。常见方式有两种：

- **ByValue**：按整个对象的值和类型绑定。
- **ByPropertyName**：按输入对象的属性名绑定。

查看参数是否接受管道输入：

```powershell
Get-Help Get-Process -Parameter Name
Get-Help Get-Process -Parameter InputObject
```

帮助中会显示“是否接受管道输入”以及绑定方式。

例如，进程对象可以通过 `InputObject` 按值传给相关命令。包含 `Name` 属性的对象，也可能通过属性名绑定到 `-Name` 参数。

如果管道没有得到预期结果，应检查：

1. 左侧实际输出什么类型：`左侧命令 | Get-Member`。
2. 右侧哪个参数接受管道输入：`Get-Help 命令 -Parameter 参数名`。
3. 参数要求的类型是否匹配。
4. 输入对象是否具有所需属性。

详细的绑定规则可在 `about_Parameters` 和 `about_Pipelines` 中查阅。

## 4.10 常见问题

### 为什么屏幕上看到的属性比 `Get-Member` 少？

PowerShell 使用默认显示规则选择部分属性。使用 `Select-Object *` 或 `Format-List *` 可以查看更多属性。

### 为什么 `Where-Object` 没有返回结果？

先检查原始命令是否有输出，再检查属性名和比较值。空集合、大小写、数据类型和空值都可能影响条件。

### `$_` 可以在任何地方使用吗？

不能。它主要在处理当前管道对象的脚本块中有意义，例如 `Where-Object` 和 `ForEach-Object`。

### 为什么格式化后不能再正常导出？

`Format-Table` 等命令产生的是显示格式对象。将格式化放在管道末端，或在导出时不要使用格式化命令。

### 管道中的命令会同时处理全部数据吗？

许多命令逐项处理流式数据，但排序和分组等命令需要先收集足够的信息。处理大文件时，应考虑内存和性能差异。

## 4.11 随堂练习

1. 获取当前目录中的文件，只显示名称、扩展名和大小。
2. 找出当前目录中大于 100 KB 的文件。
3. 按修改时间显示最近修改的五个文件。
4. 按扩展名分组，显示每组的文件数量。
5. 计算当前目录文件的总大小。
6. 将进程名称、ID 和累计处理器时间导出为 CSV。
7. 使用 `Get-Help` 找出一个接受管道输入的参数，并说明绑定方式。

## 本章小结

- 对象具有类型、属性和方法。
- 管道传递对象，供后续命令继续处理。
- `Where-Object` 筛选，`Select-Object` 选择，`Sort-Object` 排序。
- `Group-Object` 分组，`Measure-Object` 统计。
- 格式化用于阅读，导出用于保存和交换数据。
- 排查管道问题时，应检查输入对象类型和参数的管道绑定规则。
