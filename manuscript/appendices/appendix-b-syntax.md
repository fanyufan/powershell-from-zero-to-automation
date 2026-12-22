# 附录 B　运算符与常用语法速查

## 比较运算符

| 运算符 | 含义 |
| --- | --- |
| `-eq`、`-ne` | 等于、不等于 |
| `-gt`、`-ge` | 大于、大于等于 |
| `-lt`、`-le` | 小于、小于等于 |
| `-like`、`-notlike` | 通配符匹配 |
| `-match`、`-notmatch` | 正则匹配 |
| `-contains` | 集合包含值 |
| `-in` | 值位于集合中 |
| `-is` | 类型判断 |
| `-as` | 尝试类型转换 |

字符串比较默认不区分大小写。`c` 前缀表示区分大小写，例如 `-ceq`；`i` 前缀表示显式不区分大小写。

## 逻辑与算术

```powershell
-and -or -not !
+ - * / %
+= -= *= /=
++
--
```

## 变量与字符串

```powershell
$name = 'Alice'
"Hello $name"
"属性值：$($object.Name)"
'单引号中保留 $name'
"换行：`n"
```

## 数组、哈希表和对象

```powershell
$array = @(1, 2, 3)
$array[0]
$array[-1]

$hash = @{ Name = 'Demo'; Enabled = $true }
$hash.Name
$hash['Name']

$object = [PSCustomObject]@{
    Name = 'Demo'
    Enabled = $true
}
```

## 条件与循环

```powershell
if ($value -gt 10) { '大' } else { '小' }

switch ($value) {
    'a' { 'A' }
    default { 'Other' }
}

foreach ($item in $items) { $item }

for ($i = 0; $i -lt 10; $i++) { $i }

while ($condition) { $condition = $false }
```

## 管道

```powershell
Get-ChildItem -File |
    Where-Object Length -GT 1MB |
    Sort-Object Length -Descending |
    Select-Object Name, Length
```

脚本块中的当前对象：

```powershell
$items | ForEach-Object { $_ }
$items | ForEach-Object { $PSItem }
```

## 函数与错误处理

```powershell
function Get-Example {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory, ValueFromPipeline)]
        [string]$Name
    )

    process { $Name }
}

try {
    Get-Item './missing' -ErrorAction Stop
}
catch {
    $_.Exception.Message
}
finally {
    '清理'
}
```

## 常用自动变量

| 变量 | 含义 |
| --- | --- |
| `$HOME` | 当前用户主目录 |
| `$PID` | 当前 PowerShell 进程 ID |
| `$PSVersionTable` | PowerShell 版本信息 |
| `$PSItem`、`$_` | 当前管道或错误项目 |
| `$PSScriptRoot` | 当前脚本目录 |
| `$PSCmdlet` | 高级函数或脚本上下文 |
| `$?` | 最近操作状态 |
| `$LASTEXITCODE` | 最近原生程序退出码 |
| `$Error` | 错误记录集合 |
| `$Matches` | 最近正则匹配信息 |
