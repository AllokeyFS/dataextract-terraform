# DataExtract API — AWS Infrastructure (Terraform)

Infrastructure as Code for deploying the [DataExtract API](https://github.com/AllokeyFS/DataExtract-API) to AWS using Terraform.

## What this provisions

- **VPC** with DNS support enabled
- **Public Subnet** with auto-assigned public IPs
- **Internet Gateway** + **Route Table** for public internet access
- **Security Group** — allows SSH (22) and API traffic (8000)
- **EC2 instance** (t3.micro, Ubuntu 24.04) with automated bootstrap:
  - Installs Docker and Docker Compose
  - Clones the DataExtract API repository
  - Starts the full stack (API + PostgreSQL) via docker-compose

## Architecture

```
Internet
    │
Internet Gateway
    │
Public Subnet (10.0.1.0/24)
    │
EC2 Instance (t3.micro)
    ├── Security Group (ports 22, 8000)
    └── Docker Compose
        ├── FastAPI (port 8000)
        └── PostgreSQL (port 5432)
```

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) installed
- [AWS CLI](https://aws.amazon.com/cli/) configured with `aws configure`
- An existing EC2 Key Pair named `my-key` in `eu-north-1`

## Usage

```bash
# Initialize Terraform
terraform init

# Preview what will be created
terraform plan

# Create infrastructure
terraform apply

# Destroy when done (to avoid charges)
terraform destroy
```

## Output

After `terraform apply` completes, Terraform prints the API URL:

```
api_url = "http://<public-ip>:8000/docs"
```

## Notes

- Region: `eu-north-1` (Stockholm)
- Instance type: `t3.micro` (Free Tier eligible)
- Ollama/LLM not included — the API runs without it in this deployment
