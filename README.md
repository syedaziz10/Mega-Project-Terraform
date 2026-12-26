# AWS Infrastructure with Terraform

Terraform configuration for an AWS environment supporting a Kubernetes (EKS) workload: networking, compute, IAM, and cluster access managed as code.

## Layout

- `main.tf` — provider and core resources
- `variable.tf` — input variables
- `output.tf` — outputs for downstream automation (cluster and network identifiers)
- `RBAC/` — Kubernetes role-based access control manifests applied to the cluster

## Usage

```bash
terraform init
terraform plan
terraform apply
```

Review the plan before applying; state should be stored remotely (S3 with locking) for any shared or production use, and variables containing environment-specific values should be supplied through a `.tfvars` file that is not committed.

## Notes

Infrastructure changes go through the same review path as application code: plan output in the pull request, apply from CI with scoped credentials, and no manual console changes to resources Terraform owns.

## Architecture diagram

```mermaid
flowchart TB
    TF[Terraform] --> VPC[AWS VPC]
    VPC --> EKS[EKS cluster]
    TF --> IAM[IAM roles and policies]
    IAM --> EKS
    EKS --> RBAC[Kubernetes RBAC]
    TF --> OUT[Outputs for automation]
```









