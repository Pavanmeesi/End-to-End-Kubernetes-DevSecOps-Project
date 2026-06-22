# GitHub Actions Setup Checklist ✅

A step-by-step checklist to configure this DevSecOps project with GitHub Actions CI/CD.

---

## Phase 1: AWS Configuration ☁️

- [ ] **Create AWS IAM User** for GitHub Actions
  - [ ] Attach policy: `AmazonEKSFullAccess`
  - [ ] Attach policy: `AmazonEC2FullAccess`
  - [ ] Attach policy: `AmazonVPCFullAccess`
  - [ ] Attach policy: `IAMFullAccess`
  - [ ] Generate Access Key ID and Secret Access Key
  - **Note:** Save these securely - you'll need them for GitHub Secrets

- [ ] **Create AWS ECR Repository** (optional, if using AWS ECR instead of Docker Hub)
  - [ ] Create: `tetris-v1`
  - [ ] Create: `tetris-v2`
  - [ ] Copy repository URIs

---

## Phase 2: Docker Hub Setup 🐳

- [ ] **Create/Verify Docker Hub Account**
  - [ ] Login to [Docker Hub](https://hub.docker.com)
  - [ ] Note your username

- [ ] **Generate Docker Hub Access Token**
  - [ ] Go to Account Settings → Security
  - [ ] Create a new access token (e.g., "github-actions")
  - [ ] Copy token (you won't see it again)

---

## Phase 3: SonarQube Setup (Optional) 🔍

- [ ] **Setup SonarQube Instance** (if not already running)
  - [ ] Running on: `https://your-sonarqube-url`
  - [ ] Admin credentials configured
  - [ ] Network accessible from GitHub

- [ ] **Create SonarQube Projects**
  - [ ] Create project: `tetris-v1`
  - [ ] Create project: `tetris-v2`

- [ ] **Generate SonarQube Tokens**
  - [ ] Login to SonarQube
  - [ ] Go to User Profile → Security → Tokens
  - [ ] Generate token (e.g., "github-actions")
  - [ ] Copy token

---

## Phase 4: GitHub Repository Configuration 🐙

### 4.1 Repository Access

- [ ] **Clone Repository Locally**
  ```bash
  git clone https://github.com/your-username/End-to-End-Kubernetes-DevSecOps-Tetris-Project.git
  cd End-to-End-Kubernetes-DevSecOps-Tetris-Project
  ```

- [ ] **Enable GitHub Actions**
  - [ ] Go to Repository → Settings → Actions
  - [ ] Ensure "Actions permissions" is set to "Allow all actions"

### 4.2 GitHub Secrets Configuration

Navigate to: **Settings → Secrets and variables → Actions → New repository secret**

#### Add AWS Credentials
- [ ] Secret: `AWS_ACCESS_KEY_ID`
  - Value: `<your-aws-access-key-id>`

- [ ] Secret: `AWS_SECRET_ACCESS_KEY`
  - Value: `<your-aws-secret-access-key>`

- [ ] Secret: `AWS_REGION`
  - Value: `us-east-1` (or your preferred region)

#### Add Docker Hub Credentials
- [ ] Secret: `DOCKERHUB_USERNAME`
  - Value: `<your-dockerhub-username>`

- [ ] Secret: `DOCKERHUB_TOKEN`
  - Value: `<your-dockerhub-access-token>`

#### Add SonarQube Credentials (if using)
- [ ] Secret: `SONAR_HOST_URL`
  - Value: `https://your-sonarqube-url`

- [ ] Secret: `SONAR_TOKEN`
  - Value: `<your-sonarqube-token>`

#### Add Kubernetes Credentials (for EKS deployment)
- [ ] Secret: `KUBECONFIG`
  - Value: Base64-encoded kubeconfig file
  ```bash
  cat ~/.kube/config | base64 | tr -d '\n'
  ```

---

## Phase 5: Terraform Configuration 🏗️

- [ ] **Update Variables File**
  - [ ] Edit: `EKS-TF/variables.tfvars`
  
  ```hcl
  vpc-name            = "your-vpc-name"
  igw-name            = "your-igw-name"
  subnet-name         = "your-subnet-name"
  security-group-name = "your-sg-name"
  cluster-name        = "tetris-eks-cluster"
  ```

- [ ] **Review Terraform Files**
  - [ ] Check: `EKS-TF/provider.tf` (AWS region, account)
  - [ ] Check: `EKS-TF/variables.tf` (variable definitions)
  - [ ] Check: `EKS-TF/backend.tf` (remote state configuration - update if needed)

- [ ] **Test Terraform Locally** (optional)
  ```bash
  cd EKS-TF
  terraform init
  terraform validate
  terraform plan -var-file=variables.tfvars
  ```

---

## Phase 6: GitHub Actions Workflow Configuration 🔄

### 6.1 Update Workflow Files

- [ ] **Update EKS Terraform Workflow**
  - [ ] File: `.github/workflows/eks-terraform.yml`
  - [ ] Verify AWS credentials are correctly referenced
  - [ ] Verify Terraform working directory is `EKS-TF`

- [ ] **Update Tetris-V1 Workflow**
  - [ ] File: `.github/workflows/tetris-v1.yml`
  - [ ] Update `IMAGE_NAME` to use your Docker Hub username:
    ```yaml
    env:
      IMAGE_NAME: your-dockerhub-username/tetrisv1
    ```
  - [ ] Verify Node.js version (currently 16, recommend 20+)
  - [ ] Verify SonarQube project key matches `tetris-v1`

- [ ] **Update Tetris-V2 Workflow**
  - [ ] File: `.github/workflows/tetris-v2.yml`
  - [ ] Update `IMAGE_NAME` to use your Docker Hub username:
    ```yaml
    env:
      IMAGE_NAME: your-dockerhub-username/tetrisv2
    ```
  - [ ] Verify Node.js version (currently 16, recommend 20+)
  - [ ] Verify SonarQube project key matches `tetris-v2`

### 6.2 SonarQube Configuration (if using)

- [ ] **Create `Tetris-V1/sonar-project.properties`**
  ```properties
  sonar.projectKey=tetris-v1
  sonar.projectName=Tetris V1
  sonar.sources=src
  sonar.exclusions=node_modules/**,*.test.js
  ```

- [ ] **Create `Tetris-V2/sonar-project.properties`**
  ```properties
  sonar.projectKey=tetris-v2
  sonar.projectName=Tetris V2
  sonar.sources=src
  sonar.exclusions=node_modules/**,*.test.js
  ```

---

## Phase 7: Kubernetes Manifests ☸️

- [ ] **Review Manifest Files**
  - [ ] Check: `Manifest-file/deployment-service.yml`
  - [ ] Check: `Manifest-file/deployment-service-v2.yml`
  - [ ] Check: `Manifest-file/ingress.yaml`

- [ ] **Update Image References**
  - [ ] If using Docker Hub: images should match workflow `IMAGE_NAME`
  - [ ] If using AWS ECR: update image URIs to ECR repository URIs
  - [ ] Use specific tags (not `:latest`) for reproducibility

- [ ] **Configure Ingress** (if needed)
  - [ ] Update domain names
  - [ ] Update SSL certificate ARN (if using HTTPS)
  - [ ] Configure ingress controller (ALB, NGINX, etc.)

---

## Phase 8: Testing 🧪

### 8.1 Workflow Validation

- [ ] **Check Workflow Syntax**
  - [ ] Go to: Actions tab
  - [ ] Look for any workflow validation errors
  - [ ] All workflow files should show as valid

### 8.2 Manual Testing

- [ ] **Test EKS Terraform Workflow**
  - [ ] Go to: Actions → EKS Terraform
  - [ ] Click: Run workflow
  - [ ] Select: `action: plan`
  - [ ] Verify: Terraform plan completes successfully
  - [ ] Review: Proposed infrastructure changes

- [ ] **Test Tetris-V1 Workflow** (manual trigger)
  - [ ] Go to: Actions → Tetris V1 CI/CD
  - [ ] Click: Run workflow
  - [ ] Verify: All steps complete successfully
  - [ ] Check: Docker Hub shows new image pushed

- [ ] **Test Tetris-V2 Workflow** (manual trigger)
  - [ ] Go to: Actions → Tetris V2 CI/CD
  - [ ] Click: Run workflow
  - [ ] Verify: All steps complete successfully
  - [ ] Check: Docker Hub shows new image pushed

### 8.3 Verify Artifacts

- [ ] **Check Generated Reports**
  - [ ] Download OWASP Dependency-Check report
  - [ ] Download Trivy filesystem scan report
  - [ ] Download Trivy image scan report
  - [ ] Review for vulnerabilities

---

## Phase 9: Deployment 🚀

### 9.1 Deploy Infrastructure

- [ ] **Run EKS Terraform Apply**
  - [ ] Go to: Actions → EKS Terraform
  - [ ] Click: Run workflow
  - [ ] Select: `action: apply`
  - [ ] Monitor: Workflow execution
  - [ ] Verify: EKS cluster created in AWS console

### 9.2 Deploy Applications

- [ ] **Configure kubectl**
  ```bash
  aws eks update-kubeconfig --name tetris-eks-cluster --region us-east-1
  kubectl get nodes
  ```

- [ ] **Push Code to Trigger Workflows**
  - [ ] Make change to `Tetris-V1/` → push to master
  - [ ] Monitor: Actions tab for workflow execution
  - [ ] Verify: Pod deployed to EKS cluster
  ```bash
  kubectl get deployments -w
  kubectl get pods -o wide
  ```

- [ ] **Repeat for Tetris-V2**
  - [ ] Make change to `Tetris-V2/` → push to master
  - [ ] Monitor: Workflow execution
  - [ ] Verify: Pod deployed

### 9.3 Verify Deployments

- [ ] **Check Pods Running**
  ```bash
  kubectl get pods
  kubectl logs <pod-name>
  ```

- [ ] **Check Services**
  ```bash
  kubectl get svc
  ```

- [ ] **Test Application**
  ```bash
  kubectl port-forward svc/tetris-service 3000:80
  # Open http://localhost:3000 in browser
  ```

---

## Phase 10: Monitoring & Maintenance 📊

- [ ] **Enable CloudWatch Logging**
  - [ ] Go to: AWS Console → EKS → Cluster → Logging
  - [ ] Enable container logs

- [ ] **Setup GitHub Actions Notifications**
  - [ ] Go to: GitHub Settings → Notifications
  - [ ] Configure workflow failure alerts

- [ ] **Rotate Secrets Regularly**
  - [ ] Every 90 days: Rotate AWS access keys
  - [ ] Every 90 days: Rotate Docker Hub token
  - [ ] Every 90 days: Rotate SonarQube token

- [ ] **Monitor Workflow Times**
  - [ ] Review Actions tab for trends
  - [ ] Optimize slow steps

- [ ] **Archive Old Artifacts**
  - [ ] Set artifact retention policies
  - [ ] Delete old scan reports

---

## Troubleshooting 🔧

### Common Issues

**Issue: Workflow fails at "Login to Docker Hub"**
- [ ] Verify `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` secrets are set
- [ ] Verify Docker Hub token hasn't expired
- [ ] Check credentials don't have special characters

**Issue: Terraform apply fails with "AccessDenied"**
- [ ] Verify AWS IAM user has required permissions
- [ ] Check `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` are correct
- [ ] Verify AWS region is set correctly

**Issue: SonarQube scan times out**
- [ ] Verify SonarQube server is running and accessible
- [ ] Increase timeout in workflow
- [ ] Check `SONAR_HOST_URL` is correct

**Issue: Pods not deploying to EKS**
- [ ] Verify kubeconfig is correctly base64 encoded
- [ ] Check pod logs: `kubectl logs <pod-name>`
- [ ] Verify image exists in registry: `docker pull <image>`

---

## Summary ✨

You have successfully configured:
- ✅ GitHub Actions CI/CD pipelines
- ✅ Infrastructure as Code with Terraform
- ✅ Container security scanning (Trivy)
- ✅ Code quality analysis (SonarQube)
- ✅ Dependency vulnerability scanning (OWASP)
- ✅ Kubernetes deployment automation
- ✅ AWS EKS cluster deployment

Your DevSecOps pipeline is now ready for production use! 🎉

---

**For detailed information, see:** [GITHUB-ACTIONS.md](GITHUB-ACTIONS.md)
