# GitHub Actions Professional Reference Guide

> A comprehensive guide to GitHub Actions for CI/CD automation and workflow orchestration.

---

## Learning Resources

### Video Tutorials

- **Git & GitHub Crash Course for Beginners [2026]**  
  https://www.youtube.com/watch?v=mAFoROnOfHs

- **Complete GitHub Actions Course - From BEGINNER to PRO**  
  https://www.youtube.com/watch?v=Xwpi0ITkL3U

### Official Documentation

- https://docs.github.com/en/actions

---

## Table of Contents

1. [Core Concepts](#core-concepts)
2. [Workflow Syntax](#workflow-syntax)
3. [Triggers (Events)](#triggers-events)
4. [Jobs & Steps](#jobs--steps)
5. [Actions](#actions)
6. [Environment Variables & Secrets](#environment-variables--secrets)
7. [Matrix Builds](#matrix-builds)
8. [Caching & Artifacts](#caching--artifacts)
9. [Reusable Workflows](#reusable-workflows)
10. [Self-Hosted Runners](#self-hosted-runners)
11. [Common Workflow Examples](#common-workflow-examples)
12. [Best Practices](#best-practices)

---

## Core Concepts

### Key Components

| Component | Description |
|-----------|-------------|
| **Workflow** | Automated process defined in YAML, stored in `.github/workflows/` |
| **Event** | Trigger that starts a workflow (push, PR, schedule, etc.) |
| **Job** | Set of steps that run on the same runner |
| **Step** | Individual task within a job (runs commands or actions) |
| **Action** | Reusable unit of code (from Marketplace or custom) |
| **Runner** | Server that executes workflows (GitHub-hosted or self-hosted) |

### Workflow File Location

```
.github/
└── workflows/
    ├── ci.yml
    ├── deploy.yml
    └── release.yml
```

---

## Workflow Syntax

### Basic Workflow Structure

```yaml
name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  NODE_VERSION: '20'

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test
```

### Workflow Name & Run Name

```yaml
name: Build and Deploy
run-name: Deploy by @${{ github.actor }}
```

---

## Triggers (Events)

### Push & Pull Request

```yaml
on:
  push:
    branches:
      - main
      - 'release/**'
    paths:
      - 'src/**'
      - '!src/**/*.md'
    tags:
      - 'v*'
  
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]
```

### Manual Trigger (workflow_dispatch)

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Deployment environment'
        required: true
        default: 'staging'
        type: choice
        options:
          - staging
          - production
      debug:
        description: 'Enable debug mode'
        required: false
        type: boolean
        default: false
```

### Scheduled (Cron)

```yaml
on:
  schedule:
    - cron: '0 2 * * *'      # Daily at 2 AM UTC
    - cron: '0 0 * * 0'      # Weekly on Sunday
    - cron: '*/15 * * * *'   # Every 15 minutes
```

### Other Events

```yaml
on:
  release:
    types: [published, created]
  
  issues:
    types: [opened, labeled]
  
  workflow_call:              # Called by another workflow
    inputs:
      config-path:
        required: true
        type: string
  
  repository_dispatch:        # External API trigger
    types: [deploy-event]
```

---

## Jobs & Steps

### Job Configuration

```yaml
jobs:
  build:
    name: Build Application
    runs-on: ubuntu-latest
    timeout-minutes: 30
    
    permissions:
      contents: read
      packages: write
    
    environment:
      name: production
      url: https://example.com
    
    concurrency:
      group: ${{ github.workflow }}-${{ github.ref }}
      cancel-in-progress: true
    
    steps:
      - uses: actions/checkout@v4
```

### Job Dependencies

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building..."
  
  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Testing..."
  
  deploy:
    needs: [build, test]
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying..."
```

### Conditional Execution

```yaml
jobs:
  deploy:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to production
        if: success()
        run: ./deploy.sh
      
      - name: Notify on failure
        if: failure()
        run: ./notify-failure.sh
      
      - name: Always cleanup
        if: always()
        run: ./cleanup.sh
      
      - name: Skip on PR from fork
        if: github.event.pull_request.head.repo.full_name == github.repository
        run: echo "Not a fork"
```

### Step Outputs

```yaml
steps:
  - name: Get version
    id: version
    run: echo "version=$(cat VERSION)" >> $GITHUB_OUTPUT
  
  - name: Use version
    run: echo "Version is ${{ steps.version.outputs.version }}"
```

### Run Commands

```yaml
steps:
  - name: Single command
    run: npm test
  
  - name: Multi-line commands
    run: |
      echo "Installing..."
      npm ci
      npm run build
  
  - name: With working directory
    run: npm test
    working-directory: ./frontend
  
  - name: With shell
    run: |
      Get-Process
    shell: pwsh
```

---

## Actions

### Using Actions

```yaml
steps:
  # From GitHub Marketplace
  - uses: actions/checkout@v4
  
  # With inputs
  - uses: actions/setup-node@v4
    with:
      node-version: '20'
      cache: 'npm'
  
  # Specific version/branch/commit
  - uses: actions/checkout@v4.1.1
  - uses: actions/checkout@main
  - uses: actions/checkout@a81bbbf8298c0fa03ea29cdc473d45769f953675
  
  # From another repository
  - uses: owner/repo@v1
  
  # Local action
  - uses: ./.github/actions/my-action
```

### Common Actions

```yaml
# Checkout
- uses: actions/checkout@v4
  with:
    fetch-depth: 0              # Full history for tags
    submodules: recursive

# Setup languages
- uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'

- uses: actions/setup-python@v5
  with:
    python-version: '3.12'
    cache: 'pip'

- uses: actions/setup-go@v5
  with:
    go-version: '1.22'

- uses: actions/setup-java@v4
  with:
    distribution: 'temurin'
    java-version: '21'

# Docker
- uses: docker/setup-buildx-action@v3
- uses: docker/login-action@v3
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}

- uses: docker/build-push-action@v5
  with:
    push: true
    tags: ghcr.io/${{ github.repository }}:latest

# Cloud providers
- uses: azure/login@v2
  with:
    creds: ${{ secrets.AZURE_CREDENTIALS }}

- uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    aws-region: us-east-1

- uses: google-github-actions/auth@v2
  with:
    credentials_json: ${{ secrets.GCP_CREDENTIALS }}

# Kubernetes
- uses: azure/setup-kubectl@v4
- uses: azure/k8s-deploy@v5
  with:
    manifests: k8s/
    images: myregistry/myapp:${{ github.sha }}
```

---

## Environment Variables & Secrets

### Environment Variables

```yaml
# Workflow level
env:
  CI: true
  NODE_ENV: production

jobs:
  build:
    # Job level
    env:
      DATABASE_URL: postgres://localhost/test
    
    steps:
      - name: Build
        # Step level
        env:
          API_KEY: ${{ secrets.API_KEY }}
        run: npm run build
```

### Default Environment Variables

```yaml
steps:
  - run: |
      echo "Repository: ${{ github.repository }}"
      echo "Branch: ${{ github.ref_name }}"
      echo "SHA: ${{ github.sha }}"
      echo "Actor: ${{ github.actor }}"
      echo "Run ID: ${{ github.run_id }}"
      echo "Run Number: ${{ github.run_number }}"
      echo "Workflow: ${{ github.workflow }}"
      echo "Event: ${{ github.event_name }}"
```

### Using Secrets

```yaml
steps:
  - name: Deploy
    env:
      API_TOKEN: ${{ secrets.API_TOKEN }}
    run: ./deploy.sh
  
  - name: Docker login
    run: |
      echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u "${{ secrets.DOCKER_USERNAME }}" --password-stdin
```

### Environment Secrets

```yaml
jobs:
  deploy:
    environment: production
    steps:
      - run: echo "${{ secrets.PROD_API_KEY }}"
```

### GITHUB_TOKEN

```yaml
jobs:
  release:
    permissions:
      contents: write
      packages: write
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Create Release
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: gh release create v1.0.0
```

---

## Matrix Builds

### Basic Matrix

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18, 20, 22]
        os: [ubuntu-latest, windows-latest, macos-latest]
    
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      - run: npm test
```

### Matrix with Include/Exclude

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    node: [18, 20]
    include:
      - os: ubuntu-latest
        node: 22
        experimental: true
    exclude:
      - os: windows-latest
        node: 18
  
  fail-fast: false
  max-parallel: 2
```

---

## Caching & Artifacts

### Caching Dependencies

```yaml
steps:
  - uses: actions/cache@v4
    with:
      path: ~/.npm
      key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
      restore-keys: |
        ${{ runner.os }}-node-

  # Or use built-in caching
  - uses: actions/setup-node@v4
    with:
      node-version: '20'
      cache: 'npm'
```

### Upload Artifacts

```yaml
steps:
  - name: Build
    run: npm run build
  
  - name: Upload build artifacts
    uses: actions/upload-artifact@v4
    with:
      name: build-output
      path: dist/
      retention-days: 7
```

### Download Artifacts

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: build
          path: dist/
  
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: build
          path: dist/
      - run: ./deploy.sh
```

---

## Reusable Workflows

### Define Reusable Workflow

```yaml
# .github/workflows/reusable-deploy.yml
name: Reusable Deploy

on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      version:
        required: false
        type: string
        default: 'latest'
    secrets:
      deploy-token:
        required: true
    outputs:
      deploy-url:
        description: "Deployment URL"
        value: ${{ jobs.deploy.outputs.url }}

jobs:
  deploy:
    runs-on: ubuntu-latest
    outputs:
      url: ${{ steps.deploy.outputs.url }}
    steps:
      - name: Deploy
        id: deploy
        run: |
          echo "Deploying ${{ inputs.version }} to ${{ inputs.environment }}"
          echo "url=https://${{ inputs.environment }}.example.com" >> $GITHUB_OUTPUT
```

### Call Reusable Workflow

```yaml
# .github/workflows/main.yml
jobs:
  deploy-staging:
    uses: ./.github/workflows/reusable-deploy.yml
    with:
      environment: staging
      version: ${{ github.sha }}
    secrets:
      deploy-token: ${{ secrets.DEPLOY_TOKEN }}
  
  deploy-prod:
    needs: deploy-staging
    uses: ./.github/workflows/reusable-deploy.yml
    with:
      environment: production
    secrets: inherit  # Pass all secrets
```

---

## Self-Hosted Runners

### Using Self-Hosted Runners

```yaml
jobs:
  build:
    runs-on: self-hosted
    
    # Or with labels
    runs-on: [self-hosted, linux, x64, gpu]
    
    steps:
      - uses: actions/checkout@v4
      - run: ./build.sh
```

### Runner Groups

```yaml
jobs:
  build:
    runs-on:
      group: production-runners
      labels: [linux, x64]
```

---

## Common Workflow Examples

### Node.js CI/CD

```yaml
name: Node.js CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --coverage
      - uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/

  deploy:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist
      - run: ./deploy.sh
```

### Docker Build & Push

```yaml
name: Docker Build

on:
  push:
    branches: [main]
    tags: ['v*']

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    
    steps:
      - uses: actions/checkout@v4
      
      - uses: docker/setup-buildx-action@v3
      
      - uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - uses: docker/metadata-action@v5
        id: meta
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=semver,pattern={{version}}
            type=sha
      
      - uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

### Terraform Deploy

```yaml
name: Terraform

on:
  push:
    branches: [main]
    paths: ['terraform/**']
  pull_request:
    paths: ['terraform/**']

jobs:
  terraform:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: terraform
    
    steps:
      - uses: actions/checkout@v4
      
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.6.0
      
      - name: Terraform Init
        run: terraform init
      
      - name: Terraform Format
        run: terraform fmt -check
      
      - name: Terraform Plan
        run: terraform plan -out=tfplan
        env:
          ARM_CLIENT_ID: ${{ secrets.ARM_CLIENT_ID }}
          ARM_CLIENT_SECRET: ${{ secrets.ARM_CLIENT_SECRET }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.ARM_SUBSCRIPTION_ID }}
          ARM_TENANT_ID: ${{ secrets.ARM_TENANT_ID }}
      
      - name: Terraform Apply
        if: github.ref == 'refs/heads/main'
        run: terraform apply -auto-approve tfplan
```

### Kubernetes Deployment

```yaml
name: Deploy to AKS

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: azure/login@v2
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}
      
      - uses: azure/aks-set-context@v4
        with:
          resource-group: myResourceGroup
          cluster-name: myAKSCluster
      
      - uses: azure/k8s-deploy@v5
        with:
          manifests: |
            k8s/deployment.yaml
            k8s/service.yaml
          images: |
            myregistry.azurecr.io/myapp:${{ github.sha }}
```

### Release Automation

```yaml
name: Release

on:
  push:
    tags: ['v*']

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: Generate changelog
        id: changelog
        run: |
          echo "changelog<<EOF" >> $GITHUB_OUTPUT
          git log $(git describe --tags --abbrev=0 HEAD^)..HEAD --pretty=format:"- %s" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT
      
      - name: Create Release
        uses: softprops/action-gh-release@v1
        with:
          body: ${{ steps.changelog.outputs.changelog }}
          generate_release_notes: true
```

---

## Best Practices

### Security

- **Never hardcode secrets** — Use GitHub Secrets or environment secrets
- **Use least privilege** — Set minimal `permissions` for `GITHUB_TOKEN`
- **Pin action versions** — Use SHA or specific versions, not `@main`
- **Review third-party actions** — Audit before using
- **Use environments** — For production deployments with approvals

### Performance

- **Cache dependencies** — Use `actions/cache` or built-in caching
- **Use matrix wisely** — Parallelize but don't overdo it
- **Fail fast** — Set `fail-fast: true` for matrix builds
- **Limit concurrency** — Prevent resource conflicts
- **Use shallow clones** — `fetch-depth: 1` when full history not needed

### Maintainability

- **Use reusable workflows** — DRY principle for common patterns
- **Organize workflows** — Separate CI, CD, and utility workflows
- **Document workflows** — Add comments and descriptions
- **Use composite actions** — For repeated step sequences
- **Version your workflows** — Track changes in git

### Workflow Structure

```yaml
# Good practice template
name: Descriptive Workflow Name
run-name: ${{ github.workflow }} - ${{ github.ref_name }}

on:
  push:
    branches: [main]
    paths-ignore:
      - '**.md'
      - 'docs/**'

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  REGISTRY: ghcr.io

jobs:
  build:
    name: Build Application
    runs-on: ubuntu-latest
    timeout-minutes: 15
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4
```

---

## Quick Reference Card

| Syntax | Description |
|--------|-------------|
| `on: push` | Trigger on push |
| `on: pull_request` | Trigger on PR |
| `on: workflow_dispatch` | Manual trigger |
| `on: schedule` | Cron trigger |
| `runs-on: ubuntu-latest` | GitHub-hosted runner |
| `uses: actions/checkout@v4` | Use an action |
| `run: npm test` | Run shell command |
| `env:` | Set environment variables |
| `with:` | Action inputs |
| `needs: [job1, job2]` | Job dependencies |
| `if: github.ref == 'refs/heads/main'` | Conditional |
| `${{ secrets.TOKEN }}` | Access secret |
| `${{ github.sha }}` | Context variable |
| `strategy: matrix:` | Matrix builds |

---

## Useful Links

- **GitHub Actions Docs**: https://docs.github.com/en/actions
- **Workflow Syntax**: https://docs.github.com/en/actions/reference/workflow-syntax-for-github-actions
- **Actions Marketplace**: https://github.com/marketplace?type=actions
- **Context & Expressions**: https://docs.github.com/en/actions/learn-github-actions/contexts

---

*Last updated: December 2024*
