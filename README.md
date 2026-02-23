# Infrastructure Automation using Terraform (AWS)

## Project Overview
This project demonstrates **Infrastructure as Code (IaC)** using **Terraform** to provision and manage AWS resources. The infrastructure includes a **VPC**, **public subnets**, **EC2 instance**,
and proper state management using **S3** and **DynamoDB**.


## Resources Provisioned

### 1. VPC
- A custom VPC with CIDR block `10.0.0.0/16`.
- Public subnets created in multiple availability zones (`ap-south-1a`, `ap-south-1b`).
- Modular design using Terraform modules for reusability.

### 2. EC2 Instance
- Amazon Linux 2 EC2 instance (`t2.micro`) launched in the first public subnet.
- Key pair configured for SSH access.
- Tagged with `Name = MyEC2Instance`.

### 3. State Management
- **S3 bucket** used as a remote backend to store Terraform state.
- **DynamoDB table** used for state locking to prevent concurrent operations.
- Terraform **workspaces** implemented for environment separation (dev/test/prod).


## Folder Structure

terraform-aws-infra/
├── backend.tf # Remote backend configuration (S3 + DynamoDB)
├── main.tf # Main resources and modules
├── variables.tf # Input variables
├── outputs.tf # Outputs for VPC, subnets, and EC2
├── provider.tf # AWS provider configuration
├── terraform.tfvars # Variable values
├── modules/ # Reusable modules
│ ├── vpc/
│ │ ├── main.tf
│ │ ├── outputs.tf
│ │ └── variables.tf
│ └── ec2/
│ ├── main.tf
│ ├── outputs.tf
│ └── variables.tf



## How to Run the Project

1. **Initialize Terraform**  
     terraform init
2. **Plan the Infrastructure**
     terraform plan
3. **Apply the Configuration**
     terraform apply
4. **Check Outputs**
    terraform output




   
