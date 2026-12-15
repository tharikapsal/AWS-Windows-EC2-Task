AWS Windows EC2 Instance Deployment and RDP Configuration

Project Overview

This project demonstrates the provisioning and configuration of a Windows Server 2022 virtual machine using Amazon Elastic Compute Cloud (EC2), followed by successful remote access through Remote Desktop Protocol (RDP).

Technology Stack

- Cloud Platform: Amazon Web Services (AWS)
- Compute Service: Amazon EC2
- Operating System: Windows Server 2022 Base
- Instance Type: t3.micro
- Remote Access: Remote Desktop Protocol (RDP)
- Security: AWS EC2 Security Groups
- System Verification: Windows Command Prompt

Implementation Details

1. Provisioned a Windows Server 2022 instance through the AWS EC2 console.
2. Configured the EC2 security group with an RDP inbound rule restricted to the client's public IP address.
3. Generated and securely used an EC2 key pair to retrieve the Windows Administrator credentials.
4. Established a remote desktop connection to the Windows EC2 instance.
5. Executed the "systeminfo" command to retrieve and verify operating system and hardware configuration details.

Project Evidence

Screenshots documenting the deployment and verification process are included in this repository.

Outcome

Successfully deployed a Windows Server 2022 instance on AWS EC2, configured secure RDP connectivity, and verified system configuration through Windows Command Prompt.
