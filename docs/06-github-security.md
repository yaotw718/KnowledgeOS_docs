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

## 3. 创建远程仓库时的建议设置

创建文档仓库时建议：

- 仓库名：`myproject-docs`
- 可见性：Public（按当前确认结果）
- 不初始化 README
- 不初始化 `.gitignore`
- 不初始化 License

原因是本地已经包含这些文件，远程仓库保持为空可以避免首次推送冲突。

## 4. 授权页面检查事项

在浏览器授权时检查：

- 地址栏域名是 `github.com`；
- 登录的是正确的 GitHub 帐号；
- 授权应用是 Git Credential Manager 或 GitHub 官方相关应用；
- 权限范围符合代码读写需要。

## 5. 撤销授权

如果需要撤销本机授权，可以：

1. 打开 Windows 凭据管理器；
2. 查找 GitHub 相关凭据；
3. 删除对应凭据。

也可以在 GitHub 网页检查已授权应用：

```text
Settings → Applications
```

## 6. 其他授权方式对比

| 方式 | 适用场景 | 优点 | 注意事项 |
| --- | --- | --- | --- |
| OAuth | 本机 Git 操作、云端工具授权 | 不需要复制 token，可随时撤销 | 确认授权页面是 GitHub 官方页面 |
| GitHub App | 云端 AI 服务、组织权限管理 | 权限细、可按仓库授权 | 配置相对复杂 |
| Fine-grained PAT | 脚本、CI、特殊工具 | 可精确控制仓库和权限 | token 泄露风险较高，应设置过期时间 |
| SSH Deploy Key | 单仓库服务器部署 | 不依赖帐号密码 | 私钥必须保密 |
| 帐号密码 | 不推荐 | 无 | 不要提供给 AI 或第三方工具 |

## 7. 误泄露处理

如果密码、token 或私钥被误提交到公开仓库：

1. 立即吊销或更换对应凭据；
2. 检查 GitHub 安全日志和仓库访问记录；
3. 评估是否需要清理 Git 历史；
4. 更新 `.gitignore` 和文档，避免再次发生。
