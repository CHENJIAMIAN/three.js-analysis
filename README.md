[English](./README.en.md)

<!-- codex-github-rules:bilingual-summary -->
> **中文简介**：Three.js TSL 节点系统深度分析
>
> **English summary**: An in-depth analysis of the Three.js TSL node system

---
# Three.js TSL 节点系统深度分析

本仓库包含对 Three.js TSL (Three.js Shading Language) 节点系统的深入技术分析。

## 分析内容

### 1. 核心维护者分析
- **@mrdoob** - 项目创始人，主要架构师
- **@sunag** - TSL 系统架构师，负责着色器语言设计
- **@Mugen87** - WebGPU 渲染器和 TSL 系统核心贡献者

### 2. 系统架构分析
- TSL 节点系统的整体架构设计
- Fn() 函数的工作机制
- 依赖构建和分析流程
- 父子关系的建立机制

### 3. 执行流程详解
- 用户代码的编译时执行
- 节点图的构建过程
- 类型推断机制
- 着色器代码生成
- GPU 执行阶段

### 4. 技术细节
- 代理系统 (Proxy System)
- 节点缓存和共享机制
- 方法链式调用实现
- 上下文管理
- 内存管理策略

## 文档结构

请查看 `docs/` 目录下的详细分析文档：

- [01-core-maintainers.md](./docs/01-core-maintainers.md) - 核心维护者分析
- [02-fn-function-mechanism.md](./docs/02-fn-function-mechanism.md) - Fn() 函数机制
- [03-dependency-building.md](./docs/03-dependency-building.md) - 依赖构建分析
- [04-user-function-execution.md](./docs/04-user-function-execution.md) - 用户函数执行机制
- [05-parent-child-relationships.md](./docs/05-parent-child-relationships.md) - 父子关系建立

## 代码版本

基于 Three.js 仓库的 `dev` 分支，提交记录截至 2025-12-07。

## 分析方法

通过以下方式进行分析：
- 阅读源代码文件
- 跟踪执行流程
- 分析数据结构
- 研究设计模式

## 联系方式

如有问题或建议，欢迎提交 Issue 或 Pull Request。
