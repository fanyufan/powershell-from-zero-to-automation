# 第 24 章　项目四：通用自动化工具箱

本书最后一个项目将文件报告、系统检查和网站监控组织为模块，统一参数、日志、错误处理和测试，形成可持续维护的自动化工具箱。

## 学习目标

- 设计模块的公共接口和目录结构。
- 复用配置、日志和错误处理组件。
- 为模块编写帮助和 Pester 测试。
- 使用 Git、CI 和清单完成发布流程。

## 24.1 模块结构

创建 `AutomationToolbox`：

```text
AutomationToolbox/
├── AutomationToolbox.psd1
├── AutomationToolbox.psm1
├── Public/
│   ├── Get-FileReport.ps1
│   ├── Get-SystemInspection.ps1
│   └── Test-Website.ps1
├── Private/
│   ├── Write-ToolboxLog.ps1
│   └── Assert-ToolboxConfig.ps1
├── Tests/
│   ├── Get-FileReport.Tests.ps1
│   └── Test-Website.Tests.ps1
├── Examples/
│   └── config.json
├── README.md
└── CHANGELOG.md
```

公共函数是用户接口，私有函数仅供模块内部使用。测试、示例和文档随模块版本一起维护。

## 24.2 编写模块加载器

`AutomationToolbox.psm1`：

```powershell
$publicFiles = @(Get-ChildItem -Path "$PSScriptRoot/Public" -Filter '*.ps1' -ErrorAction Stop)
$privateFiles = @(Get-ChildItem -Path "$PSScriptRoot/Private" -Filter '*.ps1' -ErrorAction Stop)

foreach ($file in $privateFiles + $publicFiles) {
    try {
        . $file.FullName
    }
    catch {
        throw "加载模块文件失败：$($file.FullName)。$($_.Exception.Message)"
    }
}

Export-ModuleMember -Function $publicFiles.BaseName
```

先加载私有函数，再加载公共函数。加载错误应包含文件路径，便于定位缺失或语法错误。

## 24.3 统一公共命令

`Public/Get-FileReport.ps1`：

```powershell
function Get-FileReport {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [ValidateNotNullOrEmpty()]
        [string]$LiteralPath
    )

    $resolvedPath = Resolve-Path -LiteralPath $LiteralPath -ErrorAction Stop
    Write-ToolboxLog -Message "开始读取文件：$resolvedPath" -Level INFO

    Get-ChildItem -LiteralPath $resolvedPath -File | ForEach-Object {
        [PSCustomObject]@{
            Name          = $_.Name
            FullName      = $_.FullName
            Length        = $_.Length
            LastWriteTime = $_.LastWriteTime
        }
    }
}
```

`Private/Write-ToolboxLog.ps1`：

```powershell
function Write-ToolboxLog {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)][string]$Message,
        [ValidateSet('INFO', 'WARN', 'ERROR')][string]$Level = 'INFO'
    )

    $entry = '{0} [{1}] {2}' -f (Get-Date).ToString('o'), $Level, $Message
    Write-Verbose $entry
}
```

默认日志进入详细消息流。需要文件日志时，可由顶层脚本配置路径，私有函数只负责统一格式，避免每个命令独立决定全局日志策略。

## 24.4 创建模块清单

```powershell
New-ModuleManifest `
    -Path './AutomationToolbox/AutomationToolbox.psd1' `
    -RootModule 'AutomationToolbox.psm1' `
    -ModuleVersion '1.0.0' `
    -Author 'Your Name' `
    -Description 'PowerShell automation practice toolbox' `
    -PowerShellVersion '7.0' `
    -FunctionsToExport @('Get-FileReport', 'Get-SystemInspection', 'Test-Website')
```

测试导入：

```powershell
Import-Module './AutomationToolbox/AutomationToolbox.psd1' -Force
Get-Command -Module AutomationToolbox
Get-Help Get-FileReport -Full
```

`Get-SystemInspection` 依赖 Windows CIM，其他函数可跨平台。模块文档和测试应明确平台要求。

## 24.5 编写测试

`Tests/Get-FileReport.Tests.ps1`：

```powershell
BeforeAll {
    Import-Module "$PSScriptRoot/../AutomationToolbox.psd1" -Force
}

Describe 'Get-FileReport' {
    It '返回指定文件属性' {
        InModuleScope AutomationToolbox {
            Mock Write-ToolboxLog {}
            Mock Resolve-Path { '/test' }
            Mock Get-ChildItem {
                [PSCustomObject]@{
                    Name          = 'demo.txt'
                    FullName      = '/test/demo.txt'
                    Length        = 100
                    LastWriteTime = [datetime]'2026-01-01'
                }
            }

            $result = Get-FileReport -LiteralPath '/test'
            $result.Name | Should -Be 'demo.txt'
            $result.Length | Should -Be 100
            Should -Invoke Get-ChildItem -Times 1 -Exactly
        }
    }
}
```

运行全部测试：

```powershell
Invoke-Pester -Path './AutomationToolbox/Tests' -CI
Invoke-ScriptAnalyzer -Path './AutomationToolbox' -Recurse -EnableExit
```

除单元测试外，还应在临时目录中运行真实文件集成测试，并在 Windows 测试环境验证 CIM 命令。

## 24.6 文档与示例

模块 README 至少包含：

- 功能与平台要求。
- 安装和导入方式。
- 每个公共命令的参数与输出。
- 配置和日志说明。
- 测试方法。
- 安全与权限要求。
- 版本和变更记录。

公共函数使用注释型帮助：

```powershell
<#
.SYNOPSIS
生成目录中文件的结构化报告。

.PARAMETER LiteralPath
要读取的目录字面路径。

.EXAMPLE
Get-FileReport -LiteralPath ./data | Export-Csv ./report.csv -NoTypeInformation
#>
```

发布前逐一运行示例，避免文档参数和实际实现不一致。

## 24.7 持续集成与版本发布

CI 阶段：

```text
检出代码 → 安装固定策略的依赖 → 静态分析 → 单元测试 → 平台测试 → 打包验证
```

版本发布检查：

1. 更新 `ModuleVersion`。
2. 更新 `CHANGELOG.md`。
3. 验证 `FunctionsToExport`。
4. 在干净会话中导入。
5. 运行全部测试和分析。
6. 检查包中没有日志、状态文件、秘密和本地配置。
7. 创建 Git 标签。
8. 在批准的目标仓库发布。

```bash
git tag v1.0.0
```

发布命令中的 API Key 从受保护秘密注入，不写在工作流日志和命令历史中。

## 24.8 最终验收

完整工具箱应满足：

- 公共命令职责单一，命名一致。
- 私有实现不会意外导出。
- 结构化输出可以继续进入管道。
- 修改操作支持 `-WhatIf`。
- 错误包含目标和操作上下文。
- 日志不包含秘密。
- 核心逻辑具有正常和异常测试。
- CI 可以重复执行检查。
- 文档、示例、清单和代码版本一致。

## 24.9 继续扩展

- 添加任务配置验证和统一结果类型。
- 将文件整理和巡检报告纳入模块。
- 为不同平台提供适配层。
- 添加集成测试和发布前签名。
- 构建内部私有模块仓库。
- 使用语义化版本管理公共接口变更。

## 本章小结

通用工具箱将命令、模块、日志、测试、文档和发布流程整合起来。完成本项目后，你已经具备从单条命令到可维护 PowerShell 自动化模块的完整实践路径。
