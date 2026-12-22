# 第 2 章　搭建学习与工作环境

学习 PowerShell 的第一步，是建立一个稳定、方便观察和重复练习的环境。本章将安装 PowerShell 7，配置 Visual Studio Code，创建第一个脚本，并学习如何检查常见的环境问题。

## 学习目标

学完本章，你将能够：

- 安装并启动 PowerShell 7。
- 区分终端、Shell、编辑器和集成终端。
- 使用 VS Code 编辑和运行 PowerShell 代码。
- 执行第一批基础命令。
- 创建并运行 `.ps1` 脚本文件。
- 理解 Profile 的用途并完成简单配置。
- 收集排查环境问题所需的信息。

## 2.1 准备学习环境

本书推荐使用以下工具：

- **PowerShell 7**：执行命令和脚本。
- **终端**：输入命令并查看输出。
- **Visual Studio Code**：编写和管理脚本文件。
- **PowerShell 扩展**：为 VS Code 提供语法高亮、代码补全和调试等功能。

这些工具可以分别安装。终端并不是 PowerShell 本身，VS Code 也不能替代 PowerShell，它们共同组成学习和开发环境。

### 2.1.1 是否需要管理员权限

查看日期、当前目录和进程等入门命令通常不需要管理员权限。

以下操作可能需要更高权限：

- 为所有用户安装软件。
- 修改系统级设置。
- 管理某些 Windows 服务。
- 读取受保护的系统文件。
- 更改其他用户的配置。

学习阶段应优先使用普通权限。只有明确知道某项操作为什么需要管理员权限时，才使用提升权限的终端。

### 2.1.2 建立练习目录

建议在用户主目录下建立统一的学习目录：

```text
PowerShell-Learning/
├── Chapter01/
├── Chapter02/
├── Chapter03/
└── Practice/
```

将练习文件放在独立目录中，便于查找和备份，也能减少误操作其他文件的可能。

## 2.2 安装与启动 PowerShell

### 2.2.1 在 Windows 上安装

如果系统提供了 Windows Package Manager，可以在终端中运行：

```powershell
winget install --id Microsoft.PowerShell --source winget
```

安装完成后，关闭并重新打开终端，然后运行：

```powershell
pwsh
```

也可以从 PowerShell 官方发布页面下载安装包。组织环境中的安装方式可能受到软件管理策略限制，可以使用组织提供的软件中心或安装流程。

### 2.2.2 在 macOS 上安装

如果已经安装 Homebrew，可以运行：

```bash
brew install --cask powershell
```

安装完成后，在终端中运行：

```bash
pwsh
```

### 2.2.3 在 Linux 上安装

不同 Linux 发行版使用的软件包管理工具不同。应根据发行版选择微软官方文档提供的安装方式，安装完成后运行：

```bash
pwsh
```

### 2.2.4 确认 PowerShell 版本

进入 PowerShell 后运行：

```powershell
$PSVersionTable
```

重点查看：

```powershell
$PSVersionTable.PSVersion
$PSVersionTable.PSEdition
```

如果 `PSEdition` 显示为 `Core`，通常表示当前使用的是 PowerShell 7。

也可以不进入交互式会话，直接在系统终端中运行：

```bash
pwsh --version
```

### 2.2.5 `powershell` 与 `pwsh`

在 Windows 上，这两个命令可能同时存在：

```text
powershell   通常启动 Windows PowerShell 5.1
pwsh         通常启动 PowerShell 7
```

例如，先运行：

```powershell
powershell
```

再检查版本：

```powershell
$PSVersionTable.PSEdition
```

通常会看到 `Desktop`。

退出当前会话：

```powershell
exit
```

然后启动 PowerShell 7：

```powershell
pwsh
```

再次检查：

```powershell
$PSVersionTable.PSEdition
```

通常会看到 `Core`。

因此，排查问题时不能只描述“我打开了 PowerShell”，还需要提供具体版本和启动方式。

## 2.3 认识终端、控制台与 Shell

初学者经常把终端、PowerShell 和 VS Code 视为同一个工具。理解它们的职责，有助于判断问题发生在哪一层。

### 2.3.1 Shell

Shell 是解释和执行命令的程序。

PowerShell 是 Shell，CMD、Bash 和 Zsh 也是 Shell。不同 Shell 的语法和功能有所不同，例如：

```powershell
Get-Date
```

这是 PowerShell 命令，不能直接当作 Bash 语法使用。

### 2.3.2 终端

终端提供输入和输出界面。你可以在终端中：

- 输入命令。
- 查看命令输出。
- 查看错误信息。
- 切换目录。
- 启动不同的 Shell。

Windows Terminal、macOS 的“终端”以及许多 Linux 终端程序，都可以启动 PowerShell。

### 2.3.3 编辑器

编辑器用于创建和修改文件。VS Code 是编辑器，同时提供扩展、调试和版本管理等功能。

一个 `.ps1` 文件可以用 VS Code 编写，然后在独立终端中运行。文件的运行结果不取决于它是否由 VS Code 创建。

### 2.3.4 集成终端

VS Code 内置了集成终端，可以在编辑代码的窗口中直接运行命令。

因此，VS Code 中可能同时存在两种 PowerShell 会话：

- PowerShell 扩展启动的会话，用于语言服务和调试。
- 集成终端中的 PowerShell 会话，用于交互执行命令。

它们的版本和启动配置可能不同，遇到问题时应分别检查。

## 2.4 配置 Visual Studio Code

### 2.4.1 安装 VS Code

Windows 用户可以使用：

```powershell
winget install --id Microsoft.VisualStudioCode --source winget
```

也可以从 VS Code 官方网站下载安装包。macOS 和 Linux 用户可以选择对应平台的安装方式。

### 2.4.2 安装 PowerShell 扩展

安装 VS Code 后：

1. 打开扩展面板。
2. 搜索 `PowerShell`。
3. 找到发布者为 Microsoft 的 PowerShell 扩展。
4. 单击“安装”。

安装完成后，打开 `.ps1` 文件时，扩展会提供：

- 语法高亮。
- 命令和参数补全。
- 语法检查。
- 脚本分析。
- 断点调试。
- 命令帮助集成。

### 2.4.3 创建学习目录

在 PowerShell 中运行：

```powershell
New-Item `
    -ItemType Directory `
    -Path "$HOME/PowerShell-Learning/Chapter02" `
    -Force
```

这里使用了反引号 `` ` `` 将一条命令分成多行。也可以直接写成一行：

```powershell
New-Item -ItemType Directory -Path "$HOME/PowerShell-Learning/Chapter02" -Force
```

进入目录：

```powershell
Set-Location "$HOME/PowerShell-Learning/Chapter02"
```

确认当前位置：

```powershell
Get-Location
```

如果 `code` 命令已经加入系统路径，可以运行：

```powershell
code .
```

其中的句点表示当前目录。VS Code 将打开 `Chapter02` 文件夹。

### 2.4.4 在 VS Code 中运行代码

创建一个名为 `first-script.ps1` 的文件，输入：

```powershell
Get-Date
```

保存后，可以使用以下方式运行：

- 单击编辑器右上角的运行按钮。
- 按 `F5` 运行或调试当前脚本。
- 选中部分代码后按 `F8`，只运行选中内容。
- 在集成终端中手动执行脚本。

练习阶段建议同时使用编辑器和集成终端。这样既能观察脚本运行，也能理解每条命令的实际执行位置。

## 2.5 执行第一批基础命令

本节命令都可以在交互式 PowerShell 会话中运行。

### 2.5.1 获取当前日期和时间

```powershell
Get-Date
```

输出类似：

```text
2026年12月22日 10:30:00
```

实际格式会受到操作系统和区域设置影响。

`Get-Date` 返回日期和时间对象，而不仅是屏幕上的一段文字。后续可以读取其中的年、月、日等属性。

### 2.5.2 查看当前位置

```powershell
Get-Location
```

当前位置决定了使用相对路径时，PowerShell 从哪里开始查找文件。

例如：

```powershell
Get-ChildItem
```

没有指定路径时，它默认查看当前位置。

### 2.5.3 查看目录内容

```powershell
Get-ChildItem
```

只查看当前目录中的文件：

```powershell
Get-ChildItem -File
```

只查看目录：

```powershell
Get-ChildItem -Directory
```

查看指定路径：

```powershell
Get-ChildItem -Path $HOME
```

### 2.5.4 查看当前进程

```powershell
Get-Process
```

只查看指定名称的进程：

```powershell
Get-Process -Name pwsh
```

如果存在多个同名进程，命令可能返回多个对象。这是 PowerShell 中很常见的现象：一条命令可以返回零个、一个或多个结果。

### 2.5.5 查看环境信息

```powershell
$PSVersionTable
```

`$PSVersionTable` 是 PowerShell 自动提供的变量，不需要手动创建。

## 2.6 提高交互操作效率

### 使用方向键调取历史命令

按向上方向键，可以逐条查看之前执行过的命令。找到后按回车即可重新执行。

重新执行前应先检查命令内容，尤其是包含删除、移动和系统设置的命令。

### 使用 Tab 补全

输入命令的一部分后按 Tab：

```powershell
Get-Ch
```

PowerShell 会尝试补全命令名称。Tab 也可用于补全参数和路径。

如果存在多个候选项，可以连续按 Tab 切换。

### 中断当前操作

如果命令运行时间过长，或者需要停止当前输入，可以按：

```text
Ctrl+C
```

这会请求中断当前操作。某些命令在收到中断请求后，还需要短暂时间完成清理。

### 清空屏幕

```powershell
Clear-Host
```

清屏只改变终端显示，不会删除变量、文件或之前的命令结果。

### 退出会话

```powershell
exit
```

## 2.7 创建第一个脚本文件

交互式命令适合即时操作，脚本文件适合保存和重复执行。

### 2.7.1 编写脚本

在 `Chapter02` 目录中创建 `first-script.ps1`，输入：

```powershell
$currentTime = Get-Date
$currentLocation = Get-Location
$version = $PSVersionTable.PSVersion

Write-Host "当前时间：$currentTime"
Write-Host "当前位置：$currentLocation"
Write-Host "PowerShell 版本：$version"
```

这段脚本完成三项工作：

1. 将当前时间保存到变量。
2. 将当前位置保存到变量。
3. 将 PowerShell 版本保存到变量。

随后使用 `Write-Host` 将信息显示到终端。

双引号中的 `$currentTime` 等变量会被替换为变量值，这种写法称为字符串插值。第 5 章会详细介绍。

### 2.7.2 确认脚本位置

在集成终端中运行：

```powershell
Get-Location
Get-ChildItem
```

确认终端位于脚本所在目录，并且可以看到 `first-script.ps1`。

### 2.7.3 运行脚本

```powershell
./first-script.ps1
```

在 Windows 中也可以使用反斜杠：

```powershell
.\first-script.ps1
```

如果脚本位于其他目录，可以使用完整路径：

```powershell
& "$HOME/PowerShell-Learning/Chapter02/first-script.ps1"
```

这里的 `&` 是调用运算符。当脚本路径保存在变量中，或者路径包含空格并写在引号中时，可以使用它执行脚本。

### 2.7.4 修改并重新运行

将脚本中的输出文字改为：

```powershell
Write-Host "你好，PowerShell！"
Write-Host "现在的时间是：$currentTime"
Write-Host "脚本所在的工作目录：$currentLocation"
Write-Host "当前 PowerShell 版本：$version"
```

保存文件，再次运行：

```powershell
./first-script.ps1
```

脚本的基本工作流程就是：**编辑、保存、运行、观察结果、继续修改。**

## 2.8 脚本无法运行时检查执行策略

在 Windows 上运行本地脚本时，可能看到与执行策略有关的错误。

先查看当前设置：

```powershell
Get-ExecutionPolicy -List
```

执行策略用于控制哪些配置文件和脚本可以运行。它不是完整的安全边界，也不能替代对脚本来源和内容的检查。

对于个人学习环境，可以了解 `CurrentUser` 作用域下的 `RemoteSigned` 设置：

```powershell
Set-ExecutionPolicy `
    -Scope CurrentUser `
    -ExecutionPolicy RemoteSigned
```

其基本含义是：

- 本地创建的脚本可以运行。
- 从网络来源获得的脚本可能需要数字签名。

修改前应查看已有设置。如果设备由组织管理，执行策略可能由组策略统一配置，应遵循组织的安全要求。

macOS 和 Linux 不使用 Windows PowerShell 的这套执行策略。脚本文件是否可运行，还可能受到文件权限和调用方式影响。第 9 章会进一步讨论脚本执行与参数设计。

## 2.9 管理 PowerShell 配置文件 Profile

Profile 是 PowerShell 启动时可以自动加载的脚本，适合保存个人化设置。

### 2.9.1 查看 Profile 路径

```powershell
$PROFILE
```

默认情况下，`$PROFILE` 表示“当前用户、当前主机”的 Profile。

PowerShell 还存在其他作用范围的 Profile，例如：

```powershell
$PROFILE.CurrentUserCurrentHost
$PROFILE.CurrentUserAllHosts
$PROFILE.AllUsersCurrentHost
$PROFILE.AllUsersAllHosts
```

学习阶段优先使用当前用户的 Profile，避免影响其他用户。

### 2.9.2 检查 Profile 是否存在

```powershell
Test-Path $PROFILE
```

返回：

- `True`：文件存在。
- `False`：文件不存在。

### 2.9.3 创建 Profile

如果文件不存在，可以运行：

```powershell
New-Item -ItemType File -Path $PROFILE -Force
```

然后使用 VS Code 打开：

```powershell
code $PROFILE
```

添加：

```powershell
Write-Host "PowerShell 学习环境已就绪"
```

保存文件并重新启动 PowerShell。如果 Profile 被正常加载，就会看到这条提示。

### 2.9.4 在当前会话中重新加载

不重新启动终端，也可以运行：

```powershell
. $PROFILE
```

句点加空格表示在当前会话中加载脚本，这种操作称为点源引用。后续章节会介绍它与普通脚本调用的区别。

### 2.9.5 Profile 中适合放什么

适合放置：

- 简短的启动提示。
- 个人常用目录设置。
- 常用模块导入。
- 个人函数和别名。
- 终端显示设置。

应谨慎放置：

- 耗时很长的网络请求。
- 每次启动都会修改系统状态的操作。
- 没有错误处理的外部程序调用。
- 明文密码和访问令牌。

如果 Profile 中的命令失败，PowerShell 仍可能启动，但每次启动都会出现错误。因此，修改 Profile 后应重新打开会话进行检查。

## 2.10 建立环境检查清单

遇到“命令找不到”“脚本无法运行”或“VS Code 行为异常”时，先收集以下信息。

### PowerShell 版本

```powershell
$PSVersionTable
```

### 当前工作目录

```powershell
Get-Location
```

### PowerShell 可执行文件位置

```powershell
Get-Command pwsh -ErrorAction SilentlyContinue
```

在 Windows 上还可以检查：

```powershell
Get-Command powershell -ErrorAction SilentlyContinue
```

### VS Code 命令是否可用

```powershell
Get-Command code -ErrorAction SilentlyContinue
```

### 执行策略

Windows 环境中运行：

```powershell
Get-ExecutionPolicy -List
```

记录信息时，应保留完整错误消息，而不仅是“运行失败”。错误消息通常包含出错命令、位置和原因，是排查问题的重要依据。

## 2.11 常见问题

### 输入 `pwsh` 后提示找不到命令

可能原因包括：

- PowerShell 7 尚未安装。
- 安装后终端没有重新启动。
- 可执行文件目录没有加入 `PATH`。
- 当前机器只有 Windows PowerShell 5.1。

先确认安装状态，再重新打开终端。

### VS Code 中的版本与终端不同

分别在这两个会话中运行：

```powershell
$PSVersionTable
Get-Process -Id $PID
```

`$PID` 表示当前 PowerShell 进程的 ID。结合版本和进程信息，可以确认 VS Code 实际启动的程序。

### 提示无法加载脚本，因为禁止运行脚本

检查：

```powershell
Get-ExecutionPolicy -List
```

同时确认脚本路径、文件来源和组织策略，不要只根据错误标题反复重新运行脚本。

### 输入 `code .` 后提示找不到 `code`

VS Code 可能已经安装，但 `code` 命令没有加入 `PATH`。可以先直接启动 VS Code，再通过“打开文件夹”选择学习目录。

### 中文显示异常

先区分是脚本文件编码、终端显示，还是外部程序输出编码导致的问题。PowerShell 7 通常使用 UTF-8，但旧程序、旧脚本和不同操作系统仍可能存在编码差异。第 14 章会专门介绍文本编码。

### 修改 Profile 后没有生效

检查：

1. 修改的是否为当前会话使用的 Profile。
2. 文件是否保存。
3. 是否重新启动会话或执行 `. $PROFILE`。
4. Profile 是否在执行过程中报错。
5. 执行策略是否允许加载该文件。

## 2.12 随堂练习

### 练习 1：确认环境

分别在独立终端和 VS Code 集成终端中运行：

```powershell
$PSVersionTable.PSVersion
$PSVersionTable.PSEdition
Get-Location
```

记录结果并比较是否一致。

### 练习 2：创建学习目录

创建以下目录：

```text
PowerShell-Learning/
├── Chapter02/
└── Practice/
```

进入 `Chapter02`，使用 `Get-Location` 确认当前位置。

### 练习 3：编写环境信息脚本

创建 `environment-info.ps1`，使其显示：

- 一条欢迎信息。
- 当前日期和时间。
- 当前工作目录。
- PowerShell 版本。
- 当前用户主目录。

提示：用户主目录可以通过 `$HOME` 获取。

### 练习 4：重复运行

1. 运行 `environment-info.ps1`。
2. 使用 `Set-Location` 切换到另一个目录。
3. 再次通过完整路径运行脚本。
4. 比较两次输出中的当前工作目录。

通过这个练习观察：**脚本文件的位置和脚本运行时的当前工作目录可以是不同的。**

### 练习 5：配置 Profile

1. 查看 `$PROFILE`。
2. 检查文件是否存在。
3. 创建或打开 Profile。
4. 添加一条个人欢迎信息。
5. 重新启动 PowerShell并检查结果。

## 本章小结

- PowerShell 是 Shell，终端负责交互界面，VS Code 用于编辑和调试。
- `pwsh` 通常启动 PowerShell 7，`powershell` 通常启动 Windows PowerShell 5.1。
- `$PSVersionTable` 用于查看当前 PowerShell 环境。
- `Get-Location` 用于确认当前工作目录。
- `.ps1` 文件用于保存可以重复执行的 PowerShell 脚本。
- Tab 补全、历史命令和 `Ctrl+C` 是常用的交互操作。
- Windows 执行策略可能影响脚本运行，应先查看设置和完整错误信息。
- Profile 可以保存个人启动配置，但应保持简单、可靠。
- 排查环境问题时，应记录版本、目录、命令来源和完整错误消息。

下一章将学习 PowerShell 最重要的探索工具：`Get-Command`、`Get-Help` 和 `Get-Member`。掌握它们之后，就可以通过帮助系统主动寻找命令，而不必依赖死记命令清单。
