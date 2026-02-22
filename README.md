
# Terraform S3 Backend + DynamoDB Locking via Azure DevOps (OIDC)

This bundle contains:

- `azure-pipelines.yml` — Azure DevOps pipeline using AWS Toolkit (OIDC) to run Terraform
- `infra/backend.tf` — Partial backend and provider versions for your real stack
- `backend-bootstrap/main.tf` — One-time stack to provision the S3 bucket and DynamoDB table

## Values used
- **S3 bucket:** st-network-prod-euw2-tfstate-murali-test
- **Region:** eu-west-2
- **ADO AWS service connection:** test
- **Environment path:** prod (state key: `infra/prod/terraform.tfstate`)
- **Terraform:** >= 1.14.5, < 2.0.0
- **AWS provider:** >= 6.0.0

## Usage
1. **Bootstrap** (once):
   ```bash
   cd backend-bootstrap
   terraform init
   terraform apply -auto-approve
   ```
2. **Run pipeline** in Azure DevOps using `azure-pipelines.yml`. The pipeline performs:
   - `terraform init` with S3+DynamoDB backend (passed via `-backend-config`)
   - `terraform plan` and `apply` under OIDC-provisioned AWS credentials

> Note: DynamoDB state locking is supported today but marked deprecated in HashiCorp docs for future versions. If you later switch to S3 native locking, pass `-backend-config=use_lockfile=true` and remove the DynamoDB table.
