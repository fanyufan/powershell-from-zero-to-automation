# 第 13 章　管理文件与目录

文件处理是最常见的自动化任务之一。可靠的操作不仅要能找到文件，还要正确处理路径、通配符、重名、权限和失败恢复。

## 学习目标

- 理解路径、驱动器和提供程序。
- 创建、复制、移动和删除项目。
- 批量查找、筛选和递归处理文件。
- 使用文件属性、时间和哈希。
- 使用 `-WhatIf`、日志和前置检查降低批量操作风险。

## 13.1 路径、驱动器与提供程序

PowerShell 通过提供程序统一访问不同数据存储。文件系统是最常用的一种，Windows 注册表等也可表现为驱动器。

查看提供程序和驱动器：

```powershell
Get-PSProvider
Get-PSDrive
```

常见路径：

```powershell
'./report.csv'
'../data'
"$HOME/Documents"
'C:\Temp\report.csv'
```

`.` 表示当前位置，`..` 表示上一级目录。跨平台脚本通常可使用 `/`，并避免写死盘符。

构造路径：

```powershell
$path = Join-Path -Path $HOME -ChildPath 'report.csv'
```

多层路径：

```powershell
$path = Join-Path -Path $HOME -ChildPath 'Reports/daily.csv'
```

不要依赖手工拼接斜杠。

## 13.2 检查与解析路径

```powershell
Test-Path -LiteralPath './report.csv'
Test-Path -LiteralPath './data' -PathType Container
Test-Path -LiteralPath './report.csv' -PathType Leaf
```

`Container` 表示目录等容器，`Leaf` 表示文件等叶子项目。

解析已存在路径：

```powershell
Resolve-Path -LiteralPath './report.csv'
```

`Resolve-Path` 要求目标存在。创建新文件前，应分别验证父目录和目标状态。

`-Path` 支持通配符，`-LiteralPath` 不解释通配符。文件名包含 `[` 等字符时，优先使用 `-LiteralPath`。

## 13.3 创建目录和文件

```powershell
New-Item -ItemType Directory -Path './Practice/output' -Force
New-Item -ItemType File -Path './Practice/output/result.txt'
```

`-Force` 在目录场景中可以补全缺失路径，但不同命令中含义不同，不能把它理解为通用的“安全覆盖”。

创建前检查：

```powershell
$directory = './Practice/output'
if (-not (Test-Path -LiteralPath $directory)) {
    New-Item -ItemType Directory -Path $directory
}
```

自动化脚本通常应输出创建结果或日志，明确实际发生了什么。

## 13.4 获取目录内容

```powershell
Get-ChildItem -LiteralPath './Practice'
Get-ChildItem -LiteralPath './Practice' -File
Get-ChildItem -LiteralPath './Practice' -Directory
```

递归：

```powershell
Get-ChildItem -LiteralPath './Practice' -File -Recurse
```

按名称筛选：

```powershell
Get-ChildItem -LiteralPath './Practice' -Filter '*.ps1' -File
```

通配符：

```powershell
Get-ChildItem -Path './Practice/*.csv'
```

`-Filter` 通常由提供程序执行，适合单一名称模式；复杂条件可先用合适范围获取，再通过 `Where-Object` 筛选。

递归大型目录时，应注意权限错误、符号链接和返回数据量。不要一开始就递归整个系统盘。

## 13.5 复制项目

```powershell
Copy-Item -LiteralPath './Practice/result.txt' -Destination './Practice/output/result-copy.txt'
```

复制目录内容前，先用小目录测试目标路径行为：

```powershell
Copy-Item -Path './Practice/data/*' -Destination './Practice/output' -Recurse
```

覆盖已有目标可能需要 `-Force`，并受到文件属性和权限影响。覆盖关键文件前应保留备份或生成处理清单。

复制后可比较源和目标：

```powershell
Get-FileHash -LiteralPath './Practice/result.txt'
Get-FileHash -LiteralPath './Practice/output/result-copy.txt'
```

## 13.6 移动与重命名

移动文件：

```powershell
Move-Item -LiteralPath './Practice/output/result-copy.txt' -Destination './Practice/result-copy.txt'
```

重命名：

```powershell
Rename-Item -LiteralPath './Practice/result-copy.txt' -NewName 'archived.txt'
```

批量重命名可先预览：

```powershell
Get-ChildItem -LiteralPath './Practice' -Filter '*.tmp' -File |
    Rename-Item -NewName { $_.Name -replace '\.tmp$', '.bak' } -WhatIf
```

确认预览中的源和目标均正确后，再移除 `-WhatIf` 执行。批量重命名前应检查重名和跨目录冲突。

## 13.7 删除项目

删除测试文件：

```powershell
Remove-Item -LiteralPath './Practice/output/old.txt' -WhatIf
```

递归删除目录风险较高：

```powershell
Remove-Item -LiteralPath './Practice/output' -Recurse -WhatIf
```

`-Recurse` 会处理子项目，`-Force` 可能扩大可删除范围。关键脚本应：

1. 验证目标绝对路径。
2. 排除根目录、用户主目录等保护路径。
3. 先生成待删除清单。
4. 使用 `-WhatIf` 测试。
5. 记录成功和失败项目。
6. 必要时提供备份或恢复方案。

不要把未经检查的用户输入直接拼入递归删除路径。

## 13.8 文件属性、时间与大小

```powershell
$file = Get-Item -LiteralPath './Practice/result.txt'
$file | Select-Object Name, FullName, Length, CreationTime, LastWriteTime, Attributes
```

筛选最近七天修改的文件：

```powershell
$cutoff = (Get-Date).AddDays(-7)
Get-ChildItem -LiteralPath './Practice' -File |
    Where-Object LastWriteTime -GE $cutoff
```

时间比较应明确使用本地时间还是 UTC。跨系统交换时间时，优先保存带时区信息的标准格式。

修改时间或属性属于系统变更，应使用对应 .NET 属性或命令并先验证对象，不要随意修改用于取证或审计的原始文件。

## 13.9 计算文件哈希

```powershell
Get-FileHash -LiteralPath './Practice/result.txt' -Algorithm SHA256
```

保存基线：

```powershell
Get-ChildItem -LiteralPath './Practice' -File |
    Get-FileHash -Algorithm SHA256 |
    Export-Csv './Practice/hashes.csv' -NoTypeInformation
```

哈希一致通常说明文件内容一致，但比较时还应记录路径和算法。大文件计算哈希需要读取全部内容，应评估耗时和磁盘负载。

## 13.10 安全的批量处理模式

```powershell
$source = Resolve-Path -LiteralPath './Practice'
$files = Get-ChildItem -LiteralPath $source -Filter '*.tmp' -File

foreach ($file in $files) {
    try {
        Remove-Item -LiteralPath $file.FullName -ErrorAction Stop
        [PSCustomObject]@{ File = $file.FullName; Status = 'Removed' }
    }
    catch {
        [PSCustomObject]@{
            File    = $file.FullName
            Status  = 'Failed'
            Message = $_.Exception.Message
        }
    }
}
```

真实脚本还应支持 `ShouldProcess`，并在收集清单与执行操作之间考虑文件已经变化的情况。

## 13.11 常见问题

### `-Path` 与 `-LiteralPath` 如何选择？

需要通配符匹配使用 `-Path`，处理确定的实际路径使用 `-LiteralPath`。

### 为什么递归操作遗漏隐藏文件？

不同平台和参数对隐藏项目的处理可能不同。查看 `Get-ChildItem` 帮助中的 `-Force` 和 `-Attributes`，并测试实际环境。

### 为什么复制目录后多套了一层？

目标是否存在、源路径是否包含通配符都会影响目录复制结构。先用测试目录确认。

### 文件被占用怎么办？

记录具体错误，不要强制结束未知进程。确认占用来源，必要时重试或跳过。

### 删除后可以撤销吗？

`Remove-Item` 通常不是图形界面的回收站操作。重要数据应提前备份，并优先使用预览和清单。

## 13.12 随堂练习

1. 创建包含子目录和多种扩展名的测试目录。
2. 找出所有 `.ps1` 文件并输出完整路径。
3. 找出最近七天修改且大于 1 KB 的文件。
4. 将测试文件复制到输出目录并比较 SHA256。
5. 批量把 `.tmp` 重命名为 `.bak`，先使用 `-WhatIf`。
6. 为删除操作生成包含成功和失败状态的结果对象。
7. 为一个递归删除函数添加保护路径检查。

## 本章小结

- 路径处理应优先使用 `Join-Path`、`Resolve-Path` 和 `-LiteralPath`。
- `Get-ChildItem` 支持文件筛选和递归，但大目录需要控制范围。
- 复制、移动、重命名和删除前应测试源与目标。
- 文件时间、属性和哈希可用于筛选与校验。
- 批量修改操作应支持预览、清单、日志和失败处理。
