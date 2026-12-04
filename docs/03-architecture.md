# 技术架构

## 1. 总体架构

项目采用前后端分离架构：

```text
浏览器
  │
  ▼
myproject-frontend（Vue 前端）
  │ HTTP/JSON
  ▼
myproject-backend（Node.js API 服务）
  │
  ▼
数据库或外部服务（待确认）
```

## 2. 仓库划分

### 2.1 myproject-docs

职责：

- 保存需求、架构、计划和协作规范；
- 作为开发前的决策依据；
- 记录重要技术方案变更。

### 2.2 myproject-frontend

建议技术栈：

- Vue 3
- Vite
- Vue Router（需要多页面时引入）
- Pinia（需要集中状态管理时引入）

职责：

- 页面展示和用户交互；
- 调用后端 API；
- 处理前端路由、表单校验和状态管理。

### 2.3 myproject-backend

建议技术栈：

- Node.js
- Express 或 NestJS（正式选型待确认）
- 数据库 ORM/驱动（待确认）

职责：

- 提供 REST API；
- 处理业务逻辑；
- 进行认证、授权和数据校验；
- 连接数据库或外部服务。

## 3. 环境配置

后端环境变量通过 `.env` 管理，`.env` 不提交仓库；仓库中只提交 `.env.example`。

示例：

```text
PORT=3000
DATABASE_URL=待补充
JWT_SECRET=待补充
```

注意：示例文件中不得填写真实密钥。

## 4. 接口约定

建议后端 API 统一使用 `/api` 前缀：

```text
GET /api/health
GET /api/users
POST /api/users
```

响应格式待正式定义。建议统一包含：

```json
{
  "data": {},
  "message": "success"
}
```

错误响应建议包含：

```json
{
  "message": "错误说明",
  "code": "ERROR_CODE"
}
```

## 5. 待决策事项

| 决策项 | 备选方案 | 状态 |
| --- | --- | --- |
| 后端框架 | Express / NestJS | 待确认 |
| 数据库 | SQLite / PostgreSQL / MySQL / MongoDB | 待确认 |
| 认证方式 | Session / JWT / 第三方登录 | 待确认 |
| 部署方式 | 单机 / Docker / 云服务平台 | 待确认 |
