# DevOps Documentation

## Project: DevOps Assessment Application

This document explains the DevOps implementation of the **DevOps Assessment Application**, covering containerization, CI/CD pipeline, and AWS deployment.

---

## 🔹 Project Overview

This is a simple full-stack web application consisting of:

* **Backend:** Django (Python)
* **Frontend:** React (Vite)
* **Containerization:** Docker & Docker Compose
* **CI/CD:** GitHub Actions
* **Cloud Platform:** AWS EC2

The goal of this project is to demonstrate real-world DevOps practices such as automation, container orchestration, and cloud deployment.

---

## 🔹 Architecture Overview

```
User
  ↓
React Frontend (Docker Container)  →  Django Backend (Docker Container)
  ↓                                      ↓
Port 3000                           Port 8000
  ↓                                      ↓
AWS EC2 Instance (Docker + Docker Compose)
```

---

## 🔹 Phase 1: Containerization

### Backend (Django)

* Dockerized using a custom **Dockerfile**
* Runs Django development server on port **8000**

### Frontend (React)

* Dockerized using **Nginx** to serve the production build
* Exposed on port **3000**

### Docker Compose

Docker Compose is used to:

* Run frontend and backend containers together
* Manage networking between containers
* Expose required ports

Command used:

```
docker-compose up -d
```

---

## 🔹 Phase 2: CI/CD Pipeline (GitHub Actions)

### Workflow Overview

* Triggered on **push to main branch**
* Builds Docker images
* Connects to AWS EC2 using SSH
* Pulls latest code
* Restarts containers using Docker Compose

### Benefits

* Automated deployment
* No manual server intervention
* Faster and reliable releases

---

## 🔹 Phase 3: AWS Deployment

### EC2 Setup

* Amazon Linux / Ubuntu EC2 instance
* Docker & Docker Compose installed
* Security Group allows:

  * Port **22** (SSH)
  * Port **3000** (Frontend)
  * Port **8000** (Backend)

### Deployment Process

* Code is cloned on EC2
* Containers are started using Docker Compose
* Application becomes accessible via EC2 public IP

---

## 🔹 Environment Variables & Secrets

* SSH private key stored securely
* GitHub Secrets used for:

  * EC2_HOST
  * EC2_USER
  * SSH_PRIVATE_KEY

Sensitive files are excluded using `.gitignore`.

---

## 🔹 Troubleshooting

**Containers not running:**

```
docker ps
```

**Restart containers:**

```
docker-compose down
docker-compose up -d
```

**Check logs:**

```
docker logs <container_name>
```

---

## 🔹 Key Learnings

* Practical Docker & Docker Compose usage
* CI/CD automation with GitHub Actions
* Real-world AWS EC2 deployment
* DevOps workflow from code to production

---

## 🔹 Future Improvements

* Use Terraform for infrastructure provisioning
* Add HTTPS with Nginx & SSL
* Use AWS ECR instead of Docker Hub
* Implement monitoring (CloudWatch / Prometheus)

---

## 🔹 Author

**Kamlesh Kishor Aglave**
DevOps / Cloud Enthusiast

GitHub: [https://github.com/Kamleshaglave](https://github.com/Kamleshaglave)
