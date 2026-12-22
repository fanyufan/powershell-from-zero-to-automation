# 第 5 章　变量、数据类型与运算符

变量用于保存数据，数据类型决定数据支持的操作，运算符用于计算、比较和组合条件。它们是编写脚本的基础。

## 学习目标

- 创建、读取和修改变量。
- 使用字符串、数字、布尔值和空值。
- 理解常见类型转换。
- 使用算术、比较和逻辑运算符。
- 使用字符串插值、转义和多行字符串。
- 避免常见的变量与比较错误。

## 5.1 创建和使用变量

PowerShell 变量名以 `$` 开头：

```powershell
$name = 'PowerShell'
$count = 3
$isEnabled = $true
```

读取变量时同样使用 `$`：

```powershell
$name
$count
```

修改变量：

```powershell
$count = 5
$count = $count + 1
```

也可以使用复合赋值：

```powershell
$count += 2
$count -= 1
```

变量名不区分大小写，`$name` 和 `$Name` 指向同一个变量。脚本中应保持统一的大小写风格。

推荐让名称表达用途：

```powershell
$filePath = './report.csv'
$processCount = 10
$isDryRun = $true
```

## 5.2 自动变量与环境变量

PowerShell 会提供一些自动变量，例如：

```powershell
$HOME
$PID
$PSVersionTable
$true
$false
$null
```

不要随意覆盖 `$HOME`、`$PID` 等系统维护的变量。`$true`、`$false` 和 `$null` 有固定用途。

环境变量通过 `Env` 驱动器访问：

```powershell
$env:PATH
$env:TEMP
```

`TEMP` 等名称可能因操作系统而异。第 15 章会进一步介绍环境变量。

查看变量信息：

```powershell
Get-Variable -Name PSVersionTable
```

`Get-Variable` 返回变量的元数据。只读取值时，直接使用 `$PSVersionTable` 即可。

## 5.3 字符串

### 单引号与双引号

单引号字符串按字面内容处理：

```powershell
$name = 'Alice'
'Hello $name'
```

输出为 `Hello $name`。

双引号字符串支持变量展开：

```powershell
"Hello $name"
```

输出为 `Hello Alice`。

访问属性时，需要使用子表达式 `$()`：

```powershell
$process = Get-Process -Id $PID
"进程名称：$($process.Name)"
```

没有 `$()` 时，`$process.Name` 的字符串展开结果通常不是预期内容。

### 转义字符

PowerShell 使用反引号作为转义字符：

```powershell
"第一行`n第二行"
"包含双引号：`"PowerShell`""
"输出美元符号：`$HOME"
```

反引号不是单引号。路径中的反斜杠在 PowerShell 字符串中通常不需要转义：

```powershell
'C:\Temp\report.csv'
```

### 多行字符串

Here-String 用于保存多行文本：

```powershell
$message = @"
第一行
当前用户主目录：$HOME
最后一行
"@
```

开始标记 `@"` 后必须换行，结束标记 `"@` 必须位于行首。

不展开变量时使用单引号形式：

```powershell
$template = @'
这里保留 $name 的字面文本
'@
```

## 5.4 数字与布尔值

常见数字示例：

```powershell
$integer = 42
$decimal = 3.14
$negative = -10
```

PowerShell 提供便于表达容量的后缀：

```powershell
1KB
1MB
1GB
1TB
```

这些值采用二进制单位：`1KB` 等于 1024，`1MB` 等于 1048576。

布尔值使用：

```powershell
$true
$false
```

它们常用于条件判断和开关状态：

```powershell
$isReady = $true
```

普通字符串 `'false'` 与布尔值 `$false` 不是同一种数据。

## 5.5 空值 `$null`

`$null` 表示没有值：

```powershell
$result = $null
```

检查空值时，推荐把 `$null` 放在比较运算符左侧：

```powershell
if ($null -eq $result) {
    '结果为空'
}
```

当左侧是集合时，比较运算符可能执行筛选并返回多个匹配项。将 `$null` 放在左侧可以避免许多集合比较陷阱。

还要区分：

- `$null`：没有值。
- `''`：空字符串。
- `0`：数字零。
- `@()`：空数组。

它们不能简单视为同一种状态。

## 5.6 数据类型与类型转换

查看对象类型：

```powershell
$value = 42
$value.GetType()
```

常见类型包括：

```powershell
[string]'文本'
[int]42
[double]3.14
[bool]$true
[datetime]'2026-01-01'
```

声明强类型变量：

```powershell
[int]$count = 10
```

之后给它赋值时，PowerShell 会尝试转换：

```powershell
$count = '20'
```

转换为日期：

```powershell
[datetime]$date = '2026-01-01'
$date.Year
```

日期字符串的解析可能受到区域设置影响。数据交换时优先使用明确的 ISO 8601 格式，并在需要时指定文化信息。

并非所有值都能合理转换：

```powershell
[int]'abc'
```

这会产生转换错误。处理用户输入时，应验证格式并处理失败情况。

## 5.7 算术运算符

常用算术运算符：

```powershell
10 + 3
10 - 3
10 * 3
10 / 3
10 % 3
```

`%` 是取余运算：

```powershell
10 % 2
```

结果为 0，可用于判断偶数。

`+` 也可连接字符串：

```powershell
'Power' + 'Shell'
```

更清晰的可读文本通常可使用字符串插值：

```powershell
$name = 'PowerShell'
"正在学习 $name"
```

浮点计算可能出现精度问题。金额等场景需要选择合适的数据类型和舍入方式，不能简单依赖显示结果。

## 5.8 比较运算符

PowerShell 使用以连字符开头的比较运算符：

| 运算符 | 含义 |
| --- | --- |
| `-eq` | 等于 |
| `-ne` | 不等于 |
| `-gt` | 大于 |
| `-ge` | 大于或等于 |
| `-lt` | 小于 |
| `-le` | 小于或等于 |

示例：

```powershell
$count = 10
$count -eq 10
$count -gt 5
$count -le 9
```

字符串比较默认不区分大小写：

```powershell
'PowerShell' -eq 'powershell'
```

需要区分大小写时，在运算符前加 `c`：

```powershell
'PowerShell' -ceq 'powershell'
```

显式不区分大小写可使用 `i`，例如 `-ieq`。

通配符匹配：

```powershell
'PowerShell' -like 'Power*'
'PowerShell' -like '*Shell'
```

正则匹配：

```powershell
'PowerShell 7' -match '\d'
```

集合包含判断：

```powershell
'csv', 'json', 'xml' -contains 'json'
'json' -in 'csv', 'json', 'xml'
```

`-contains` 检查左侧集合是否包含右侧值，`-in` 的方向相反。

## 5.9 逻辑运算符

组合条件：

```powershell
$age = 20
$isEnabled = $true

$age -ge 18 -and $isEnabled
```

常用逻辑运算符：

- `-and`：所有条件都成立。
- `-or`：至少一个条件成立。
- `-not`：对布尔结果取反。
- `!`：`-not` 的简写。

示例：

```powershell
$count -gt 0 -and $count -le 100
$extension -eq '.csv' -or $extension -eq '.json'
-not $isEnabled
```

复杂条件应使用括号明确优先级：

```powershell
($extension -eq '.csv' -or $extension -eq '.json') -and $isEnabled
```

## 5.10 类型运算符与类型转换注意事项

检查对象类型：

```powershell
$value = Get-Date
$value -is [datetime]
$value -is [string]
```

检查类型继承或兼容关系可使用 `-is`，`-as` 则尝试转换，失败时通常返回空值：

```powershell
'123' -as [int]
'abc' -as [int]
```

比较时，PowerShell 可能根据左侧操作数转换右侧值：

```powershell
'10' -eq 10
10 -eq '10'
```

跨类型比较应保持左右类型清晰，必要时先显式转换，避免依赖隐式规则。

## 5.11 常见问题

### 为什么变量没有展开？

单引号字符串不会展开变量。需要展开时使用双引号，属性访问使用 `$()`。

### 为什么 `$false` 与 `'false'` 的行为不同？

前者是布尔值，后者是非空字符串。不要根据显示文字判断类型，可使用 `GetType()` 检查。

### 为什么数字相加变成字符串连接？

检查变量实际类型。来自文本输入的数字通常需要先转换为数字类型。

### 为什么 `$null` 建议写在左边？

集合位于比较运算符左侧时，比较可能返回筛选结果。`$null` 在左侧更适合判断单个值是否为空。

### 变量名可以使用空格吗？

可以使用 `${variable name}` 等特殊形式，但脚本中推荐使用清晰、无需特殊语法的名称。

## 5.12 随堂练习

1. 创建姓名、学习天数和是否完成练习三个变量，并输出一句完整描述。
2. 分别使用单引号和双引号输出 `$HOME`，比较结果。
3. 将字符串 `'42'` 转换为整数，再加 8。
4. 使用运算符判断一个数字是否为 1 到 100 之间的偶数。
5. 判断文件名是否以 `.ps1` 结尾，分别尝试 `-like` 和字符串方法。
6. 创建多行字符串，包含当前日期和 PowerShell 版本。
7. 分别观察 `$null`、空字符串、零和空数组的比较结果。

## 本章小结

- 变量使用 `$` 访问，赋值时不需要提前声明类型。
- 双引号支持插值，单引号保留字面内容。
- PowerShell 提供数字、字符串、布尔值、日期和空值等常见数据形式。
- 比较和逻辑运算符使用 `-eq`、`-and` 等写法。
- 隐式类型转换方便但也可能产生意外结果，重要数据应显式转换并验证。
- `$null`、空字符串、零和空数组表示不同状态。
