# Terraform EC2 Project

## Overview
Creates an AWS EC2 instance using Terraform.

## Prerequisites
- Terraform installed
- AWS CLI configured with valid credentials

## Resources Created
- EC2 instance (t2.micro) with Amazon Linux AMI
- Tag: Name = Terraform-Student-Instance
- Region: ap-south-1

## Steps to Run

1. Clone this repository
2. Configure AWS credentials: `aws configure`
3. Initialize Terraform: `terraform init`
4. Preview changes: `terraform plan`
5. Apply changes: `terraform apply`

## Cleanup
To destroy the created resources:
