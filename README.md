# KnowledgeOS_docs

本仓库用于集中管理 KnowledgeOS 项目的开发文档，包括项目介绍、需求、架构、开发计划、Git 工作流和 GitHub 授权安全说明。

## 文档索引

| 文档 | 说明 |
| --- | --- |
| [01-project-overview](docs/01-project-overview.md) | 项目背景、目标、范围和推荐下一步 |
| [02-requirements](docs/02-requirements.md) | KnowledgeOS 功能需求与非功能需求 |
| [03-architecture](docs/03-architecture.md) | Vue + Go 前后端架构、数据模型和接口约定 |
| [04-development-plan](docs/04-development-plan.md) | 当前状态、阶段计划和交付物 |
| [05-git-workflow](docs/05-git-workflow.md) | 分支、提交和代码审查规范 |
| [06-github-security](docs/06-github-security.md) | GitHub OAuth 授权与访问安全 |

## 编写原则

- 先写清楚需求，再开始编码。
- 文档内容保持简洁、可执行、可验证。
- 重要决策需要记录原因和备选方案。
- 公开仓库中不得写入密码、访问令牌、私钥、内部地址或真实个人信息。
- 文档随代码和架构变化持续更新。

## 本地目录规划

```text
D:\myproject\
  docs\       # 文档仓库 https://github.com/yaotw718/KnowledgeOS_docs.git
  frontend\   # 前端仓库 https://github.com/yaotw718/KnowledgeOS_frontend.git
  backend\    # 后端仓库 https://github.com/yaotw718/KnowledgeOS_backend.git
```

## 当前状态

- 三个仓库已经完成首次提交和推送。
- 前端 Vue 3 Monorepo 骨架已完成。
- 后端 Go/Gin 骨架、MySQL 连接和健康检查已完成。
- 当前进入 MVP 核心闭环开发：认证、个人空间和笔记 CRUD。
