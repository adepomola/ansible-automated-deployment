# 🚀 Ansible Automated Deployment to AWS

A comprehensive DevOps project demonstrating automated AWS infrastructure provisioning, server configuration, web server deployment, database setup, and network storage using Ansible.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Project Objectives](#-project-objectives)
- [Architecture](#️-architecture)
- [Technologies Used](#️-technologies-used)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [1. Environment Setup](#1-environment-setup)
- [2. Installing and Testing Ansible](#2-installing-and-testing-ansible)
- [3. AWS Configuration](#3-aws-configuration)
- [4. EC2 Provisioning](#4-ec2-provisioning)
- [5. SSH Connectivity](#5-ssh-connectivity)
- [6. Ansible Inventory](#6-ansible-inventory)
- [7. Ansible Connectivity Test](#7-ansible-connectivity-test)
- [8. Apache Web Server Deployment](#8-apache-web-server-deployment)
- [9. MySQL Database Deployment](#9-mysql-database-deployment)
- [10. Amazon EFS Configuration](#10-amazon-efs-configuration)
- [11. Security Group Configuration](#11-security-group-configuration)
- [12. Final Verification](#12-final-verification)
- [Troubleshooting](#-troubleshooting)
- [Security Considerations](#-security-considerations)
- [Key DevOps Concepts](#-key-devops-concepts)
- [Future Improvements](#-future-improvements)
- [Project Status](#-project-status)
- [Conclusion](#-conclusion)
- [Author](#-author)

---

## 📌 Project Overview

The *Ansible Automated Deployment to AWS* project demonstrates how Ansible can be used to automate the provisioning and configuration of cloud infrastructure on Amazon Web Services.

The project combines AWS infrastructure with Linux administration and Ansible automation.

The infrastructure created during the project included:

- An AWS EC2 instance
- Ubuntu Linux
- Apache Web Server
- MySQL Database
- Amazon Elastic File System (EFS)
- AWS Security Groups
- SSH connectivity
- NFS storage connectivity

Instead of manually configuring every component on the EC2 server, Ansible was used to automate repeatable configuration tasks.

This project also involved real-world troubleshooting of SSH connectivity, Ansible inventory configuration, playbook syntax, security groups, and EFS networking.

---

## 🎯 Project Objectives

The main objectives of this project were to:

- Set up an Ubuntu development environment using WSL.
- Install and configure Ansible.
- Install the AWS Ansible collection.
- Install and configure AWS CLI.
- Verify AWS permissions.
- Create an EC2 key pair.
- Select an Ubuntu AMI.
- Identify the required subnet.
- Provision an EC2 instance.
- Configure SSH connectivity.
- Create an Ansible inventory.
- Test Ansible connectivity.
- Deploy Apache automatically.
- Deploy MySQL automatically.
- Create an Amazon EFS filesystem.
- Create an EFS mount target.
- Mount EFS to the EC2 server.
- Verify the infrastructure.
- Document the complete implementation.

---

## 🏗️ Architecture


                         ┌─────────────────────────┐
                         │       Developer PC      │
                         │                         │
                         │     Windows + WSL       │
                         │     Ubuntu Linux        │
                         │                         │
                         │  AWS CLI + Ansible      │
                         └────────────┬────────────┘
                                      │
                                      │ SSH / Ansible
                                      ▼
                         ┌─────────────────────────┐
                         │        AWS EC2          │
                         │                         │
                         │     Ubuntu Server       │
                         │                         │
                         │     ┌──────────────┐    │
                         │     │    Apache    │    │
                         │     │ Web Server   │    │
                         │     └──────────────┘    │
                         │                         │
                         │     ┌──────────────┐    │
                         │     │    MySQL     │    │
                         │     │   Database   │    │
                         │     └──────────────┘    │
                         │                         │
                         │       /mnt/efs          │
                         └────────────┬────────────┘
                                      │
                                      │ NFS
                                      │ TCP 2049
                                      ▼
                         ┌─────────────────────────┐
                         │       Amazon EFS        │
                         │                         │
                         │   Network File Storage  │
                         └─────────────────────────┘


---

## 🛠️ Technologies Used

| Technology       | Purpose                          |
|------------------|----------------------------------|
| AWS              | Cloud infrastructure             |
| Amazon EC2       | Virtual cloud server             |
| Amazon EFS       | Network file storage             |
| AWS VPC          | Cloud networking                 |
| Security Groups  | Network access control           |
| Ubuntu           | Operating system                 |
| WSL              | Local Linux environment          |
| Ansible          | Automation and configuration management |
| AWS CLI          | AWS resource management          |
| Apache           | Web server                       |
| MySQL            | Database                         |
| SSH              | Secure remote administration     |
| NFS              | EFS filesystem access            |
| VS Code          | Development and documentation    |
| Git              | Version control                  |

---

## 📁 Project Structure

The project was organized into Ansible configuration, inventories, playbooks, AWS resources, and documentation.


ansible-automated-deployment/
│
├── .github/
│
├── ansible/
│   ├── inventory/
│   │   └── hosts.yml
│   │
│   ├── playbooks/
│   │   ├── database.yml
│   │   ├── provision-ec2.yml
│   │   ├── test-connection.yml
│   │   └── webserver.yml
│   │
│   └── roles/
│
├── aws/
│   ├── README.md
│   └── THIRD_PARTY_LICENSES
│
├── screenshots/
│   ├── 01-project-structure.png
│   ├── 02-wsl-status.png
│   ├── 03-ubuntu-user.png
│   ├── 04-ansible-installed.png
│   ├── 05-ansible-test-success.png
│   ├── 06-aws-ansible-collection.png
│   ├── 07-aws-cli-installed.png
│   ├── 08-aws-permissions-verified.png
│   ├── 09-aws-key-pair.png
│   ├── 10-ubuntu-ami.png
│   ├── 11-default-subnet.png
│   ├── 12-ec2-playbook-syntax.png
│   ├── 13-ec2-instance-created.png
│   ├── 14-ec2-ssh-connection.png
│   ├── 15-ansible-inventory.png
│   ├── 16-ansible-connection-test.png
│   ├── 17-webserver-syntax-check.png
│   ├── 18-apache-installation.png
│   ├── 19-apache-web-test.png
│   ├── 19-mysql-installatio.png
│   ├── 20-efs-mount-verification.png
│   └── 21-final-ansible-verification.png
│
└── README.md


![Project Structure](screenshots/01-project-structure.png)

---

## 📋 Prerequisites

Before starting the project, the following were required:

- AWS account
- Windows PC
- WSL
- Ubuntu
- Ansible
- AWS CLI
- SSH
- Git
- VS Code
- Internet connectivity

---

## 1. Environment Setup

### 1.1 WSL Environment

Windows Subsystem for Linux was used to provide a Linux environment for running Ansible and AWS CLI commands.

The WSL environment was successfully verified before continuing.

![WSL Status](screenshots/02-wsl-status.png)

### 1.2 Ubuntu User Verification

The active Ubuntu user was verified.

This confirmed that the project commands were being executed from the expected Ubuntu environment.

![Ubuntu User](screenshots/03-ubuntu-user.png)

---

## 2. Installing and Testing Ansible

### 2.1 Ansible Installation

Ansible was installed inside Ubuntu.

Ansible was selected as the automation tool because it allows infrastructure and server configuration tasks to be defined in YAML playbooks.

![Ansible Installed](screenshots/04-ansible-installed.png)

### 2.2 Ansible Test

A basic Ansible test was performed after installation.

This confirmed that Ansible was installed and functioning correctly.

![Ansible Test Success](screenshots/05-ansible-test-success.png)

---

## 3. AWS Configuration

### 3.1 AWS Ansible Collection

The AWS Ansible collection was installed to provide AWS-specific modules.

The collection used was:

bash
amazon.aws


![AWS Ansible Collection](screenshots/06-aws-ansible-collection.png)

### 3.2 AWS CLI Installation

AWS CLI was installed inside the Ubuntu environment.

AWS CLI was used throughout the project to:

- Inspect AWS resources
- Create infrastructure
- Verify EC2
- Inspect Security Groups
- Create EFS
- Create EFS mount targets
- Troubleshoot infrastructure

![AWS CLI Installed](screenshots/07-aws-cli-installed.png)

### 3.3 AWS Permissions Verification

AWS permissions were verified before creating infrastructure.

This ensured that the configured AWS identity could perform the required operations.

![AWS Permissions Verified](screenshots/08-aws-permissions-verified.png)

---

## 4. EC2 Provisioning

### 4.1 EC2 Key Pair

An EC2 key pair was created for SSH access.

The private key was stored locally and referenced by Ansible.

Example:

bash
/home/ayomide/ansible-deployment-key.pem


> *Security:* Private SSH keys must never be committed to GitHub.

![AWS Key Pair](screenshots/09-aws-key-pair.png)

### 4.2 Ubuntu AMI

An Ubuntu AMI was selected as the operating system for the EC2 instance.

![Ubuntu AMI](screenshots/10-ubuntu-ami.png)

### 4.3 Default Subnet

The required subnet was identified before provisioning the EC2 instance.

![Default Subnet](screenshots/11-default-subnet.png)

### 4.4 EC2 Provisioning Playbook

The EC2 provisioning playbook was stored at:


ansible/playbooks/provision-ec2.yml


The playbook syntax was checked before execution.

bash
ansible-playbook \
  --syntax-check \
  ansible/playbooks/provision-ec2.yml


![EC2 Playbook Syntax](screenshots/12-ec2-playbook-syntax.png)

### 4.5 EC2 Instance Creation

The EC2 provisioning process successfully created the server.

The deployed instance was verified using AWS CLI.


Instance ID: i-0ee7860261898c426
State:       running
Public IP:   13.60.226.15
Private IP:  172.31.28.158


![EC2 Instance Created](screenshots/13-ec2-instance-created.png)

---

## 5. SSH Connectivity

SSH was used to connect to the Ubuntu EC2 server.

Successful SSH connectivity confirmed that the EC2 server could be remotely administered.

![EC2 SSH Connection](screenshots/14-ec2-ssh-connection.png)

---

## 6. Ansible Inventory

The Ansible inventory was created at:


ansible/inventory/hosts.yml


The inventory configured the EC2 server as webserver.

yaml
all:
  hosts:
    webserver:
      ansible_host: 13.60.226.15
      ansible_user: ubuntu
      ansible_ssh_private_key_file: /home/ayomide/ansible-deployment-key.pem


The inventory allowed Ansible to identify the target server and the SSH credentials required for the connection.

![Ansible Inventory](screenshots/15-ansible-inventory.png)

---

## 7. Ansible Connectivity Test

The Ansible ping module was used to test communication with the EC2 instance.

bash
ansible all -i ansible/inventory/hosts.yml -m ping


Successful result:

json
webserver | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}


This confirmed:

- The inventory was correct.
- SSH authentication worked.
- Ansible could reach the EC2 server.
- Python was available.
- Ansible modules could execute remotely.

![Ansible Connection Test](screenshots/16-ansible-connection-test.png)

---

## 8. Apache Web Server Deployment

Apache was deployed using:


ansible/playbooks/webserver.yml


The playbook performed three main configuration tasks:

1. Update the APT package cache.
2. Install Apache.
3. Start and enable Apache.

Example playbook:

yaml
---
- name: Configure Web Server
  hosts: webserver
  become: true
  tasks:
    - name: Update apt package cache
      ansible.builtin.apt:
        update_cache: true
    - name: Install Apache
      ansible.builtin.apt:
        name: apache2
        state: present
    - name: Ensure Apache is running
      ansible.builtin.service:
        name: apache2
        state: started
        enabled: true


### 8.1 Apache Syntax Check

Before execution, the Apache playbook syntax was verified.

bash
ansible-playbook \
  --syntax-check \
  -i ansible/inventory/hosts.yml \
  ansible/playbooks/webserver.yml


![Webserver Syntax Check](screenshots/17-webserver-syntax-check.png)

### 8.2 Apache Installation

The Apache playbook was executed.

bash
ansible-playbook \
  -i ansible/inventory/hosts.yml \
  ansible/playbooks/webserver.yml


The deployment completed successfully with:


PLAY RECAP
webserver : ok=4 changed=2 unreachable=0 failed=0 skipped=0


The result confirmed that Apache was installed and running.

![Apache Installation](screenshots/18-apache-installation.png)

### 8.3 Apache Web Test

The Apache web server was accessed using the EC2 public IP address.

This verified that the web server was reachable after automated deployment.

![Apache Web Test](screenshots/19-apache-web-test.png)

---

## 9. MySQL Database Deployment

The database configuration was handled through:


ansible/playbooks/database.yml


The playbook was used to automate the MySQL database installation/configuration on the Ubuntu EC2 server.

This provided a database component alongside the Apache web server.

![MySQL Installation](screenshots/19-mysql-installatio.png)

---

## 10. Amazon EFS Configuration

### 10.1 Creating the EFS Filesystem

Amazon Elastic File System was created to provide network-accessible persistent storage.

The filesystem was created in:


Region: eu-north-1


The filesystem ID was:


fs-00761ce749a1da19a


Configuration:


Performance Mode: generalPurpose
Throughput Mode:  bursting


The filesystem was successfully created.

### 10.2 Creating the EFS Mount Target

A mount target was created for the EFS filesystem.


Mount Target ID: fsmt-0ffcf9853e6d9d02b
IP Address:      172.31.14.154
Availability:    eu-north-1c


The mount target eventually became available.

### 10.3 Mounting EFS

The EFS filesystem was mounted to:


/mnt/efs


The NFS client was installed using:

bash
sudo apt update
sudo apt install -y nfs-common


The mount directory was created:

bash
sudo mkdir -p /mnt/efs


The EFS filesystem was then mounted using NFS.

bash
sudo mount -t nfs4 \
  -o nfsvers=4.1,noresvport \
  172.31.14.154:/ \
  /mnt/efs


The mount was verified using:

bash
df -T /mnt/efs


The successful verification confirmed that the EC2 instance could access the EFS filesystem.

![EFS Mount Verification](screenshots/20-efs-mount-verification.png)

---

## 11. Security Group Configuration

Security Groups controlled network access to the AWS resources.

Important ports used in the project included:

| Port | Protocol | Purpose          |
|------|----------|------------------|
| 22   | TCP      | SSH              |
| 80   | TCP      | HTTP / Apache    |
| 2049 | TCP      | NFS / EFS        |

- Port *22* was required for SSH.
- Port *80* was required to access Apache.
- Port *2049* was required for NFS communication with EFS.

The EC2 Security Group was also inspected using AWS CLI to verify its inbound rules.

---

## 12. Final Verification

After completing the infrastructure deployment, the final Ansible connectivity test was performed.

bash
ansible all -i ansible/inventory/hosts.yml -m ping


Expected successful output:

json
webserver | SUCCESS => {
    "changed": false,
    "ping": "pong"
}


![Final Ansible Verification](screenshots/21-final-ansible-verification.png)

---

## 🔍 Infrastructure Verification

The EC2 instance was verified using AWS CLI:

bash
aws ec2 describe-instances \
  --region eu-north-1 \
  --instance-ids i-0ee7860261898c426 \
  --query 'Reservations[0].Instances[0].[InstanceId,State.Name,PublicIpAddress,PrivateIpAddress]' \
  --output table


The instance was confirmed as:


Instance ID: i-0ee7860261898c426
State:       running
Public IP:   13.60.226.15
Private IP:  172.31.28.158


---

## 🧪 Troubleshooting

This project involved several troubleshooting stages.

### Ansible Inventory Issue

Ansible initially reported:


Unable to parse inventory
No inventory was parsed


The problem was related to the inventory path and execution location.

The inventory was eventually configured correctly at:


ansible/inventory/hosts.yml


After correction, Ansible successfully returned:


webserver | SUCCESS
ping: pong


### SSH Connectivity Issue

During deployment, SSH connection attempts encountered connectivity problems including:


Operation not permitted


and:


Connection timed out


The problem was investigated by checking:

- EC2 instance status
- Public IP address
- SSH key
- Security Group rules
- Network configuration

After correcting the relevant configuration, SSH access succeeded.

### EFS DNS Resolution Issue

The initial EFS mount attempt returned:


mount.nfs4:
Failed to resolve server
No address associated with hostname


The EFS mount target and networking configuration were investigated.

The mount target was confirmed to be available, and the filesystem was subsequently accessed through the appropriate network configuration.

### Ansible Playbook Syntax Issue

A temporary syntax error occurred in the Apache playbook.

Ansible returned:


ERROR! playbook entries must be either valid plays
or 'import_playbook' statements


The playbook structure was corrected and successfully executed afterward.

---

## 🔐 Security Considerations

Security should always be considered when deploying cloud infrastructure.

Recommended practices include:

- Never commit private SSH keys.
- Never commit AWS access keys or secret keys.
- Use IAM roles whenever possible.
- Follow the principle of least privilege.
- Restrict SSH access to trusted IP addresses.
- Only expose required network ports.
- Use Ansible Vault for secrets.
- Enable EFS encryption in production.
- Keep Ubuntu packages updated.
- Use HTTPS for production web applications.
- Monitor AWS resources using CloudWatch.
- Regularly review Security Group rules.

---

## 🧠 Key DevOps Concepts Demonstrated

This project provided hands-on experience with:

- *Infrastructure Automation* – Using Ansible to automate infrastructure and server configuration.
- *Configuration Management* – Maintaining consistent server configurations through YAML playbooks.
- *Infrastructure as Code* – Representing configuration and deployment procedures as code.
- *Cloud Computing* – Deploying resources within AWS.
- *Linux Administration* – Managing an Ubuntu-based cloud server.
- *SSH* – Securely connecting to and managing remote infrastructure.
- *Web Server Deployment* – Installing and configuring Apache automatically.
- *Database Deployment* – Installing/configuring MySQL.
- *Network Storage* – Using Amazon EFS as shared network storage.
- *NFS* – Connecting the EC2 server to EFS through NFS.
- *Troubleshooting* – Diagnosing real infrastructure and connectivity problems.
- *Technical Documentation* – Documenting the complete implementation with commands, explanations, and screenshots.

---

## 📊 Project Status

| Component                    | Status     |
|------------------------------|------------|
| WSL Environment              | ✅ Completed |
| Ubuntu Environment           | ✅ Completed |
| Ansible Installation         | ✅ Completed |
| Ansible Test                 | ✅ Completed |
| AWS Ansible Collection       | ✅ Completed |
| AWS CLI                      | ✅ Completed |
| AWS Permissions              | ✅ Completed |
| EC2 Key Pair                 | ✅ Completed |
| Ubuntu AMI                   | ✅ Completed |
| Subnet Selection             | ✅ Completed |
| EC2 Provisioning             | ✅ Completed |
| SSH Connectivity             | ✅ Completed |
| Ansible Inventory            | ✅ Completed |
| Ansible Connection Test      | ✅ Completed |
| Apache Deployment            | ✅ Completed |
| Apache Web Test              | ✅ Completed |
| MySQL Deployment             | ✅ Completed |
| EFS Creation                 | ✅ Completed |
| EFS Mount Target             | ✅ Completed |
| EFS Mount Verification       | ✅ Completed |
| Final Ansible Verification   | ✅ Completed |
| Documentation                | ✅ Completed |

---

## 🚀 Future Improvements

The project can be expanded with additional DevOps technologies and practices.

Possible improvements include:

- Create reusable Ansible roles.
- Use Ansible Vault for secrets.
- Automate EFS creation completely through Ansible.
- Use IAM roles instead of long-lived AWS credentials.
- Add an Application Load Balancer.
- Add Auto Scaling.
- Configure HTTPS.
- Add CloudWatch monitoring.
- Configure automated backups.
- Create development and production inventories.
- Integrate GitHub Actions.
- Introduce Terraform.
- Containerize applications with Docker.
- Build a complete CI/CD pipeline.

---

## 🎓 What I Learned

Through this project, I gained practical experience with:

- AWS
- EC2
- EFS
- Ubuntu Linux
- WSL
- Ansible
- YAML
- AWS CLI
- SSH
- Security Groups
- Apache
- MySQL
- NFS
- Cloud networking
- Infrastructure troubleshooting
- Infrastructure automation
- Technical documentation

The project also reinforced an important DevOps principle:

> *Automate repetitive tasks, verify deployments, troubleshoot systematically, and document the process.*

---

## 🏁 Conclusion

The *Ansible Automated Deployment to AWS* project successfully demonstrated the use of Ansible to automate cloud infrastructure and server configuration.

The project followed this workflow:


Environment Setup
        ↓
Ansible Installation
        ↓
AWS Configuration
        ↓
EC2 Provisioning
        ↓
SSH Connectivity
        ↓
Ansible Inventory
        ↓
Ansible Connectivity Test
        ↓
Apache Deployment
        ↓
MySQL Deployment
        ↓
EFS Configuration
        ↓
EFS Mount
        ↓
Infrastructure Verification
        ↓
Documentation


One of the most valuable parts of the project was the troubleshooting process.

The implementation involved resolving issues related to:

- Ansible inventory parsing
- SSH connectivity
- Security Groups
- Playbook syntax
- EFS DNS resolution
- NFS/EFS connectivity

These challenges provided practical experience beyond simply following successful commands.

The completed project demonstrates the integration of:

*AWS + Ubuntu + Ansible + Apache + MySQL + Amazon EFS*

and provides a strong foundation for more advanced DevOps projects involving CI/CD, Terraform, Docker, monitoring, load balancing, and automated scaling.

---

# 📚 References

The following official documentation and resources were consulted during the project:

1. *Amazon Web Services (AWS) Documentation*  
   https://docs.aws.amazon.com/

2. *Amazon EC2 Documentation*  
   https://docs.aws.amazon.com/ec2/

3. *Amazon Elastic File System (EFS) Documentation*  
   https://docs.aws.amazon.com/efs/

4. *AWS Command Line Interface (AWS CLI) Documentation*  
   https://docs.aws.amazon.com/cli/

5. *Ansible Documentation*  
   https://docs.ansible.com/

6. *Ansible Amazon AWS Collection Documentation*  
   https://docs.ansible.com/ansible/latest/collections/amazon/aws/

7. *Ansible Playbook Documentation*  
   https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html

8. *Ansible Inventory Documentation*  
   https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html

9. *Ubuntu Documentation*  
   https://documentation.ubuntu.com/

10. *Apache HTTP Server Documentation*  
    https://httpd.apache.org/docs/

11. *MySQL Documentation*  
    https://dev.mysql.com/doc/

12. *Git Documentation*  
    https://git-scm.com/doc

13. *GitHub Documentation*  
    https://docs.github.com/

14. *Microsoft WSL Documentation*  
    https://learn.microsoft.com/windows/wsl/

15. *NFS Documentation — Ubuntu Server Guide*  
    https://documentation.ubuntu.com/server/how-to/storage/network-file-system/

---


---

## ⭐ Project Highlights

- ☁️ AWS Cloud Infrastructure
- ⚙️ Ansible Automation
- 🐧 Ubuntu Linux
- 🌐 Apache Web Server
- 🗄️ MySQL Database
- 💾 Amazon EFS
- 🔐 SSH & Security Groups
- 📡 NFS Storage
- 🧪 Infrastructure Verification
- 🛠️ Real-World Troubleshooting
- 📚 Comprehensive Documentation

---

## 👨‍💻 Author

*Ayomide Adepomola*

DevOps / Cloud Engineering Project


---

## ✅ Project Completed

*Ansible Automated Deployment to AWS*

*Provision → Configure → Automate → Deploy → Verify → Document