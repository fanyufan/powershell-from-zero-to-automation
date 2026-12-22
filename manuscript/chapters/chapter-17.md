# 第 17 章　调用 Web 与 REST API

PowerShell 可以请求网页、下载文件并调用 REST API，将外部数据纳入自动化流程。可靠的调用需要处理身份验证、状态码、分页、限流和超时。

## 学习目标

- 理解 HTTP 请求和 REST API 的基本概念。
- 使用 `Invoke-WebRequest` 与 `Invoke-RestMethod`。
- 构造查询参数、请求头和 JSON 请求体。
- 处理分页、限流和下载校验。
- 安全使用 API Token。

## 17.1 HTTP 与 REST 基础

一次 HTTP 请求通常包含：

- 方法：`GET`、`POST`、`PUT`、`PATCH`、`DELETE` 等。
- URI：资源地址。
- 请求头：内容类型、身份验证等元数据。
- 请求体：提交的数据，常用于 `POST` 和 `PATCH`。

响应通常包含状态码、响应头和响应体：

- `200`：成功。
- `201`：已创建。
- `204`：成功且无响应体。
- `400`：请求无效。
- `401`：未认证。
- `403`：无权限。
- `404`：资源不存在。
- `429`：请求过多。
- `500` 及以上：服务端错误。

REST API 通常使用 URI 表示资源，用 HTTP 方法表示操作，但具体行为必须查阅服务文档。

## 17.2 使用 `Invoke-RestMethod`

请求 GitHub 的公开仓库信息：

```powershell
$uri = 'https://api.github.com/repos/PowerShell/PowerShell'
$response = Invoke-RestMethod -Uri $uri -Headers @{
    'User-Agent' = 'PowerShellBook'
}

$response.full_name
$response.default_branch
$response.stargazers_count
```

`Invoke-RestMethod` 会根据响应内容自动尝试解析 JSON 等数据，返回对象。

保存响应：

```powershell
$response | ConvertTo-Json -Depth 5 |
    Set-Content './repository.json' -Encoding utf8
```

API 返回字段、限流和访问政策可能变化，正式脚本应以服务当前文档为准。

## 17.3 使用 `Invoke-WebRequest`

```powershell
$response = Invoke-WebRequest -Uri 'https://www.example.com'
$response.StatusCode
$response.Content
$response.Headers
```

它适合需要访问原始响应、网页内容、响应头或下载文件的场景。

在 PowerShell 7 中，非成功 HTTP 状态码默认可能产生错误。需要自行检查错误响应时可了解：

```powershell
Invoke-WebRequest -Uri $uri -SkipHttpErrorCheck
```

该参数并非 Windows PowerShell 5.1 的通用选项。跨版本脚本应明确处理差异。

## 17.4 构造查询参数

简单查询：

```powershell
$uri = 'https://api.example.com/items?page=2&pageSize=50'
```

动态值应进行 URI 编码：

```powershell
$keyword = 'Power Shell'
$encoded = [uri]::EscapeDataString($keyword)
$uri = "https://api.example.com/search?q=$encoded"
```

不要直接拼接包含 `&`、`#` 或空格的未编码用户输入，否则查询含义可能改变。

请求公共 API 时使用文档规定的参数名和分页方式，不要假设所有服务都使用 `page` 和 `pageSize`。

## 17.5 请求头与 JSON 请求体

```powershell
$headers = @{
    Accept        = 'application/json'
    Authorization = "Bearer $token"
}

$body = @{
    name    = 'demo'
    enabled = $true
    count   = 3
} | ConvertTo-Json

Invoke-RestMethod `
    -Method Post `
    -Uri 'https://api.example.com/items' `
    -Headers $headers `
    -ContentType 'application/json' `
    -Body $body
```

`ContentType` 告诉服务端请求体格式。身份验证方式可能是 Bearer Token、API Key、基本认证或签名，应遵循 API 文档。

不要将包含 `Authorization` 的完整请求头输出到日志。

## 17.6 处理分页

常见分页方式包括页码、游标和链接头。下面是页码模式示例：

```powershell
$allItems = [System.Collections.Generic.List[object]]::new()
$page = 1

do {
    $response = Invoke-RestMethod `
        -Uri "https://api.example.com/items?page=$page&pageSize=100" `
        -ErrorAction Stop

    foreach ($item in $response.items) {
        $allItems.Add($item)
    }

    $page++
} while ($response.items.Count -gt 0)
```

真实脚本应增加最大页数、空响应检查和终止条件，防止 API 行为变化导致无限循环。

若响应使用游标，应保存 `nextCursor` 并以其是否存在作为继续条件，而不是套用上例。

## 17.7 处理限流与重试

遇到 `429` 或服务端临时错误时，可根据响应头和 API 文档重试：

```powershell
$maximumAttempts = 3

for ($attempt = 1; $attempt -le $maximumAttempts; $attempt++) {
    try {
        $result = Invoke-RestMethod -Uri $uri -TimeoutSec 30 -ErrorAction Stop
        break
    }
    catch {
        if ($attempt -eq $maximumAttempts) {
            throw
        }

        $delay = [math]::Pow(2, $attempt)
        Write-Warning "请求失败，$delay 秒后重试"
        Start-Sleep -Seconds $delay
    }
}
```

如果服务提供 `Retry-After`，应优先遵循。`401` 和多数 `400` 类错误通常需要修正认证或请求，盲目重试没有意义。

## 17.8 下载文件并校验

```powershell
$uri = 'https://example.com/tool.zip'
$destination = './tool.zip'

Invoke-WebRequest -Uri $uri -OutFile $destination -ErrorAction Stop
Get-FileHash -LiteralPath $destination -Algorithm SHA256
```

如果发布者提供校验值，应比较哈希：

```powershell
$expected = '发布者提供的SHA256值'
$actual = (Get-FileHash -LiteralPath $destination -Algorithm SHA256).Hash

if ($actual -ne $expected) {
    throw '下载文件校验失败'
}
```

校验值应通过可信渠道获得。仅从同一不可信来源同时下载文件和哈希，不能建立完整信任。

## 17.9 身份认证与 Token

从受保护环境读取 Token：

```powershell
$token = $env:API_TOKEN
if ([string]::IsNullOrWhiteSpace($token)) {
    throw '缺少 API_TOKEN'
}
```

环境变量适合演示进程级注入，但长期密钥管理应使用组织认可的密钥库。日志中避免输出 Token、完整认证请求和敏感响应。

最小化 Token 权限、设置过期时间并支持轮换。仓库中应忽略本地密钥文件。

## 17.10 常见问题

### 为什么返回的是字符串而不是对象？

响应可能不是 JSON，或 `Content-Type` 不符合解析预期。检查原始响应和服务文档。

### 为什么浏览器能访问，脚本却返回 401？

浏览器可能使用已有登录状态，脚本需要自己的认证方式。检查 Token、权限和请求头。

### 为什么分页结果重复或遗漏？

确认排序是否稳定、页码从 0 还是 1 开始，以及采集期间数据是否变化。游标分页通常更适合动态数据。

### 超时如何设置？

PowerShell 7 可使用 `-TimeoutSec`，同时配置有限重试。超时不能只靠无限等待外部命令。

### 如何调试请求失败？

记录 URI 的非敏感部分、状态码和响应摘要。必要时在测试环境查看完整响应，但清除认证信息。

## 17.11 随堂练习

1. 请求一个公开 API 并输出三个字段。
2. 将响应保存为 JSON，再重新读取。
3. 对包含空格的搜索词进行 URI 编码。
4. 构造包含布尔值和数组的 JSON 请求体。
5. 为 API 请求添加三次有限重试。
6. 下载测试文件并计算 SHA256。
7. 检查日志和异常输出是否泄露 Token。

## 本章小结

- `Invoke-RestMethod` 适合解析 API 数据，`Invoke-WebRequest` 适合原始响应和下载。
- 查询参数应正确编码，JSON 请求体应明确内容类型。
- 分页和限流方式由 API 定义，需要明确终止条件。
- 认证失败和请求格式错误通常不应盲目重试。
- 下载文件应校验来源和哈希，Token 应使用受保护存储。
