# Git 工作流

## 1. 仓库结构

```text
KnowledgeOS_docs       开发文档
KnowledgeOS_frontend   前端代码
KnowledgeOS_backend    后端代码
```

## 2. 分支约定

建议分支：

```text
main                 稳定分支
feat/<功能名>         新功能
fix/<问题名>          问题修复
docs/<文档主题>       文档变更
chore/<事项名>        工程配置或依赖维护
```

示例：

```text
docs/initial-planning
feat/user-login
fix/api-health-check
```

## 3. 提交原则

- 只有用户明确要求“提交”时才执行 `git commit`。
- 只有用户明确要求推送或已确认推送范围时才执行 `git push`。
- 一次提交只包含一组相关修改。
- 提交信息说明“为什么修改”，不只描述“改了什么”。
- 不提交 `node_modules`、`.env`、密钥、构建产物和临时文件。

## 4. 推送和合并

推荐流程：

```text
创建分支 → 修改 → 本地验证 → 提交 → 推送分支 → 创建 Pull Request → 审查 → 合并
```

对于个人项目，也建议保留分支和 Pull Request 流程，这样可以形成清晰的变更记录。

## 5. 公开仓库注意事项

由于当前计划使用公开仓库：

- 不提交密码、token、私钥和真实内部地址；
- 不提交包含个人敏感信息的文档；
- `.env` 只能保留在本机；
- 示例配置统一放到 `.env.example`；
- 如误提交密钥，应立即吊销并更换，而不是只删除文件。

## 6. AI 操作边界

AI 可以执行：

- 读取和修改本机项目文件；
- 在用户明确要求后创建提交；
- 在用户确认远程仓库和分支后推送；
- 创建分支、合并分支和 Pull Request。

AI 不应执行：

- 索要或记录 GitHub 密码；
- 未经验证直接推送 `main`；
- 擅自删除文件或分支；
- 擅自执行强制推送；
- 擅自修改 GitHub 仓库权限或安全设置。
