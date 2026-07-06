# Payroll Service Exercise

## Overview
This repository contains a sample Payroll Service application along with Docker, Kubernetes, GitHub Actions, and Terraform configuration.

## Project Structure

```text
.
├── src/
├── k8s/
├── terraform/
├── .github/workflows/
├── Dockerfile
├── package.json
├── REVIEW.md
├── APPROACH.md
└── README.md
```

## Prerequisites

- Node.js 18+
- npm
- Docker
- Kubernetes (Minikube/EKS/AKS)
- Terraform 1.x
- AWS CLI (for Terraform deployment)

## Install Dependencies

```bash
npm ci
```

## Run the Application

```bash
npm start
```

Application:
- http://localhost:3000
- Health endpoint: http://localhost:3000/health

## Run Tests

```bash
npm test
```

## Build Docker Image

```bash
docker build -t payroll-service .
```

## Run Docker Container

```bash
docker run -p 3000:3000 payroll-service
```

## Kubernetes Deployment

```bash
kubectl apply -f k8s/
```

Verify:

```bash
kubectl get pods
kubectl get svc
```

## Terraform Deployment

Initialize:

```bash
terraform init
```

Validate:

```bash
terraform validate
```

Plan:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

## Assignment Deliverables

- REVIEW.md – Technical review and recommendations.
- APPROACH.md – Review approach and implementation decisions.
- Updated Dockerfile.
- Updated GitHub Actions workflow (staging approval gate).
- Existing Kubernetes and Terraform configuration reviewed.

## Recommended Improvements

- Use `npm ci` in CI/CD.
- Use Git SHA image tags instead of `latest`.
- Add a staging deployment with manual approval.
- Store secrets in Kubernetes Secrets or AWS Secrets Manager.
- Enable readiness/liveness probes and resource limits.
- Apply least-privilege IAM policies.
- Use an S3 backend with DynamoDB locking for Terraform state.

## Author

Kakitapalli Pratap
Senior DevOps & Cloud Engineer
