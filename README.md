# 🚀 End-to-End DevSecOps Kubernetes Project 🌐

## Directories 📂

1. **EKS-TF:** Terraform scripts for deploying EKS clusters on AWS.
2. **.github/workflows:** GitHub Actions workflows for CI/CD pipeline automation.
3. **Manifest-file:** Kubernetes manifest files for Tetris application deployment.
4. **Tetris-V1:** Initial version of the Tetris game application.
5. **Tetris-V2:** Enhanced version of the Tetris game application.

## Getting Started 🚀

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/PavanMeesi/End-to-End-Kubernetes-DevSecOps-Project.git
   ```
2. **Explore the Project Structure:**
   Navigate into each directory to find detailed configurations, workflows, and documentation.

## Architecture 🏗️

```
GitHub Repository (Push Code)
         ↓
GitHub Actions Workflows Triggered
         ↓
┌────────┴────────────────────────┐
│                                 │
▼                                 ▼
EKS Terraform Deployment    Tetris App Build & Deploy
(Infrastructure as Code)    (SonarQube, OWASP, Trivy scans)
         │                               │
         └───────────────┬───────────────┘
                        ▼
                   AWS EKS Cluster
                   (Kubernetes)
                        │
                        ▼
                  ArgoCD GitOps
                  (Sync Desired State)
                        │
                        ▼
                Tetris V1 & V2
              (Running on EKS)
```

## Tools Explored 🛠️
1. **GitHub Actions:** Automated CI/CD pipelines and workflows
2. **ArgoCD:** Continuous deployment to Kubernetes
3. **Kubernetes:** Orchestration for containerized applications
4. **Trivy:** Container vulnerability scanner
5. **OWASP Dependency-Check:** Ensuring secure dependencies
6. **Docker:** Containerized application deployment
7. **SonarQube:** Code quality and SAST analysis
8. **Terraform:** Infrastructure as Code for AWS EKS

## Quick Start 🏃

### Prerequisites
- AWS account with appropriate IAM permissions
- GitHub account with repository access
- Docker Hub account (optional, for pushing images)
- kubectl installed locally

### Setup Instructions

1. **Configure GitHub Secrets:** See [GITHUB-ACTIONS.md](GITHUB-ACTIONS.md) for detailed setup
2. **Update Terraform Variables:** Edit `EKS-TF/variables.tfvars`
3. **Deploy EKS Infrastructure:**
   - Go to Actions tab
   - Run `EKS Terraform` workflow with `action: apply`
4. **Trigger Application Deployment:**
   - Push changes to Tetris-V1 or Tetris-V2 folders
   - GitHub Actions automatically builds, scans, and deploys

For detailed CI/CD pipeline setup, see the [GITHUB-ACTIONS.md](GITHUB-ACTIONS.md) guide.

## Acknowledgments 🙌
   Special thanks to the open-source community and the contributors who make learning and collaboration an incredible journey.

## License 📄
   This project is licensed under the Apache-2.0 license see the [LICENSE](http://www.apache.org/licenses/) file for details.