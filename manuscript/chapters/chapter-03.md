# 第 3 章　掌握命令与帮助系统

面对一项新任务时，初学者最常问的问题是：“这条命令是什么？”随着学习的命令越来越多，仅靠记忆会变得困难。更有效的方法是掌握 PowerShell 提供的三个探索工具：

- `Get-Command`：查找有哪些命令。
- `Get-Help`：了解命令如何使用。
- `Get-Member`：查看命令返回了什么。

这三个工具贯穿 PowerShell 的学习和实际工作。即使已经熟悉常用命令，遇到新模块、新版本或不熟悉的对象时，仍然需要使用它们。

## 学习目标

学完本章，你将能够：

- 识别命令、参数和参数值。
- 根据“动词—名词”规则推测 Cmdlet 的用途。
- 使用通配符、动词和名词查找命令。
- 阅读帮助文档中的语法、参数和示例。
- 使用 `Get-Member` 探索对象的属性和方法。
- 理解别名与完整命令名的关系。
- 组合三个探索工具完成一项新任务。

## 3.1 认识 PowerShell 命令

在 PowerShell 中，可以执行多种类型的命令：

- **Cmdlet**：PowerShell 提供的基础命令，例如 `Get-Process`。
- **函数**：由 PowerShell 代码定义的命令，例如模块提供的函数。
- **别名**：另一个命令的简短名称，例如 `gci`。
- **外部程序**：操作系统中的可执行程序，例如 `pwsh`、`git` 或 `code`。

日常交流中，我们经常把它们统称为“命令”。需要区分时，可以使用 `Get-Command` 查看命令类型：

```powershell
Get-Command Get-ChildItem
```

输出类似：

```text
CommandType     Name                Version    Source
-----------     ----                -------    ------
Cmdlet          Get-ChildItem       7.0.0.0    Microsoft.PowerShell.Management
```

具体版本号取决于当前环境。

再查看一个外部程序：

```powershell
Get-Command pwsh
```

此时 `CommandType` 通常会显示为 `Application`。

## 3.2 Cmdlet 的“动词—名词”命名规则

许多 Cmdlet 使用以下命名格式：

```text
动词-名词
```

例如：

```powershell
Get-Process
Get-Service
Get-ChildItem
Set-Location
Stop-Process
Test-Path
```

可以拆分为：

| 命令 | 动词 | 名词 | 基本用途 |
| --- | --- | --- | --- |
| `Get-Process` | `Get` | `Process` | 获取进程 |
| `Get-Service` | `Get` | `Service` | 获取服务 |
| `Set-Location` | `Set` | `Location` | 设置当前位置 |
| `Stop-Process` | `Stop` | `Process` | 停止进程 |
| `Test-Path` | `Test` | `Path` | 测试路径是否存在 |

动词描述操作，名词描述操作对象。Cmdlet 的名词通常使用单数形式，即使命令可能返回多个结果，也写作 `Get-Process`，而不是 `Get-Processes`。

### 3.2.1 常见动词

以下动词会频繁出现：

- `Get`：获取信息或对象。
- `Set`：设置或修改信息。
- `New`：创建新对象或项目。
- `Remove`：删除对象或项目。
- `Start`：启动某个过程。
- `Stop`：停止某个过程。
- `Test`：检查条件是否成立。
- `Import`：从外部来源导入数据。
- `Export`：将数据导出到外部格式。
- `ConvertTo`：转换为另一种形式。

查看 PowerShell 约定的动词：

```powershell
Get-Verb
```

只查看与数据操作有关的动词：

```powershell
Get-Verb -Group Data
```

`Get-Verb` 返回的结果可以帮助模块作者选择合适的动词，也能帮助读者推测命令含义。

### 3.2.2 名称相近的命令可能执行不同操作

例如：

```text
Get-Process      获取进程信息
Start-Process    启动进程
Stop-Process     停止进程
```

仅仅替换动词，操作性质就可能发生很大变化。因此，在运行带有 `Set`、`Remove`、`Stop` 等动词的命令前，应阅读帮助并确认参数和影响范围。

## 3.3 参数、参数值与位置参数

命令可以接收参数，用于指定操作对象、修改行为或控制输出。

### 3.3.1 命名参数

观察下面的命令：

```powershell
Get-ChildItem -Path $HOME -File
```

可以拆解为：

| 部分 | 含义 |
| --- | --- |
| `Get-ChildItem` | 要执行的命令 |
| `-Path` | 路径参数 |
| `$HOME` | 传给 `-Path` 的值 |
| `-File` | 只返回文件的开关参数 |

参数名称通常以连字符 `-` 开头。参数和值之间使用空格分隔。

下面的命令指定目录和筛选条件：

```powershell
Get-ChildItem -Path $HOME -Filter *.ps1 -File
```

其中：

- `-Path` 指定搜索位置。
- `-Filter` 指定名称筛选条件。
- `*.ps1` 是筛选条件，表示扩展名为 `.ps1` 的项目。
- `-File` 限定只返回文件。

### 3.3.2 开关参数

`-File` 不需要额外的参数值，这种参数称为开关参数。写出它，就启用对应行为：

```powershell
Get-ChildItem -File
Get-ChildItem -Directory
```

其他常见开关参数还有 `-Recurse`、`-Force` 和 `-Descending`，但它们是否可用取决于具体命令。

### 3.3.3 位置参数

查看 `Get-ChildItem` 的帮助后，会发现 `-Path` 可以按位置传入。因此，下面两种写法通常等价：

```powershell
Get-ChildItem -Path $HOME
Get-ChildItem $HOME
```

第二种写法省略了参数名，PowerShell 根据值的位置判断它属于哪个参数。

位置参数适合简短、明确的交互操作。脚本中建议保留重要参数名，以提高可读性：

```powershell
Get-ChildItem -Path $HOME -File
```

当命令包含多个参数值时，只依赖位置会增加阅读和维护难度。

### 3.3.4 包含空格的路径

如果参数值包含空格，应使用引号将其括起来：

```powershell
Get-ChildItem -Path "$HOME/My Documents"
```

引号告诉 PowerShell：整个字符串是一个参数值。

单引号和双引号在处理变量时存在差异，第 5 章会详细介绍。

### 3.3.5 参数集

有些命令提供多组不同的使用方式。例如，一条命令可能允许通过名称指定进程，也可能允许通过进程 ID 指定进程，但某些参数不能同时使用。

帮助文档会分别列出这些组合，称为**参数集**。阅读语法时，应先确定自己使用哪一组参数，再检查组内参数是否必选以及能否组合。

## 3.4 别名及其使用边界

别名是命令的另一个名称，通常用于减少交互输入。

### 3.4.1 查看别名

列出当前会话中的别名：

```powershell
Get-Alias
```

查看某个别名指向哪里：

```powershell
Get-Alias -Name gci
```

输出类似：

```text
CommandType     Name
-----------     ----
Alias           gci -> Get-ChildItem
```

查找某个命令的所有别名：

```powershell
Get-Alias -Definition Get-ChildItem
```

在典型 Windows 环境中，可能看到 `gci`、`ls` 和 `dir` 等别名。

### 3.4.2 下面的命令含义相同

```powershell
gci
Get-ChildItem
```

同样：

```powershell
gps
Get-Process
```

别名只是名称映射，不会创建另一套命令功能。

### 3.4.3 不要根据名称猜测行为

`ls` 和 `dir` 在其他 Shell 中也有相似名称，但 PowerShell 别名指向的是 `Get-ChildItem`，其参数和输出规则由 PowerShell 决定。

例如，在 PowerShell 中：

```powershell
dir -File
```

实际使用的是 `Get-ChildItem -File`。不能仅凭 CMD 或 Bash 的经验推测它的行为。

### 3.4.4 脚本中使用完整命令名

交互输入时，别名可以节省时间：

```powershell
gci | ? Length -gt 1mb | sort Length
```

同样的逻辑写成完整命令更容易阅读：

```powershell
Get-ChildItem |
    Where-Object Length -GT 1MB |
    Sort-Object Length
```

本书正文和脚本示例优先使用完整命令名。看到旧脚本中的别名时，可以使用 `Get-Alias` 查明它指向的命令。

## 3.5 使用 `Get-Command` 查找命令

`Get-Command` 用于回答“有什么命令”。

### 3.5.1 查询指定命令

```powershell
Get-Command Get-Process
```

如果命令存在，可以看到名称、类型、版本和来源模块。

同时查看命令语法：

```powershell
Get-Command Get-Process -Syntax
```

`-Syntax` 适合快速查看参数组合，详细说明仍需查阅 `Get-Help`。

### 3.5.2 使用通配符搜索

如果只记得命令中可能包含 `Process`，可以运行：

```powershell
Get-Command *Process*
```

星号 `*` 表示任意数量的字符。因此，这个模式可以匹配名称中包含 `Process` 的命令。

缩小到 Cmdlet：

```powershell
Get-Command *Process* -CommandType Cmdlet
```

### 3.5.3 按动词搜索

列出使用 `Get` 动词的命令：

```powershell
Get-Command -Verb Get
```

结果可能很多，可以结合命令类型：

```powershell
Get-Command -Verb Get -CommandType Cmdlet
```

### 3.5.4 按名词搜索

查找与服务有关的命令：

```powershell
Get-Command -Noun Service
```

查找与文件项目有关的命令：

```powershell
Get-Command -Noun ChildItem
```

结合动词和名词：

```powershell
Get-Command -Verb Get -Noun Process
```

### 3.5.5 按模块搜索

命令通常由模块提供。查看 `Get-ChildItem` 的来源：

```powershell
Get-Command Get-ChildItem | Select-Object Name, Source
```

列出某个模块中的命令：

```powershell
Get-Command -Module Microsoft.PowerShell.Management
```

模块名称可能因系统和安装内容不同而有所差异。

### 3.5.6 一个实用的搜索流程

假设你想“获取正在运行的服务”，但不知道命令，可以按以下步骤操作：

1. 猜测名词是 `Service`。
2. 运行 `Get-Command -Noun Service`。
3. 找到 `Get-Service`。
4. 运行 `Get-Help Get-Service -Examples`。
5. 先执行只读的 `Get-Service` 观察结果。
6. 再根据需要查找筛选方法。

这种“搜索—阅读—验证”的过程，比逐个尝试不熟悉的命令更可靠。

## 3.6 使用 `Get-Help` 学习命令

`Get-Help` 用于回答“命令怎么用”。

### 3.6.1 查看基本帮助

```powershell
Get-Help Get-ChildItem
```

基本帮助通常包含：

- 命令名称。
- 语法。
- 描述。
- 相关链接。

### 3.6.2 查看不同详细程度

查看更完整的参数说明：

```powershell
Get-Help Get-ChildItem -Detailed
```

查看完整帮助：

```powershell
Get-Help Get-ChildItem -Full
```

只查看示例：

```powershell
Get-Help Get-ChildItem -Examples
```

查看某个参数：

```powershell
Get-Help Get-ChildItem -Parameter Path
```

查看 `-Recurse` 参数：

```powershell
Get-Help Get-ChildItem -Parameter Recurse
```

如果本机帮助支持在线链接，可以在浏览器中查看：

```powershell
Get-Help Get-ChildItem -Online
```

### 3.6.3 阅读 `SYNOPSIS` 和 `DESCRIPTION`

`SYNOPSIS` 用简短文字说明命令用途，`DESCRIPTION` 提供更详细的行为说明。

例如，在阅读 `Get-ChildItem` 帮助时，应重点确认：

- 获取的是哪些位置中的项目。
- 默认是否包含子目录。
- 隐藏项目如何处理。
- `-File` 和 `-Directory` 的作用。
- `-Filter` 和 `-Recurse` 如何配合。

命令名称只能概括用途，具体行为应以当前版本的帮助为准。

### 3.6.4 阅读 `SYNTAX`

帮助中的语法可能类似：

```text
Get-ChildItem [[-Path] <string[]>] [[-Filter] <string>] [-File] [-Recurse] ...
```

常见符号含义如下：

- `[-File]`：方括号中的参数是可选的。
- `[[-Path] <string[]>]`：`-Path` 可选，值可以按位置传入。
- `<string>`：需要一个字符串值。
- `<string[]>`：可以传入多个字符串，即字符串数组。
- 开关参数不需要 `<...>` 形式的参数值。

同一个命令可能出现多行语法，代表不同参数集。不要把不同参数集中的参数随意混合。

### 3.6.5 阅读 `PARAMETERS`

参数说明通常包含：

- 是否必选。
- 参数位置。
- 默认值。
- 是否接受管道输入。
- 是否接受通配符。
- 参数值类型。

例如：

```powershell
Get-Help Get-Process -Parameter Name
```

可以了解 `-Name` 接受什么值，以及是否支持通配符。

“接受管道输入”表示可以通过管道向参数提供值。管道绑定将在第 4 章详细介绍。

### 3.6.6 阅读 `EXAMPLES`

示例展示了典型用法：

```powershell
Get-Help Get-ChildItem -Examples
```

模仿示例时，应注意：

- 示例中的路径在自己的机器上是否存在。
- 示例适用于哪个操作系统。
- 示例是否需要管理员权限。
- 示例是否会修改或删除数据。
- 当前 PowerShell 版本是否支持相关参数。

先替换为练习目录和测试数据，再运行命令。

### 3.6.7 阅读 `INPUTS` 和 `OUTPUTS`

`INPUTS` 说明命令接受哪些类型的输入，`OUTPUTS` 说明命令通常返回哪些类型的对象。

这些信息可以帮助你判断两个命令能否通过管道组合。实际返回结果还可以使用 `Get-Member` 验证。

### 3.6.8 更新本地帮助

某些新安装的 PowerShell 环境只提供简要帮助，可以运行：

```powershell
Update-Help
```

更新帮助需要网络连接，并可能受到权限、组织策略和模块来源影响。更新当前用户的帮助时，可以使用：

```powershell
Update-Help -Scope CurrentUser
```

如果本地帮助无法更新，仍可使用 `-Online` 查看支持在线文档的命令，或者阅读模块随附的帮助文件。

### 3.6.9 阅读概念性帮助

除了命令帮助，PowerShell 还提供以 `about_` 开头的主题帮助。例如：

```powershell
Get-Help about_Command_Syntax
Get-Help about_Parameters
Get-Help about_Aliases
Get-Help about_Pipelines
```

这些主题用于解释语法规则和工作原理。后续学习变量、运算符、函数和错误处理时，也会遇到对应的 `about_` 主题。

## 3.7 使用 `Get-Member` 探索对象

`Get-Member` 用于回答“命令返回了什么”。

### 3.7.1 探索日期对象

运行：

```powershell
Get-Date | Get-Member
```

输出开头类似：

```text
   TypeName: System.DateTime

Name        MemberType     Definition
----        ----------     ----------
Add         Method         datetime Add(timespan value)
Day         Property       int Day {get;}
Hour        Property       int Hour {get;}
Month       Property       int Month {get;}
Year        Property       int Year {get;}
...
```

其中：

- `TypeName` 是对象类型。
- `Name` 是成员名称。
- `MemberType` 是成员类别。
- `Definition` 描述成员的类型或调用形式。

`Day`、`Month` 和 `Year` 是属性，可以直接读取：

```powershell
$currentDate = Get-Date

$currentDate.Year
$currentDate.Month
$currentDate.Day
```

`Add` 是方法，表示对象支持的一项操作。本章主要使用属性，方法将在后续章节介绍。

### 3.7.2 探索进程对象

```powershell
Get-Process | Get-Member
```

可以看到 `Name`、`Id`、`CPU`、`StartTime` 等成员。不同操作系统和进程权限可能影响某些属性的值。

只查看一个进程的全部显示属性：

```powershell
Get-Process |
    Select-Object -First 1 -Property *
```

`Select-Object -Property *` 用于展示对象属性，便于观察。实际脚本中通常只选择需要的属性，避免产生过多输出。

### 3.7.3 探索文件对象

先取得一个文件：

```powershell
$file = Get-ChildItem -Path $HOME -File |
    Select-Object -First 1
```

查看它的成员：

```powershell
$file | Get-Member
```

重点寻找：

- `Name`
- `FullName`
- `Length`
- `Extension`
- `CreationTime`
- `LastWriteTime`

然后输出这些属性：

```powershell
$file |
    Select-Object Name, FullName, Length, Extension, LastWriteTime
```

如果 `$HOME` 中没有文件，`$file` 可能为空，后续命令就不会显示文件属性。此时可以改为查看一个已知存在的脚本文件，例如：

```powershell
$file = Get-Item "$HOME/PowerShell-Learning/Chapter02/first-script.ps1"
$file | Get-Member
```

### 3.7.4 只看属性

```powershell
Get-Date | Get-Member -MemberType Property
```

这样可以减少方法等成员的干扰。对象还可能包含由 PowerShell 扩展的属性类型，后续会学习 `NoteProperty`、`ScriptProperty` 等成员。

### 3.7.5 为什么先使用 `Get-Member`，再选择属性

下面两条命令观察的对象不同：

```powershell
Get-ChildItem | Get-Member
```

```powershell
Get-ChildItem |
    Select-Object Name, Length |
    Get-Member
```

第一条查看原始文件或目录对象。第二条查看经过 `Select-Object` 选择后的对象，它只保留指定属性，类型名称也可能发生变化。

因此，探索原始结果时，通常先运行：

```powershell
原始命令 | Get-Member
```

确定需要的属性后，再使用 `Select-Object`。

## 3.8 组合三个探索工具

现在通过一个完整案例，练习“找命令、读帮助、看对象”。

### 任务

显示用户主目录中文件的名称、大小和最后修改时间。

### 第一步：查找命令

任务与目录项目有关，可以尝试：

```powershell
Get-Command *ChildItem*
```

找到 `Get-ChildItem`。

### 第二步：阅读命令帮助

```powershell
Get-Help Get-ChildItem -Examples
Get-Help Get-ChildItem -Parameter Path
Get-Help Get-ChildItem -Parameter File
```

确认可以使用：

```powershell
Get-ChildItem -Path $HOME -File
```

### 第三步：探索返回对象

```powershell
Get-ChildItem -Path $HOME -File |
    Select-Object -First 1 |
    Get-Member
```

这里的 `Select-Object -First 1` 只是减少探索时的数据量。它将一个文件对象传给 `Get-Member`。

### 第四步：选择属性

确认属性名称后，运行：

```powershell
Get-ChildItem -Path $HOME -File |
    Select-Object Name, Length, LastWriteTime
```

### 第五步：验证结果

检查：

- 是否只包含文件。
- 是否包含预期目录中的项目。
- `Length` 是否表示文件大小。
- `LastWriteTime` 是否为最后修改时间。
- 输出数量是否符合目录内容。

可以把这个过程概括为：

```text
Get-Command：有什么命令？
       ↓
Get-Help：命令怎么用？
       ↓
运行安全示例：实际得到什么？
       ↓
Get-Member：结果有哪些成员？
       ↓
组合命令：完成最终任务
```

## 3.9 常见问题

### 输入命令后提示“无法识别”

先检查拼写，然后运行：

```powershell
Get-Command 命令名称 -ErrorAction SilentlyContinue
```

如果没有结果，可能是：

- 命令名称写错。
- 所属模块尚未安装或导入。
- 外部程序未安装。
- 外部程序目录未加入 `PATH`。
- 当前 PowerShell 版本或平台不提供该命令。

### `Get-Help` 只显示简要内容

可以尝试：

```powershell
Update-Help -Scope CurrentUser
```

如果更新失败，使用：

```powershell
Get-Help 命令名称 -Online
```

并非所有命令都提供在线帮助链接，此时可以查阅所属模块的文档。

### `Update-Help` 执行失败

记录完整错误信息，检查网络、权限和模块来源。某些系统模块需要特定权限，某些第三方模块可能没有可更新的帮助文件。更新帮助失败通常不影响命令本身运行。

### 参数名能否只输入一部分

PowerShell 在参数名没有歧义时可能接受缩写，但脚本中应写出完整参数名。命令增加新参数后，原本没有歧义的缩写可能失效。

### `Get-Member` 没有任何输出

常见原因是管道中没有对象。例如，目录中没有匹配文件时，`Get-ChildItem` 不返回结果，后续 `Get-Member` 也就没有对象可检查。

先单独运行原始命令，确认是否返回数据。

### 属性存在，为什么值为空

对象具有某个属性，不代表每个实例都有可用的值。例如：

- 目录对象通常没有文件大小意义上的 `Length`。
- 某些进程信息可能受到权限限制。
- 某些属性只在特定操作系统中有效。
- 对象尚未完成初始化时，部分属性可能为空。

应结合对象类型、平台和实际数据判断。

### 帮助示例为什么不能直接运行

示例可能使用不同的目录、模块、操作系统或权限。先理解示例结构，再替换路径和参数值，并确认命令是否会修改数据。

## 3.10 随堂练习

### 练习 1：按名词搜索

使用 `Get-Command` 找出至少五个与进程有关的 Cmdlet：

```powershell
Get-Command *Process* -CommandType Cmdlet
```

记录其中三个命令的用途。

### 练习 2：阅读示例

运行：

```powershell
Get-Help Get-Process -Examples
```

选择一个只读示例，在自己的环境中运行并观察输出。

### 练习 3：查询参数说明

运行：

```powershell
Get-Help Get-ChildItem -Parameter Recurse
Get-Help Get-ChildItem -Parameter Filter
```

用自己的话说明两个参数分别解决什么问题。

### 练习 4：识别别名

运行：

```powershell
Get-Alias -Definition Get-Service
Get-Alias -Definition Get-Process
Get-Alias -Definition Set-Location
```

记录查到的别名，再将一条使用别名的命令改写为完整命令形式。

### 练习 5：探索日期对象

使用 `Get-Member` 查看日期对象，找出至少五个属性：

```powershell
Get-Date | Get-Member
```

然后读取当前日期的年份、月份和星期信息。

### 练习 6：探索文件对象

选择一个实际存在的 `.ps1` 文件，使用 `Get-Item` 获取它，再回答：

1. 对象的类型名称是什么？
2. 哪个属性表示完整路径？
3. 哪个属性表示扩展名？
4. 哪个属性表示最后修改时间？

### 练习 7：独立完成新任务

仅通过 `Get-Command`、`Get-Help` 和 `Get-Member`，完成以下任务：

1. 获取当前目录中的文件。
2. 按名称排序。
3. 只显示名称和扩展名。

提示：排序命令的名词是 `Object`。

## 3.11 第一篇综合实践：制作系统信息探索卡

创建一个名为 `system-exploration.ps1` 的脚本，依次输出：

1. 当前日期和时间。
2. 当前 PowerShell 版本。
3. 当前工作目录。
4. 当前目录中的文件列表。
5. 文件的名称、大小和最后修改时间。
6. 当前进程列表。
7. 第一个进程对象的主要属性。

可以先尝试下面的结构：

```powershell
Write-Host "=== 日期和时间 ==="
Get-Date

Write-Host "=== PowerShell 版本 ==="
$PSVersionTable.PSVersion

Write-Host "=== 当前工作目录 ==="
Get-Location

Write-Host "=== 当前目录中的文件 ==="
Get-ChildItem -File

Write-Host "=== 文件属性 ==="
Get-ChildItem -File |
    Select-Object Name, Length, LastWriteTime

Write-Host "=== 当前进程 ==="
Get-Process

Write-Host "=== 第一个进程的属性 ==="
Get-Process |
    Select-Object -First 1 -Property *
```

完成后检查：

- 是否使用了完整命令名。
- 是否能在不同工作目录中重复运行。
- 是否能解释每条命令的作用。
- 是否使用过帮助系统确认至少一个参数。
- 是否使用 `Get-Member` 验证过至少一种返回对象。

## 本章小结

- Cmdlet 通常采用“动词—名词”命名规则。
- 参数控制命令行为，开关参数不需要额外的参数值。
- 别名适合交互输入，脚本中优先使用完整命令名和参数名。
- `Get-Command` 用于查找命令及其来源。
- `Get-Help` 用于查看语法、参数、示例和概念说明。
- `Get-Member` 用于探索对象类型、属性和方法。
- `Select-Object` 可以选择结果数量和属性，也可能改变后续看到的对象类型。
- 面对新任务时，可以采用“搜索命令—阅读帮助—运行安全示例—探索对象—组合命令”的流程。

到这里，第一篇已经完成。你已经能够搭建环境、运行脚本并借助帮助系统探索命令。第二篇将深入对象与管道，学习如何筛选、排序、转换和统计数据。
