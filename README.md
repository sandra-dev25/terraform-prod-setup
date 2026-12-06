# AWS Infrastructure Automation & Container CI/CD

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonwebservices)
![Terraform](https://img.shields.io/badge/Terraform-IaC-844FBA?logo=terraform)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?logo=docker)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI-2088FF?logo=githubactions)
![Linux](https://img.shields.io/badge/Linux-Administration-FCC624?logo=linux)

## Project Overview

A hands-on AWS DevOps project demonstrating modular
infrastructure provisioning, network segmentation,
load balancing, automated scaling, infrastructure
monitoring and container image delivery.

The project uses Terraform to provision AWS infrastructure
and GitHub Actions to automate Docker image builds
and publishing to Amazon ECR.

## Architecture

```mermaid
flowchart TD
    User[Internet Users] --> ALB

    subgraph AWS["AWS Cloud"]
        subgraph VPC["VPC - 10.0.0.0/16"]
            subgraph Public["Public Subnets"]
                ALB[Application Load Balancer]
                NAT[NAT Gateway]
            end

            subgraph Private["Private Subnets"]
                ASG[EC2 Auto Scaling Group]
                EC1[EC2 Instance]
                EC2[EC2 Instance]
                ASG --> EC1
                ASG --> EC2
            end

            ALB --> ASG
            EC1 -. Outbound Traffic .-> NAT
            EC2 -. Outbound Traffic .-> NAT
        end

        CW[CloudWatch CPU Alarms] --> ASG
        ECR[Amazon ECR]
        SSM[AWS Systems Manager]
        SSM -. Management .-> EC1
        SSM -. Management .-> EC2
    end

    GitHub[GitHub Repository] --> CI[GitHub Actions]
    CI --> Docker[Docker Build and Tag]
    Docker --> ECR
    ECR -. Planned Container Deployment .-> ASG
```

## Key Features

- Modular AWS infrastructure provisioning using Terraform.
- VPC with public and private subnet segmentation.
- NAT Gateway for private subnet outbound connectivity.
- Application Load Balancer and target group integration.
- EC2 Auto Scaling using reusable launch templates.
- CloudWatch CPU-based scaling policies.
- IAM instance profiles with Systems Manager permissions.
- Automated Docker image builds and ECR publishing.
- Git commit SHA-based image versioning.
- Non-root Nginx container with HTTP health checks.
- Responsive infrastructure showcase application.

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud | AWS |
| Infrastructure as Code | Terraform |
| Networking | VPC, Subnets, NAT Gateway, Security Groups |
| Compute | EC2, Auto Scaling, Launch Templates |
| Load Balancing | Application Load Balancer |
| Monitoring | Amazon CloudWatch |
| Containerization | Docker, Nginx |
| Container Registry | Amazon ECR |
| CI Automation | GitHub Actions |
| Security | IAM, Systems Manager, GitHub Secrets |
| Operating System | Linux |
| Version Control | Git, GitHub |

## Repository Structure

```text
terraform-prod-setup/
├── .github/
│   └── workflows/
│       └── docker-build-push.yml
├── app/
│   ├── Dockerfile
│   └── index.html
├── environments/
│   └── dev/
├── global/
│   └── s3-backend/
├── modules/
│   ├── alb/
│   ├── asg/
│   ├── ecr/
│   ├── security-group/
│   └── vpc/
├── .gitignore
└── README.md
```

## Infrastructure Configuration

| Resource | Configuration |
|---|---|
| VPC CIDR | 10.0.0.0/16 |
| Public Subnets | 2 |
| Private Subnets | 2 |
| EC2 Instance Type | t2.micro |
| Minimum Capacity | 1 |
| Desired Capacity | 2 |
| Maximum Capacity | 3 |
| Scale-out Threshold | CPU > 70% |
| Scale-in Threshold | CPU < 30% |
| Alarm Evaluation | Two 60-second periods |

Scaling behavior depends on metric availability,
configured capacity limits and scaling cooldowns.

## Container Image Pipeline

```mermaid
flowchart LR
    A[Git Push] --> B[GitHub Actions]
    B --> C[AWS Authentication]
    C --> D[Docker Build]
    D --> E[Image Tagging]
    E --> F[Amazon ECR]
```

The workflow is triggered by changes to application
files or the workflow configuration on the main branch.

Images are published using:

- Git commit SHA-based tags.
- Latest tag.

AWS credentials are referenced through GitHub Secrets
rather than hardcoded in the workflow.

## Application

CloudInfra is a responsive infrastructure showcase
application built using HTML, CSS and Nginx.

It presents the infrastructure architecture,
Terraform modules, Auto Scaling configuration
and container delivery workflow.

Displayed infrastructure values represent configuration
details rather than live monitoring metrics.

### Run Locally

```bash
git clone https://github.com/sandra-dev25/terraform-prod-setup.git

cd terraform-prod-setup

docker build -t cloudinfra:v1 ./app

docker run -d --name cloudinfra \
  -p 8080:8080 cloudinfra:v1
```

Open:

http://localhost:8080

### Verify Container Health

```bash
docker ps

curl -I http://localhost:8080

docker exec cloudinfra id

docker inspect --format='{{.State.Health.Status}}' cloudinfra
```

### Clean Up

```bash
docker rm -f cloudinfra
```

## Engineering Decisions

- Reusable Terraform modules separate infrastructure
  components from environment-specific configurations.
- Private subnets provide network isolation for
  application instances.
- CPU-based scaling policies adjust compute capacity
  according to configured utilization thresholds.
- Commit-based image tags improve build traceability.
- Non-root container execution reduces container
  privilege requirements.
- Selective file copying avoids including unnecessary
  files in the application image.

## Current Implementation Status

The Terraform infrastructure currently uses an
Apache bootstrap script to serve an instance health page.

The container image build and ECR publishing workflow
is implemented separately.

Automated deployment of ECR container images to EC2
is a planned enhancement.

This is a learning and portfolio project, not a
production-certified deployment.

## Future Enhancements

- GitHub OIDC authentication with short-lived credentials.
- Trivy container vulnerability scanning.
- Automated application testing and Docker build caching.
- ECR-to-EC2 deployment integration.
- Controlled deployment using ASG instance refresh.
- Immutable container image deployment.
- IMDSv2 enforcement and EBS encryption.
- Restricted SSH access and SSM-based administration.
- Application-aware load balancer health checks.
- Improved CloudWatch metric collection and scaling.
- Migration to Amazon Linux 2023.

## Cost and Security Considerations

Deploying this infrastructure may incur AWS charges
for EC2, NAT Gateway, ALB, ECR and other resources.

Review IAM permissions, security group rules,
Terraform state configuration and AWS credentials
before deploying.

Destroy unused infrastructure after testing.

## Author

**Sandra Sauji**

Cloud & DevOps Engineer

AWS | Terraform | Docker | Kubernetes | CI/CD | GitOps

[GitHub Portfolio](https://github.com/sandra-dev25)

[LinkedIn](https://www.linkedin.com/in/sandrasauji)
