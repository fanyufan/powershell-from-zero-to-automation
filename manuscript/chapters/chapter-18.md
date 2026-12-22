# 第 18 章　凭据、权限与脚本安全

自动化脚本常需要访问文件、远程计算机和 API。安全设计的目标是保护凭据、限制权限，并确保外部输入不会扩大脚本的操作范围。

## 学习目标

- 使用 `PSCredential` 获取凭据。
- 理解安全字符串的适用范围。
- 选择合适的凭据库和密钥管理方式。
- 应用最小权限原则。
- 了解脚本签名和外部输入验证。

## 18.1 避免明文密码

不应在脚本中写：

```powershell
$password = 'MyPassword123'
```

也不应把密码、Token 或私钥提交到 Git。常见泄露位置包括：

- 源代码和配置文件。
- 命令历史。
- 日志和异常消息。
- 管道转储的完整对象。
- CI 构建产物。
- 截图和故障报告。

如果凭据已经泄露，仅删除文件或最新提交不能撤销其效力，应立即轮换并检查使用情况。

## 18.2 使用 `PSCredential`

交互获取：

```powershell
$credential = Get-Credential -Message '请输入远程管理凭据'
$credential.UserName
```

传给支持凭据的命令：

```powershell
Invoke-Command -ComputerName 'Server01' -Credential $credential -ScriptBlock {
    Get-Date
}
```

密码部分保存在 `SecureString` 中。`PSCredential` 便于传递用户名和密码，但不是自动加密存储系统。

从凭据获取明文密码是可能的，因此不要为了让日志“更完整”而输出凭据对象或调用密码转换方法。

## 18.3 安全字符串的适用范围

创建安全字符串：

```powershell
$secure = Read-Host '请输入密码' -AsSecureString
```

构造凭据：

```powershell
$credential = [PSCredential]::new('username', $secure)
```

安全字符串可以减少内存中明文暴露，并提供受控传递方式，但它不能解决所有密钥管理问题：

- 脚本仍可能把其转换为明文。
- 进程转储和恶意代码仍可能获取秘密。
- 跨用户、跨机器持久化能力有限。
- 不同平台的保护机制不同。

不要把 `ConvertFrom-SecureString` 生成的文本默认理解为可安全共享的密码文件。密钥、用户和机器范围必须明确。

## 18.4 使用凭据库与密钥管理工具

生产环境优先考虑：

- Windows 凭据管理器。
- 操作系统密钥链。
- 云密钥管理服务。
- 企业密码保险库。
- CI/CD 平台的受保护秘密变量。
- PowerShell SecretManagement 及经过批准的扩展。

SecretManagement 是统一接口，实际秘密存储由扩展提供。评估时应确认：

- 加密和访问控制方式。
- 当前用户或服务账户是否可用。
- 非交互计划任务能否读取。
- 秘密如何轮换和审计。
- 扩展来源和维护状态。

秘密应通过受保护通道在运行时注入，不要为了让计划任务方便而复制到多个明文文件。

## 18.5 最小权限原则

自动化账户只应拥有完成任务所需的权限：

- 只读巡检使用只读权限。
- 限定可访问目录和 API 范围。
- 限定目标计算机和资源组。
- 避免长期使用管理员账户。
- 为测试和生产使用不同凭据。
- 定期审查和撤销不再需要的权限。

修改操作与查询操作可以分离权限。例如，报告生成器不需要删除文件的权限。

## 18.6 脚本签名基础

Authenticode 签名可帮助验证脚本发布者和内容是否被修改。签名需要代码签名证书：

```powershell
$certificate = Get-ChildItem Cert:\CurrentUser\My -CodeSigningCert |
    Select-Object -First 1
```

签名：

```powershell
Set-AuthenticodeSignature `
    -FilePath './script.ps1' `
    -Certificate $certificate
```

验证：

```powershell
Get-AuthenticodeSignature './script.ps1'
```

自签名证书适合理解流程，但不自动提供组织范围内的信任。生产环境应使用受信任证书、时间戳和组织的发布流程。

签名不能证明脚本逻辑安全，也不能替代代码审查。

## 18.7 安全处理外部输入

验证允许值：

```powershell
param(
    [ValidateSet('Daily', 'Weekly')]
    [string]$ReportType
)
```

限制路径范围：

```powershell
$root = [System.IO.Path]::GetFullPath('./data')
$target = [System.IO.Path]::GetFullPath($InputPath)

if (-not $target.StartsWith($root + [System.IO.Path]::DirectorySeparatorChar, [System.StringComparison]::OrdinalIgnoreCase)) {
    throw '目标路径超出允许目录'
}
```

此示例适合 Windows 的大小写规则。跨平台脚本应根据文件系统调整比较方式，并考虑符号链接和路径规范化。

其他原则：

- 优先使用参数化 API，避免拼接命令文本。
- 使用 `-LiteralPath` 处理确定路径。
- 对文件名、扩展名、大小和数量设置限制。
- 不执行下载后未经检查的脚本。
- 反序列化不可信数据前评估风险。

## 18.8 日志与敏感数据

日志应记录：

- 时间和任务名称。
- 目标的必要标识。
- 成功、失败和重试状态。
- 错误摘要和关联 ID。

避免记录：

- 密码、Token、私钥。
- 完整认证请求头。
- 不必要的个人数据。
- 包含秘密的完整配置对象。

可以集中脱敏：

```powershell
function Protect-LogText {
    param([string]$Text)

    $Text -replace '(?i)(Bearer\s+)[A-Za-z0-9._-]+', '$1***'
}
```

脱敏规则只是最后防线，不能替代“不要记录秘密”的设计。

## 18.9 常见问题

### `SecureString` 是否意味着密码绝对安全？

它提供一定保护，但不能防止所有内存、宿主和恶意代码风险。秘密生命周期仍需管理。

### 可以把加密密码文件提交到仓库吗？

不建议把秘密材料与代码共同分发。解密钥匙的位置、用户范围和轮换流程都会增加风险。

### 脚本签名后就能运行所有签名脚本吗？

还取决于证书信任、执行策略和组织设置。签名只是验证来源和完整性的一部分。

### 为什么计划任务读取不到当前用户凭据？

任务可能使用不同账户或会话。应使用任务账户可访问且经过批准的密钥存储。

### 路径验证为什么需要规范化？

`..`、符号链接和大小写规则可能让表面路径与实际路径不同。仅检查字符串开头不够。

## 18.10 随堂练习

1. 使用 `Get-Credential` 创建凭据对象，但不输出密码。
2. 检查脚本和日志是否包含明文秘密。
3. 为自动化任务列出最小权限清单。
4. 为报告类型和重试次数添加输入验证。
5. 编写限制在测试目录内的路径检查。
6. 在测试环境创建自签名证书并了解签名流程。
7. 制定秘密泄露后的轮换和清理步骤。

## 本章小结

- 明文秘密不应进入源码、历史、日志和构建产物。
- `PSCredential` 和 `SecureString` 提供受控传递，但不等同于完整密钥管理。
- 生产秘密应使用受批准的凭据库，并支持轮换和审计。
- 自动化账户应遵循最小权限原则。
- 签名验证来源和完整性，输入验证限制操作范围。
- 日志应保留诊断上下文，同时避免敏感数据。
