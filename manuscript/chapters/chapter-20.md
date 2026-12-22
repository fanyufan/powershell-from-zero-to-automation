# 第 20 章　测试、质量检查与版本管理

自动化脚本会修改真实环境，因此需要测试和版本管理。Pester 验证行为，PSScriptAnalyzer 检查常见问题，Git 记录变更，持续集成让检查自动执行。

## 学习目标

- 使用 Git 管理脚本版本。
- 使用 PSScriptAnalyzer 检查代码。
- 使用 Pester 编写单元测试。
- Mock 外部命令并测试错误路径。
- 在持续集成中运行检查并准备发布。

## 20.1 使用 Git 管理脚本

初始化仓库：

```bash
git init
git status
```

查看变更：

```bash
git diff
```

提交前检查：

```bash
git add .
git diff --cached
git commit -m "Add file report module"
```

`.gitignore` 可忽略：

```gitignore
*.log
/output/
/local-config.json
/secrets/
```

忽略规则不会自动删除已经提交的秘密。秘密泄露后需要轮换，并使用正式流程清理历史。

提交应围绕可理解的变更，避免一次混合功能、格式和无关文件。

## 20.2 使用 PSScriptAnalyzer

安装：

```powershell
Install-Module -Name PSScriptAnalyzer -Scope CurrentUser
```

检查文件：

```powershell
Invoke-ScriptAnalyzer -Path './FileTools'
```

递归检查：

```powershell
Invoke-ScriptAnalyzer -Path './FileTools' -Recurse
```

输出包含规则、严重级别、位置和消息。应逐项理解警告，不要机械关闭规则。

可以通过设置文件选择规则和例外：

```powershell
Invoke-ScriptAnalyzer -Path './FileTools' -Recurse -Settings './PSScriptAnalyzerSettings.psd1'
```

确需抑制规则时，应限定范围并记录原因，而不是对整个仓库禁用。

## 20.3 创建第一个 Pester 测试

安装 Pester 5：

```powershell
Install-Module -Name Pester -Scope CurrentUser
```

假设 `MathTools.psm1` 包含：

```powershell
function ConvertTo-Megabyte {
    param([double]$Bytes)
    [math]::Round($Bytes / 1MB, 2)
}

Export-ModuleMember -Function ConvertTo-Megabyte
```

创建 `MathTools.Tests.ps1`：

```powershell
BeforeAll {
    Import-Module "$PSScriptRoot/MathTools.psm1" -Force
}

Describe 'ConvertTo-Megabyte' {
    It '将 1 MB 转换为 1' {
        ConvertTo-Megabyte -Bytes 1MB | Should -Be 1
    }

    It '保留两位小数' {
        ConvertTo-Megabyte -Bytes 1572864 | Should -Be 1.5
    }
}
```

运行：

```powershell
Invoke-Pester -Path './MathTools.Tests.ps1'
```

测试名称应描述行为和预期，测试数据应简单明确。

## 20.4 测试边界和错误路径

为函数添加验证：

```powershell
function Get-EvenNumber {
    param(
        [ValidateRange(0, 100)]
        [int]$Number
    )

    if ($Number % 2 -ne 0) {
        throw '数字必须是偶数'
    }

    $Number
}
```

测试：

```powershell
Describe 'Get-EvenNumber' {
    It '接受偶数' {
        Get-EvenNumber 2 | Should -Be 2
    }

    It '拒绝奇数' {
        { Get-EvenNumber 3 } | Should -Throw '*偶数*'
    }

    It '拒绝超出范围的数字' {
        { Get-EvenNumber 102 } | Should -Throw
    }
}
```

边界测试至少考虑最小值、最大值、空值、空集合和无效输入。

## 20.5 Mock 外部命令

测试文件处理函数时，可以避免访问真实文件系统：

```powershell
BeforeAll {
    Import-Module "$PSScriptRoot/FileTools.psm1" -Force
}

Describe 'Get-FileSizeReport' {
    It '返回文件大小对象' {
        InModuleScope FileTools {
            Mock Get-ChildItem {
                [PSCustomObject]@{
                    Name   = 'demo.txt'
                    Length = 100
                }
            }

            $result = Get-FileSizeReport -LiteralPath './unused'
            $result.Name | Should -Be 'demo.txt'
            $result.Length | Should -Be 100

            Should -Invoke Get-ChildItem -Times 1 -Exactly
        }
    }
}
```

Mock 应隔离进程、网络、注册表和真实删除操作，同时保留需要验证的核心逻辑。Mock 过多会导致测试只复制实现细节，应围绕可观察行为设计。

## 20.6 测试清理和临时文件

需要真实文件测试时，使用独立临时目录：

```powershell
Describe 'Export report' {
    BeforeEach {
        $testDirectory = Join-Path ([System.IO.Path]::GetTempPath()) ([guid]::NewGuid().ToString())
        New-Item -ItemType Directory -Path $testDirectory
    }

    AfterEach {
        if (Test-Path -LiteralPath $testDirectory) {
            Remove-Item -LiteralPath $testDirectory -Recurse -Force
        }
    }

    It '创建报告文件' {
        $path = Join-Path $testDirectory 'report.csv'
        [PSCustomObject]@{ Name = 'demo' } |
            Export-Csv -LiteralPath $path -NoTypeInformation

        Test-Path -LiteralPath $path | Should -BeTrue
    }
}
```

测试只能删除自己创建且经过验证的临时目录，避免变量为空时扩大删除范围。

## 20.7 在持续集成中运行检查

GitHub Actions 示例：

```yaml
name: test
on:
  push:
  pull_request:

jobs:
  pester:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install modules
        shell: pwsh
        run: |
          Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
          Install-Module Pester, PSScriptAnalyzer -Force -Scope CurrentUser
      - name: Analyze
        shell: pwsh
        run: Invoke-ScriptAnalyzer -Path . -Recurse -EnableExit
      - name: Test
        shell: pwsh
        run: Invoke-Pester -Path . -CI
```

示例会安装最新兼容模块。稳定项目应评估固定主要版本、缓存和供应链要求。Windows 专属测试应选择 Windows Runner，并区分平台测试矩阵。

## 20.8 发布脚本与模块

发布前检查：

- 所有测试和分析通过。
- 模块清单版本已更新。
- 导出函数与文档一致。
- 变更记录完整。
- 不包含本地配置和秘密。
- 在干净环境验证安装和导入。

发布模块：

```powershell
Publish-Module -Path './FileTools' -Repository PSGallery -NuGetApiKey $apiKey
```

API Key 应从受保护秘密存储注入。发布通常难以撤销且影响用户，应先检查包内容和目标仓库。

## 20.9 常见问题

### 测试通过是否代表脚本完全可靠？

测试只覆盖已定义场景。还需要真实环境验证、权限测试、失败注入和运行监控。

### 单元测试与集成测试如何分工？

单元测试用 Mock 验证局部逻辑，集成测试在受控环境验证真实文件、网络和系统交互。两者都需要。

### 分析器警告必须全部关闭吗？

应理解并修复实际问题。确有合理例外时局部抑制并说明原因。

### CI 中为什么要固定依赖策略？

模块更新可能改变规则和行为。版本策略让结果更可重复，同时应定期评估安全更新。

### 发布后发现错误怎么办？

按仓库政策发布修复版本并通知用户。不要把删除包或覆盖版本当作唯一恢复手段。

## 20.10 随堂练习

1. 为转换函数编写正常、边界和错误测试。
2. 使用 Mock 隔离 `Get-ChildItem`。
3. 验证外部命令被调用指定次数。
4. 编写使用独立临时目录的集成测试。
5. 对模块运行 PSScriptAnalyzer 并处理警告。
6. 建立 Git 提交并检查暂存内容。
7. 配置一个运行分析和 Pester 的 CI 工作流。

## 本章小结

- Git 用于记录和审查变更，秘密管理需要额外流程。
- PSScriptAnalyzer 提供静态质量检查。
- Pester 使用 `Describe`、`It`、`Should` 验证行为。
- Mock 隔离外部副作用，临时目录用于受控集成测试。
- CI 自动运行分析和测试，发布前还需版本、清单和干净环境验证。
