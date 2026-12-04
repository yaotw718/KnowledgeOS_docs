# 技术架构

本文档根据 `01-project-overview.md` 和当前已初始化的代码仓库编写，替代早期 Node.js 后端假设。

## 1. 总体架构

KnowledgeOS 采用前后端分离架构：

```text
浏览器
  │
  ▼
KnowledgeOS_frontend
Vue 3 + TypeScript + Element Plus + pnpm Monorepo
  │ HTTP/JSON，统一访问 /api/v1
  ▼
KnowledgeOS_backend
Go 1.27 + Gin + GORM
  │
  ├── MySQL：核心业务数据
  ├── Redis：缓存、限流、任务状态（第二阶段）
  ├── 对象存储：文件内容（第二阶段）
  ├── 向量数据库：语义检索（第二阶段）
  └── AI 服务：摘要、标签、Embedding、RAG（第一阶段开始接入）
```

MVP 阶段只保留必要组件：

```text
Vue 前端 → Gin 后端 → MySQL
                    → AI 服务（仅摘要和自动标签）
```

## 2. 仓库划分

| 仓库 | 本地目录 | 职责 |
| --- | --- | --- |
| `KnowledgeOS_docs` | `D:\myproject\docs` | 需求、架构、计划、协作规范和安全说明 |
| `KnowledgeOS_frontend` | `D:\myproject\frontend` | Vue 3 Monorepo 前端 |
| `KnowledgeOS_backend` | `D:\myproject\backend` | Go/Gin 后端 API 服务 |

仓库边界原则：

- 文档仓库不保存业务代码；
- 前端不直接连接数据库；
- 后端不保存前端构建产物；
- 三个仓库可以独立克隆、独立开发、独立验证。

## 3. 前端架构

### 3.1 技术栈

- Vue 3
- TypeScript
- Vite
- Element Plus
- Vue Router
- Pinia
- Axios
- pnpm Monorepo

### 3.2 Monorepo 结构

当前结构：

```text
frontend/
  apps/
    web/                 # 用户端 Web 应用
      src/
        api/             # API 请求封装
        router/          # 路由
        stores/          # Pinia 状态
        styles/          # 全局样式
        views/           # 页面
  packages/
    api-client/          # API Client 扩展包
    shared/              # 共享类型和工具
```

后续可扩展：

```text
frontend/
  apps/
    web/                 # 用户端
    admin/               # 管理后台
  packages/
    api-client/          # API 请求封装和类型定义
    ui/                  # 通用组件
    shared/              # 工具函数、常量、类型
```

### 3.3 前端职责

- 页面展示和用户交互；
- 登录状态和路由守卫；
- 表单校验和错误提示；
- 调用后端 REST API；
- Markdown 编辑与预览；
- AI 摘要和问答的流式展示；
- 大列表分页、筛选和加载状态。

### 3.4 前端分层约定

- `views`：页面级组件，负责组合页面结构；
- `stores`：跨页面共享状态，例如认证状态；
- `api`：HTTP 请求封装，不直接写业务页面逻辑；
- `router`：路由和导航守卫；
- `packages/shared`：跨应用共享类型和工具；
- `packages/api-client`：后续沉淀统一 API SDK。

### 3.5 前端代理

本地开发时，Vite 将 `/api` 代理到：

```text
http://localhost:8080
```

因此前端代码统一使用 `/api/v1` 作为 API 前缀，不直接写死后端域名。

## 4. 后端架构

### 4.1 技术栈

- Go 1.27
- Gin
- GORM
- MySQL
- Zap
- godotenv
- JWT（认证功能实现时引入）
- Redis、对象存储、向量数据库（第二阶段按需引入）

### 4.2 当前目录结构

```text
backend/
  cmd/
    server/              # HTTP 服务入口
  internal/
    config/              # 配置加载
    database/            # MySQL 连接和迁移
    handler/             # HTTP Handler
    middleware/          # 请求日志等中间件
    model/               # GORM 模型
    repository/          # 数据访问层
    response/            # 统一响应
    router/              # 路由注册
    service/             # 业务逻辑层
  migrations/            # 后续版本化数据库迁移
  deployments/           # 后续部署配置
```

### 4.3 后端分层职责

依赖方向应保持单向：

```text
cmd/server
  → router
  → middleware
  → handler
  → service
  → repository
  → model/database
```

各层职责：

| 层 | 职责 | 不应该做什么 |
| --- | --- | --- |
| `handler` | 解析请求、参数校验、调用 service、返回响应 | 不直接写复杂业务，不直接操作 GORM |
| `service` | 实现业务规则、事务边界、权限判断 | 不关心 HTTP 请求格式 |
| `repository` | 封装数据库查询和写入 | 不处理 HTTP 状态码 |
| `model` | 定义 GORM 表结构 | 不写业务流程 |
| `middleware` | 认证、日志、限流、跨域、恢复 panic | 不实现具体业务 |
| `config` | 加载环境变量和配置 | 不保存真实密钥 |

MVP 初期业务较简单，但为了练习后端工程化，新增功能时应按该结构逐步补齐 `service` 和 `repository`。

### 4.4 当前已实现能力

后端当前已经完成：

- Go 工程初始化；
- Gin HTTP 服务；
- Zap 结构化请求日志；
- MySQL 连接池；
- GORM AutoMigrate 初始化基础表；
- 统一 JSON 响应格式；
- `/api/v1/health` 健康检查；
- 优雅关闭；
- 基础单元测试。

尚未实现：

- 用户注册和登录；
- JWT 认证中间件；
- 笔记、文件夹、标签业务接口；
- AI 摘要接口；
- 权限校验和审计日志。

## 5. 配置设计

后端通过 `.env` 或环境变量读取配置。`.env` 不提交仓库，仓库只提交 `.env.example`。

当前配置：

```text
APP_ENV=local
HTTP_PORT=8080
MYSQL_DSN=user:password@tcp(host:port)/database?charset=utf8mb4&parseTime=True&loc=Local
```

后续将增加：

```text
JWT_ACCESS_SECRET=change_me
JWT_REFRESH_SECRET=change_me
JWT_ACCESS_TTL=15m
JWT_REFRESH_TTL=168h
AI_BASE_URL=
AI_API_KEY=
AI_MODEL=
STORAGE_ENDPOINT=
REDIS_ADDR=
```

配置原则：

- 示例文件只写占位符，不写真实密钥；
- 生产环境必须通过环境变量或密钥管理服务注入；
- 本地配置、开发环境配置和生产环境配置应明确区分；
- 密钥轮换不应需要修改代码。

## 6. API 设计

### 6.1 前缀和版本

后端 API 统一使用：

```text
/api/v1
```

当前已实现：

```text
GET /api/v1/health
```

MVP 计划实现：

```text
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
GET    /api/v1/users/me

GET    /api/v1/workspaces
GET    /api/v1/workspaces/:id

GET    /api/v1/notes
POST   /api/v1/notes
GET    /api/v1/notes/:id
PUT    /api/v1/notes/:id
DELETE /api/v1/notes/:id

GET    /api/v1/folders
POST   /api/v1/folders
PUT    /api/v1/folders/:id
DELETE /api/v1/folders/:id

GET    /api/v1/tags
POST   /api/v1/tags
PUT    /api/v1/tags/:id
DELETE /api/v1/tags/:id

POST   /api/v1/ai/summary
POST   /api/v1/ai/tags
```

### 6.2 统一响应格式

成功响应：

```json
{
  "code": 0,
  "message": "ok",
  "data": {}
}
```

失败响应：

```json
{
  "code": 40001,
  "message": "invalid request parameter",
  "data": null
}
```

约定：

- HTTP 状态码表达传输层结果；
- `code` 表达业务错误码；
- 成功时 `code` 固定为 `0`；
- 参数校验失败使用 `400xx`；
- 认证失败使用 `401xx`；
- 权限不足使用 `403xx`；
- 资源不存在使用 `404xx`；
- 服务内部错误使用 `500xx`。

### 6.3 分页格式

请求参数：

```text
page=1&page_size=20
```

响应数据：

```json
{
  "items": [],
  "total": 0,
  "page": 1,
  "page_size": 20
}
```

约束：

- 默认 `page=1`；
- 默认 `page_size=20`；
- 最大 `page_size=100`；
- 列表默认按更新时间倒序排列。

## 7. 认证与授权设计

### 7.1 注册流程

注册必须在同一个数据库事务中完成：

```text
创建 users 记录
  → 创建个人 workspaces 记录
  → 创建 workspace_members owner 记录
  → 提交事务
```

任一步骤失败都应回滚，避免出现只有用户、没有个人空间的脏数据。

### 7.2 登录流程

```text
校验邮箱和密码
  → 生成 Access Token
  → 生成 Refresh Token
  → 返回用户信息和令牌
```

密码使用 bcrypt 或 Argon2id 哈希，禁止明文保存。

### 7.3 Token 设计

建议：

- Access Token：短期有效，用于访问受保护 API；
- Refresh Token：长期有效，用于刷新 Access Token；
- Refresh Token 后续应支持轮换和撤销；
- JWT 密钥必须通过环境变量配置。

### 7.4 授权设计

MVP 阶段授权规则：

- 用户只能访问自己的个人空间；
- 所有笔记、文件夹、标签查询都必须带 `workspace_id` 条件；
- 修改或删除前必须确认资源属于当前用户可访问的空间。

后续团队空间支持：

- `owner`：管理空间、成员和全部内容；
- `editor`：创建和编辑内容；
- `viewer`：只读访问。

## 8. 数据架构

### 8.1 当前已建模表

后端当前已经定义以下 GORM 模型：

| 表 | 说明 |
| --- | --- |
| `users` | 用户基础信息 |
| `workspaces` | 个人或团队知识空间 |
| `workspace_members` | 空间成员和角色 |
| `folders` | 文件夹树 |
| `tags` | 标签 |
| `notes` | 笔记内容 |
| `note_tags` | 笔记和标签关联 |

### 8.2 第二阶段扩展表

| 表 | 说明 |
| --- | --- |
| `assets` | 上传文件和网页资料 |
| `asset_parse_jobs` | 文件解析异步任务 |
| `document_chunks` | 文档切片 |
| `conversations` | AI 问答会话 |
| `messages` | 问答消息和引用来源 |

### 8.3 第三阶段扩展表

| 表 | 说明 |
| --- | --- |
| `audit_logs` | 审计日志 |
| `share_links` | 文档分享链接 |
| `note_versions` | 笔记历史版本 |
| `comments` | 评论和讨论 |

### 8.4 索引和约束原则

- `users.email` 必须唯一；
- `tags` 在同一空间内名称唯一；
- 笔记、文件夹、标签都应包含 `workspace_id` 索引；
- 笔记列表需要支持按 `workspace_id + updated_at` 查询；
- 多对多关系表使用复合主键或唯一约束避免重复关联；
- 外键约束和软删除策略需要在第一版迁移设计时明确。

### 8.5 迁移策略

当前为了快速初始化，后端使用 GORM AutoMigrate 创建基础表。

后续应演进为：

1. MVP 早期继续使用 AutoMigrate 辅助本地开发；
2. 数据模型稳定后引入版本化迁移文件；
3. 生产环境禁止直接依赖 AutoMigrate 修改核心表；
4. 每次结构性变更都必须有可审查、可回滚的迁移方案。

## 9. 文件、AI 与异步任务架构

该部分属于第二阶段，但当前设计需要预留扩展方向。

### 9.1 文件解析流程

```text
上传文件或提交 URL
  → 创建 asset 记录
  → 创建 parse job
  → 返回任务 ID
  → worker 异步解析
  → 写入 document_chunks
  → 更新任务状态
```

### 9.2 RAG 问答流程

```text
用户提问
  → 根据空间和文档范围生成查询向量
  → 向量检索相关 document_chunks
  → 拼接上下文和引用信息
  → 调用 AI 模型
  → 返回答案和引用来源
```

### 9.3 异步任务选型

候选方案：

| 方案 | 优点 | 缺点 | 适用阶段 |
| --- | --- | --- | --- |
| Goroutine + MySQL 状态表 | 简单、无额外组件 | 可靠性和重试能力有限 | 学习和早期验证 |
| Redis + Asynq | Go 生态友好、任务能力完整 | 需要 Redis | 第二阶段推荐 |
| RabbitMQ / Kafka | 通用消息队列能力强 | 运维复杂度更高 | 后续扩展 |

当前推荐第二阶段优先使用 Redis + Asynq。

## 10. 部署架构

### 10.1 MVP 部署目标

```text
用户浏览器
  │
  ▼
Nginx / 静态托管平台 ── 前端构建产物
  │
  ▼ 反向代理 /api
Go 后端服务
  │
  ▼
MySQL
```

### 10.2 环境划分

- `local`：本地开发；
- `dev`：开发或测试环境；
- `prod`：生产环境。

### 10.3 部署原则

- 前端构建为静态资源；
- 后端编译为 Go 二进制或使用 Docker 镜像；
- 数据库不与应用容器混布在生产环境；
- 密钥通过环境变量或密钥管理服务注入；
- 部署前必须完成构建、测试和数据库迁移验证。

## 11. 安全架构

- 所有受保护接口必须经过认证中间件；
- 所有业务查询必须包含空间隔离条件；
- 密码使用安全哈希算法；
- 登录、注册和 AI 调用需要超时控制；
- 后续增加登录限流和操作审计；
- 生产环境启用 HTTPS；
- 生产环境 CORS 只允许可信前端域名；
- 不在日志中输出密码、Token 或 AI API Key；
- 不在公开仓库中提交真实 `.env`、密钥、证书或内部地址。

## 12. 可观测性设计

当前已实现：

- Zap 结构化日志；
- 请求方法、路径、状态码、耗时和客户端 IP 日志；
- 数据库健康检查。

后续需要增加：

- 请求 ID；
- 统一错误追踪；
- AI 调用次数和耗时统计；
- 异步任务状态监控；
- 慢查询日志；
- Sentry 或类似错误监控；
- 指标暴露和告警。

## 13. 技术决策记录

| 决策项 | 当前决策 | 状态 | 原因 |
| --- | --- | --- | --- |
| 前端框架 | Vue 3 | 已确认 | 用户指定，生态成熟 |
| 前端语言 | TypeScript | 已确认 | 提升可维护性和类型安全 |
| UI 组件库 | Element Plus | 已确认 | 适合管理类和数据密集型页面 |
| 前端组织方式 | pnpm Monorepo | 已确认 | 便于后续拆分 web/admin 和共享包 |
| 后端语言 | Go 1.27 | 已确认 | 用户指定，适合后端能力练习 |
| Web 框架 | Gin | 已确认 | 轻量、常用、适合 REST API |
| ORM | GORM | 已确认 | 用户指定，便于模型和迁移练习 |
| 数据库 | MySQL | 已确认 | 用户指定，通用关系型数据库 |
| 认证方式 | JWT | 已确认方向 | 适合前后端分离，尚未实现 |
| API 风格 | REST + `/api/v1` | 已确认 | 简单清晰，便于文档和测试 |
| 响应格式 | `{code,message,data}` | 已确认 | 已在后端实现 |
| 初始迁移 | GORM AutoMigrate | 临时确认 | 适合初始化，后续过渡到版本化迁移 |
| AI 服务提供商 | 待确认 | 待确认 | 需要结合成本、网络、模型能力选择 |
| 向量数据库 | 待确认 | 待确认 | 第二阶段开始前决策 |
| 异步任务方案 | 待确认 | 待确认 | 倾向 Redis + Asynq |
| 部署方式 | 待确认 | 待确认 | MVP 后根据实际情况选择 |

## 14. 当前架构结论

当前架构已完成基础骨架验证：

```text
Vue 前端可以启动
  → Vite 代理 /api 到 Go 后端
  → Go 后端连接 MySQL
  → /api/v1/health 返回数据库正常
```

下一步架构落地重点是：

1. 按当前分层实现注册、登录和个人空间创建；
2. 在认证中间件完成后实现笔记 CRUD；
3. 保持所有接口统一响应和空间隔离；
4. 在 MVP 数据模型稳定后引入版本化迁移。
