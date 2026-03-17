# 1.Project Title: Multi-Cloud IAM Infrastructure with Terraform

## 2. Project Overview
This project focuses on automating Identity and Access Management (IAM) across a multi-cloud environment involving Azure and AWS. Using Terraform, I have created a centralized way to manage users, groups, and permissions, ensuring consistent security governance across different cloud platforms.

## 3. Key Features
* **Multi-Cloud Management:** Simultaneous provisioning of IAM resources on both Microsoft Azure and AWS.
* **Security Governance:** Implementing the principle of least privilege by assigning users to specific security groups with predefined policies.
* **Infrastructure as Code (IaC):** Using Terraform to maintain a version-controlled and auditable identity infrastructure.

## 4. Technical Workflow
* **Provider Integration:** Configuring AzureAD and AWS providers within the Terraform environment.
* **Identity Provisioning:** Creating IAM users and Security Groups programmatically.
* **Access Control:** Attaching managed policies (like ReadOnlyAccess) to groups to ensure secure resource interaction.

## 5. Skills Demonstrated
* **Cloud Platforms:** Hands-on experience with Azure Entra ID (Active Directory) and AWS IAM.
* **Terraform Expertise:** Managing multiple providers, resource dependencies, and state files.
* **Cybersecurity:** Applying IAM best practices and identity lifecycle management.

## 6. How to Run
1. `terraform init` (to initialize Azure and AWS providers)
2. `terraform fmt` (to ensure clean code formatting)
3. `terraform validate` (to check for configuration errors)
4. `terraform plan` (to preview the identity infrastructure changes)
