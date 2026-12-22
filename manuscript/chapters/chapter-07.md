# 第 7 章　条件判断与循环

条件判断让脚本根据数据选择不同操作，循环让脚本重复处理多个项目。两者结合后，脚本才能从固定命令序列发展为完整的自动化流程。

## 学习目标

- 使用 `if`、`elseif`、`else` 和 `switch`。
- 使用 `for`、`foreach`、`while` 和 `do`。
- 区分 `foreach` 语句与 `ForEach-Object`。
- 使用 `break`、`continue` 和 `return` 控制流程。
- 避免死循环和低效处理。

## 7.1 使用 `if` 判断条件

基本结构：

```powershell
if (条件) {
    条件成立时执行的代码
}
```

例如：

```powershell
$count = 10

if ($count -gt 5) {
    '数量大于 5'
}
```

条件表达式会被转换为布尔结果。正式脚本中最好让条件明确表达比较或状态，避免依赖不直观的类型转换。

## 7.2 使用 `elseif` 和 `else`

```powershell
$score = 85

if ($score -ge 90) {
    '优秀'
}
elseif ($score -ge 60) {
    '合格'
}
else {
    '需要继续努力'
}
```

PowerShell 从上到下检查分支，执行第一个成立的分支后，不再检查后续分支。

因此，条件顺序很重要：

```powershell
if ($score -ge 60) {
    '合格'
}
elseif ($score -ge 90) {
    '永远不会到达这里'
}
```

第二个分支不会执行，因为 90 分以上已经满足第一个条件。

判断路径是否存在：

```powershell
$path = './report.csv'

if (Test-Path -Path $path) {
    '文件存在'
}
else {
    '文件不存在'
}
```

## 7.3 使用 `switch` 处理多分支

当同一个值需要匹配多个固定选项时，`switch` 通常更清晰：

```powershell
$extension = '.json'

switch ($extension) {
    '.csv'  { '处理 CSV' }
    '.json' { '处理 JSON' }
    '.xml'  { '处理 XML' }
    default { '不支持的格式' }
}
```

`default` 用于处理没有匹配任何分支的值。

`switch` 默认对字符串不区分大小写。它还可以直接处理集合：

```powershell
switch ('csv', 'json', 'txt') {
    'csv'  { 'CSV 数据' }
    'json' { 'JSON 数据' }
    default { "其他类型：$_" }
}
```

此时 `$_` 表示当前正在匹配的项目。

需要匹配后停止后续分支时，可在分支中使用 `break`。涉及多个匹配和正则表达式时，先阅读 `about_Switch`，避免把 `switch` 简单当作其他语言中的等价语句。

## 7.4 使用 `foreach` 遍历集合

```powershell
$names = 'Alice', 'Bob', 'Carol'

foreach ($name in $names) {
    "Hello $name"
}
```

处理文件：

```powershell
$files = Get-ChildItem -Path $HOME -File

foreach ($file in $files) {
    "$($file.Name): $($file.Length) bytes"
}
```

`foreach` 语句的结构是：

```text
foreach (当前项目变量 in 集合) {
    处理当前项目
}
```

集合为空时，循环体不会执行。

## 7.5 使用 `for` 按计数循环

```powershell
for ($i = 1; $i -le 5; $i++) {
    "第 $i 次"
}
```

三个部分分别是：

1. 初始化：`$i = 1`。
2. 继续条件：`$i -le 5`。
3. 每轮结束后的更新：`$i++`。

`for` 适合需要索引或固定次数的场景：

```powershell
$names = 'Alice', 'Bob', 'Carol'

for ($i = 0; $i -lt $names.Count; $i++) {
    "$i : $($names[$i])"
}
```

只是遍历所有元素时，`foreach` 通常更简洁。

## 7.6 使用 `while` 和 `do`

`while` 在条件成立时重复执行：

```powershell
$count = 3

while ($count -gt 0) {
    "剩余 $count"
    $count--
}
```

如果开始条件就不成立，循环体一次也不会执行。

`do while` 至少执行一次：

```powershell
$count = 0

do {
    "执行一次，当前值为 $count"
    $count++
} while ($count -lt 1)
```

`do until` 则持续执行，直到条件成立：

```powershell
$count = 0

do {
    $count++
} until ($count -ge 3)
```

使用这些循环时，必须确保条件最终会改变。否则可能形成无限循环。

## 7.7 `ForEach-Object` 与 `Where-Object`

`ForEach-Object` 逐项处理管道输入：

```powershell
1..5 | ForEach-Object {
    "数字：$_"
}
```

访问当前对象属性：

```powershell
Get-ChildItem -File | ForEach-Object {
    "$($_.Name) $($_.Length)"
}
```

`ForEach-Object` 支持 `begin`、`process` 和 `end` 块：

```powershell
Get-ChildItem -File | ForEach-Object -Begin {
    $total = 0
} -Process {
    $total += $_.Length
} -End {
    "总大小：$total"
}
```

`begin` 在输入开始前执行一次，`process` 对每个对象执行，`end` 在全部处理结束后执行一次。

### 与 `foreach` 语句的区别

```powershell
foreach ($file in $files) {
    # 处理 $file
}
```

```powershell
$files | ForEach-Object {
    # 处理 $_
}
```

`foreach` 语句通常适合已经保存在变量中的集合；`ForEach-Object` 适合接入管道。性能和内存行为会因场景而异，不应只根据语法长短判断。

## 7.8 使用 `break` 和 `continue`

`continue` 跳过当前轮剩余代码，进入下一轮：

```powershell
foreach ($number in 1..5) {
    if ($number % 2 -eq 0) {
        continue
    }

    "奇数：$number"
}
```

`break` 退出当前循环：

```powershell
foreach ($number in 1..10) {
    if ($number -eq 4) {
        break
    }

    $number
}
```

嵌套循环中，`break` 默认只退出当前层。复杂嵌套可以通过重构函数或标签循环提高可读性，但不宜过度使用跳转。

## 7.9 使用 `return` 返回结果

`return` 结束当前函数或脚本，并可返回指定值：

```powershell
function Test-Number {
    param($Number)

    if ($Number -lt 0) {
        return '负数'
    }

    return '非负数'
}
```

在函数中，未被命令捕获的输出也可能成为返回值，而不只是 `return` 后面的表达式。函数输出将在第 10 章详细介绍。

## 7.10 避免常见问题

### 防止无限循环

下面的计数没有变化：

```powershell
$count = 1
while ($count -le 5) {
    '循环中'
}
```

应确保更新：

```powershell
while ($count -le 5) {
    '循环中'
    $count++
}
```

网络重试等无法保证自然结束的场景，应设置最大次数或截止时间。

### 减少重复获取数据

不推荐：

```powershell
for ($i = 0; $i -lt (Get-ChildItem).Count; $i++) {
    # 每轮重新获取目录
}
```

可以先保存集合：

```powershell
$files = @(Get-ChildItem)
for ($i = 0; $i -lt $files.Count; $i++) {
    # 使用 $files
}
```

### 避免过多嵌套

多层 `if` 和循环会降低可读性。可以提前检查异常条件、拆分函数或使用更明确的数据筛选。

## 7.11 常见问题

### `foreach` 和 `ForEach-Object` 是同一个东西吗？

不是。`foreach` 是语言语句，`ForEach-Object` 是处理管道输入的 Cmdlet。`foreach` 也可能作为 `ForEach-Object` 的别名出现，应结合语法位置判断。

### `while` 与 `do while` 如何选择？

需要先检查条件时使用 `while`；无论条件如何都至少执行一次时使用 `do while`。

### 为什么 `switch` 执行了多个分支？

`switch` 的匹配规则与其他语言可能不同，尤其在处理集合或正则匹配时。需要停止时使用 `break`，并检查输入类型。

### 空集合会报错吗？

`foreach` 遇到空数组通常直接跳过。若变量为 `$null`，现代 PowerShell 通常也不会执行循环体，但脚本仍应明确处理无数据状态。

## 7.12 随堂练习

1. 根据文件大小将文件分类为“空文件”“小文件”和“大文件”。
2. 使用 `switch` 根据 `.csv`、`.json` 和 `.xml` 输出数据处理提示。
3. 使用 `foreach` 遍历文件并输出名称和大小。
4. 使用 `for` 输出带编号的文件名列表。
5. 编写最多重试三次的循环，确保每次计数都会更新。
6. 使用 `continue` 跳过目录，只处理文件。
7. 使用 `ForEach-Object` 的 `begin`、`process`、`end` 计算文件总大小。

## 本章小结

- `if` 和 `switch` 用于选择执行路径。
- `foreach` 遍历集合，`for` 适合索引和固定次数。
- `while`、`do while` 和 `do until` 根据条件重复执行。
- `ForEach-Object` 在管道中逐项处理对象。
- `continue` 跳过当前轮，`break` 退出当前循环，`return` 结束当前函数或脚本。
- 循环必须具有明确的结束条件，并注意重复获取数据造成的性能问题。
