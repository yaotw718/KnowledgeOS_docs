# GitHub 授权与访问安全

## 1. 核心原则

AI 不需要也不应获取 GitHub 帐号密码。AI 操作仓库时应使用受限授权，例如：

- OAuth 授权；
- GitHub App；
- 细粒度 Personal Access Token；
- SSH Deploy Key。

当前项目优先使用 **Git Credential Manager 的 OAuth 授权**。

## 2. 不使用 GitHub CLI 时的 OAuth 流程

本机不安装 GitHub CLI 时，可以采用以下流程：

1. 在 GitHub 网页手动创建一个空仓库；
2. 本地仓库添加远程地址；
3. 第一次执行 `git push`；
4. Git Credential Manager 打开 GitHub 官方登录/授权页面；
5. 用户在浏览器中完成授权；
6. 授权凭据保存在 Windows 凭据管理器中；
7. 后续 `git pull`、`git push` 自动使用该凭据。

AI 在整个过程中只调用 Git 命令，不需要看到密码或 token。

## 3. 当前远程仓库

项目当前使用以下远程仓库：

- `KnowledgeOS_docs`
- `KnowledgeOS_frontend`
- `KnowledgeOS_backend`

可见性按当前确认为 Public。公开仓库中不得提交密码、Token、私钥、真实 `.env`、内部系统地址或个人敏感信息。

如果后续重新创建仓库，建议不要初始化 README、`.gitignore` 或 License。本地已经包含这些文件时，远程仓库保持为空可以避免首次推送冲突。

## 4. HTTPS 证书校验

Git 的 HTTPS 证书校验不应全局关闭。`http.sslverify=false` 会影响当前用户下所有使用 HTTPS 的仓库，不只是 GitHub，也可能影响公司 GitLab 或其他代码平台。

推荐原则：

- 全局保持 TLS/HTTPS 证书校验开启；
- 如果公司内部平台使用自签名证书，优先配置公司 CA 证书；
- 不要把关闭证书校验作为长期方案；
- 不要因为网络代理或证书拦截问题，把真实凭证交给不可信环境；
- 如果发现凭据可能泄露，应立即撤销并更换。

## 5. 授权页面检查事项

在浏览器授权时检查：

- 地址栏域名是 `github.com`；
- 登录的是正确的 GitHub 帐号；
- 授权应用是 Git Credential Manager 或 GitHub 官方相关应用；
- 权限范围符合代码读写需要。

## 6. 撤销授权

如果需要撤销本机授权，可以：

1. 打开 Windows 凭据管理器；
2. 查找 GitHub 相关凭据；
3. 删除对应凭据。

也可以在 GitHub 网页检查已授权应用：

```text
Settings → Applications
```

## 7. 其他授权方式对比

| 方式 | 适用场景 | 优点 | 注意事项 |
| --- | --- | --- | --- |
| OAuth | 本机 Git 操作、云端工具授权 | 不需要复制 token，可随时撤销 | 确认授权页面是 GitHub 官方页面 |
| GitHub App | 云端 AI 服务、组织权限管理 | 权限细、可按仓库授权 | 配置相对复杂 |
| Fine-grained PAT | 脚本、CI、特殊工具 | 可精确控制仓库和权限 | token 泄露风险较高，应设置过期时间 |
| SSH Deploy Key | 单仓库服务器部署 | 不依赖帐号密码 | 私钥必须保密 |
| 帐号密码 | 不推荐 | 无 | 不要提供给 AI 或第三方工具 |

## 8. 误泄露处理

如果密码、token 或私钥被误提交到公开仓库：

1. 立即吊销或更换对应凭据；
2. 检查 GitHub 安全日志和仓库访问记录；
3. 评估是否需要清理 Git 历史；
4. 更新 `.gitignore` 和文档，避免再次发生。
