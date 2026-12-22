# 第一篇写作指南：初识 PowerShell

本篇帮助零基础读者完成三个目标：理解 PowerShell 的用途、搭建可用环境、学会借助帮助系统自主探索命令。

每章统一采用“学习目标—正文与示例—常见问题—随堂练习—本章小结”的结构。示例优先使用完整命令名，涉及平台差异时明确标注。

## 第 1 章　为什么学习 PowerShell

### 学习目标

- 说明 PowerShell 适合解决哪些问题。
- 理解从手工操作到自动化的基本思路。
- 初步认识命令、对象和管道。
- 区分 Windows PowerShell 与 PowerShell 7。
- 判断自己的学习环境和实践方向。

### 核心示例

- 分析批量文件整理任务的输入、规则、输出和异常。
- 使用 `Get-Process`、`Sort-Object` 和 `Select-Object` 观察命令组合。
- 使用 `$PSVersionTable` 查看版本。
- 使用 `Get-ChildItem` 查找用户主目录中最大的五个文件。

### 练习重点

- 描述一项重复任务。
- 识别 PowerShell 版本。
- 修改文件查询示例并观察输出变化。

## 第 2 章　搭建学习与工作环境

### 学习目标

- 安装并启动 PowerShell 7。
- 区分终端、Shell 和编辑器。
- 使用 VS Code 编写并运行 PowerShell 命令。
- 创建并运行第一个脚本。
- 理解 Profile 的用途。
- 收集排查环境问题所需的信息。

### 核心示例

- 使用 `pwsh` 启动 PowerShell 7。
- 使用 `$PSVersionTable` 确认版本。
- 创建 `PowerShell-Learning` 学习目录。
- 创建并运行 `first-script.ps1`。
- 使用 `Get-ExecutionPolicy -List` 检查 Windows 执行策略。
- 使用 `$PROFILE` 创建简单的个人配置。

### 练习重点

- 比较独立终端和 VS Code 中的运行环境。
- 创建 `environment-info.ps1`。
- 从不同工作目录运行同一个脚本。
- 配置并验证 Profile。

## 第 3 章　掌握命令与帮助系统

### 学习目标

- 识别 Cmdlet、参数和参数值。
- 根据“动词—名词”规则推测命令用途。
- 使用 `Get-Command` 查找命令。
- 使用 `Get-Help` 阅读语法和示例。
- 使用 `Get-Member` 探索命令结果。
- 理解别名，并在脚本中使用完整命令名。
- 借助帮助系统独立解决简单问题。

### 核心示例

```powershell
Get-Verb
Get-Command -Noun Service
Get-Help Get-ChildItem -Examples
Get-Help Get-ChildItem -Parameter Path
Get-Date | Get-Member
Get-Alias -Definition Get-ChildItem
```

通过“获取文件并显示名称、大小和修改时间”案例串联三个探索工具：

```powershell
Get-ChildItem -Path $HOME -File |
    Select-Object Name, Length, LastWriteTime
```

### 练习重点

- 按动词或名词搜索命令。
- 阅读命令示例和指定参数帮助。
- 探索日期、进程和文件对象的属性。
- 仅通过命令搜索和帮助系统完成新任务。

## 第一篇综合实践：制作系统信息探索卡

读者只使用前三章介绍的内容，完成一份简单报告，包含：

- 当前日期和时间。
- 当前 PowerShell 版本。
- 当前工作目录。
- 当前目录中的文件列表。
- 文件名称、大小和修改时间。
- 当前进程列表。
- 任意一个进程对象的主要属性。

要求：

1. 将命令保存为 `system-exploration.ps1`。
2. 使用完整命令名。
3. 在脚本中标明每条命令的用途。
4. 记录至少一次使用 `Get-Command`、`Get-Help` 或 `Get-Member` 解决问题的过程。
5. 重新运行脚本，确认可以稳定得到结果。

## 第一篇完成标准

读者能够独立回答：

- 我使用的是哪个 PowerShell 版本？
- 当前命令在哪个目录执行？
- 如何查找完成某项任务的命令？
- 如何查看命令的参数和示例？
- 如何知道命令结果中有哪些属性？
- 如何将一组命令保存为脚本并重复运行？

完成这些目标后，进入第二篇，学习对象、管道、变量、数据结构和流程控制。
