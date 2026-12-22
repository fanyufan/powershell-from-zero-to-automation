# PowerShell 从零入门到自动化实战

一本面向零基础读者的 PowerShell 中文教程：从命令行、对象与管道，到 Windows 自动化脚本实战。书稿以 PowerShell 7.x 为主，兼顾 Windows PowerShell 5.1 差异。

## 阅读入口

- [全书目录与内容规划](manuscript/outline.md)
- [第一篇写作指南：初识 PowerShell](manuscript/part-01-plan.md)
- [第二篇写作指南：PowerShell 语言核心](manuscript/part-02-plan.md)
- [第三篇写作指南：编写可靠的脚本](manuscript/part-03-plan.md)
- [第四篇写作指南：数据处理与系统管理](manuscript/part-04-plan.md)
- [第五篇写作指南：自动化进阶与工程实践](manuscript/part-05-plan.md)
- [第六篇写作指南：综合自动化项目](manuscript/part-06-plan.md)

## 正文

### 第一篇：初识 PowerShell

1. [为什么学习 PowerShell](manuscript/chapters/chapter-01.md)
2. [搭建学习与工作环境](manuscript/chapters/chapter-02.md)
3. [掌握命令与帮助系统](manuscript/chapters/chapter-03.md)

### 第二篇：PowerShell 语言核心

4. [理解对象与管道](manuscript/chapters/chapter-04.md)
5. [变量、数据类型与运算符](manuscript/chapters/chapter-05.md)
6. [数组、哈希表与自定义对象](manuscript/chapters/chapter-06.md)
7. [条件判断与循环](manuscript/chapters/chapter-07.md)
8. [脚本块与基础文本处理](manuscript/chapters/chapter-08.md)

### 第三篇：编写可靠的脚本

9. [从命令到脚本](manuscript/chapters/chapter-09.md)
10. [编写可复用函数](manuscript/chapters/chapter-10.md)
11. [错误处理与调试](manuscript/chapters/chapter-11.md)
12. [模块与代码组织](manuscript/chapters/chapter-12.md)

### 第四篇：数据处理与系统管理

13. [管理文件与目录](manuscript/chapters/chapter-13.md)
14. [处理文本与结构化数据](manuscript/chapters/chapter-14.md)
15. [管理操作系统](manuscript/chapters/chapter-15.md)
16. [远程管理与后台任务](manuscript/chapters/chapter-16.md)

### 第五篇：自动化进阶与工程实践

17. [调用 Web 与 REST API](manuscript/chapters/chapter-17.md)
18. [凭据、权限与脚本安全](manuscript/chapters/chapter-18.md)
19. [让自动化脚本稳定可维护](manuscript/chapters/chapter-19.md)
20. [测试、质量检查与版本管理](manuscript/chapters/chapter-20.md)

### 第六篇：综合自动化项目

21. [项目一：批量文件整理工具](manuscript/chapters/chapter-21.md)
22. [项目二：计算机巡检报告](manuscript/chapters/chapter-22.md)
23. [项目三：网站与服务监控](manuscript/chapters/chapter-23.md)
24. [项目四：通用自动化工具箱](manuscript/chapters/chapter-24.md)

## 附录

- [附录 A：常用 Cmdlet 速查表](manuscript/appendices/appendix-a-cmdlets.md)
- [附录 B：运算符与常用语法速查](manuscript/appendices/appendix-b-syntax.md)
- [附录 C：PowerShell 7 与 Windows PowerShell 5.1 差异](manuscript/appendices/appendix-c-versions.md)
- [附录 D：常见错误与排查方法](manuscript/appendices/appendix-d-troubleshooting.md)
- [附录 E：跨平台使用注意事项](manuscript/appendices/appendix-e-cross-platform.md)
- [附录 F：推荐阅读与官方学习资源](manuscript/appendices/appendix-f-resources.md)

## 项目结构

```text
manuscript/
├── outline.md
├── part-01-plan.md
├── ... part-06-plan.md
├── chapters/
│   ├── chapter-01.md
│   └── ... chapter-24.md
└── appendices/
    ├── appendix-a-cmdlets.md
    └── ... appendix-f-resources.md
```

每章包含学习目标、操作示例、练习和本章小结；前 20 章还包含常见问题。综合项目提供实现代码、验收要点和扩展方向。
