# GitHub Actions Deployment Guide

This project provides multiple deployment solutions that can be automatically deployed to different platforms via GitHub Actions.

## 📋 Deployment Options

### 1. **Heroku Deployment**
- **File**: `.github/workflows/deploy-heroku.yml`
- **Features**: Classic PaaS platform, supports Node.js applications
- **Configuration Steps**:
  1. Create an app on Heroku
  2. Add the following Secrets in GitHub repository settings:
     - `HEROKU_API_KEY`: Heroku API key
     - `HEROKU_APP_NAME`: Heroku app name
     - `HEROKU_EMAIL`: Heroku account email

### 2. **Railway Deployment**
- **File**: `.github/workflows/deploy-railway.yml`
- **Features**: Modern PaaS platform, simple and fast deployment
- **Configuration Steps**:
  1. Create project and service on Railway
  2. Add the following Secrets in GitHub repository settings:
     - `RAILWAY_TOKEN`: Railway API token
     - `RAILWAY_SERVICE_ID`: Railway service ID

### 3. **Render Deployment**
- **File**: `.github/workflows/deploy-render.yml`
- **Features**: Generous free tier, supports persistent databases
- **Configuration Steps**:
  1. Create Web Service on Render
  2. Add the following Secrets in GitHub repository settings:
     - `RENDER_API_KEY`: Render API key
     - `RENDER_SERVICE_ID`: Render service ID

### 4. **Docker Image Build**
- **File**: `.github/workflows/docker-build.yml`
- **Features**: Build and push Docker image to Docker Hub
- **Configuration Steps**:
  1. Create Docker Hub account
  2. Add the following Secrets in GitHub repository settings:
     - `DOCKER_USERNAME`: Docker Hub username
     - `DOCKER_PASSWORD`: Docker Hub password

### 5. **Complete CI/CD Pipeline**
- **File**: `.github/workflows/ci-cd.yml`
- **Features**: Complete workflow including testing, building, and deployment
- **Configuration Steps**:
  1. Uncomment the deployment steps as needed
  2. Add corresponding GitHub Secrets

## 🔧 GitHub Secrets Configuration

### How to add Secrets:
1. Open GitHub repository page
2. Go to **Settings** → **Secrets and variables** → **Actions**
3. Click **New repository secret**
4. Add the required secret

### Getting Platform Credentials:

#### Heroku:
```bash
# Install Heroku CLI
# Login
heroku login

# Get API Key
heroku auth:token

# Create app
heroku create your-app-name
```

#### Railway:
1. Login to [Railway](https://railway.app/)
2. Create new project
3. Find API Token in project settings
4. Get Service ID after creating service

#### Render:
1. Login to [Render](https://render.com/)
2. Create Web Service
3. Get API Key in account settings
4. Get Service ID in service settings

#### Docker Hub:
1. Login to [Docker Hub](https://hub.docker.com/)
2. Create access token in account settings
3. Use username and token as password

## 🚀 Usage

### Method 1: Use Standalone Deployment Workflows
1. Select the `.yml` file for the deployment platform you want to use
2. Configure corresponding GitHub Secrets
3. Push code to master branch to trigger deployment

### Method 2: Use Complete CI/CD Pipeline
1. Edit `.github/workflows/ci-cd.yml`
2. Uncomment the deployment steps you want to use
3. Configure corresponding GitHub Secrets
4. Push code to master branch

## 📝 Workflow Description

### CI Workflow (`.github/workflows/nodejs.yml`)
- Run tests
- Generate code coverage report
- Upload coverage report as artifact

### Deployment Workflows
- Run tests to ensure code quality
- Install dependencies
- Deploy to specified platform

### CI/CD Pipeline
- Test and build stage
- Deployment stage (only on master branch)
- Support multiple deployment targets

## 🎯 Best Practices

1. **Test First**: All deployment workflows run tests first
2. **Environment Isolation**: Use different environment variables for different environments
3. **Rollback Mechanism**: Keep deployment history for quick rollback
4. **Monitoring and Alerts**: Configure health checks and error monitoring
5. **Security**: Never hardcode sensitive information in code

## 🐛 Troubleshooting

### Deployment Failure
1. Check GitHub Actions logs
2. Verify Secrets configuration is correct
3. Confirm platform service status is normal

### Test Failure
1. Run `npm test` locally to confirm tests pass
2. Check dependency version compatibility
3. View test coverage report

### Environment Variable Issues
1. Confirm all required environment variables are configured
2. Check variable name spelling is correct
3. Verify variable value format is correct

## 📚 Related Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Heroku Documentation](https://devcenter.heroku.com/)
- [Railway Documentation](https://docs.railway.app/)
- [Render Documentation](https://render.com/docs)
- [Docker Documentation](https://docs.docker.com/)

## 🔄 Workflow Trigger Conditions

All deployment workflows are triggered by default in the following situations:
- Push to `master` branch
- Create Pull Request (CI part only)

You can customize trigger conditions by modifying the `on` section in `.yml` files.
