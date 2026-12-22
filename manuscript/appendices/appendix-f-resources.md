# 附录 F　推荐阅读与官方学习资源

## 官方文档

- [PowerShell 文档](https://learn.microsoft.com/powershell/)
- [PowerShell 安装指南](https://learn.microsoft.com/powershell/scripting/install/installing-powershell)
- [PowerShell GitHub 仓库](https://github.com/PowerShell/PowerShell)
- [PowerShell Gallery](https://www.powershellgallery.com/)
- [VS Code PowerShell 扩展](https://marketplace.visualstudio.com/items?itemName=ms-vscode.PowerShell)
- [Pester](https://pester.dev/)
- [PSScriptAnalyzer](https://github.com/PowerShell/PSScriptAnalyzer)

链接内容和模块版本会更新，学习时应以当前官方文档为准。

## 推荐 `about_` 主题

```powershell
Get-Help about_Command_Syntax
Get-Help about_Parameters
Get-Help about_Pipelines
Get-Help about_Objects
Get-Help about_Variables
Get-Help about_Arrays
Get-Help about_Hash_Tables
Get-Help about_Operators
Get-Help about_Comparison_Operators
Get-Help about_If
Get-Help about_Switch
Get-Help about_Foreach
Get-Help about_Functions
Get-Help about_Functions_Advanced
Get-Help about_Scopes
Get-Help about_Try_Catch_Finally
Get-Help about_Modules
Get-Help about_Comment_Based_Help
```

如果本地帮助不完整，可使用 `Update-Help` 或访问在线文档。

## 后续学习路径

### 系统管理方向

- 深入 CIM 和 Windows 管理类。
- 学习 Active Directory、组策略和远程管理。
- 研究权限、日志和配置管理。
- 在实验环境练习故障恢复。

### DevOps 方向

- 学习 Git、CI/CD 和构建自动化。
- 研究 Pester 集成测试和测试矩阵。
- 使用 SecretManagement 与云密钥服务。
- 发布私有模块并维护语义化版本。

### 数据与 API 方向

- 深入学习 JSON、XML 和 HTTP。
- 研究 API 分页、限流、认证和幂等。
- 使用结构化日志和报表。
- 评估大数据量下的流式处理和性能。

## 实践建议

1. 每周选择一个小而明确的重复任务。
2. 先用只读命令获取和验证数据。
3. 将逻辑拆成可测试函数。
4. 为修改操作加入预览、日志和恢复方案。
5. 使用 Git 保存每次可理解的改进。
6. 在真实部署前使用非生产账户和数据验收。
