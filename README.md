# ☁️ AWS Cloud Portfolio — EC2 Deployed Website

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Web_Server-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![HTML](https://img.shields.io/badge/HTML5-CSS3-E34F26?style=for-the-badge&logo=html5&logoColor=white)

> A personal AWS Cloud Learning Portfolio website, deployed on an AWS EC2 instance using Nginx web server on Ubuntu 24.04 LTS.

---

## 🌐 Live Demo

**URL:** [http://13.206.195.141](http://13.206.195.141)

> Hosted on AWS EC2 (Mumbai Region — ap-south-1)

---

## 📸 Project Overview

This project is a fully responsive, dark-themed portfolio website that showcases my AWS cloud learning journey. It was manually deployed on an AWS EC2 instance — demonstrating real-world cloud deployment skills.

The website includes:
- **Hero section** — Introduction with call-to-action buttons
- **About section** — Background and stats
- **AWS Services section** — Services I am actively learning
- **Roadmap section** — My AWS learning journey timeline
- **Skills section** — Technical skills
- **Goals section** — Career goals and targets
- **Contact section** — Ways to connect

---

## 🏗️ Architecture

```
User Browser
     │
     ▼
AWS EC2 Instance (t2.micro — Free Tier)
     │
     ▼
Nginx Web Server (Port 80)
     │
     ▼
Portfolio Website (HTML + CSS + JS)
```

---

## ☁️ AWS Services Used

| Service | Purpose |
|---|---|
| **EC2 (t2.micro)** | Virtual server to host the website |
| **Security Groups** | Firewall — allowed HTTP (80) and SSH (22) |
| **Key Pair (RSA)** | Secure SSH access to the instance |
| **Elastic Public IP** | Public IP to access the website |
| **S3** | Static file storage (previous project) |
| **CloudWatch** | Billing alarm to monitor AWS costs |
| **IAM** | Secure user access management |

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling, animations, responsive design |
| JavaScript | Smooth scroll, navbar effects, button animations |
| Nginx | Web server to serve the website |
| Ubuntu 24.04 LTS | EC2 instance operating system |
| Git | Version control and deployment from GitHub |

---

## 🚀 Deployment Steps

### 1. Launch EC2 Instance
- AMI: Ubuntu Server 24.04 LTS (Free Tier eligible)
- Instance type: t2.micro (Free Tier eligible)
- Security Group: HTTP port 80 open, SSH port 22 restricted to my IP
- Key Pair: RSA `.pem` key created for SSH access

### 2. Connect to EC2 via SSH
```bash
chmod 400 ~/.ssh/Proj1.pem
ssh -i ~/.ssh/Proj1.pem ubuntu@13.206.195.141
```

### 3. Install Nginx Web Server
```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```

### 4. Deploy Website from GitHub
```bash
cd /var/www/html
sudo rm -f index.nginx-debian.html
sudo git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME .
```

### 5. Verify Deployment
Open browser and navigate to:
```
http://13.206.195.141
```

---

## 💡 Key Concepts Demonstrated

- **Cloud Computing** — Provisioning and managing a virtual server on AWS
- **Linux Administration** — Installing and configuring software on Ubuntu
- **Web Server Configuration** — Setting up and managing Nginx
- **Network Security** — Configuring Security Groups and SSH access
- **CI/CD basics** — Deploying directly from GitHub to EC2
- **Cost Management** — Using Free Tier and setting billing alarms
- **IAM Best Practices** — Using IAM user instead of root account

---

## 📁 Project Structure

```
├── index.html       # Main HTML file
├── style.css        # Stylesheet with animations and responsive design
├── script.js        # JavaScript for scroll effects and interactions
└── README.md        # Project documentation
```

---

## ⚠️ Free Tier Notice

This project was built entirely within the **AWS Free Tier**:
- EC2 t2.micro — 750 hrs/month free
- No Load Balancer (to avoid charges)
- Billing alarm set at $0 threshold

---

## 👨‍💻 Author

**Thaneshwar K**
- AWS Fresher | Cloud Enthusiast
- Currently learning: EC2, S3, IAM, CloudWatch

---

## 📌 Related Projects

- [AWS S3 Static Website Hosting](#) — Previous project using S3

---

*This project is part of my AWS learning journey. Built to demonstrate real-world cloud deployment skills for fresher roles.*
