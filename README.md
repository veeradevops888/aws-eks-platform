# AWS EKS Platform with Terraform

Production-style AWS EKS platform project built with Terraform. This project demonstrates how to provision a secure, scalable Kubernetes platform on AWS using VPC, EKS, IAM, security groups, node groups, and observability-ready outputs.

## What this project includes

- AWS VPC with public and private subnets
- EKS cluster provisioning
- Managed node groups
- IAM roles and policies
- Security group configuration
- Terraform modules
- Environment-based variables
- Outputs for cluster name, endpoint, and region

## Tools Used

AWS, EKS, Terraform, Kubernetes, IAM, VPC, Security Groups, CloudWatch

## Architecture

Internet traffic enters through AWS load balancing and routes into Kubernetes services running on EKS worker nodes inside private subnets. Terraform manages the AWS infrastructure end to end.

## How to use

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

## Resume Talking Point

Designed a production-style AWS EKS platform using Terraform, including networking, IAM, node groups, and secure infrastructure configuration.
