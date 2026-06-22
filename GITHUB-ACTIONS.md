# 🚀 GitHub Actions CI/CD Pipeline

## Overview

This project uses **GitHub Actions** for continuous integration and deployment (CI/CD). The pipeline automates building, testing, scanning, and deploying the Tetris application to AWS EKS.

---

## Workflow Files

### 1. **eks-terraform.yml** - Infrastructure as Code
- **Trigger:** Manual workflow dispatch
- **Purpose:** Manage EKS cluster infrastructure using Terraform
- **Actions:**
  - `plan` - Preview infrastructure changes
  - `apply` - Deploy EKS cluster
  - `destroy` - Tear down infrastructure

**Required Secrets:**
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

### 2. **tetris-v1.yml** - Tetris V1 Build & Deploy
- **Trigger:** Push to master branch (changes in `Tetris-V1/` folder)
- **Purpose:** Build, scan, and deploy Tetris V1 application
- **Steps:**
  1. Checkout code
  2. Setup Node.js environment
  3. Install dependencies
  4. SonarQube code quality scan
  5. OWASP Dependency-Check scan
  6. Trivy filesystem scan
  7. Build and push Docker image to Docker Hub
  8. Trivy container image scan
  9. Deploy to EKS cluster

**Required Secrets:**
- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`
- `SONAR_TOKEN`
- `SONAR_HOST_URL`

### 3. **tetris-v2.yml** - Tetris V2 Build & Deploy
- **Trigger:** Push to master branch (changes in `Tetris-V2/` folder)
- **Purpose:** Build, scan, and deploy Tetris V2 application
- **Steps:** Same as tetris-v1.yml

**Required Secrets:**
- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`
- `SONAR_TOKEN`
- `SONAR_HOST_URL`

---

## Setup Instructions

### Step 1: Configure GitHub Secrets

Navigate to your GitHub repository → **Settings** → **Secrets and variables** → **Actions**

Add the following secrets:

#### AWS Credentials (for Terraform)
```
AWS_ACCESS_KEY_ID: <your-aws-access-key>
AWS_SECRET_ACCESS_KEY: <your-aws-secret-key>
AWS_REGION: us-east-1
```

#### Docker Hub Credentials (for image push)
```
DOCKERHUB_USERNAME: <your-dockerhub-username>
DOCKERHUB_TOKEN: <your-dockerhub-token>
```

#### SonarQube Credentials (for code quality)
```
SONAR_TOKEN: <your-sonarqube-token>
SONAR_HOST_URL: <your-sonarqube-url>
```

#### Kubernetes Credentials (for EKS deployment)
```
KUBECONFIG: <base64-encoded-kubeconfig>
```

### Step 2: Update Image Names

Edit the workflows to use your Docker Hub username:

**In `.github/workflows/tetris-v1.yml`:**
```yaml
env:
  IMAGE_NAME: your-dockerhub-username/tetrisv1
```

**In `.github/workflows/tetris-v2.yml`:**
```yaml
env:
  IMAGE_NAME: your-dockerhub-username/tetrisv2
```

### Step 3: Configure Terraform Variables

Update `EKS-TF/variables.tfvars` with your AWS configuration:
```hcl
vpc-name           = "your-vpc-name"
igw-name           = "your-igw-name"
subnet-name        = "your-subnet-name"
security-group-name = "your-sg-name"
cluster-name       = "tetris-eks-cluster"
```

### Step 4: Setup SonarQube (Optional)

If using SonarQube for code quality:

1. **Create SonarQube Project:**
   - Login to your SonarQube instance
   - Create projects for `tetris-v1` and `tetris-v2`
   - Generate tokens for each project

2. **Create SonarQube Properties Files:**

**`Tetris-V1/sonar-project.properties`:**
```properties
sonar.projectKey=tetris-v1
sonar.projectName=Tetris V1
sonar.sources=src
sonar.exclusions=node_modules/**,*.test.js
sonar.javascript.lcov.reportPaths=coverage/lcov.info
```

**`Tetris-V2/sonar-project.properties`:**
```properties
sonar.projectKey=tetris-v2
sonar.projectName=Tetris V2
sonar.sources=src
sonar.exclusions=node_modules/**,*.test.js
sonar.javascript.lcov.reportPaths=coverage/lcov.info
```

---

## Workflow Execution

### Manual Trigger (EKS Terraform)

1. Go to **Actions** tab in GitHub
2. Select **EKS Terraform** workflow
3. Click **Run workflow**
4. Choose:
   - **file-name:** `variables.tfvars` (or your custom file)
   - **action:** `plan`, `apply`, or `destroy`
5. Click **Run workflow**

### Automatic Triggers (Application Builds)

- **Tetris-V1:** Automatically triggered on push to master with changes in `Tetris-V1/`
- **Tetris-V2:** Automatically triggered on push to master with changes in `Tetris-V2/`

To trigger manually:
1. Go to **Actions** tab
2. Select the desired workflow
3. Click **Run workflow**
4. Click **Run workflow** button

---

## Security Scanning

### SonarQube
- **Type:** SAST (Static Application Security Testing)
- **Purpose:** Code quality, bug detection, security vulnerabilities
- **Reports:** Generated during CI/CD pipeline
- **Quality Gate:** Pipeline fails if quality gate doesn't pass

### OWASP Dependency-Check
- **Type:** Dependency vulnerability scanning
- **Purpose:** Detect known vulnerabilities in npm dependencies
- **Reports:** Uploaded as artifacts
- **Threshold:** Fails on critical/high vulnerabilities (configurable)

### Trivy
- **Type:** Container and filesystem scanning
- **Purpose:** Scan source code and Docker images for vulnerabilities
- **Scans:**
  - **Filesystem scan:** Scans source code before building image
  - **Image scan:** Scans built Docker image before pushing
- **Reports:** Uploaded as artifacts

---

## Deployment to EKS

After successful Docker image build and push:

1. **Image is pushed to Docker Hub** with tags:
   - `image:run-number` (e.g., `image:123`)
   - `image:latest`

2. **Update Kubernetes manifests** to pull new image:
   ```yaml
   image: your-dockerhub-username/tetrisv1:123
   ```

3. **Apply manifests to EKS:**
   ```bash
   kubectl apply -f Manifest-file/deployment-service.yml
   ```

4. **Verify deployment:**
   ```bash
   kubectl get deployments -w
   kubectl get pods -o wide
   ```

---

## Troubleshooting

### Workflow Failures

#### Docker Login Failed
- **Issue:** `Error: No credentials provided` when pushing to Docker Hub
- **Solution:** Check `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` secrets are correctly set

#### SonarQube Connection Error
- **Issue:** `Could not connect to SonarQube`
- **Solution:** Verify `SONAR_HOST_URL` is accessible and `SONAR_TOKEN` is valid

#### AWS Credentials Error
- **Issue:** `InvalidClientTokenId` or `UnrecognizedClientException`
- **Solution:** Verify AWS credentials in secrets are correct and have EKS permissions

#### Terraform Apply Failed
- **Issue:** `Error: Authorization failed`
- **Solution:** Ensure AWS IAM user has permissions for EKS, EC2, IAM, VPC resources

### Artifact Issues

#### Reports Not Generated
- **Issue:** OWASP or Trivy reports not uploading
- **Solution:** Check if scan completed successfully; check report file names match workflow expectations

---

## Best Practices

### 1. Secret Management
- ✅ Store all credentials as GitHub Secrets
- ✅ Rotate tokens/keys regularly
- ✅ Use IAM roles instead of access keys (when possible)
- ❌ Never commit secrets to repository

### 2. Workflow Optimization
- ✅ Use workflow filters (paths, branches) to run only when needed
- ✅ Cache dependencies (npm, Docker layers) to speed up builds
- ✅ Run scans in parallel where possible
- ✅ Set appropriate timeouts

### 3. Deployment Safety
- ✅ Test manifests locally before merging
- ✅ Use image tags (not `:latest`) for reproducibility
- ✅ Implement GitOps with ArgoCD for cluster state management
- ✅ Use staging environment for testing before production

### 4. Monitoring & Alerts
- ✅ Monitor workflow run times
- ✅ Set up GitHub Actions notifications
- ✅ Monitor EKS cluster health
- ✅ Setup CloudWatch alarms for application errors

---

## Additional Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Workflow Syntax Reference](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [Using Secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets)
- [Marketplace Actions](https://github.com/marketplace?type=actions)

---

**Last Updated:** 2026-06-22
