# 第三篇写作指南：编写可靠的脚本

本篇帮助读者把语言知识转化为可复用工具：设计脚本参数、编写高级函数、处理错误、调试代码，并使用模块组织公共接口和内部实现。

示例应优先输出结构化对象，修改操作应支持 `-WhatIf`，错误消息应包含操作和目标上下文。

## 第 9 章　从命令到脚本

### 学习目标

- 创建高级脚本并定义参数接口。
- 使用参数类型、默认值和验证属性。
- 使用参数集表达互斥输入。
- 处理脚本路径、输出和变量作用域。
- 区分普通调用与点源引用。

### 核心示例

```powershell
[CmdletBinding()]
param(
    [Parameter(Mandatory)]
    [ValidateNotNullOrEmpty()]
    [string]$Path,

    [ValidateRange(1, 100)]
    [int]$Top = 10
)
```

使用 `$PSScriptRoot` 定位脚本附带文件，使用 `$PSCmdlet.ParameterSetName` 区分调用方式。

### 练习重点

- 将固定命令改为参数化脚本。
- 验证空值、范围和允许值。
- 从不同工作目录运行脚本。
- 检查意外输出和作用域影响。

## 第 10 章　编写可复用函数

### 学习目标

- 使用“动词—名词”命名函数。
- 创建高级函数并输出结构化对象。
- 支持按值或按属性名接收管道输入。
- 使用 `begin`、`process`、`end`。
- 使用 `ShouldProcess` 支持模拟执行。

### 核心示例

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

编写文件报告函数，并为测试目录中的删除函数加入 `SupportsShouldProcess`。

### 练习重点

- 将重复代码提取为单一职责函数。
- 验证多个管道输入。
- 使用 `Write-Verbose` 输出诊断信息。
- 确认 `-WhatIf` 不产生实际修改。

## 第 11 章　错误处理与调试

### 学习目标

- 区分终止错误与非终止错误。
- 使用 `$Error`、`$?` 和 `$LASTEXITCODE`。
- 使用 `try`、`catch`、`finally`。
- 使用 `ErrorAction` 控制错误行为。
- 使用 VS Code 断点和变量观察调试。

### 核心示例

```powershell
try {
    Get-Content './missing.txt' -ErrorAction Stop
}
catch {
    Write-Error "读取失败：$($_.Exception.Message)"
}
finally {
    Write-Verbose '清理完成'
}
```

演示特定异常、显式 `throw`、外部程序退出码和 `Set-StrictMode`。

### 练习重点

- 分别验证成功和失败路径。
- 捕获文件、配置和外部程序错误。
- 在 `finally` 中释放资源。
- 使用条件断点排查循环状态。

## 第 12 章　模块与代码组织

### 学习目标

- 创建 `.psm1` 脚本模块和 `.psd1` 清单。
- 导入、重新加载、查看和移除模块。
- 控制公共函数导出。
- 使用模块搜索路径和 PowerShell Gallery。
- 组织公共函数、私有函数和测试文件。

### 核心示例

```powershell
Import-Module './FileTools/FileTools.psd1' -Force
Get-Command -Module FileTools
Get-Module FileTools | Select-Object Name, Version, Path
```

创建 `FileTools` 模块，使用 `Export-ModuleMember` 和清单明确公共接口。

### 练习重点

- 将函数拆分到模块。
- 隐藏内部辅助函数。
- 修改代码后验证实际加载路径。
- 检查模块依赖和版本信息。

## 第三篇综合实践：构建文件工具模块

读者创建 `FileTools` 模块，至少包含：

- `Get-FileReport`：输出文件结构化信息。
- `Get-LargestFile`：按大小返回指定数量的文件。
- `ConvertTo-Megabyte`：支持管道输入的单位转换。
- 私有路径验证函数。
- 一个支持 `-WhatIf` 的测试文件修改命令。

要求：

1. 提供模块清单、版本和导出列表。
2. 参数具有类型和必要验证。
3. 文件错误使用 `try/catch` 处理。
4. 函数输出可继续排序、筛选和导出。
5. 提供注释型帮助和手动验证记录。

## 第三篇完成标准

读者能够独立回答：

- 脚本接口如何防止无效输入？
- 函数如何支持单项和多项管道输入？
- 为什么 `try` 中常需要 `-ErrorAction Stop`？
- 如何避免业务输出被日志或状态值污染？
- 如何区分模块公共接口与内部实现？
- 如何确认当前加载的是哪个模块版本？

完成这些目标后，进入第四篇，把脚本能力应用于文件、数据、操作系统和远程任务。
