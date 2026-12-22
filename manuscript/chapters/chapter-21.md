# 第 21 章　项目一：批量文件整理工具

本项目按扩展名分类文件，支持递归扫描、重名处理、模拟执行、处理清单和撤销。所有练习都应在专用测试目录中完成。

## 学习目标

- 将文件整理需求拆分为可测试函数。
- 实现安全的批量移动和重名处理。
- 使用 `ShouldProcess` 支持预览。
- 生成处理日志和撤销清单。

## 21.1 需求与设计

输入为源目录，输出为分类目录和 CSV 清单。规则示例：

| 类别 | 扩展名 |
| --- | --- |
| `Images` | `.jpg`、`.jpeg`、`.png`、`.gif` |
| `Documents` | `.txt`、`.md`、`.pdf`、`.docx` |
| `Archives` | `.zip`、`.7z`、`.tar`、`.gz` |
| `Scripts` | `.ps1`、`.py`、`.sh` |
| `Others` | 其他文件 |

目录结构：

```text
FileOrganizer/
├── Invoke-FileOrganizer.ps1
├── Undo-FileOrganizer.ps1
└── Tests/
```

处理流程：

```text
验证路径 → 收集文件 → 计算目标 → 检查重名 → 预览或移动 → 输出清单
```

## 21.2 计算分类与唯一路径

在脚本中添加：

```powershell
function Get-FileCategory {
    param([Parameter(Mandatory)][string]$Extension)

    switch -Regex ($Extension.ToLowerInvariant()) {
        '^\.(jpg|jpeg|png|gif)$' { 'Images'; break }
        '^\.(txt|md|pdf|docx)$' { 'Documents'; break }
        '^\.(zip|7z|tar|gz)$' { 'Archives'; break }
        '^\.(ps1|py|sh)$' { 'Scripts'; break }
        default { 'Others' }
    }
}

function Resolve-UniqueFilePath {
    param(
        [Parameter(Mandatory)][string]$Directory,
        [Parameter(Mandatory)][string]$Name
    )

    $candidate = Join-Path $Directory $Name
    if (-not (Test-Path -LiteralPath $candidate)) {
        return $candidate
    }

    $baseName = [System.IO.Path]::GetFileNameWithoutExtension($Name)
    $extension = [System.IO.Path]::GetExtension($Name)

    for ($index = 1; ; $index++) {
        $candidateName = '{0}-{1}{2}' -f $baseName, $index, $extension
        $candidate = Join-Path $Directory $candidateName
        if (-not (Test-Path -LiteralPath $candidate)) {
            return $candidate
        }
    }
}
```

唯一路径检查不能防止并发进程同时创建同名文件。高并发场景需要更严格的文件锁定或创建策略。

## 21.3 实现整理脚本

保存为 `Invoke-FileOrganizer.ps1`：

```powershell
[CmdletBinding(SupportsShouldProcess, ConfirmImpact = 'High')]
param(
    [Parameter(Mandatory)]
    [string]$SourcePath,

    [Parameter(Mandatory)]
    [string]$DestinationPath,

    [switch]$Recurse,

    [string]$ManifestPath = './organizer-manifest.csv'
)

function Get-FileCategory {
    param([string]$Extension)

    switch -Regex ($Extension.ToLowerInvariant()) {
        '^\.(jpg|jpeg|png|gif)$' { 'Images'; break }
        '^\.(txt|md|pdf|docx)$' { 'Documents'; break }
        '^\.(zip|7z|tar|gz)$' { 'Archives'; break }
        '^\.(ps1|py|sh)$' { 'Scripts'; break }
        default { 'Others' }
    }
}

function Resolve-UniqueFilePath {
    param([string]$Directory, [string]$Name)

    $candidate = Join-Path $Directory $Name
    if (-not (Test-Path -LiteralPath $candidate)) { return $candidate }

    $baseName = [IO.Path]::GetFileNameWithoutExtension($Name)
    $extension = [IO.Path]::GetExtension($Name)
    for ($index = 1; ; $index++) {
        $candidate = Join-Path $Directory ('{0}-{1}{2}' -f $baseName, $index, $extension)
        if (-not (Test-Path -LiteralPath $candidate)) { return $candidate }
    }
}

$source = [IO.Path]::GetFullPath($SourcePath)
$destination = [IO.Path]::GetFullPath($DestinationPath)

if (-not (Test-Path -LiteralPath $source -PathType Container)) {
    throw "源目录不存在：$source"
}
if ($source -eq $destination) {
    throw '源目录与目标目录不能相同'
}

$files = Get-ChildItem -LiteralPath $source -File -Recurse:$Recurse |
    Where-Object {
        -not $_.FullName.StartsWith(
            $destination + [IO.Path]::DirectorySeparatorChar,
            [StringComparison]::OrdinalIgnoreCase
        )
    }

$results = foreach ($file in $files) {
    $category = Get-FileCategory $file.Extension
    $targetDirectory = Join-Path $destination $category
    $targetPath = Resolve-UniqueFilePath -Directory $targetDirectory -Name $file.Name
    $status = 'Preview'
    $message = $null

    if ($PSCmdlet.ShouldProcess($file.FullName, "移动到 $targetPath")) {
        try {
            if (-not (Test-Path -LiteralPath $targetDirectory)) {
                New-Item -ItemType Directory -Path $targetDirectory -Force -ErrorAction Stop | Out-Null
            }
            Move-Item -LiteralPath $file.FullName -Destination $targetPath -ErrorAction Stop
            $status = 'Moved'
        }
        catch {
            $status = 'Failed'
            $message = $_.Exception.Message
        }
    }

    [PSCustomObject]@{
        SourcePath      = $file.FullName
        DestinationPath = $targetPath
        Category        = $category
        Status          = $status
        Message         = $message
        ProcessedAt     = (Get-Date).ToString('o')
    }
}

$results | Export-Csv -LiteralPath $ManifestPath -NoTypeInformation -Encoding utf8
$results
```

先预览：

```powershell
./Invoke-FileOrganizer.ps1 `
    -SourcePath './Practice/Input' `
    -DestinationPath './Practice/Sorted' `
    -ManifestPath './Practice/manifest.csv' `
    -WhatIf
```

确认清单后去掉 `-WhatIf` 执行。若清单位于被扫描的源目录中，应避免在后续运行时把清单本身纳入整理范围。

## 21.4 实现撤销脚本

撤销清单只应包含状态为 `Moved` 的记录。基本流程：

```powershell
[CmdletBinding(SupportsShouldProcess)]
param(
    [Parameter(Mandatory)][string]$ManifestPath
)

$records = Import-Csv -LiteralPath $ManifestPath -Encoding utf8 |
    Where-Object Status -EQ 'Moved'

foreach ($record in $records) {
    if (-not (Test-Path -LiteralPath $record.DestinationPath -PathType Leaf)) {
        Write-Warning "文件不存在，跳过：$($record.DestinationPath)"
        continue
    }
    if (Test-Path -LiteralPath $record.SourcePath) {
        Write-Warning "原位置已有文件，跳过：$($record.SourcePath)"
        continue
    }

    $parent = Split-Path -LiteralPath $record.SourcePath -Parent
    if ($PSCmdlet.ShouldProcess($record.DestinationPath, "移回 $($record.SourcePath)")) {
        New-Item -ItemType Directory -Path $parent -Force | Out-Null
        Move-Item -LiteralPath $record.DestinationPath -Destination $record.SourcePath
    }
}
```

撤销前应重新验证文件状态。清单不是事务日志，外部程序可能在整理后修改或移动文件。

## 21.5 测试与验收

准备包含重名、无扩展名、空文件和子目录的测试数据，验证：

- 分类规则正确。
- `-WhatIf` 不移动文件。
- 重名文件不会被覆盖。
- 目标目录在源目录内时不会重复整理已分类文件。
- 失败项目有错误消息。
- 撤销不会覆盖原位置的新文件。

可为 `Get-FileCategory` 和 `Resolve-UniqueFilePath` 编写 Pester 测试，并在独立临时目录中测试移动逻辑。

## 21.6 扩展方向

- 按修改年份和月份分类。
- 从 JSON 读取分类规则。
- 排除指定目录和扩展名。
- 添加最大文件数量限制。
- 生成 HTML 汇总报告。
- 使用哈希检查源与目标内容。

## 本章小结

本项目将文件查询、循环、函数、错误处理和 `ShouldProcess` 组合成完整工具。关键成果是可预览的处理流程、可审计的清单，以及带前置验证的撤销能力。
