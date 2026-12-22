# 附录 E　跨平台使用注意事项

## 路径

- 推荐使用 `Join-Path` 构造路径。
- PowerShell 通常接受 `/`，但原生程序可能有自己的要求。
- Windows 路径通常不区分大小写，Linux 和 macOS 的实际行为取决于文件系统。
- 避免写死 `C:\`、用户主目录和临时目录。
- 使用 `[IO.Path]::GetFullPath` 规范化路径，并考虑符号链接。

## 平台判断

```powershell
if ($IsWindows) {
    # Windows
}
elseif ($IsLinux) {
    # Linux
}
elseif ($IsMacOS) {
    # macOS
}
```

这些变量用于 PowerShell 7。需要兼容 Windows PowerShell 5.1 时增加版本分支。

## 行尾与编码

Windows 常见 CRLF，其他平台常见 LF。PowerShell 通常可以读取两者，但 shell 脚本、原生工具和某些解析器可能敏感。

文本文件显式使用 UTF-8，并通过编辑器或版本控制配置统一行尾策略。

## 环境变量

```powershell
Get-ChildItem Env:
$env:PATH
```

环境变量名称大小写行为可能随平台不同。路径列表分隔符也不同：

```powershell
$env:PATH -split [IO.Path]::PathSeparator
```

## 系统管理

Windows 注册表、服务、事件日志和 CIM 类属于特定平台能力。Linux 和 macOS 应使用相应系统接口或原生工具。

将平台调用封装为函数，返回统一对象，可减少核心逻辑中的条件分支。

## 原生程序

PowerShell 与 Bash 对参数、引号和通配符的处理不同。调用原生程序时：

- 检查 `$LASTEXITCODE`。
- 使用简单、明确的参数数组。
- 测试包含空格和特殊字符的参数。
- 不把 PowerShell 对象行为套用到原生文本输出。

## 远程与凭据

WinRM 和 SSH 的配置方式不同，凭据保护机制也依赖操作系统。跨平台密钥管理应使用经过验证的密钥库扩展或服务。

## 测试矩阵

至少在与目标用户一致的平台上运行测试。核心语言测试通过，不代表平台专属系统管理功能也可用。
