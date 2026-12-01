Project Overview

This project demonstrates how to automate the installation and deployment of Apache Tomcat 9 on multiple Linux servers using Ansible. The playbook installs Java, downloads Tomcat, extracts the package, configures the Tomcat directory, and starts the Tomcat service on target servers.

Architecture
Ansible Control Node: Amazon Linux EC2 Instance
Managed Nodes:
Development Server
Test Server
Configuration Management Tool: Ansible
Application Server: Apache Tomcat 9
Cloud Platform: AWS EC2
Prerequisites
AWS EC2 instances
Ansible installed on the control node
SSH connectivity between control node and managed nodes
Security Group allowing:
SSH (22)
Tomcat (8080)
Project Structure
Plain Text
tomcat-project/
├── tomcat.yml
├── inventory
└── README.md
Playbook Tasks

The playbook performs the following tasks:

Install Java (Amazon Corretto 17)
Download Apache Tomcat 9.0.124
Extract the Tomcat package
Rename the Tomcat directory
Start the Tomcat server
Execution Steps
Run the Playbook
Shell
ansible-playbook tomcat.yml -b
Verify Connectivity
Shell
ansible all -m ping
Check Tomcat Process
Shell
ansible all -a "ps -ef | grep tomcat" -b
Access the Application

Open the browser and access:

Plain Text
http://<DEV-PUBLIC-IP>:8080
http://<TEST-PUBLIC-IP>:8080

If the deployment is successful, the Apache Tomcat welcome page will be displayed.

Technologies Used
AWS EC2
Ansible
Apache Tomcat 9
Amazon Linux
SSH
Git & GitHub
Learning Outcomes

Through this project, I gained hands-on experience in:

Ansible inventory management
Playbook development
Package installation automation
Application deployment automation
Managing multiple servers from a single control node
AWS EC2 administration
Remote configuration management
