# 第 12 章　模块与代码组织

当函数数量增加后，应使用模块组织代码。模块提供加载边界、导出控制和版本信息，也便于测试、共享和发布。

## 学习目标

- 创建脚本模块和模块清单。
- 导入、查找、更新和移除模块。
- 控制函数导出并封装内部实现。
- 使用 PowerShell Gallery 安装模块。
- 组织一个可维护的自动化工具模块。

## 12.1 认识模块

模块是相关命令和资源的集合，常见形式包括：

- 脚本模块：`.psm1`。
- 模块清单：`.psd1`。
- 二进制模块：由编译代码组成。
- 清单组织的多文件模块：生产项目中较常见。

查看已加载模块：

```powershell
Get-Module
```

查看可用模块：

```powershell
Get-Module -ListAvailable
```

查看某个模块的命令：

```powershell
Get-Command -Module Microsoft.PowerShell.Management
```

## 12.2 创建第一个脚本模块

创建目录 `FileTools`，在其中新建 `FileTools.psm1`：

```powershell
function Get-FileSizeReport {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [string]$LiteralPath
    )

    Get-ChildItem -LiteralPath $LiteralPath -File | ForEach-Object {
        [PSCustomObject]@{
            Name   = $_.Name
            Length = $_.Length
        }
    }
}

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

Export-ModuleMember -Function Get-FileSizeReport, ConvertTo-Megabyte
```

导入：

```powershell
Import-Module './FileTools/FileTools.psm1' -Force
```

`-Force` 可重新加载已经导入的模块，开发调试时很实用。

检查：

```powershell
Get-Module FileTools
Get-Command -Module FileTools
Get-FileSizeReport -LiteralPath $HOME
```

## 12.3 导出函数与封装内部实现

模块可以包含仅供内部使用的辅助函数：

```powershell
function Assert-Directory {
    param([string]$Path)

    if (-not (Test-Path -LiteralPath $Path -PathType Container)) {
        throw "目录不存在：$Path"
    }
}

function Get-PublicReport {
    [CmdletBinding()]
    param([string]$Path)

    Assert-Directory -Path $Path
    Get-ChildItem -LiteralPath $Path
}

Export-ModuleMember -Function Get-PublicReport
```

`Assert-Directory` 可以被模块内其他函数调用，但不会作为模块公共命令导出。

公共接口应保持稳定，内部实现可以调整。发布前使用 `Get-Command -Module 模块名` 检查实际导出的命令。

## 12.4 创建模块清单

在 `FileTools` 目录中创建清单：

```powershell
New-ModuleManifest `
    -Path './FileTools/FileTools.psd1' `
    -RootModule 'FileTools.psm1' `
    -ModuleVersion '0.1.0' `
    -Author 'Your Name' `
    -Description 'File reporting tools' `
    -FunctionsToExport 'Get-FileSizeReport', 'ConvertTo-Megabyte'
```

导入清单：

```powershell
Import-Module './FileTools/FileTools.psd1' -Force
```

清单可以描述：

- 模块版本。
- 作者和说明。
- 根模块。
- 依赖模块。
- 导出的函数、Cmdlet 和别名。
- 项目链接和发布信息。

清单中的导出列表与 `Export-ModuleMember` 应保持一致，避免实际导出范围难以判断。

## 12.5 模块搜索路径与自动加载

查看模块搜索路径：

```powershell
$env:PSModulePath -split [System.IO.Path]::PathSeparator
```

PowerShell 会在这些位置查找可自动加载的模块。通常目录结构为：

```text
模块搜索根目录/
└── FileTools/
    └── 0.1.0/
        ├── FileTools.psd1
        └── FileTools.psm1
```

简单单版本模块也可能直接位于 `FileTools` 目录中。发布和并排管理多个版本时，推荐使用版本子目录。

调用已安装模块中的命令时，PowerShell 通常可以自动导入模块。显式导入适合指定路径、强制重载或排查版本问题。

## 12.6 管理模块生命周期

导入：

```powershell
Import-Module FileTools
```

查看：

```powershell
Get-Module FileTools
```

移除当前会话中的模块：

```powershell
Remove-Module FileTools
```

`Remove-Module` 只是从会话卸载，不会删除磁盘文件。

开发多文件模块时，修改代码后通常需要重新导入：

```powershell
Import-Module './FileTools/FileTools.psd1' -Force
```

如果命令仍然表现旧行为，应检查实际加载路径和版本：

```powershell
Get-Module FileTools |
    Select-Object Name, Version, Path
```

## 12.7 使用 PowerShell Gallery

PowerShell Gallery 是常用的模块发布平台。

搜索模块：

```powershell
Find-Module -Name Pester
Find-Module -Name PSScriptAnalyzer
```

查看模块信息：

```powershell
Find-Module -Name Pester |
    Select-Object Name, Version, Author, Description
```

为当前用户安装：

```powershell
Install-Module -Name Pester -Scope CurrentUser
```

查看已安装模块：

```powershell
Get-InstalledModule
```

更新：

```powershell
Update-Module -Name Pester
```

首次访问仓库时可能出现信任或提供程序相关提示。安装前应确认模块名称、作者、仓库、版本和组织安全要求，不要仅凭功能名称安装来源不明的模块。

## 12.8 组织较大的模块

一种常见结构：

```text
FileTools/
├── FileTools.psd1
├── FileTools.psm1
├── Public/
│   ├── Get-FileSizeReport.ps1
│   └── ConvertTo-Megabyte.ps1
├── Private/
│   └── Assert-Directory.ps1
└── Tests/
    └── FileTools.Tests.ps1
```

根 `.psm1` 可以加载这些文件：

```powershell
$publicFiles = Get-ChildItem -Path "$PSScriptRoot/Public" -Filter '*.ps1'
$privateFiles = Get-ChildItem -Path "$PSScriptRoot/Private" -Filter '*.ps1'

foreach ($file in @($publicFiles) + @($privateFiles)) {
    . $file.FullName
}

Export-ModuleMember -Function $publicFiles.BaseName
```

这种加载器适合学习模块结构。较大项目还可以使用构建工具验证文件、生成清单和运行测试。公开函数与私有函数分目录后，导出意图更清楚。

## 12.9 版本与依赖

模块版本通常采用语义化版本：

```text
主版本号.次版本号.修订号
```

- 主版本号：包含不兼容变更。
- 次版本号：增加兼容功能。
- 修订号：修复兼容问题。

如果模块依赖其他模块，应在清单中明确版本要求，并在安装和使用文档中说明。加载时检查依赖版本，比运行到中途才出现未知命令更容易排错。

## 12.10 常见问题

### 修改函数后为什么仍然运行旧代码？

检查是否重新导入、是否加载了另一个路径的模块，以及 VS Code 是否使用独立会话。

### 函数在模块内可用，外部为什么找不到？

检查 `Export-ModuleMember` 和清单中的 `FunctionsToExport`。未导出的函数属于模块内部实现。

### `Remove-Module` 会卸载磁盘文件吗？

不会。它只影响当前会话。删除已安装模块是另一项操作，应确认模块路径和其他版本。

### 通配符导出是否方便？

开发初期方便，但公共接口不够明确。发布模块时建议显式列出公共函数。

### 自动加载失败怎么排查？

检查 `$env:PSModulePath`、目录和文件名、清单有效性、依赖以及完整错误消息。

## 12.11 随堂练习

1. 创建包含两个公共函数的 `FileTools` 模块。
2. 添加一个私有路径验证函数，确认它不会导出。
3. 创建模块清单并指定版本和导出列表。
4. 修改函数后使用 `-Force` 重新导入并验证。
5. 查看模块实际加载路径和版本。
6. 将公共函数与私有函数拆分到不同目录。
7. 使用 `Find-Module` 查看 Pester 信息，但不安装来源未确认的模块。

## 本章小结

- `.psm1` 保存模块代码，`.psd1` 保存模块元数据。
- `Export-ModuleMember` 和清单导出列表共同定义公共接口。
- 模块搜索路径和自动加载影响命令来源。
- `Import-Module -Force` 适合开发时重新加载。
- PowerShell Gallery 提供模块分发，安装前应确认来源和版本。
- 多文件模块应区分公共函数、私有函数、测试和清单。
