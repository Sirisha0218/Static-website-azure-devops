# Azure-Static-Website
# 🚀 Static Website Deployment with Terraform, Ansible & Azure DevOps

This project demonstrates how to provision infrastructure on AWS, configure it with Ansible, and automate deployments using Azure DevOps pipelines.  
It was completed as part of my second assignment to practice **Infrastructure as Code (IaC)** and **CI/CD** concepts.

---

## 📋 Project Overview

- **Cloud Provider**: AWS (EC2, Security Groups, Key Pairs)
- **Configuration Management**: Ansible
- **CI/CD Tool**: Azure DevOps Pipelines
- **Web Server**: Nginx (serving a static website)
- **Languages/Tools**: Terraform, YAML, Bash, Git

---

## 🛠 Steps Followed

1. **Provision Infrastructure with Terraform**
   - Created a new AWS key pair (`ubuntu-key`) using `ssh-keygen`.
   - Defined Terraform resources for:
     - EC2 instance (Ubuntu 22.04)
     - Security group (allowing SSH & HTTP)
     - AWS key pair
   - Applied the configuration with `terraform apply`.

2. **Configure the Server with Ansible**
   - Wrote an `inventory.ini` pointing to the EC2 instance.
   - Created a `site.yml` playbook to install and configure **Nginx**.
   - Verified connectivity and deployed the static site structure.

3. **Set Up Azure DevOps SSH Service Connection**
   - Created an SSH service connection (`ubuntu-nginx-ssh`) using the private key.
   - Configured it with EC2 public IP, user `ubuntu`, and port 22.

4. **Register a Self‑Hosted Agent**
   - Installed the Azure Pipelines agent on the AWS VM.
   - Registered it under the pool `linux-hosted-agent-pool`.
   - Installed and started the agent as a service.

5. **Create Azure Pipeline**
   - Authored `azure-pipelines.yml` to:
     - Checkout source code
     - Copy static website files to the VM
     - Move files into `/var/www/html` with `sudo`
     - Verify Nginx is running

6. **Run & Verify**
   - Triggered the pipeline on commits to `main`.
   - Confirmed deployment by accessing `http://<EC2-public-IP>` in a browser.

---

## 📂 Repository Structure
├── main.tf # Terraform configuration
├── inventory.ini # Ansible inventory
├── site.yml # Ansible playbook for Nginx 
├── azure-pipelines.yml # Azure DevOps pipeline definition └
── README.md # Project documentation


---

## 🌐 Outcome

- Fully automated provisioning, configuration, and deployment pipeline.
- Static website served via Nginx on AWS EC2.
- CI/CD pipeline in Azure DevOps ensures every commit to `main` redeploys the site.

---

## 📖 Lessons Learned

- How to manage AWS infrastructure with Terraform.
- Using Ansible for server configuration and automation.
- Setting up self‑hosted agents in Azure DevOps.
- Building end‑to‑end CI/CD pipelines with SSH service connections.

---


