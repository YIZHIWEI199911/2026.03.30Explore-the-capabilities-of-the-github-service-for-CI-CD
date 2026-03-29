# GitHub Actions 部署指南

本项目提供了多种部署方案，可以通过 GitHub Actions 自动部署到不同的平台。

## 📋 部署选项

### 1. **Heroku 部署**
- **文件**: `.github/workflows/deploy-heroku.yml`
- **特点**: 经典的 PaaS 平台，支持 Node.js 应用
- **配置步骤**:
  1. 在 Heroku 创建应用
  2. 在 GitHub 仓库设置中添加以下 Secrets:
     - `HEROKU_API_KEY`: Heroku API 密钥
     - `HEROKU_APP_NAME`: Heroku 应用名称
     - `HEROKU_EMAIL`: Heroku 账户邮箱

### 2. **Railway 部署**
- **文件**: `.github/workflows/deploy-railway.yml`
- **特点**: 现代化的 PaaS 平台，部署简单快速
- **配置步骤**:
  1. 在 Railway 创建项目和服务
  2. 在 GitHub 仓库设置中添加以下 Secrets:
     - `RAILWAY_TOKEN`: Railway API 令牌
     - `RAILWAY_SERVICE_ID`: Railway 服务 ID

### 3. **Render 部署**
- **文件**: `.github/workflows/deploy-render.yml`
- **特点**: 免费额度充足，支持持久化数据库
- **配置步骤**:
  1. 在 Render 创建 Web Service
  2. 在 GitHub 仓库设置中添加以下 Secrets:
     - `RENDER_API_KEY`: Render API 密钥
     - `RENDER_SERVICE_ID`: Render 服务 ID

### 4. **Docker 镜像构建**
- **文件**: `.github/workflows/docker-build.yml`
- **特点**: 构建并推送 Docker 镜像到 Docker Hub
- **配置步骤**:
  1. 创建 Docker Hub 账户
  2. 在 GitHub 仓库设置中添加以下 Secrets:
     - `DOCKER_USERNAME`: Docker Hub 用户名
     - `DOCKER_PASSWORD`: Docker Hub 密码

### 5. **完整 CI/CD 流水线**
- **文件**: `.github/workflows/ci-cd.yml`
- **特点**: 包含测试、构建和部署的完整流程
- **配置步骤**:
  1. 根据需要取消注释对应的部署步骤
  2. 添加相应的 GitHub Secrets

## 🔧 GitHub Secrets 配置

### 如何添加 Secrets:
1. 打开 GitHub 仓库页面
2. 进入 **Settings** → **Secrets and variables** → **Actions**
3. 点击 **New repository secret**
4. 添加所需的 secret

### 获取各平台凭证：

#### Heroku:
```bash
# 安装 Heroku CLI
# 登录
heroku login

# 获取 API Key
heroku auth:token

# 创建应用
heroku create your-app-name
```

#### Railway:
1. 登录 [Railway](https://railway.app/)
2. 创建新项目
3. 在项目设置中找到 API Token
4. 创建服务后获取 Service ID

#### Render:
1. 登录 [Render](https://render.com/)
2. 创建 Web Service
3. 在账户设置中获取 API Key
4. 在服务设置中获取 Service ID

#### Docker Hub:
1. 登录 [Docker Hub](https://hub.docker.com/)
2. 在账户设置中创建访问令牌
3. 使用用户名和令牌作为密码

## 🚀 使用方法

### 方法 1: 使用独立的部署工作流
1. 选择要使用的部署平台对应的 `.yml` 文件
2. 配置相应的 GitHub Secrets
3. 推送代码到 master 分支触发部署

### 方法 2: 使用完整 CI/CD 流水线
1. 编辑 `.github/workflows/ci-cd.yml`
2. 取消注释要使用的部署步骤
3. 配置相应的 GitHub Secrets
4. 推送代码到 master 分支

## 📝 工作流说明

### CI 工作流 (`.github/workflows/nodejs.yml`)
- 运行测试
- 生成代码覆盖率报告
- 上传覆盖率报告作为产物

### 部署工作流
- 运行测试确保代码质量
- 安装依赖
- 部署到指定平台

### CI/CD 流水线
- 测试和构建阶段
- 部署阶段（仅在 master 分支）
- 支持多种部署目标

## 🎯 最佳实践

1. **测试先行**: 所有部署工作流都会先运行测试
2. **环境隔离**: 使用不同的环境变量管理不同环境
3. **回滚机制**: 保留部署历史，便于快速回滚
4. **监控告警**: 配置健康检查和错误监控
5. **安全性**: 永远不要在代码中硬编码敏感信息

## 🐛 故障排查

### 部署失败
1. 检查 GitHub Actions 日志
2. 验证 Secrets 配置是否正确
3. 确认平台服务状态正常

### 测试失败
1. 本地运行 `npm test` 确认测试通过
2. 检查依赖版本兼容性
3. 查看测试覆盖率报告

### 环境变量问题
1. 确认所有必需的环境变量都已配置
2. 检查变量名称拼写是否正确
3. 验证变量值格式是否正确

## 📚 相关资源

- [GitHub Actions 文档](https://docs.github.com/en/actions)
- [Heroku 文档](https://devcenter.heroku.com/)
- [Railway 文档](https://docs.railway.app/)
- [Render 文档](https://render.com/docs)
- [Docker 文档](https://docs.docker.com/)

## 🔄 工作流触发条件

所有部署工作流默认在以下情况下触发：
- 推送到 `master` 分支
- 创建 Pull Request（仅 CI 部分）

可以通过修改 `.yml` 文件中的 `on` 部分来自定义触发条件。
