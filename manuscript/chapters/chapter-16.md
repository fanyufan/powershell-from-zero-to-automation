# 第 16 章　远程管理与后台任务

当任务需要跨多台计算机执行，或运行时间较长时，可以使用 PowerShell 远程会话、后台 Job 和计划任务。

## 学习目标

- 理解 PowerShell 远程处理的基本原理。
- 执行一对一和一对多远程命令。
- 创建、复用和清理会话。
- 使用后台 Job 执行异步任务。
- 将脚本配置为定时运行。

## 16.1 远程处理基础

PowerShell 远程处理允许在目标计算机上执行命令并返回结果。常见连接方式包括：

- Windows 环境中的 WinRM/WSMan。
- 支持平台上的 SSH 远程处理。

远程执行需要满足：

- 目标启用并配置远程服务。
- 网络和防火墙允许连接。
- 凭据具有目标权限。
- 主机名、证书和信任配置符合要求。

Windows 上可用管理员权限检查并配置：

```powershell
Enable-PSRemoting
```

该命令会修改系统远程管理配置，应在了解组织策略后执行。域环境常通过组策略统一管理。

## 16.2 执行远程命令

Windows/WinRM 示例：

```powershell
Invoke-Command -ComputerName 'Server01' -ScriptBlock {
    Get-ComputerInfo | Select-Object CsName, OsVersion
}
```

获取简单信息：

```powershell
Invoke-Command -ComputerName 'Server01' -ScriptBlock {
    [PSCustomObject]@{
        ComputerName = $env:COMPUTERNAME
        Time         = Get-Date
    }
}
```

指定凭据：

```powershell
$credential = Get-Credential
Invoke-Command -ComputerName 'Server01' -Credential $credential -ScriptBlock {
    Get-Process | Select-Object -First 5
}
```

`Get-Credential` 会安全提示输入凭据，不需要在脚本中写入明文密码。

SSH 远程处理通常使用 `-HostName`，并依赖相应 SSH 配置：

```powershell
Invoke-Command -HostName 'server01.example.com' -UserName 'admin' -ScriptBlock {
    Get-Process | Select-Object -First 5
}
```

实际可用参数和认证方式以当前环境帮助为准。

## 16.3 一对多批量执行

```powershell
$computers = 'Server01', 'Server02'

Invoke-Command -ComputerName $computers -ScriptBlock {
    Get-Date
}
```

返回对象通常附带 `PSComputerName`、`RunspaceId` 等远程元数据，可用于标识来源。

批量执行应处理单台失败：

```powershell
$results = foreach ($computer in $computers) {
    try {
        Invoke-Command -ComputerName $computer -ScriptBlock { Get-Date } -ErrorAction Stop
    }
    catch {
        [PSCustomObject]@{
            PSComputerName = $computer
            Status         = 'Failed'
            Message        = $_.Exception.Message
        }
    }
}
```

逐台调用更容易控制错误，但并发性能不同。大量计算机应评估连接数、超时、限流和目标负载。

## 16.4 使用持久会话

创建会话：

```powershell
$session = New-PSSession -ComputerName 'Server01'
```

复用：

```powershell
Invoke-Command -Session $session -ScriptBlock {
    Get-Location
}
```

进入交互式远程会话：

```powershell
Enter-PSSession -Session $session
```

退出交互会话：

```powershell
exit
```

清理：

```powershell
$session | Remove-PSSession
```

持久会话适合多次调用，但会占用本地和远程资源。脚本应使用 `try/finally` 确保会话清理。

## 16.5 本地变量与远程反序列化对象

将本地变量传入远程脚本块：

```powershell
$processName = 'pwsh'

Invoke-Command -ComputerName 'Server01' -ScriptBlock {
    Get-Process -Name $using:processName
}
```

`$using:` 作用域修饰符将本地值传入远程命令。

远程返回的对象通常是反序列化对象，保留数据属性，但不再具有原始对象的实时方法。需要执行远程操作时，应在远程脚本块内完成：

```powershell
Invoke-Command -ComputerName 'Server01' -ScriptBlock {
    Get-ChildItem -LiteralPath 'C:\Temp' -File |
        Select-Object Name, Length
}
```

不要把远程反序列化对象当成本地实时文件或进程句柄。

## 16.6 使用后台 Job

启动本地后台 Job：

```powershell
$job = Start-Job -ScriptBlock {
    Start-Sleep -Seconds 2
    Get-Date
}
```

查看状态：

```powershell
Get-Job
```

等待：

```powershell
$job | Wait-Job
```

接收结果：

```powershell
$job | Receive-Job
```

`Receive-Job` 默认会取出结果，使后续再次接收时看不到相同数据。保留结果：

```powershell
$job | Receive-Job -Keep
```

清理：

```powershell
$job | Remove-Job
```

后台 Job 不一定加快单条简单命令。进程启动和序列化有开销，适合独立、耗时或需要并行的任务。

## 16.7 管理 Job 错误和生命周期

```powershell
$jobs = 1..3 | ForEach-Object {
    Start-Job -ScriptBlock {
        param($value)
        "处理 $value"
    } -ArgumentList $_
}

$jobs | Wait-Job | Out-Null

foreach ($job in $jobs) {
    if ($job.State -eq 'Completed') {
        $job | Receive-Job
    }
    else {
        [PSCustomObject]@{
            Id     = $job.Id
            State  = $job.State
            Reason = $job.ChildJobs[0].JobStateInfo.Reason
        }
    }
}

$jobs | Remove-Job
```

Job 运行后应及时接收结果、检查子 Job 状态并清理。仅等待完成不等于所有业务逻辑都成功。

## 16.8 使用 Windows 计划任务

创建每五分钟执行一次的任务前，可先了解计划任务 Cmdlet：

```powershell
Get-Command -Module ScheduledTasks
```

下面创建一次性测试任务：

```powershell
$action = New-ScheduledTaskAction `
    -Execute 'pwsh.exe' `
    -Argument '-NoProfile -File "C:\Scripts\SystemReport.ps1"'

$trigger = New-ScheduledTaskTrigger `
    -Once `
    -At (Get-Date).AddMinutes(5)

Register-ScheduledTask `
    -TaskName 'PowerShellBook-SystemReport' `
    -Action $action `
    -Trigger $trigger `
    -Description 'PowerShell book practice'
```

查看：

```powershell
Get-ScheduledTask -TaskName 'PowerShellBook-SystemReport'
```

删除测试任务：

```powershell
Unregister-ScheduledTask -TaskName 'PowerShellBook-SystemReport' -Confirm:$false
```

生产任务还应配置运行账户、权限、条件、重试和日志。脚本应使用绝对路径，避免依赖交互桌面和当前目录。

macOS 和 Linux 可使用系统调度服务，例如 `cron` 或 `systemd` 定时器。无论平台如何，都应测试非交互环境、权限和输出重定向。

## 16.9 常见问题

### 远程命令提示拒绝访问怎么办？

检查远程服务、防火墙、账户权限、认证方式和主机信任。不要通过关闭全部安全验证来绕过问题。

### 为什么远程对象不能调用方法？

远程结果通常是反序列化快照。需要实时方法的操作应在远程端执行。

### 为什么后台 Job 没有结果？

检查 `State`、子 Job 错误和 `Receive-Job` 是否已经取出结果。必要时使用 `-Keep`。

### 计划任务手动运行正常，定时为什么失败？

常见原因包括运行账户不同、工作目录不同、缺少环境变量、执行策略、网络凭据和相对路径。

### 任务失败后为什么没有日志？

计划任务宿主和脚本权限可能不同。将日志写入明确可写目录，并同时记录标准输出、错误和退出码。

## 16.10 随堂练习

1. 在受控测试计算机上执行只读远程命令。
2. 使用 `$using:` 向远程脚本块传递进程名。
3. 创建持久会话，执行两次命令后清理。
4. 启动三个后台 Job，等待、接收结果并删除。
5. 为一个 Job 制造失败并检查失败原因。
6. Windows 用户创建一次性计划任务，验证后删除。
7. 为计划任务脚本补充绝对路径、日志和退出码。

## 本章小结

- 远程处理依赖服务、网络、身份验证和权限配置。
- `Invoke-Command` 支持一对一和一对多执行，持久会话可复用连接。
- 远程结果是反序列化对象，`$using:` 可传入本地值。
- 后台 Job 需要等待、检查、接收和清理。
- 计划任务必须考虑非交互账户、工作目录、权限和日志。
