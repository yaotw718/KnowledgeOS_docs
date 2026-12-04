# 项目介绍

## 1. 项目名称

推荐名称：**KnowledgeOS**

中文名称：**AI 知识库与自动化内容处理平台**

仓库和代码中可继续使用 `myproject` 作为工程代号，后续正式命名时再统一替换。

## 2. 一句话介绍

KnowledgeOS 是一个面向个人和小团队的 AI 知识库系统：用户可以保存笔记、网页、文档和资料，系统自动完成整理、标签、摘要、语义检索和知识问答，并支持后续扩展成多租户 SaaS。

## 3. 为什么推荐这个项目

本项目适合以**后端开发练习为主、全栈上线为目标**的学习场景。

相比博客、Todo 或电商项目，它的后端复杂度更自然地逐步加深，并且可以覆盖真实后端工作中的核心能力：

- REST API 设计与版本管理
- Gin 路由、中间件、参数校验和统一错误处理
- GORM 模型设计、关联查询、事务和迁移
- MySQL 索引、分页、查询优化和数据一致性
- JWT 认证、刷新令牌、RBAC 权限控制
- 文件上传、对象存储和异步文档解析
- 消息队列、后台任务、定时任务和任务状态追踪
- Redis 缓存、限流、分布式锁和热点数据优化
- AI 摘要、向量检索、RAG 问答和流式响应
- 审计日志、操作追踪、系统配置和管理后台
- Docker、CI/CD、日志、监控和线上部署

同时，该项目的前端需求足够明确，不会把主要精力消耗在复杂产品设计上，适合后端开发者完成一个真正能上线的全栈作品。

## 4. 项目目标

### 4.1 学习目标

- 熟练使用 Go、Gin、GORM 和 MySQL 完成真实业务后端。
- 掌握后端工程结构、分层设计和依赖注入方式。
- 掌握认证、权限、事务、缓存、异步任务和文件处理。
- 掌握 AI 应用后端常见能力：摘要、Embedding、语义搜索、RAG 和流式输出。
- 能够独立完成接口设计、数据库设计、联调、测试、部署和线上问题排查。

### 4.2 产品目标

最小可用版本完成后，用户应能够：

1. 注册、登录并进入个人知识空间。
2. 创建、编辑、删除和搜索笔记。
3. 上传文档或保存网页资料。
4. 使用 AI 自动生成摘要和标签。
5. 基于知识库内容进行语义搜索和问答。
6. 查看 AI 回答引用的资料来源。

## 5. 目标用户

| 角色 | 说明 | 核心诉求 |
| --- | --- | --- |
| 个人用户 | 学生、开发者、研究者、内容创作者 | 收集资料、整理笔记、快速搜索和问答 |
| 小团队成员 | 需要共享资料的小团队 | 共享知识库、协作维护文档、控制访问权限 |
| 管理员 | 系统运营和维护人员 | 管理用户、查看系统状态、处理异常任务 |

## 6. 技术栈

### 6.1 前端

- Vue 3
- TypeScript
- Vite
- Element Plus
- Vue Router
- Pinia
- pnpm Monorepo

前端 Monorepo 建议结构：

```text
frontend/
  apps/
    web/              # 用户端 Web 应用
    admin/            # 后续扩展：管理后台
  packages/
    api-client/       # API 请求封装和类型定义
    ui/               # 通用组件
    shared/           # 工具函数、常量、类型
```

第一阶段只需要实现 `apps/web`，但 Monorepo 结构可以提前保留扩展空间。

### 6.2 后端

- Go 1.27
- Gin
- GORM
- MySQL
- Redis（第二阶段引入）
- JWT 认证
- Zap 日志
- Swagger / OpenAPI 文档

后端建议采用清晰的分层结构：

```text
backend/
  cmd/
    server/           # 服务入口
    worker/           # 后续扩展：异步任务 worker
  internal/
    config/           # 配置加载
    router/           # 路由注册
    middleware/       # 认证、日志、限流、跨域等中间件
    handler/          # HTTP 层，处理请求和响应
    service/          # 业务逻辑层
    repository/       # 数据访问层
    model/            # GORM 模型
    dto/              # 请求和响应对象
    pkg/              # 内部通用工具
  migrations/         # 数据库迁移
  docs/               # Swagger 文档
```

### 6.3 存储与外部服务

第一阶段：

- MySQL：核心业务数据
- 本地磁盘或对象存储：上传文件

后续扩展：

- Redis：缓存、限流、任务状态、分布式锁
- MinIO / 阿里云 OSS / Cloudflare R2：文件对象存储
- Qdrant / Milvus / pgvector：向量检索
- RabbitMQ / Kafka / Asynq：异步任务
- OpenAI、Claude、通义千问或 DeepSeek：AI 能力

## 7. 核心业务场景

### 7.1 用户认证与个人空间

- 用户注册、登录、退出登录。
- 支持 JWT Access Token 和 Refresh Token。
- 每个用户默认拥有个人知识空间。
- 后续扩展团队空间和多成员权限。

### 7.2 笔记和知识库管理

- 创建、编辑、删除 Markdown 笔记。
- 支持文件夹、标签、收藏、置顶和回收站。
- 支持关键词搜索和分页查询。
- 支持批量移动、批量删除和批量打标签。

### 7.3 文件与网页资料入库

- 上传 PDF、Markdown、TXT 等文件。
- 输入 URL 保存网页，后端异步抓取和解析正文。
- 文件解析任务异步执行，并记录任务状态。
- 解析后的内容拆分为文本块，用于搜索和 AI 问答。

### 7.4 AI 自动整理

- 自动生成摘要。
- 自动推荐标签。
- 自动提取标题和关键信息。
- 自动识别重复或相似内容。
- 自动生成知识卡片。

### 7.5 语义搜索和知识库问答

- 文档内容切分后生成向量。
- 支持关键词搜索与语义搜索。
- 用户可以选择知识库或文档范围进行提问。
- AI 回答时返回引用来源，便于追溯。
- 后端支持 SSE 流式返回 AI 回答。

## 8. 后端练习重点

本项目可以按照后端能力逐级加深：

| 阶段 | 后端能力 | 对应功能 |
| --- | --- | --- |
| 阶段 1 | REST API、GORM、MySQL、事务、分页 | 用户、笔记、文件夹、标签 CRUD |
| 阶段 2 | JWT、RBAC、中间件、审计日志 | 登录认证、权限控制、操作记录 |
| 阶段 3 | 文件上传、异步任务、状态机 | PDF 上传、网页解析、任务进度 |
| 阶段 4 | Redis、缓存、限流、分布式锁 | 登录限流、热门数据缓存、防重复任务 |
| 阶段 5 | AI API、Embedding、RAG、SSE | 自动摘要、语义搜索、流式问答 |
| 阶段 6 | 多租户、团队协作、数据隔离 | 团队空间、成员角色、共享文档 |
| 阶段 7 | 可观测性、测试、CI/CD、部署 | 日志、指标、链路追踪、自动化发布 |

## 9. 核心数据模型

第一阶段建议设计以下核心表：

| 表 | 说明 |
| --- | --- |
| `users` | 用户基础信息 |
| `workspaces` | 个人或团队知识空间 |
| `workspace_members` | 空间成员和角色 |
| `notes` | 笔记内容 |
| `folders` | 文件夹树 |
| `tags` | 标签 |
| `note_tags` | 笔记和标签关联 |
| `assets` | 上传文件和网页资料 |
| `asset_parse_jobs` | 文件解析异步任务 |
| `document_chunks` | 文档切片 |
| `conversations` | AI 问答会话 |
| `messages` | 问答消息和引用来源 |
| `audit_logs` | 审计日志 |

第一版可以不实现团队协作，但表结构可以预留 `workspaces` 和 `workspace_members`，避免后续大规模重构。

## 10. API 设计方向

后端 API 统一使用 `/api/v1` 前缀。

示例：

```text
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
GET    /api/v1/users/me

GET    /api/v1/workspaces
POST   /api/v1/workspaces
GET    /api/v1/workspaces/:id

GET    /api/v1/notes
POST   /api/v1/notes
GET    /api/v1/notes/:id
PUT    /api/v1/notes/:id
DELETE /api/v1/notes/:id

GET    /api/v1/folders
POST   /api/v1/folders
GET    /api/v1/tags
POST   /api/v1/tags

POST   /api/v1/assets/upload
POST   /api/v1/assets/webpage
GET    /api/v1/assets/:id/parse-status

POST   /api/v1/search
POST   /api/v1/ai/summary
POST   /api/v1/ai/chat
```

接口设计应包含统一响应格式、错误码、分页参数、参数校验和鉴权要求。

## 11. 项目范围

### 11.1 MVP 包含

- 用户注册和登录
- 个人知识空间
- 笔记 CRUD
- 文件夹和标签
- 关键词搜索
- Markdown 编辑和预览
- AI 摘要和自动标签
- 基础部署上线

### 11.2 第二阶段包含

- 文件上传和解析
- 网页剪藏
- 异步任务队列
- 文档切片
- 语义搜索
- RAG 问答
- SSE 流式响应

### 11.3 第三阶段包含

- 团队空间
- RBAC 权限控制
- 成员邀请
- 文档分享
- 评论和版本历史
- 审计日志
- 管理后台

### 11.4 暂不包含

- 复杂在线协同编辑
- 完整办公文档格式兼容
- 移动端原生应用
- 支付订阅
- 自建大模型推理服务

这些能力可以作为后续扩展方向，不建议在第一版中实现。

## 12. 部署目标

第一版建议采用简单可维护的部署方式：

- 前端：构建静态资源，部署到 Nginx 或静态托管平台
- 后端：Go 二进制或 Docker 容器
- 数据库：MySQL
- 缓存：第一阶段可选，第二阶段加入 Redis
- 对象存储：第一阶段可使用本地目录，后续替换为 MinIO 或云对象存储

部署时需要区分环境：

- `local`：本地开发
- `dev`：开发环境
- `prod`：生产环境

敏感配置必须通过环境变量或密钥管理服务注入，不能提交到公开仓库。

## 13. 验收标准

MVP 完成后至少满足：

- 前端可以在本地和线上正常访问。
- 后端可以提供健康检查接口。
- 用户可以注册、登录并访问个人知识空间。
- 用户可以完成笔记创建、编辑、删除、搜索。
- 用户可以对单篇笔记生成 AI 摘要。
- 数据库数据可以持久化保存。
- 后端具备统一错误处理和基础日志。
- 公开仓库不包含密码、Token、私钥或真实环境配置。
- README 中包含本地启动和部署说明。

## 14. 仓库规划

| 仓库 | 本地目录 | 说明 |
| --- | --- | --- |
| `KnowledgeOS_docs` | `D:\myproject\docs` | 项目开发文档 |
| `KnowledgeOS_frontend` | `D:\myproject\frontend` | Vue 3 Monorepo 前端 |
| `KnowledgeOS_backend` | `D:\myproject\backend` | Go/Gin 后端服务 |

## 15. 当前已确认信息

- 项目练习重点：后端开发
- 项目方向：AI 知识库与自动化内容处理平台
- 前端技术栈：Vue 3、TypeScript、Element Plus、pnpm Monorepo
- 后端技术栈：Go 1.27、Gin、GORM、MySQL
- 代码托管：GitHub 个人帐号
- 仓库可见性：公开
- 授权方式：不使用 GitHub CLI，优先通过 Git Credential Manager 完成 OAuth 授权
- 三个远程仓库已创建并完成首次推送
- 前端骨架、后端骨架和健康检查联调已完成

## 16. 待确认事项

- 项目正式名称是否长期使用 `KnowledgeOS`
- AI 服务提供方和模型选型
- 文件存储方式：本地存储、MinIO 或云对象存储
- 向量检索方案：MySQL 向量能力、pgvector、Qdrant 或 Milvus
- 后端异步任务方案：Goroutine + MySQL 状态表、Asynq 或消息队列
- 部署目标：VPS、云服务器、Docker Compose 或 Kubernetes

## 17. 推荐下一步

1. 实现后端注册、登录、刷新 Token 和 JWT 认证中间件。
2. 在注册事务中创建用户、个人空间和 owner 成员关系。
3. 实现前端登录状态管理、路由守卫和认证接口联调。
4. 实现笔记 CRUD、分页、关键词搜索和空间隔离。
5. 将前端笔记原型替换为真实 API 数据。
6. 接入 Markdown 编辑预览、文件夹、标签和 AI 摘要。
