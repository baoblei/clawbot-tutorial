

# 使用 Clawbot 管理 Git 项目

本指南介绍如何使用 Clawbot 高效管理项目代码并与 GitHub 集成。

## 目录

1. [Clawbot 简介](#clawbot-简介)
2. [基本 Git 操作](#基本-git-操作)
3. [使用 Clawbot 进行 Git 管理](#使用-clawbot-进行-git-管理)
4. [GitHub 集成](#github-集成)
5. [常见工作流](#常见工作流)

---

## Clawbot 简介

Clawbot 是一个 AI 助手，可以直接执行 shell 命令、管理文件、并与 GitHub 交互。通过自然语言指令，你可以：

- 创建和管理 Git 仓库
- 提交代码和推送更改
- 创建 Issue 和 Pull Request
- 管理 GitHub 仓库

---

## 基本 Git 操作

### 初始化仓库

```bash
git init
```

### 添加文件

```bash
git add .              # 添加所有文件
git add filename       # 添加指定文件
```

### 提交更改

```bash
git commit -m "提交信息"
```

### 查看状态

```bash
git status
git log                # 查看提交历史
```

---

## 使用 Clawbot 进行 Git 管理

### 示例 1：初始化并提交代码

**直接告诉 Clawbot：**

> "帮我把这个目录初始化为 git 仓库，并创建一个 .gitignore 文件"

Clawbot 会自动执行：
1. `git init`
2. 创建 `.gitignore` 文件
3. `git add .`
4. `git commit -m "Initial commit"`

### 示例 2：提交更改

**自然语言指令：**

> "提交当前更改，信息是：修复登录 bug"

Clawbot 会：
1. `git add .`
2. `git commit -m "修复登录 bug"`

### 示例 3：查看状态

> "查看 git 状态和最近 5 次提交"

---

## GitHub 集成

### 连接到远程仓库

#### 步骤 1：创建 GitHub 仓库

1. 登录 [GitHub](https://github.com)
2. 点击右上角 `+` → `New repository`
3. 填写仓库名称（例如：`clawbot-tutorial`）
4. 选择 Public 或 Private
5. **不要**勾选 "Initialize this repository with a README"（因为我们已经有本地代码）
6. 点击 `Create repository`

#### 步骤 2：添加远程仓库

**告诉 Clawbot：**

> "连接到 GitHub 仓库：https://github.com/你的用户名/clawbot-tutorial.git"

或者手动执行：

```bash
git remote add origin https://github.com/你的用户名/clawbot-tutorial.git
git remote -v          # 查看远程仓库配置
```

#### 步骤 3：推送代码

**告诉 Clawbot：**

> "把代码推送到 GitHub"

或者手动执行：

```bash
git branch -M main            # 重命名主分支为 main
git push -u origin main       # 首次推送
```

### 后续提交和推送

**使用 Clawbot：**

> "提交并推送：更新 README 文档"

Clawbot 会自动：
1. `git add .`
2. `git commit -m "更新 README 文档"`
3. `git push`

---

## 常见工作流

### 场景 1：开发新功能

```
1. 创建分支：git checkout -b feature/new-feature
2. 编写代码
3. 告诉 Clawbot："提交：实现新功能 X"
4. 推送分支：git push origin feature/new-feature
5. 在 GitHub 上创建 Pull Request
```

### 场景 2：修复 Bug

```
1. 告诉 Clawbot："创建 hotfix 分支并提交修复：修复 Y bug"
2. Clawbot 会：
   - git checkout -b hotfix/fix-y
   - git add .
   - git commit -m "修复 Y bug"
   - git push origin hotfix/fix-y
3. 在 GitHub 上合并 PR
```

### 场景 3：日常开发

```
开始工作前：
- 告诉 Clawbot："拉取最新代码"
- Clawbot 执行：git pull

完成工作后：
- 告诉 Clawbot："提交并推送：完成 Z 功能"
- Clawbot 自动完成 add、commit、push
```

---

## 高级技巧

### 使用 SSH 密钥（推荐）

配置 SSH 后可以避免每次输入密码：

```bash
# 生成 SSH 密钥
ssh-keygen -t ed25519 -C "your_email@example.com"

# 添加到 GitHub（复制 ~/.ssh/id_ed25519.pub 内容）
# Settings → SSH and GPG keys → New SSH key

# 使用 SSH 连接
git remote set-url origin git@github.com:用户名/仓库.git
```

### Clawbot + GitHub CLI (gh)

Clawbot 可以结合 `gh` 命令：

> "帮我创建一个 GitHub Issue，标题是：需要添加测试用例"

Clawbot 会执行：
```bash
gh issue create --title "需要添加测试用例" --body "详细描述..."
```

---

## 总结

**使用 Clawbot 的优势：**

✅ **自然语言操作** - 用中文直接告诉 Clawbot 要做什么
✅ **自动执行** - 减少手动输入命令
✅ **智能理解** - Clawbot 会根据上下文执行合适的 Git 操作
✅ **提高效率** - 专注于代码，让 AI 处理繁琐的命令

**典型工作流：**

```
开始 → Clawbot："初始化 git 仓库"
编码 → Clawbot："提交：添加新功能"
推送 → Clawbot："推送到 GitHub"
```

---

## 相关资源

- [Clawbot 文档](https://docs.clawd.bot)
- [GitHub 官方文档](https://docs.github.com)
- [Git 参考手册](https://git-scm.com/doc)
- [功能说明](FEATURES.md)

---

**开始使用 Clawbot 让你的 Git 工作更高效！** 🚀
