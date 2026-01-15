# Lab M2.01 - Launch Your First EC2 Instance

**Course:** Cloud Engineering Bootcamp - Week 2  
**Module:** Core Services & Secure Deployment  
**Lab Type:** Individual  
**Estimated Time:** 45-60 minutes

---

## 📋 Overview

This lab walks you through launching your first EC2 instance on AWS, configuring security groups, connecting via SSH, and serving a simple web page.

## 🎯 Learning Objectives

- Launch an EC2 instance using the AWS Console
- Configure security groups for SSH and HTTP access
- Connect to your instance using SSH
- Install and configure a basic web server
- Understand instance lifecycle and management

## 📁 Repository Structure

```
ce-lab-launch-ec2-instance/
├── README.md (this file - update with your documentation)
├── screenshots/
│   ├── 01-instance-running.png
│   ├── 02-security-group-rules.png
│   ├── 03-ssh-connection.png
│   ├── 04-web-server-browser.png
│   └── 05-instance-details.png
├── security-group-rules.txt
├── instance-details.txt
└── reflection.md
```

## 📝 What to Include

### 1. README.md (Update This File!)
Replace this template with:
- Your name and date
- Lab completion summary
- Instance details (ID, type, public IP)
- Security group configuration
- Step-by-step process you followed
- Challenges faced and solutions
- Screenshots with descriptions

### 2. Screenshots Folder
Include all required screenshots showing:
- EC2 instance in "running" state
- Security group inbound/outbound rules
- Successful SSH connection
- Web browser showing your served webpage
- EC2 instance details page

### 3. security-group-rules.txt
Copy/paste your security group rules:
```
Inbound Rules:
[Your inbound rules here]

Outbound Rules:
[Your outbound rules here]
```

### 4. instance-details.txt
Document your instance configuration:
```
Instance ID: i-xxxxx
Instance Type: t2.micro
AMI ID: ami-xxxxx
Public IP: x.x.x.x
Private IP: x.x.x.x
Availability Zone: us-east-1a
Security Group: sg-xxxxx
Key Pair: your-keypair-name
```

### 5. reflection.md
Answer these questions:
- What was the most challenging part of this lab?
- How do security groups work?
- Why is SSH key-based authentication important?
- What would you do differently next time?

## 🚀 Getting Started

1. Clone this repository
2. Complete the lab following the instructions in the course
3. Add your screenshots to the `screenshots/` folder
4. Update this README with your documentation
5. Create the other required files
6. Commit and push your changes
7. Submit the repository URL

## ✅ Submission Checklist

- [ ] README.md updated with your lab documentation
- [ ] All 5 screenshots included in `screenshots/` folder
- [ ] security-group-rules.txt created with your SG rules
- [ ] instance-details.txt created with your instance info
- [ ] reflection.md created with thoughtful answers
- [ ] All files committed to the repository
- [ ] Repository URL submitted on course platform

## 📚 Resources

- [EC2 User Guide](https://docs.aws.amazon.com/ec2/)
- [Security Groups Guide](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
- [SSH Connection Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)

---

**Good luck with your first EC2 instance!** 🚀

*Remember to stop or terminate your instance when done to avoid unnecessary charges.*
