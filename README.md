# CSPM Lab Environment
This folder contains Terraform code for deploying an intentionally misconfigured AWS environment suitable for CSPM demos.

## Features Deployed
- Public S3 bucket (unencrypted)
- EC2 instance with:
  - Public IP
  - Open security group (0.0.0.0/0)
  - AdministratorAccess IAM role
  - Unencrypted EBS volume
- IAM user with:
  - ReadOnlyAccess policy
  - Access key (no MFA)

## Requirements
- Terraform >= 1.2.0
- AWS CLI configured with credentials
- A non-production AWS account

## Usage
```bash
terraform init
terraform apply -auto-approve
```

## Destroy Environment
```bash
terraform destroy -auto-approve
```

**Use only for testing. Never deploy in production!**
