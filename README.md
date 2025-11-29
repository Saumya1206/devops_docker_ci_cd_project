🚀 DevOps CI/CD Project with Docker & GitHub Actions
A Complete DevOps Pipeline • Dockerized Application • Automated CI • Test Integration

Author: Saumya Kumari (B.Tech CSE, Bennett University)

🏆 Project Highlights










This project demonstrates a complete DevOps workflow, showcasing how modern applications are built, tested, containerized, and automated using Docker and GitHub Actions.

It is designed as a clean, industry-style CI/CD project ideal for academic submission, learning, or portfolio display.

📘 Table of Contents

Overview

Architecture

Features

Tech Stack

Project Structure

Running Locally

Docker Instructions

CI/CD Pipeline

Screenshots

Future Enhancements

Author

📌 Overview

This repository contains a simple Node.js application designed to demonstrate:

✔ How to package an application into a Docker Image
✔ How to automate builds & tests using GitHub Actions CI
✔ How to run containers using Docker Compose
✔ How to structure a clean, maintainable DevOps project

The goal is to simulate a real production-ready pipeline used in DevOps and SRE environments.

🏗️ Architecture
                 ┌──────────────────────────┐
                 │      GitHub Repo         │
                 │  (Source Code + CI/CD)   │
                 └─────────────┬────────────┘
                               │ Push/PR
                               ▼
                  ┌─────────────────────────┐
                  │    GitHub Actions CI    │
                  │  - Install Dependencies │
                  │  - Run Tests            │
                  │  - Build Docker Image   │
                  └─────────────┬───────────┘
                                │
                                ▼
                   ┌────────────────────────┐
                   │      Docker Engine     │
                   │  Run Application Image │
                   └─────────────┬──────────┘
                                │
                                ▼
                    ┌────────────────────────┐
                    │   Running Application   │
                    │   http://localhost:3000 │
                    └────────────────────────┘

✨ Features
🐳 Docker Containerization

Fully containerized Node.js app

Lightweight image

Works anywhere: Windows / Linux / Mac

⚙️ CI Pipeline (GitHub Actions)

Auto-triggered on every push

Installs packages

Runs Jest tests

Builds Docker image

Ensures high code quality

🧪 Jest Test Integration

Includes sample unit test

Demonstrates test automation in pipelines

📁 Clean Folder Structure

Easy to understand

Clear separation of logic, tests, and configs

🧰 Tech Stack
Technology	Purpose
Node.js + Express	Backend application
Docker	Containerization
Docker Compose	Multi-service orchestration
GitHub Actions	Continuous Integration
Jest	Automated testing
YAML	Workflow configuration
📂 Project Structure
.
├── src/
│   ├── app.js
│   └── tests/
│       └── app.test.js
├── Dockerfile
├── docker-compose.yml
├── package.json
├── README.md
└── .github/
    └── workflows/
        └── ci.yml

🧪 Running Locally
Install packages
npm install

Start the application
npm start

Run tests
npm test

🐳 Docker Instructions
Build Image
docker build -t devops-demo .

Run Container
docker run -p 3000:3000 devops-demo

Or use Docker Compose
docker-compose up --build

🔄 CI/CD Pipeline

GitHub Actions Workflow:

.github/workflows/ci.yml


The pipeline includes:

✔ Checkout code
✔ Setup Node.js
✔ Install dependencies
✔ Run Jest tests
✔ Build Docker image
✔ Show build results

This ensures code is always tested & verified before deployment.


🚀 Future Enhancements

Planned improvements:

Add CD Pipeline (Docker Hub or AWS)

Add Kubernetes deployment

Add SonarQube code quality checks

Add Monitoring (Prometheus + Grafana)
