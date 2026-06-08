# Azure Todo List App — Terraform IaC

A modular Infrastructure as Code (IaC) project for deploying a **Todo List** web application on Microsoft Azure using Terraform.

This project demonstrates a production-ready approach to infrastructure management: modular structure, remote state, automated application deployment, and security best practices.

Project Structure
.
├── modules/
│   ├── network/
│   ├── compute/
│   └── storage/
├── main.tf
├── variables.tf
├── outputs.tf
├── backend.tf
├── terraform.tfvars.example
├── install-app.sh
└── README.md

##  Key Features

- Fully modular architecture (`network`, `compute`, `storage`)
- Remote State Backend using Azure Blob Storage
- Automated application deployment via Custom Script Extension
- SSH key-based authentication (passwordless)
- Secure Network Security Group with minimal rules
- Ready for CI/CD (GitHub Actions)

##  Technologies

- **Terraform** — Infrastructure as Code
- **Microsoft Azure**:
  - Resource Group
  - Virtual Network + Subnet
  - Network Security Group (NSG)
  - Public IP
  - Network Interface
  - Linux Virtual Machine
  - Storage Account + Blob Container
- **Custom Script Extension**
- **GitHub Actions** (optional CI/CD)

## Architecture

The infrastructure is divided into three main modules:

- **network** — VNet, Subnet, NSG, Public IP
- **storage** — Storage Account and Container for remote backend
- **compute** — Network Interface, Virtual Machine and application deployment

All resources are deployed in the **UK South** region.

##  How to Deploy

### Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/downloads) installed
- Azure CLI (`az login`)
- SSH key pair (`~/.ssh/id_rsa.pub`)

### Steps

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd devops_todolist_terraform_task

# 2. Copy variables example
cp terraform.tfvars.example terraform.tfvars

# 3. Initialize Terraform
terraform init

# 4. Validate and plan
terraform validate
terraform plan

# 5. Deploy
terraform apply



