# 附录 A　常用 Cmdlet 速查表

## 探索与帮助

| 命令 | 用途 |
| --- | --- |
| `Get-Command` | 查找命令、来源和语法 |
| `Get-Help` | 查看命令帮助 |
| `Get-Member` | 查看对象类型和成员 |
| `Get-Verb` | 查看约定动词 |
| `Get-Alias` | 查看别名映射 |
| `Update-Help` | 更新本地帮助 |

## 对象与数据

| 命令 | 用途 |
| --- | --- |
| `Where-Object` | 筛选对象 |
| `Select-Object` | 选择属性或结果数量 |
| `Sort-Object` | 排序 |
| `Group-Object` | 分组 |
| `Measure-Object` | 计数和数值统计 |
| `ForEach-Object` | 逐项处理管道对象 |
| `ConvertTo-Json` | 对象转 JSON |
| `ConvertFrom-Json` | JSON 转对象 |
| `Export-Csv` | 导出 CSV |
| `Import-Csv` | 导入 CSV |

## 文件与文本

| 命令 | 用途 |
| --- | --- |
| `Get-Location` | 查看当前位置 |
| `Set-Location` | 切换位置 |
| `Get-ChildItem` | 获取目录项目 |
| `Get-Item` | 获取指定项目 |
| `New-Item` | 创建项目 |
| `Copy-Item` | 复制项目 |
| `Move-Item` | 移动项目 |
| `Rename-Item` | 重命名 |
| `Remove-Item` | 删除项目 |
| `Test-Path` | 检查路径 |
| `Resolve-Path` | 解析路径 |
| `Join-Path` | 拼接路径 |
| `Get-Content` | 读取文本 |
| `Set-Content` | 写入文本 |
| `Add-Content` | 追加文本 |
| `Select-String` | 搜索文本 |
| `Get-FileHash` | 计算文件哈希 |

## 系统与远程

| 命令 | 用途 |
| --- | --- |
| `Get-Process` | 获取进程 |
| `Start-Process` | 启动进程 |
| `Stop-Process` | 停止进程 |
| `Get-Service` | 获取 Windows 服务 |
| `Get-WinEvent` | 查询 Windows 事件日志 |
| `Get-CimInstance` | 查询 CIM 管理信息 |
| `Invoke-Command` | 执行本地或远程脚本块 |
| `New-PSSession` | 创建持久远程会话 |
| `Remove-PSSession` | 清理远程会话 |
| `Start-Job` | 启动后台 Job |
| `Receive-Job` | 接收 Job 结果 |
| `Remove-Job` | 清理 Job |

## Web 与模块

| 命令 | 用途 |
| --- | --- |
| `Invoke-WebRequest` | 请求 Web 或下载文件 |
| `Invoke-RestMethod` | 调用并解析 REST API |
| `Get-Credential` | 获取凭据 |
| `Import-Module` | 导入模块 |
| `Get-Module` | 查看模块 |
| `Remove-Module` | 从会话卸载模块 |
| `Find-Module` | 搜索仓库模块 |
| `Install-Module` | 安装模块 |
| `Export-ModuleMember` | 导出模块成员 |
