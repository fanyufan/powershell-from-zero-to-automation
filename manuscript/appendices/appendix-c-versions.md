# 附录 C　PowerShell 7 与 Windows PowerShell 5.1 差异

| 方面 | PowerShell 7.x | Windows PowerShell 5.1 |
| --- | --- | --- |
| 启动命令 | 通常为 `pwsh` | 通常为 `powershell` |
| `PSEdition` | `Core` | `Desktop` |
| 平台 | Windows、macOS、Linux | Windows |
| 运行时 | 现代 .NET | .NET Framework |
| 默认文本编码 | 多数文本命令为 UTF-8 无 BOM | 命令间默认值不同，可能为 ANSI 或 UTF-16 |
| 新运算符 | 支持 `??`、三元、管道链运算符等 | 不支持这些新语法 |
| 并行管道 | 支持 `ForEach-Object -Parallel` | 不支持 |
| WMI | 使用 CIM Cmdlet | 可使用 CIM 或旧 WMI Cmdlet |
| 跨平台变量 | `$IsWindows` 等 | 不应依赖 |

## 常见迁移点

### WMI 命令

旧代码：

```powershell
Get-WmiObject Win32_OperatingSystem
```

迁移：

```powershell
Get-CimInstance -ClassName Win32_OperatingSystem
```

### JSON 哈希表

较新版本可运行：

```powershell
ConvertFrom-Json -AsHashtable
```

旧版本使用默认自定义对象并调整属性访问。

### HTTP 错误

PowerShell 7 可使用：

```powershell
Invoke-WebRequest -SkipHttpErrorCheck
```

旧版本需要通过异常和响应对象处理非成功状态码。

### 编码

跨版本文本文件应显式指定 `-Encoding`，并在目标版本验证支持的编码名称。不要依赖 `Out-File`、`Set-Content` 和导出命令具有相同默认值。

### 平台分支

PowerShell 7：

```powershell
if ($IsWindows) {
    Get-Service
}
```

需要兼容 5.1 时，应同时检查 `$PSVersionTable.PSEdition` 和实际命令是否存在。

## 兼容脚本检查

1. 在目标版本实际运行测试。
2. 避免目标版本不支持的语法，而不仅是命令。
3. 检查模块是否支持目标版本。
4. 显式处理编码、路径和外部程序差异。
5. 使用版本条件隔离无法统一的实现。
