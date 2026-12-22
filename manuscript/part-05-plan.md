# 第五篇写作指南：自动化进阶与工程实践

本篇帮助读者把可运行脚本提升为可长期维护的自动化工具：调用外部 API、保护凭据、处理临时故障、编写测试，并通过 Git 和持续集成管理发布。

所有示例应避免真实秘密和高风险生产操作，网络请求使用有限超时与重试，测试通过 Mock 隔离外部副作用。

## 第 17 章　调用 Web 与 REST API

### 学习目标

- 理解 HTTP 方法、状态码和 REST 资源。
- 使用 `Invoke-WebRequest` 与 `Invoke-RestMethod`。
- 构造查询参数、请求头和 JSON 请求体。
- 处理分页、限流和下载校验。
- 安全使用 API Token。

### 核心示例

```powershell
$response = Invoke-RestMethod `
    -Uri 'https://api.github.com/repos/PowerShell/PowerShell' `
    -Headers @{ 'User-Agent' = 'PowerShellBook' } `
    -TimeoutSec 30
```

演示 URI 编码、JSON 请求体、分页终止条件、`429` 处理和 SHA256 校验。

### 练习重点

- 保存并重新读取 API 响应。
- 区分认证错误与临时网络失败。
- 防止分页无限循环。
- 检查日志是否泄露认证信息。

## 第 18 章　凭据、权限与脚本安全

### 学习目标

- 避免在源码和日志中保存明文秘密。
- 使用 `PSCredential` 和 `SecureString`。
- 选择受保护的凭据库。
- 应用最小权限原则。
- 了解脚本签名和输入验证。

### 核心示例

```powershell
$credential = Get-Credential
Invoke-Command -ComputerName 'Server01' -Credential $credential -ScriptBlock {
    Get-Date
}
```

演示路径范围检查、日志脱敏、签名验证和秘密轮换流程。

### 练习重点

- 审查脚本中的敏感信息。
- 为自动化账户列出最小权限。
- 验证外部路径和允许值。
- 制定凭据泄露后的处理步骤。

## 第 19 章　让自动化脚本稳定可维护

### 学习目标

- 分离配置、逻辑、数据和秘密。
- 设计日志和结构化运行结果。
- 实现幂等、超时和有限重试。
- 检查前置条件并处理部分成功。
- 提供退出码和注释型帮助。

### 核心示例

```powershell
Invoke-WithRetry -MaximumAttempts 3 -Operation {
    Invoke-RestMethod -Uri $uri -TimeoutSec 30 -ErrorAction Stop
}
```

实现幂等目录创建、逐目标结果对象和批处理退出码约定。

### 练习重点

- 将环境配置提取到 JSON。
- 区分可重试和不可重试错误。
- 模拟部分成功并生成报告。
- 使用 `Get-Help` 验证脚本帮助。

## 第 20 章　测试、质量检查与版本管理

### 学习目标

- 使用 Git 管理脚本变更。
- 使用 PSScriptAnalyzer 检查代码。
- 使用 Pester 验证正常和异常路径。
- Mock 外部命令和真实系统依赖。
- 在持续集成中运行检查并准备发布。

### 核心示例

```powershell
Describe 'ConvertTo-Megabyte' {
    It '将 1 MB 转换为 1' {
        ConvertTo-Megabyte -Bytes 1MB | Should -Be 1
    }
}
```

演示 `Mock`、`Should -Invoke`、临时测试目录和 CI 工作流。

### 练习重点

- 测试边界、空值和异常。
- 隔离文件、网络和进程副作用。
- 处理静态分析警告。
- 在干净环境验证模块导入和测试。

## 第五篇综合实践：可靠的 API 数据采集器

读者创建一个 API 数据采集模块，完成：

- 从 JSON 读取非敏感配置。
- 从受保护来源注入 Token。
- 处理查询参数、分页、超时和有限重试。
- 保存结构化结果和运行日志。
- 使用 Pester Mock API 响应。
- 使用 Git、静态分析和 CI 验证变更。

要求：

1. 不包含任何真实秘密。
2. 分页具有明确终止条件。
3. 认证错误不会被无意义重试。
4. 日志包含上下文但完成敏感信息保护。
5. 正常、分页、限流和失败路径均有测试。

## 第五篇完成标准

读者能够独立回答：

- 如何构造并验证一个可靠的 API 请求？
- 凭据、配置和普通数据分别应该保存在哪里？
- 为什么幂等和重试需要共同设计？
- 如何表达部分成功并设置退出码？
- 单元测试与集成测试分别验证什么？
- 发布前如何确认版本、依赖和包内容？

完成这些目标后，进入第六篇，通过四个综合项目整合全书知识。
