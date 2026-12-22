# 附录 D　常见错误与排查方法

## 通用排查流程

1. 保存完整命令和错误消息。
2. 确认 `$PSVersionTable`、平台和当前目录。
3. 将复杂管道拆成单个命令。
4. 检查输入对象：`命令 | Get-Member`。
5. 阅读参数帮助：`Get-Help 命令 -Parameter 参数名`。
6. 缩小到最小可复现示例。
7. 在测试目录验证修改操作。

## 命令无法识别

```text
The term '...' is not recognized
```

检查：

```powershell
Get-Command 命令名 -ErrorAction SilentlyContinue
Get-Module -ListAvailable
```

确认拼写、模块、安装状态、`PATH` 和平台支持。

## 路径不存在

```powershell
Get-Location
Test-Path -LiteralPath $Path
Resolve-Path -LiteralPath $Path
```

检查相对路径基准、脚本目录 `$PSScriptRoot`、空格和通配符。

## 脚本被禁止运行

```powershell
Get-ExecutionPolicy -List
```

确认 Windows 执行策略、组策略、脚本来源和签名。执行策略不是完整安全边界。

## 参数绑定失败

检查：

- 参数是否属于当前参数集。
- 值类型是否正确。
- 是否漏掉必需值。
- 路径或字符串是否被拆成多个参数。
- 上游对象属性是否符合管道绑定要求。

## `try/catch` 没有捕获错误

为 Cmdlet 添加：

```powershell
-ErrorAction Stop
```

然后检查错误是否发生在外部程序、后台 Job 或另一个作用域中。

## 输出类型不符合预期

```powershell
$result | Get-Member
$result.GetType()
```

检查未捕获的方法输出、`Select-Object`、JSON/CSV 反序列化和远程反序列化。

## 中文乱码

分别确认：

- 源文件编码。
- `-Encoding` 参数。
- PowerShell 版本。
- 终端字体和代码页。
- 原生程序输出编码。
- 接收 CSV 的软件编码。

## 计划任务失败

检查运行账户、绝对路径、工作目录、Profile 差异、网络凭据、日志目录权限和 `$LASTEXITCODE`。手动测试应使用与计划任务相同的非交互账户。

## 远程失败

检查远程服务、防火墙、DNS、认证、权限和会话配置。保留目标计算机名称与错误记录，不用关闭安全验证代替排查。
