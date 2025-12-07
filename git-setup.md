# Git 设置和发布指南

本文档说明如何将分析内容发布到 GitHub。

## 初始化 Git 仓库

```bash
# 初始化 git 仓库
git init

# 添加远程仓库（替换为你的仓库地址）
git remote add origin https://github.com/your-username/three.js-analysis.git

# 创建并切换到 main 分支
git checkout -b main
```

## 提交文件

```bash
# 添加所有文件
git add .

# 提交文件
git commit -m "feat: 添加 Three.js TSL 节点系统深度分析

- 核心维护者分析
- Fn() 函数机制详解
- 依赖构建流程分析
- 用户函数执行机制
- 父子关系建立机制

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

## 推送到 GitHub

```bash
# 推送到远程仓库
git push -u origin main
```

## 后续更新

当有新的分析内容时：

```bash
# 添加更改
git add .

# 提交更改
git commit -m "更新分析内容"

# 推送到 GitHub
git push origin main
```

## 文档结构说明

```
three.js-analysis/
├── README.md                    # 项目总览
├── docs/
│   ├── 01-core-maintainers.md   # 核心维护者分析
│   ├── 02-fn-function-mechanism.md # Fn() 函数机制
│   ├── 03-dependency-building.md # 依赖构建分析
│   ├── 04-user-function-execution.md # 用户函数执行机制
│   └── 05-parent-child-relationships.md # 父子关系建立
└── git-setup.md                 # 本文件
```

## 注意事项

1. 确保已经创建了 GitHub 仓库
2. 替换 `your-username` 为你的实际用户名
3. 如果仓库是私有的，需要配置相应的访问权限
4. 建议在 README.md 中添加 License 信息