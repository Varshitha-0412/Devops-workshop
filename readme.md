# Flask Registration App – Kubernetes & Selenium

## 📌 Project Overview
A Flask-based registration application containerized with Docker, deployed on Kubernetes,
and tested using Selenium automation.

## 🧱 Tech Stack
- Python
- Flask
- Docker
- Kubernetes (Docker Desktop)
- Selenium
- Git

## 🚀 Features
- Registration form
- Kubernetes NodePort service
- Automated Selenium testing

## ▶️ Run Instructions
```bash
docker build -t flask-reg-app .
kubectl apply -f k8s-deploy.yaml