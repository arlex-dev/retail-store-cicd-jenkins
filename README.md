# Retail Store — CI/CD Pipeline with Jenkins on AWS EC2

## Overview
This project demonstrates a full CI/CD pipeline deployment of a
microservices-based retail store application using Jenkins on AWS EC2.
The pipeline automatically builds Docker images from source code and
deploys all 11 services using Docker Compose every time code is pushed.

## Live Demo
- **AWS EC2:** http://100.59.204.90:8888
- **RabbitMQ UI:** http://100.59.204.90:15672

## CI/CD Flow
Developer pushes code to GitHub → Jenkins detects the change → Jenkins builds 6 Docker images from source → Jenkins deploys 11 containers with Docker Compose → App is live on AWS EC2

## Tech Stack

| Category | Technology |
|---|---|
| CI/CD | Jenkins 2.555 |
| Cloud | AWS EC2 Ubuntu 22.04 |
| Containerization | Docker and Docker Compose |
| Frontend | Java 17 / Spring Boot |
| Catalog API | Go |
| Cart API | Java 17 / Spring Boot |
| Orders API | Java 17 / Spring Boot |
| Checkout API | Node.js / NestJS |
| Static Assets | Nginx |
| Databases | MariaDB, DynamoDB Local |
| Messaging | RabbitMQ |
| Cache | Redis |

## Services Deployed

| Service | Type | Image |
|---|---|---|
| ui | Built from source | retail-store-ui:local |
| catalog | Built from source | retail-store-catalog:local |
| carts | Built from source | retail-store-carts:local |
| orders | Built from source | retail-store-orders:local |
| checkout | Built from source | retail-store-checkout:local |
| assets | Built from source | retail-store-assets:local |
| catalog-db | Public image | mariadb:10.9 |
| orders-db | Public image | mariadb:10.9 |
| carts-db | Public image | amazon/dynamodb-local:1.20.0 |
| checkout-redis | Public image | redis:6-alpine |
| rabbitmq | Public image | rabbitmq:3-management |

## Jenkins Pipeline Stages

| Stage | Description |
|---|---|
| Checkout SCM | Pulls latest code from GitHub |
| Checkout | Switches to feature branch |
| Create .env | Creates environment variables file |
| Build Images | Builds 6 Docker images from source |
| Deploy | Runs docker compose down then up |
| Verify | Checks all containers are running |
| Post Actions | Confirms successful deployment |

## Screenshots

### Jenkins Pipeline — All Stages Green
![Jenkins Pipeline](Screenshots/jenkins-pipeline-success.png)

### App Running on AWS EC2
![AWS Homepage](Screenshots/homepage.png)

### Catalog Page
![Catalog](Screenshots/catalog.png)

### Docker Compose PS — All 11 Containers Running
![Docker PS](Screenshots/docker_ps.png)

### RabbitMQ Management UI
![RabbitMQ](Screenshots/RabbitMQ%20.png)

## Infrastructure Setup

### AWS EC2
- Instance type: t2.medium
- OS: Ubuntu 22.04 LTS
- Storage: 30GB EBS
- Security groups: ports 22, 8080, 8888, 15672

### Jenkins Setup
- Jenkins 2.555.3
- Plugins: Git, GitHub Integration, Docker Pipeline
- Jenkins user added to docker group
- Pipeline defined as code via Jenkinsfile

## How to Run Locally

1 - Clone the repo:
    git clone https://github.com/arlex-dev/retail-store-cicd-jenkins.git
    cd retail-store-cicd-jenkins

2 - Create environment file:
    echo "MYSQL_PASSWORD=your-password" > .env

3 - Build and start:
    docker compose build
    docker compose up -d

4 - Access the app:
    http://localhost:8888

## How to Stop
    docker compose down

## Key Learnings
- Setting up Jenkins on AWS EC2 from scratch
- Writing a Jenkinsfile with multiple pipeline stages
- Fixing Docker socket permission issues for Jenkins
- Managing disk space on EC2 for Docker image builds
- Deploying a real multi-service application automatically
- Debugging container startup issues with health checks

## Author
**Arlex** — Cloud and DevOps Engineer
- GitHub: https://github.com/arlex-dev
- Stack: AWS | Docker | Jenkins | Terraform | Kubernetes
