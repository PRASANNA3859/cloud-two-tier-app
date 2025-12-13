# Two-Tier Web Application Deployment on AWS

## Overview

This project demonstrates the deployment of a **two-tier web application** on **AWS EC2** using **Terraform**, **Docker**, and **Bash automation**.

The main goal of this project is to showcase **cloud infrastructure provisioning**, **containerized application deployment**, and **basic DevOps automation practices** at a beginner level.

---

## Architecture

User
↓
Browser
↓
Nginx (Web Server)
↓
Flask Application (Backend)

yaml
Copy code

All components are deployed on a single AWS EC2 instance and run inside Docker containers.

---

## Technology Stack

- **Cloud Provider**: AWS (EC2)
- **Infrastructure as Code**: Terraform
- **Containerization**: Docker
- **Automation**: Bash (user_data scripts)
- **Backend**: Python Flask
- **Web Server**: Nginx

---

## Project Features

- Automated AWS EC2 provisioning using Terraform  
- Zero manual server configuration using Bash scripts  
- Dockerized Flask application served via Nginx  
- Simple and beginner-friendly two-tier architecture  
- Reproducible and consistent deployments  

---

## Deployment Flow

1. Terraform provisions AWS EC2 and security groups  
2. A Bash `user_data` script installs Docker on the EC2 instance  
3. Docker builds and runs the application container  
4. The application becomes accessible via the EC2 public IP  

---

## Accessing the Application

After successful deployment, open the application in a browser:

http://<EC2_PUBLIC_IP>

yaml
Copy code

---

## Learning Objectives

- Understand Infrastructure as Code using Terraform  
- Deploy Dockerized applications on AWS EC2  
- Automate server setup using Bash  
- Learn basic two-tier application architecture  
- Gain hands-on experience with cloud deployments  

---

## Attribution

This project is **based on open-source work** from the following repository:

- https://github.com/tiangolo/uwsgi-nginx-flask-docker  

The original project is licensed under the **Apache License 2.0**.  
This repository adapts the base image for **learning and cloud deployment purposes**.

---

## License

This project is licensed under the **Apache License 2.0**.

---

## Disclaimer

This project is intended for **learning and portfolio purposes only**.

It does **not** claim:
- Production-ready architecture  
- High availability or autoscaling  
- Kubernetes or advanced orchestration  

---

## Interview Explanation (Short)

> “This project deploys a two-tier Flask application on AWS EC2 using Terraform for infrastructure provisioning, Docker for containerization, and Bash for automation.”
