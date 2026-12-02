# Jenkins CI/CD on AWS EC2 | Docker Compose | DinD | ECR | EKS

## 1. Project Overview

This project demonstrates how to deploy a self-hosted Jenkins CI/CD environment on AWS EC2 using Docker Compose and Docker-in-Docker (DinD).

The objective is to build a secure and automated CI/CD environment that integrates Jenkins with GitHub, Docker, Amazon ECR and Amazon EKS.

The environment is designed to support a monorepo containing multiple microservices, with change detection to ensure that only modified services are built and deployed.

### Project Objectives

- Deploy Jenkins on AWS EC2.
- Run Jenkins and Docker-in-Docker using Docker Compose.
- Install Docker CLI and Docker Compose inside the Jenkins image.
- Install AWS CLI v2 for AWS integration.
- Install kubectl for Kubernetes deployments.
- Use an EC2 IAM Role instead of hardcoded AWS access keys.
- Build Docker images through Jenkins pipelines.
- Push container images to Amazon ECR.
- Deploy applications to Amazon EKS.
- Implement monorepo change detection.
- Automate microservice build and deployment processes.

## 2. Architecture

```text
                         AWS CLOUD
                             |
                       EC2 INSTANCE
                             |
                      Docker Compose
                             |
                  -----------------------
                  |                     |
               Jenkins               Docker-in-Docker
               Container              Container
                  |                     |
                  |<------ TLS -------->|
                  |
             Jenkins Pipeline
                  |
            GitHub Repository
                  |
            Change Detection
                  |
            Docker Image Build
                  |
              AWS CLI v2
                  |
             EC2 IAM Role
                  |
                  v
             Amazon ECR
                  |
                  v
              Amazon EKS
                  |
          Kubernetes Workloads
                  |
             Microservices
```

### Architecture Components

| Component | Purpose |
|---|---|
| AWS EC2 | Hosts Jenkins |
| Ubuntu Server | EC2 operating system |
| Docker Engine | Container runtime |
| Docker Compose | Manages Jenkins and DinD |
| Jenkins | CI/CD automation |
| Docker-in-Docker | Provides a separate Docker daemon |
| Docker CLI | Builds and manages Docker images |
| AWS CLI v2 | Communicates with AWS services |
| kubectl | Manages Kubernetes resources |
| EC2 IAM Role | Provides temporary AWS credentials |
| Amazon ECR | Stores Docker images |
| Amazon EKS | Runs Kubernetes workloads |
| GitHub | Source code management |

## 3. AWS EC2 Instance Setup

Launch an EC2 instance with the following recommended configuration:

| Configuration | Recommendation |
|---|---|
| Operating System | Ubuntu Server 24.04 LTS |
| Instance Type | t3.medium or higher |
| vCPU | 2 or more |
| RAM | 4 GB or more |
| Storage | 30 GB or more |
| Security | EC2 Security Group |

The instance size can be increased depending on the number of builds and workloads.

### Security Group Configuration

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | Your public IP |
| Custom TCP | 8080 | Your public IP |
| Custom TCP | 50000 | Only if using inbound Jenkins agents |

Do not expose Docker's remote API port 2376 publicly.

Jenkins communicates with the DinD daemon through the internal Docker Compose network.

## 4. Connect to EC2

Connect to the EC2 instance:

```bash
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

Update the operating system:

```bash
sudo apt update && sudo apt upgrade -y
```

Install required dependencies:

```bash
sudo apt install -y ca-certificates curl gnupg unzip
```

## 5. Install Docker Engine and Docker Compose

Add Docker's official GPG key:

```bash
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Add the Docker repository:

```bash
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo ${UBUNTU_CODENAME:-$VERSION_CODENAME}) stable" \
| sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Install Docker Engine and Docker Compose:

```bash
sudo apt update

sudo apt install -y \
docker-ce \
docker-ce-cli \
containerd.io \
docker-buildx-plugin \
docker-compose-plugin
```

Enable Docker:

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Verify installation:

```bash
sudo docker --version
sudo docker compose version
```

## 6. Configure Docker DNS

Create the Docker daemon configuration:

```bash
sudo mkdir -p /etc/docker
sudo nano /etc/docker/daemon.json
```

Add:

```json
{
  "dns": [
    "1.1.1.1",
    "8.8.8.8"
  ]
}
```

Validate the configuration:

```bash
sudo python3 -m json.tool /etc/docker/daemon.json
```

Restart Docker:

```bash
sudo systemctl restart docker
```

This configuration provides DNS settings for Docker containers. Actual DNS resolution also depends on the EC2 instance's network connectivity and VPC configuration.

## 7. Configure EC2 IAM Role

### Why use an EC2 IAM Role?

Jenkins needs permissions to interact with AWS services such as ECR and EKS.

Instead of storing AWS Access Key IDs and Secret Access Keys inside Jenkins, this project uses an IAM Role attached to the EC2 instance.

The EC2 instance obtains temporary credentials through the Instance Metadata Service (IMDS).

### Create the IAM Role

1. Open the AWS IAM Console.
2. Select Roles.
3. Select Create role.
4. Choose AWS service.
5. Select EC2 as the use case.
6. Attach the required permissions.
7. Name the role `Jenkins-EC2-Role`.
8. Create the role.

### ECR Permissions

The role requires permissions for the intended ECR repositories.

Typical actions include:

```text
ecr:GetAuthorizationToken
ecr:BatchCheckLayerAvailability
ecr:InitiateLayerUpload
ecr:UploadLayerPart
ecr:CompleteLayerUpload
ecr:PutImage
ecr:BatchGetImage
ecr:GetDownloadUrlForLayer
```

Prefer a custom least-privilege policy scoped to the repositories Jenkins needs.

### EKS Permissions

For EKS integration, the role will require:

- `eks:DescribeCluster` for the intended cluster.
- Appropriate EKS cluster access.
- Kubernetes RBAC permissions for the namespaces and resources Jenkins must deploy.

IAM permissions do not automatically authorize Kubernetes deployments. EKS access entries or another configured authentication mechanism and Kubernetes RBAC must also authorize Jenkins.

### Attach the IAM Role to EC2

1. Open the EC2 Console.
2. Select your Jenkins instance.
3. Select Actions.
4. Select Security.
5. Select Modify IAM role.
6. Choose `Jenkins-EC2-Role`.
7. Save.

## 8. Configure EC2 Instance Metadata Service (IMDSv2)

Since Jenkins runs inside a Docker container, we must configure and test access to the EC2 metadata service.

In the EC2 Console:

1. Select your EC2 instance.
2. Open Actions.
3. Select Instance settings.
4. Select Modify instance metadata options.

Configure:

| Setting | Value |
|---|---|
| IMDS endpoint | Enabled |
| IMDS version | V2 only |
| Metadata response hop limit | 2 |

The hop limit of 2 allows an additional network hop for container access in this design.

**Security consideration:** Containers that can access IMDS may obtain the EC2 instance-role credentials. Only use this approach with trusted containers and restricted access. A dedicated Jenkins build agent with its own IAM role provides stronger isolation.

The Jenkins container must be able to reach the metadata endpoint and obtain an IMDSv2 token. Verify that container networking and host firewall rules allow the traffic.

## 9. Create the Jenkins Project Directory

Create the project directory:

```bash
mkdir -p ~/jenkins-docker
cd ~/jenkins-docker
```

Project structure:

```text
jenkins-docker/
│
├── Dockerfile
├── docker-compose.yaml
└── README.md
```

## 10. Create the Jenkins Dockerfile

Create the Dockerfile:

```bash
nano Dockerfile
```

Add the complete configuration below.

### Complete Dockerfile

```dockerfile
FROM jenkins/jenkins:2.580.3-lts-jdk21

USER root

# Install required dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    curl \
    gnupg \
    lsb-release \
    zip \
    unzip \
    && install -m 0755 -d /etc/apt/keyrings \
    && rm -rf /var/lib/apt/lists/*

# Add Docker official GPG key
RUN curl -fsSL https://download.docker.com/linux/debian/gpg \
    -o /etc/apt/keyrings/docker.asc \
    && chmod a+r /etc/apt/keyrings/docker.asc

# Add Docker repository
RUN echo \
    "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo ${VERSION_CODENAME}) stable" \
    > /etc/apt/sources.list.d/docker.list

# Install Docker CLI and Docker Compose plugin
RUN apt-get update && apt-get install -y --no-install-recommends \
    docker-ce-cli \
    docker-compose-plugin \
    && rm -rf /var/lib/apt/lists/*

# Install AWS CLI v2
RUN ARCH=$(dpkg --print-architecture) \
    && case "$ARCH" in \
       amd64) AWS_ARCH=x86_64 ;; \
       arm64) AWS_ARCH=aarch64 ;; \
       *) echo "Unsupported architecture: $ARCH" && exit 1 ;; \
       esac \
    && curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-${AWS_ARCH}.zip" \
       -o awscliv2.zip \
    && unzip awscliv2.zip \
    && ./aws/install \
    && rm -rf aws awscliv2.zip

# Install kubectl
# Set this version to one compatible with your EKS cluster.
ARG KUBECTL_VERSION=v1.35.0

RUN ARCH=$(dpkg --print-architecture) \
    && case "$ARCH" in \
       amd64) KUBECTL_ARCH=amd64 ;; \
       arm64) KUBECTL_ARCH=arm64 ;; \
       *) echo "Unsupported architecture: $ARCH" && exit 1 ;; \
       esac \
    && curl -fsSL \
       "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${KUBECTL_ARCH}/kubectl" \
       -o /usr/local/bin/kubectl \
    && chmod +x /usr/local/bin/kubectl

# Return to Jenkins user
USER jenkins

# Install Jenkins plugins
RUN jenkins-plugin-cli --plugins \
    blueocean \
    docker-workflow
```

### Tools installed in the Jenkins image

| Tool | Purpose |
|---|---|
| Docker CLI | Build and manage Docker images |
| Docker Compose plugin | Run Docker Compose commands |
| AWS CLI v2 | Communicate with AWS |
| kubectl | Deploy and manage Kubernetes workloads |
| unzip | Extract AWS CLI installation package |
| zip | Archive support |
| Blue Ocean | Jenkins pipeline visualization |
| Docker Pipeline | Docker integration with Jenkins pipelines |

**Important:** The Jenkins base image uses Debian, so the Docker repository inside this image uses Docker's Debian package repository. The EC2 host itself uses Ubuntu's Docker repository.

The AWS CLI installation dynamically handles both x86_64 and ARM64 architectures.

The kubectl version is configurable through the `KUBECTL_VERSION` build argument. Select a version supported by your EKS cluster.

## 11. Create Docker Compose Configuration

Create the Compose file:

```bash
nano docker-compose.yaml
```

Add:

### Complete docker-compose.yaml

```yaml
networks:
  custom:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 192.168.61.0/24

volumes:
  jenkins-docker-certs:
  jenkins-data:

services:

  jenkins:
    image: myjenkins/jenkins-docker:2.580.3
    build:
      context: ./
      dockerfile: Dockerfile

    ports:
      - "8080:8080"
      - "50000:50000"

    environment:
      - DOCKER_HOST=tcp://docker:2376
      - DOCKER_CERT_PATH=/certs/client
      - DOCKER_TLS_VERIFY=1

    networks:
      custom:
        ipv4_address: 192.168.61.15

    hostname: jenkins
    restart: on-failure

    volumes:
      - jenkins-data:/var/jenkins_home
      - jenkins-docker-certs:/certs/client:ro

    depends_on:
      - docker

  docker:
    image: docker:dind

    environment:
      - DOCKER_TLS_CERTDIR=/certs

    networks:
      custom:
        ipv4_address: 192.168.61.16
        aliases:
          - docker

    privileged: true
    hostname: docker
    restart: always

    volumes:
      - jenkins-docker-certs:/certs/client
```

### Understanding the Configuration

**Jenkins container**

- Hosts the Jenkins application.
- Contains Docker CLI.
- Contains Docker Compose.
- Contains AWS CLI v2.
- Contains kubectl.
- Executes Jenkins pipelines.
- Communicates with DinD through TLS.

**Docker-in-Docker container**

- Runs the Docker daemon.
- Builds and manages Docker images.
- Provides a separate Docker daemon for Jenkins.

### TLS Configuration

```yaml
DOCKER_HOST=tcp://docker:2376
DOCKER_CERT_PATH=/certs/client
DOCKER_TLS_VERIFY=1
```

These environment variables configure Jenkins to communicate securely with the DinD daemon over the internal Compose network.

The Docker daemon is not exposed through a public EC2 port.

## 12. Build and Start Jenkins

Build the custom Jenkins image:

```bash
sudo docker compose build
```

Start the services:

```bash
sudo docker compose up -d
```

Check container status:

```bash
sudo docker compose ps
```

View Jenkins logs:

```bash
sudo docker compose logs -f jenkins
```

Retrieve the initial administrator password:

```bash
sudo docker compose exec jenkins \
cat /var/jenkins_home/secrets/initialAdminPassword
```

Access Jenkins:

```text
http://YOUR_EC2_PUBLIC_IP:8080
```

Complete the initial Jenkins configuration.

## 13. Verify Installed Tools

Enter the Jenkins container:

```bash
sudo docker compose exec jenkins bash
```

Verify Docker CLI:

```bash
docker --version
```

Verify Docker Compose:

```bash
docker compose version
```

Verify AWS CLI:

```bash
aws --version
```

Verify kubectl:

```bash
kubectl version --client
```

Check the DinD connection:

```bash
docker info
```

The Docker client should connect to the DinD daemon through `tcp://docker:2376`.

## 14. Test AWS IAM Role Access from Jenkins

After attaching the EC2 IAM Role and configuring IMDSv2 access, test AWS authentication from inside the Jenkins container.

Run:

```bash
aws sts get-caller-identity
```

Expected output:

```json
{
    "UserId": "EXAMPLE",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/Jenkins-EC2-Role/i-xxxxxxxx"
}
```

The example values are placeholders.

A successful response confirms that AWS CLI can obtain credentials and identify the assumed role.

If the command fails, check:

- IAM Role attachment.
- IMDSv2 configuration.
- Metadata endpoint connectivity from the Jenkins container.
- Metadata hop limit.
- Container network and firewall rules.

Do not use hardcoded AWS access keys as a workaround.

## 15. Authenticate Jenkins with Amazon ECR

Create an ECR repository for the microservice before pushing images.

Example:

```bash
aws ecr get-login-password \
--region eu-west-1 | \
docker login \
--username AWS \
--password-stdin \
123456789012.dkr.ecr.eu-west-1.amazonaws.com
```

Replace the region and account ID with your actual AWS details.

The AWS CLI obtains the ECR authorization token using the EC2 IAM Role.

The Docker CLI communicates with the DinD daemon to perform the image operations.

## 16. Example Jenkins Pipeline for ECR

The following example demonstrates AWS identity verification, ECR authentication, Docker image building and image pushing.

```groovy
pipeline {
    agent any

    environment {
        AWS_REGION = 'eu-west-1'
        AWS_ACCOUNT_ID = '123456789012'
        ECR_REPOSITORY = 'auth-service'
        IMAGE_TAG = "${BUILD_NUMBER}"
        ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
    }

    stages {

        stage('Verify AWS Identity') {
            steps {
                sh 'aws sts get-caller-identity'
            }
        }

        stage('Authenticate with ECR') {
            steps {
                sh '''
                    aws ecr get-login-password \
                    --region "$AWS_REGION" | \
                    docker login \
                    --username AWS \
                    --password-stdin "$ECR_REGISTRY"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t "$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG" .
                '''
            }
        }

        stage('Push Image to ECR') {
            steps {
                sh '''
                    docker push \
                    "$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG"
                '''
            }
        }
    }
}
```

This example assumes that:

- The ECR repository already exists.
- The EC2 IAM Role has the necessary ECR permissions.
- Docker CLI can communicate with DinD.
- The Jenkins workspace contains a valid Dockerfile.

The example uses the Jenkins build number as the image tag.

## 17. Configure kubectl and EKS Access

The Jenkins image already contains kubectl.

The pipeline will use AWS CLI to retrieve EKS cluster configuration.

Example:

```bash
aws eks update-kubeconfig \
--region eu-west-1 \
--name YOUR_EKS_CLUSTER
```

Verify cluster access:

```bash
kubectl get nodes
```

The IAM Role must be granted EKS cluster access, and Kubernetes RBAC must authorize the required operations.

For production, use namespace-scoped permissions wherever possible rather than unrestricted cluster-admin access.

## 18. Planned Monorepo CI/CD Architecture

The project will support nine microservices:

1. Admin
2. Web
3. Auth
4. Billing
5. Transaction
6. Payment
7. Notification
8. User
9. Wallet

### Intended Pipeline Workflow

```text
Developer
    |
    v
GitHub Monorepo
    |
    v
GitHub Webhook
    |
    v
Jenkins Pipeline
    |
    v
Change Detection
    |
    v
Identify Modified Service
    |
    v
Build Only Changed Service
    |
    v
Authenticate with ECR
    |
    v
Push Docker Image
    |
    v
Connect to EKS
    |
    v
Deploy Updated Service
```

### Change Detection

The Jenkins pipeline will inspect Git changes and identify modified service directories.

For example:

```text
backend/
    auth/
    billing/
    payment/
    transaction/
    notification/
    user/
    wallet/

frontend/
    admin/
    web/
```

If changes are made to the Auth service, Jenkins should:

1. Detect changes in the Auth directory.
2. Build the Auth Docker image.
3. Tag the image.
4. Push the image to ECR.
5. Update the Auth deployment in EKS.

Unchanged services should not be rebuilt or deployed.

Change detection will depend on Git changelog availability and correct handling of the previous successful build or commit SHA.

## 19. Useful Docker Compose Commands

Check containers:

```bash
sudo docker compose ps
```

View logs:

```bash
sudo docker compose logs -f
```

Stop services:

```bash
sudo docker compose down
```

Start services:

```bash
sudo docker compose up -d
```

Rebuild Jenkins:

```bash
sudo docker compose build --no-cache jenkins
```

Restart Jenkins:

```bash
sudo docker compose restart jenkins
```

Check Docker images:

```bash
sudo docker images
```

## 20. Security Considerations

- Use EC2 IAM Roles instead of long-lived AWS access keys.
- Require IMDSv2.
- Restrict access to EC2 metadata credentials.
- Restrict SSH and Jenkins access to trusted IP addresses.
- Never expose the Docker daemon publicly.
- Use TLS for Jenkins-to-DinD communication.
- Keep Jenkins and plugins updated.
- Protect Jenkins credentials and persistent data.
- Apply least-privilege IAM permissions.
- Configure EKS access and Kubernetes RBAC separately.
- Treat privileged DinD as a significant security risk.
- Consider dedicated, isolated Jenkins build agents for production.
- Back up Jenkins persistent data.
- Pin tool and plugin versions where reproducibility is required.

## 21. Project Goals

The goal of this project is to implement a practical AWS-based CI/CD environment using Jenkins, Docker, Amazon ECR and Amazon EKS.

The project demonstrates:

- Jenkins deployment on AWS EC2.
- Docker Compose-based container orchestration.
- Docker-in-Docker integration.
- Docker CLI and Compose installation.
- AWS CLI v2 integration.
- kubectl installation.
- EC2 IAM Role authentication.
- Secure ECR image management.
- GitHub monorepo change detection.
- Automated microservice builds.
- Kubernetes application deployment using EKS.

**Project status:** The infrastructure and CI/CD environment are being implemented progressively. ECR publishing, monorepo automation and EKS deployment are subsequent implementation stages.
