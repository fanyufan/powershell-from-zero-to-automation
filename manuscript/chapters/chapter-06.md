# 第 6 章　数组、哈希表与自定义对象

单个变量只能表达一项数据。实际自动化任务经常需要处理文件列表、配置项和结构化结果，这时需要使用数组、哈希表和自定义对象。

## 学习目标

- 创建、访问和遍历数组。
- 使用哈希表保存键值数据。
- 创建 `[PSCustomObject]` 结构化结果。
- 读取和修改嵌套数据。
- 根据任务选择合适的数据结构。

## 6.1 创建数组

使用逗号创建数组：

```powershell
$names = 'Alice', 'Bob', 'Carol'
```

使用数组子表达式：

```powershell
$files = @(Get-ChildItem -File)
```

`@()` 确保结果被收集为数组，即使命令只返回零个或一个对象：

```powershell
$empty = @()
$empty.Count
```

创建连续整数：

```powershell
$numbers = 1..5
```

数组可以保存不同类型的对象，但实际脚本中通常让同一数组保存同类数据，以便统一处理。

## 6.2 访问数组元素

索引从 0 开始：

```powershell
$names = 'Alice', 'Bob', 'Carol'
$names[0]
$names[1]
```

`-1` 表示最后一个元素：

```powershell
$names[-1]
```

获取元素数量：

```powershell
$names.Count
```

一次访问多个索引：

```powershell
$names[0, 2]
```

访问不存在的索引通常不会得到有意义的值。遍历前可检查 `Count`，处理可能为空的命令结果时可使用 `@()`。

## 6.3 遍历与筛选数组

使用 `foreach`：

```powershell
foreach ($name in $names) {
    "Hello $name"
}
```

使用管道：

```powershell
$names | ForEach-Object {
    "Hello $_"
}
```

筛选元素：

```powershell
$numbers = 1..10
$numbers | Where-Object { $_ % 2 -eq 0 }
```

PowerShell 的比较运算符作用于集合时也能执行筛选：

```powershell
$names -eq 'Bob'
$names -ne 'Bob'
```

第二种写法返回所有不等于 `Bob` 的元素，而不是一个简单的布尔值。这是集合比较的重要特点。

## 6.4 添加和移除数组元素

使用 `+=` 添加元素：

```powershell
$list = 'a', 'b'
$list += 'c'
```

固定大小数组的 `+=` 实际上会创建更大的新数组并复制原内容。少量数据很方便，大量循环追加时可能较低效。

需要频繁添加时，可以使用泛型列表：

```powershell
$list = [System.Collections.Generic.List[string]]::new()
$list.Add('a')
$list.Add('b')
```

`List<T>.Add` 在 PowerShell 7 中不会把内部返回值作为普通输出，但仍建议只把有意产生的数据写入输出流。

移除固定大小数组中的元素通常通过筛选生成新数组：

```powershell
$list = $list | Where-Object { $_ -ne 'b' }
```

## 6.5 使用哈希表保存键值数据

哈希表由键和值组成：

```powershell
$config = @{
    SourcePath = './input'
    OutputPath = './output'
    Retries    = 3
    Enabled    = $true
}
```

读取值：

```powershell
$config['SourcePath']
$config.SourcePath
```

添加或修改：

```powershell
$config['LogPath'] = './run.log'
$config.Retries = 5
```

检查键：

```powershell
$config.ContainsKey('SourcePath')
```

删除键：

```powershell
$config.Remove('LogPath')
```

遍历键值：

```powershell
foreach ($entry in $config.GetEnumerator()) {
    "$($entry.Key) = $($entry.Value)"
}
```

普通哈希表不保证按书写顺序显示。需要保留顺序时：

```powershell
$config = [ordered]@{
    Name    = 'Demo'
    Version = '1.0'
    Enabled = $true
}
```

`[ordered]` 创建有序字典，适合生成顺序稳定的配置或对象属性。

## 6.6 创建自定义对象

使用 `[PSCustomObject]` 将一组属性组织成对象：

```powershell
$result = [PSCustomObject]@{
    Name      = 'demo.ps1'
    Size      = 2048
    Processed = $true
}
```

读取属性：

```powershell
$result.Name
$result | Get-Member
```

自定义对象特别适合作为函数输出：

```powershell
$file = Get-Item $PROFILE

$report = [PSCustomObject]@{
    Name         = $file.Name
    FullName     = $file.FullName
    Length       = $file.Length
    LastWriteTime = $file.LastWriteTime
}
```

多个结果可以组成对象数组：

```powershell
$reports = Get-ChildItem -File | ForEach-Object {
    [PSCustomObject]@{
        Name   = $_.Name
        Length = $_.Length
    }
}
```

与输出表格文本相比，自定义对象可以继续排序、筛选、导出 CSV 或转换为 JSON。

## 6.7 嵌套数据结构

哈希表和对象可以互相嵌套：

```powershell
$config = @{
    Task = [PSCustomObject]@{
        Name    = 'Backup'
        Enabled = $true
    }
    Paths = @(
        './data'
        './logs'
    )
}
```

读取嵌套值：

```powershell
$config.Task.Name
$config.Paths[0]
```

包含多个对象的数组：

```powershell
$servers = @(
    [PSCustomObject]@{ Name = 'Server01'; Enabled = $true }
    [PSCustomObject]@{ Name = 'Server02'; Enabled = $false }
)
```

筛选启用的服务器：

```powershell
$servers | Where-Object Enabled
```

遍历并访问属性：

```powershell
foreach ($server in $servers) {
    "$($server.Name): $($server.Enabled)"
}
```

JSON 转换后的数据通常也表现为自定义对象和数组，因此这些操作会直接用于第 14 章。

## 6.8 选择合适的数据结构

**数组**适合：

- 文件列表。
- 服务器列表。
- 一组需要按顺序处理的项目。

**哈希表**适合：

- 配置项。
- 按键快速查找的数据。
- 参数集合。
- 创建自定义对象前的属性定义。

**自定义对象**适合：

- 函数的结构化输出。
- 报表中的一行记录。
- 包含固定属性的数据。
- CSV、JSON 和后续管道处理。

如果数据主要表达“一个实体的属性”，优先考虑对象；如果表达“名称到值的对应关系”，优先考虑哈希表。

## 6.9 常见问题

### 为什么命令只返回一个结果时，`Count` 表现不同？

不同 PowerShell 版本和对象类型对单对象展开的处理可能不同。需要稳定数组行为时使用 `@(...)`。

### 为什么 `$array += $item` 在循环中很慢？

每次追加都可能创建并复制数组。大量数据可使用泛型列表，或让 PowerShell 收集管道输出。

### 为什么哈希表顺序变了？

普通哈希表不保证显示顺序。需要固定顺序时使用 `[ordered]`。

### 什么时候使用点号，什么时候使用方括号？

对象属性常用 `$object.Name`，哈希表两者均可。键名包含空格、特殊字符或保存在变量中时，使用 `$hash[$key]` 更清晰。

### 自定义对象和格式化输出有什么区别？

自定义对象保存数据，格式化命令控制显示。应先创建和处理对象，最后再决定如何显示。

## 6.10 随堂练习

1. 创建包含五个文件名的数组，输出第一个和最后一个元素。
2. 遍历 1 到 20，筛选能被 3 整除的数字。
3. 创建自动化任务配置哈希表，包含输入路径、输出路径、重试次数和启用状态。
4. 将配置转换为 `[PSCustomObject]` 并查看成员。
5. 创建包含三台服务器的对象数组，每台服务器具有名称、地址和启用状态。
6. 筛选已启用的服务器并导出其名称。
7. 创建包含嵌套路径数组和任务信息的对象，读取其中一个嵌套值。

## 本章小结

- 数组用于保存多个项目，索引从 0 开始。
- `@()` 可以将命令结果稳定地收集为数组。
- 哈希表用于保存键值对应关系，`[ordered]` 保留定义顺序。
- `[PSCustomObject]` 用于创建具有固定属性的结构化对象。
- 数组、哈希表和自定义对象可以嵌套。
- 选择数据结构时，应考虑数据含义、查找方式和后续输出需求。
