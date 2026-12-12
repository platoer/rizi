# ALMA.md - Alma Workspaces

> Alma 工作区主仓库，通过 git worktrees 拆分为多个独立工作目录。

## 项目概述

- **项目名称**：Alma Workspaces
- **用途**：Alma 的工作区管理仓库
- **技术栈**：Git Worktrees, SynologyDrive 同步

## 项目结构

```
Alma/workspaces/
├── README.md                                            # 本文件
├── index.html                                         # Alma Web UI（宁静山水主题）
└── .alma-snapshots/                                   # 快照存储
```

## 特殊配置

- **Worktree 位置**：`~/alma/worktrees/workspaces/`
- **命名规则**：`{adjective}-{animal}`（自动生成）

## Alma 行为指令

- 使用简体中文输出

## 常用命令

| 命令 | 描述 |
|------|------|
| `git worktree list` | 查看 worktree 列表 |
| `git worktree add ~/alma/worktrees/workspaces/{name}` | 创建新 worktree |
| `git worktree prune` | 清理已删除的 worktree |
