# Task 3: Infrastructure as Code (IaC) with Terraform

## Objective
Provision a Docker container using Terraform.

## Tools Used
- Terraform
- Docker
- AWS EC2 (Ubuntu)

## Steps Followed
1. Installed Terraform and Docker on an EC2 Ubuntu instance.
2. Wrote Terraform configuration (`main.tf`) using Docker provider.
3. Ran `terraform init` to initialize the provider.
4. Used `terraform plan` to verify the configuration.
5. Executed `terraform apply` to deploy an NGINX Docker container.
6. Verified container using `docker ps`.
7. Accessed the NGINX welcome page on port 8080.
8. Destroyed infrastructure using `terraform destroy`.

## Outcome
Successfully provisioned and managed a Docker container using Terraform as Infrastructure as Code (IaC).

## Screenshots
- terraform_apply.png
- docker_ps.png
- nginx_browser.png
