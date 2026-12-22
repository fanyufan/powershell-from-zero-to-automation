# 第 1 章　为什么学习 PowerShell

每天使用计算机时，我们经常会重复一些操作：整理文件、检查系统状态、导出数据、运行程序、生成报告。这些操作单独看起来并不复杂，但重复执行会消耗时间，也容易因遗漏步骤而出错。

PowerShell 可以将这些操作记录为命令和脚本，让计算机按照既定步骤重复执行。本书将从最简单的命令开始，逐步学习如何编写可靠的自动化工具。

## 学习目标

学完本章，你将能够：

- 说明 PowerShell 适合解决哪些问题。
- 理解从手工操作到自动化的基本过程。
- 初步认识命令、对象、属性和管道。
- 了解 PowerShell 在不同操作系统中的使用场景。
- 区分 Windows PowerShell 与 PowerShell 7。
- 运行第一段 PowerShell 示例，并解释它的基本作用。

## 1.1 从重复操作到自动化

假设下载目录中积累了大量文件，其中包含文档、图片、压缩包和安装程序。现在需要完成以下工作：

1. 找出所有图片文件。
2. 按修改日期进行分类。
3. 将图片移动到对应目录。
4. 记录哪些文件被移动。
5. 如果发现重名文件，暂停处理并给出提示。

如果只有几个文件，手工操作可能更方便。如果文件数量很多，而且每周都要处理一次，就值得考虑自动化。

### 1.1.1 描述任务

自动化之前，首先要把任务描述清楚。一个任务通常包含四个部分：

- **输入**：任务处理什么，例如下载目录中的文件。
- **规则**：如何处理，例如按扩展名和修改日期分类。
- **输出**：得到什么结果，例如分类后的目录和处理清单。
- **异常处理**：出现问题时怎么办，例如目标目录不存在或文件重名。

以文件整理为例，可以写成：

```text
输入：下载目录中的图片文件
规则：按照修改年份和月份分类
输出：保存到 Pictures/年份/月份 目录
异常：遇到重名文件时跳过，并写入处理日志
```

这段描述还不涉及任何 PowerShell 语法，却已经确定了自动化脚本需要完成的工作。

### 1.1.2 从手工步骤到脚本

编写自动化脚本通常经历以下过程：

1. 手工完成一次任务。
2. 将操作拆分为明确的步骤。
3. 找到每个步骤对应的命令。
4. 先用少量测试数据验证命令。
5. 将命令组合成脚本。
6. 添加参数检查、错误处理和运行日志。
7. 重复运行并检查结果。

刚开始学习时，不必急于编写很长的脚本。先让一个命令得到正确结果，再组合第二个命令，通常更容易理解和排查问题。

## 1.2 PowerShell 能做什么

PowerShell 既是一种命令行 Shell，也是一种脚本语言。你可以直接在终端中输入命令，也可以将命令保存到 `.ps1` 文件中重复执行。

它的常见应用包括以下几类。

### 文件与目录管理

- 批量查找文件。
- 按名称、类型或日期整理文件。
- 批量创建目录。
- 检查文件大小和修改时间。
- 计算文件哈希，用于校验文件内容。

### 系统管理

- 查看和管理进程。
- 查看和管理 Windows 服务。
- 收集操作系统、磁盘和环境信息。
- 查询事件日志。
- 在多台计算机上执行管理命令。

### 数据处理

- 读取文本文件。
- 导入和导出 CSV。
- 处理 JSON 和 XML。
- 筛选、排序、分组和统计数据。
- 生成结构化报表。

### Web 与 API 自动化

- 请求网页和下载文件。
- 调用 REST API。
- 提交查询参数和 JSON 数据。
- 定期采集数据。
- 检查网站或接口是否可用。

### 定时任务与监控

- 定期检查磁盘空间。
- 监控网站状态。
- 定时备份指定目录。
- 生成系统巡检报告。
- 将脚本配置为计划任务。

这些应用的共同点是：**任务具有明确的输入、处理规则和输出，而且可能需要重复执行。**

### 示例：查看进程信息

下面是一段简单的 PowerShell 命令：

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 5
```

它由三个命令组成：

- `Get-Process`：获取当前进程。
- `Sort-Object`：按照指定属性排序。
- `Select-Object`：选择指定数量的结果。

这里的 `CPU` 表示进程累计使用的处理器时间，单位通常为秒。因此，这段命令查找的是**累计处理器时间较高的五个进程**，而不是实时 CPU 使用率最高的进程。

命令中的竖线 `|` 称为管道符。它把前一个命令的结果交给后一个命令继续处理。

即使暂时不了解完整语法，也可以大致读出这段命令的意图：获取进程、排序、选取前五个结果。清晰的命令命名是 PowerShell 的重要特点。

## 1.3 PowerShell 与传统命令行的区别

学习 PowerShell 时，最需要建立的概念是：**许多命令返回的是对象，而对象可以携带多种信息。**

### 1.3.1 什么是对象

在 PowerShell 中，一个文件可以表示为一个对象。这个对象可能包含：

- `Name`：文件名。
- `FullName`：完整路径。
- `Length`：文件大小。
- `Extension`：扩展名。
- `CreationTime`：创建时间。
- `LastWriteTime`：最后修改时间。

这些信息称为对象的**属性**。

运行：

```powershell
Get-ChildItem
```

屏幕上会看到文件和目录列表。这个列表是 PowerShell 为对象生成的可读视图，对象本身还可能包含更多没有显示出来的属性。

例如：

```powershell
Get-ChildItem |
    Select-Object Name, Length, LastWriteTime
```

这条命令只选择名称、大小和最后修改时间三个属性。

### 1.3.2 什么是管道

管道用于连接命令：

```powershell
第一个命令 | 第二个命令 | 第三个命令
```

可以把它理解为一条处理流水线：

```text
获取数据 → 筛选数据 → 处理数据 → 输出结果
```

例如：

```powershell
Get-ChildItem -Path $HOME -File |
    Where-Object Length -GT 1MB |
    Sort-Object Length -Descending
```

这段命令依次完成：

1. 获取用户主目录中的文件。
2. 找出大小超过 1 MB 的文件。
3. 按文件大小从大到小排序。

其中，`$HOME` 是 PowerShell 提供的自动变量，通常表示当前用户的主目录。变量将在第 5 章详细介绍。

### 1.3.3 对象带来的便利

如果命令只返回一段文本，后续命令通常需要分析空格、列位置和字符格式，才能提取其中的信息。

使用对象时，可以直接根据属性名称处理数据：

```powershell
Where-Object Length -GT 1MB
Sort-Object LastWriteTime
Select-Object Name, Extension
```

这使得命令组合更直观，也减少了对显示格式的依赖。

不过，最终展示在屏幕上的内容仍然可以转换为文本。例如生成日志、保存报表或将结果交给其他程序时，就可能需要文本、CSV 或 JSON。后续章节会分别介绍这些格式。

## 1.4 Windows、macOS 与 Linux 中的 PowerShell

PowerShell 7 可以运行在 Windows、macOS 和多种 Linux 发行版上。

### 跨平台的核心能力

以下能力在不同操作系统中基本一致：

- 变量和运算符。
- 条件判断与循环。
- 函数和脚本。
- 对象与管道。
- 文件和目录处理。
- CSV、JSON 等数据处理。
- HTTP 请求与 API 调用。

例如，下面的命令在多个平台上都可以使用：

```powershell
Get-Date
Get-Process
Get-ChildItem
```

### 平台专属功能

有些管理功能依赖操作系统提供的能力。例如：

- Windows 注册表。
- Windows 服务管理。
- Windows 事件日志。
- Active Directory 管理。
- Linux 系统服务及权限体系。
- macOS 的特定系统配置工具。

因此，判断一个示例能否跨平台运行时，需要区分：

1. 示例使用的是 PowerShell 核心语言。
2. 示例是否调用了某个操作系统专属功能。

本书以 Windows 自动化为主要实践场景。涉及平台专属功能时，会在正文中标明适用范围。

## 1.5 Windows PowerShell 与 PowerShell 7

学习过程中，你可能会看到两个名称：

- **Windows PowerShell**，常见版本为 5.1。
- **PowerShell**，通常指 PowerShell 7 及后续版本。

### 主要区别

**Windows PowerShell 5.1**

- 随 Windows 提供。
- 只能运行在 Windows 上。
- 基于 .NET Framework。
- 常见于旧教程、旧脚本和部分企业环境。
- 启动命令通常是 `powershell`。

**PowerShell 7.x**

- 可以安装在 Windows、macOS 和 Linux 上。
- 基于现代 .NET。
- 增加了新的语言特性和命令改进。
- 启动命令通常是 `pwsh`。

在 Windows 上，两者可以同时安装。启动命令不同，因此应注意当前打开的究竟是哪一个版本。

### 查看当前版本

运行：

```powershell
$PSVersionTable
```

你会看到类似下面的信息：

```text
Name                           Value
----                           -----
PSVersion                      7.x.x
PSEdition                      Core
OS                             ...
Platform                       ...
```

具体输出取决于安装版本和操作系统。

重点关注两个字段：

- `PSVersion`：PowerShell 版本。
- `PSEdition`：版本类别。`Core` 通常表示 PowerShell 7，`Desktop` 通常表示 Windows PowerShell 5.1。

也可以单独查看：

```powershell
$PSVersionTable.PSVersion
$PSVersionTable.PSEdition
```

本书的新示例以 PowerShell 7.x 为主。遇到 Windows PowerShell 5.1 中行为不同的语法或命令时，会单独说明。

## 1.6 第一个自动化案例预览

下面尝试完成一个小任务：找出用户主目录中最大的五个文件。

运行：

```powershell
Get-ChildItem -Path $HOME -File |
    Sort-Object Length -Descending |
    Select-Object -First 5 Name, Length
```

### 第一步：获取文件

```powershell
Get-ChildItem -Path $HOME -File
```

- `Get-ChildItem` 获取目录中的项目。
- `-Path $HOME` 指定用户主目录。
- `-File` 表示只返回文件。

这里没有使用 `-Recurse`，所以只检查主目录本身，不继续搜索子目录。

### 第二步：按大小排序

```powershell
Sort-Object Length -Descending
```

- `Length` 是文件对象的大小属性。
- `-Descending` 表示降序排列，也就是从大到小。

### 第三步：选择结果

```powershell
Select-Object -First 5 Name, Length
```

- `-First 5` 表示只保留前五个对象。
- `Name, Length` 表示只显示文件名和大小。

`Length` 的数值以字节为单位。学习后续章节后，你可以将结果转换为更易读的 KB、MB 或 GB，也可以保存为 CSV 报表。

### 将命令保存为脚本

把完整命令保存到 `find-large-files.ps1` 文件中，就得到了第一个脚本。脚本的价值在于：处理步骤被保存下来，可以重复运行、继续修改，也可以交给其他人使用。

目前只需理解这段命令的处理流程。文件管理、排序、选择和脚本运行方式都会在后续章节详细介绍。

## 1.7 常见问题

### 没有编程基础，可以学习 PowerShell 吗？

可以。PowerShell 允许从单条命令开始。先学习如何获取信息、筛选结果和组合命令，再逐步学习变量、条件和函数，会比直接阅读复杂脚本更容易。

### 学习 PowerShell 前必须掌握 CMD 吗？

不需要。PowerShell 有自己的命令体系、语法和帮助系统。了解 CMD 有助于维护旧批处理文件，但不是学习本书的前置条件。

### 是否需要背下大量命令？

不需要。更重要的是掌握探索方法：

- 用 `Get-Command` 查找命令。
- 用 `Get-Help` 学习命令。
- 用 `Get-Member` 查看命令结果。

第 3 章会专门介绍这三个工具。

### 图形界面和 PowerShell 应该如何选择？

可以根据任务选择工具。一次性、操作路径不固定的任务，图形界面可能更直观；重复执行、批量处理、需要记录过程的任务，通常更适合使用脚本。

### 所有任务都应该自动化吗？

可以先考虑任务频率、步骤稳定性、操作风险和验证成本。步骤尚不明确的任务，适合先手工执行并整理规则；高风险操作则需要充分的测试、预览和恢复方案。

## 1.8 随堂练习

### 练习 1：分析一项重复任务

选择一项你经常执行的计算机操作，回答：

1. 输入是什么？
2. 需要经过哪些处理步骤？
3. 最终输出是什么？
4. 可能出现哪些异常？
5. 如何确认任务执行成功？

### 练习 2：确认运行环境

在 PowerShell 中运行：

```powershell
$PSVersionTable
```

记录：

- `PSVersion`
- `PSEdition`
- `OS`

然后判断自己使用的是 Windows PowerShell 还是 PowerShell 7。

### 练习 3：观察对象属性

运行：

```powershell
Get-ChildItem |
    Select-Object -First 5 Name, Length, LastWriteTime
```

回答：

1. `Get-ChildItem` 的作用是什么？
2. 管道符将结果传递给了哪个命令？
3. 输出中显示了哪些属性？
4. `Length` 对目录项目可能为什么显示为空？

### 练习 4：修改案例

修改 1.6 节中的命令，使其：

1. 显示最大的三个文件。
2. 额外显示文件的完整路径 `FullName`。
3. 按最后修改时间 `LastWriteTime` 降序排列。

每次只修改一处，观察输出变化。

## 本章小结

- PowerShell 既可以交互执行命令，也可以运行脚本。
- 自动化任务通常包含输入、处理规则、输出和异常处理。
- PowerShell 命令可以返回对象，属性用于描述对象的信息。
- 管道将一个命令的结果传递给另一个命令继续处理。
- PowerShell 7 支持多个操作系统，但部分管理功能依赖具体平台。
- Windows PowerShell 5.1 和 PowerShell 7 是学习和实践中经常遇到的两类环境。
- 开始学习时，应先理解命令意图，再逐步掌握语法和细节。

下一章将搭建 PowerShell 学习环境，使用 VS Code 创建并运行第一个脚本文件。
