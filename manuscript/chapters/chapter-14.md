# 第 14 章　处理文本与结构化数据

自动化经常需要在对象、文本、CSV、JSON 和 XML 之间转换。正确选择格式和编码，可以让脚本与其他工具可靠地交换数据。

## 学习目标

- 读取和写入文本并处理编码。
- 使用适合大文件的流式处理方式。
- 导入和导出 CSV。
- 转换和查询 JSON。
- 读取和修改 XML。
- 生成可供后续处理的报表数据。

## 14.1 读取与写入文本

读取全部行：

```powershell
$lines = Get-Content -LiteralPath './notes.txt'
```

读取原始字符串：

```powershell
$text = Get-Content -LiteralPath './notes.txt' -Raw
```

默认逐行返回字符串对象，`-Raw` 返回包含换行的完整文本。

写入：

```powershell
Set-Content -LiteralPath './output.txt' -Value 'Hello PowerShell'
```

追加：

```powershell
Add-Content -LiteralPath './output.txt' -Value '第二行'
```

写入数组：

```powershell
'first', 'second' | Set-Content -LiteralPath './lines.txt'
```

`Set-Content` 会替换文件内容，重要文件写入前应确认目标。

## 14.2 字符编码

PowerShell 7 中许多文本命令默认使用无 BOM 的 UTF-8；Windows PowerShell 5.1 的部分默认编码不同。跨版本脚本应显式指定：

```powershell
Get-Content -LiteralPath './notes.txt' -Encoding utf8
Set-Content -LiteralPath './output.txt' -Value '中文内容' -Encoding utf8
```

查看当前版本支持的编码：

```powershell
Get-Help Get-Content -Parameter Encoding
```

中文乱码可能发生在：

- 读取文件时使用了错误编码。
- 编辑器保存编码与脚本假设不同。
- 原生程序使用控制台代码页输出。
- CSV 被其他软件按另一编码打开。

排查时应分别确认源文件编码、PowerShell 版本、终端显示和接收软件的编码要求。

## 14.3 大文件处理

`Get-Content -Raw` 会把整个文件读入内存。大日志可逐行流式处理：

```powershell
Get-Content -LiteralPath './large.log' -ReadCount 1 |
    Where-Object { $_ -match 'ERROR' }
```

使用 `Select-String` 搜索：

```powershell
Select-String -LiteralPath './large.log' -Pattern 'ERROR'
```

只读取末尾若干行：

```powershell
Get-Content -LiteralPath './large.log' -Tail 20
```

需要持续观察增长日志时可了解 `-Wait`，但自动化任务应设置结束条件，避免无限等待。

处理极大文件时，还可以使用 .NET 流读取器，并确保在 `finally` 中释放资源。

## 14.4 导入和导出 CSV

导出对象：

```powershell
Get-Process |
    Select-Object Name, Id, CPU |
    Export-Csv -LiteralPath './processes.csv' -NoTypeInformation -Encoding utf8
```

PowerShell 7 的 `Export-Csv` 默认不包含类型信息行，显式 `-NoTypeInformation` 可兼顾旧示例风格。

导入：

```powershell
$processes = Import-Csv -LiteralPath './processes.csv' -Encoding utf8
$processes | Select-Object -First 5
```

CSV 导入后的属性值通常是字符串：

```powershell
$processes[0].Id.GetType()
```

需要数字比较时显式转换：

```powershell
$processes | Where-Object { [int]$_.Id -gt 1000 }
```

分隔符不是逗号时：

```powershell
Import-Csv -LiteralPath './data.tsv' -Delimiter "`t"
Export-Csv -LiteralPath './data.tsv' -Delimiter "`t" -NoTypeInformation
```

复杂嵌套对象不适合直接展开为一个 CSV 单元格，应先设计扁平化字段。

## 14.5 转换和查询 JSON

对象转 JSON：

```powershell
$report = [PSCustomObject]@{
    Name      = 'SystemReport'
    CreatedAt = Get-Date
    Items     = @(
        [PSCustomObject]@{ Name = 'A'; Value = 1 }
        [PSCustomObject]@{ Name = 'B'; Value = 2 }
    )
}

$json = $report | ConvertTo-Json -Depth 5
$json
```

写入文件：

```powershell
$report | ConvertTo-Json -Depth 5 |
    Set-Content -LiteralPath './report.json' -Encoding utf8
```

读取 JSON：

```powershell
$config = Get-Content -LiteralPath './report.json' -Raw -Encoding utf8 |
    ConvertFrom-Json

$config.Name
$config.Items[0].Value
```

`-Raw` 很重要，它把完整 JSON 文档作为一个字符串交给解析器。

嵌套数据被截断或显示不完整时，检查 `ConvertTo-Json -Depth`。深度过大也可能暴露不需要的数据，应按实际结构设置。

无效 JSON 会产生解析错误，应在读取外部配置时使用 `try/catch` 并验证必需字段。

## 14.6 处理 XML

将文本转换为 XML 对象：

```powershell
[xml]$xml = @'
<configuration>
  <task name="Backup" enabled="true">
    <path>./data</path>
  </task>
</configuration>
'@
```

读取节点和属性：

```powershell
$xml.configuration.task.name
$xml.configuration.task.enabled
$xml.configuration.task.path
```

从文件读取：

```powershell
[xml]$xml = Get-Content -LiteralPath './config.xml' -Raw -Encoding utf8
```

修改并保存：

```powershell
$xml.configuration.task.enabled = 'false'
$xml.Save((Join-Path (Get-Location) 'config-updated.xml'))
```

XML 适合已有 XML 配置和数据交换场景。新配置通常可以优先考虑 JSON，但应以实际系统要求为准。

## 14.7 生成报表数据

报表先生成结构化对象：

```powershell
$report = Get-ChildItem -LiteralPath './Practice' -File | ForEach-Object {
    [PSCustomObject]@{
        Name          = $_.Name
        Extension     = $_.Extension
        SizeBytes     = $_.Length
        LastWriteTime = $_.LastWriteTime.ToString('o')
    }
}
```

导出 CSV：

```powershell
$report | Export-Csv './file-report.csv' -NoTypeInformation -Encoding utf8
```

导出 JSON：

```powershell
$report | ConvertTo-Json -Depth 3 |
    Set-Content './file-report.json' -Encoding utf8
```

生成简单 HTML：

```powershell
$report |
    ConvertTo-Html -Title 'File Report' -PreContent '<h1>File Report</h1>' |
    Set-Content './file-report.html' -Encoding utf8
```

HTML 中若包含外部输入，应考虑转义和脚本注入风险。`ConvertTo-Html` 适合简单报告，复杂样式可结合 CSS 模板。

## 14.8 数据转换原则

1. 在内存中尽量保留对象。
2. 只在交换或保存时序列化。
3. 明确字符编码、日期格式和时区。
4. CSV 适合扁平表格，JSON 适合嵌套结构。
5. 导入外部数据后验证类型和必需字段。
6. 写文件时避免意外覆盖原始数据。

## 14.9 常见问题

### 为什么 CSV 中的数字不能正确比较？

`Import-Csv` 通常将值作为字符串。比较或计算前转换为预期类型，并处理空值和无效值。

### 为什么 JSON 只有数组的一行，后续数据不完整？

分别检查输入管道、`ConvertTo-Json -Depth` 和读取时是否使用 `-Raw`。

### 为什么 Excel 打开 CSV 中文乱码？

确认双方编码。可以根据目标软件要求选择带 BOM 的 UTF-8 或其他明确编码，但应记录交换约定。

### `Set-Content` 与 `Out-File` 如何选择？

`Set-Content` 处理内容值，`Out-File` 将 PowerShell 的显示格式写入文本。保存结构化数据优先使用对应导出命令。

### XML 点号访问为什么返回意外结果？

节点重复、命名空间和属性类型都可能影响访问。检查 XML 结构和节点集合，不要只按单层示例推测。

## 14.10 随堂练习

1. 使用 UTF-8 写入并读取包含中文的多行文本。
2. 从大日志中筛选包含 `ERROR` 的行。
3. 导出进程 CSV，再导入并按数字 ID 排序。
4. 创建嵌套报表对象并转换为 JSON。
5. 从 JSON 配置读取路径数组和重试次数。
6. 修改 XML 配置节点并保存为新文件。
7. 将同一份文件报表分别导出为 CSV、JSON 和 HTML。

## 本章小结

- 文本处理应明确编码，跨版本脚本不要依赖默认编码。
- 大文件优先流式读取，避免不必要的完整加载。
- CSV 适合表格数据，导入后通常需要类型转换。
- JSON 适合嵌套对象，注意 `-Raw` 和 `-Depth`。
- XML 可通过 `[xml]` 类型解析和保存。
- 报表先生成结构化对象，再按需求序列化。
