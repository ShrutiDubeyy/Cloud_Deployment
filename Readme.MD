# ☀️ Helios CI/CD Platform

### Automated Docker Deployment with GitHub Webhooks

Helios is a lightweight, event-driven **CI/CD platform** that automates the process of deploying an application from a GitHub repository to a live server.

With Helios, a simple:

```bash
git push
```

automatically triggers the deployment pipeline. The system receives a GitHub webhook, clones the latest source code, builds a Docker image, deploys the application in a container, and provides real-time deployment status through a web dashboard.

---

## 📌 Project Overview

Traditional deployment often requires developers to manually:

* Connect to the server using SSH
* Pull the latest source code
* Install or update dependencies
* Stop the existing application
* Start the new application
* Check whether the deployment was successful

This process is time-consuming, inconsistent, and difficult to monitor.

Helios automates these steps using **GitHub Webhooks, Flask, Docker, and React**.

---

## ✨ Key Features

### 🚀 Fully Automated Deployment

A single `git push` triggers the complete deployment workflow:

```text
Git Push
   ↓
GitHub Webhook
   ↓
Ngrok
   ↓
Flask Orchestrator
   ↓
Clone Repository
   ↓
Build Docker Image
   ↓
Stop Old Container
   ↓
Start New Container
   ↓
Application Live
```

The deployment process runs automatically without requiring manual server intervention.

### 🐳 Docker Containerization

The application is packaged inside a Docker container.

This provides:

* Environment consistency
* Application isolation
* Portability
* Easier deployment
* Reduced dependency-related problems

Docker is the core containerization technology used in the project.

### 📊 Real-Time Deployment Dashboard

Helios provides a React-based dashboard for monitoring deployment activity.

Deployment states include:

* `READY`
* `IN_PROGRESS`
* `SUCCESS`
* `FAILED`

This makes it easier to understand the current state of the deployment pipeline.

### 🔔 Event-Driven Architecture

GitHub Webhooks are used to trigger the deployment process whenever code is pushed to the repository.

```text
Event: git push
       ↓
GitHub Webhook
       ↓
Deployment Pipeline
```

This follows an event-driven architecture where an event automatically initiates an action.

---

## 🏗️ System Architecture

```text
                    ┌──────────────────┐
                    │    Developer     │
                    └────────┬─────────┘
                             │
                         git push
                             │
                             ▼
                    ┌──────────────────┐
                    │      GitHub      │
                    │   Repository     │
                    └────────┬─────────┘
                             │
                       Webhook Event
                             │
                             ▼
                    ┌──────────────────┐
                    │      Ngrok       │
                    │ Secure Tunnel    │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Flask            │
                    │ Orchestrator     │
                    │ Port: 5001       │
                    └────────┬─────────┘
                             │
                    ┌────────┴─────────┐
                    │                  │
                    ▼                  ▼
             Clone Repository    Build Docker Image
                                      │
                                      ▼
                              ┌───────────────┐
                              │    Docker     │
                              │   Container   │
                              └───────┬───────┘
                                      │
                                      ▼
                              Application
                              Port: 5002
                                      │
                                      ▼
                              Live Web App
```

The Flask orchestrator listens on port **5001**, while the deployed application runs from the Docker container on port **5002**.

---

## 🔄 Deployment Workflow

### 1. Code Push

The developer pushes new code to the GitHub repository:

```bash
git add .
git commit -m "Update application"
git push
```

### 2. GitHub Webhook

GitHub detects the push event and sends a webhook containing information about the event to the configured endpoint.

### 3. Ngrok Tunnel

Ngrok exposes the locally running Flask server to the public internet through a secure tunnel.

This allows GitHub to communicate with the private virtual machine.

### 4. Flask Orchestrator

The Flask application receives the webhook on:

```text
Port: 5001
```

The webhook is acknowledged immediately, and the deployment process runs in a background thread to prevent webhook timeouts.

### 5. Repository Cloning

The latest version of the GitHub repository is cloned using **GitPython**.

### 6. Docker Image Build

The orchestrator builds a new Docker image containing the application and its required environment.

### 7. Container Deployment

The old application container is stopped and the newly built container is started.

### 8. Application Goes Live

The new containerized application becomes available on:

```text
Port: 5002
```

---

## 🛠️ Technology Stack

| Category         | Technology      | Purpose                                 |
| ---------------- | --------------- | --------------------------------------- |
| Backend          | Python          | Core programming language               |
| Backend          | Flask           | API, webhook handling and orchestration |
| Backend          | GitPython       | Git repository operations               |
| Frontend         | React           | Deployment monitoring dashboard         |
| Frontend         | Tailwind CSS    | Dashboard styling                       |
| Frontend         | HTML5 / JSX     | Web interface                           |
| Containerization | Docker          | Application packaging and deployment    |
| Version Control  | GitHub          | Source code management                  |
| Automation       | GitHub Webhooks | Deployment trigger                      |
| Networking       | Ngrok           | Secure public tunnel                    |
| Platform         | Linux           | Server environment                      |

The technology stack and roles are defined in the project documentation.

---

## ☁️ Cloud & DevOps Concepts

Although the current implementation runs on a local virtual machine, it demonstrates several important cloud and DevOps concepts.

### Infrastructure as a Service — IaaS

The virtual machine acts as a private IaaS environment similar to a cloud VM such as AWS EC2 or Google Compute Engine.

The server provides control over:

* Operating system
* Installed software
* Docker
* Application environment

### Containerization as a Service — CaaS

Docker packages the application into a lightweight, isolated container.

This demonstrates the fundamental principles behind container-based cloud services such as:

* Amazon ECS
* Google Kubernetes Engine
* Azure Container Instances

### Event-Driven Architecture

GitHub Webhooks demonstrate an event-driven architecture:

```text
Event → Action

git push → Deployment
```

This is conceptually similar to event-triggered cloud services such as AWS Lambda and Google Cloud Functions.

### Continuous Deployment

The project automates the **Continuous Deployment (CD)** portion of CI/CD by automatically deploying new code whenever changes are pushed to the repository.

---

## 📂 Suggested Project Structure

```text
helios-ci-cd/
│
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   └── ...
│
├── frontend/
│   ├── src/
│   ├── package.json
│   └── ...
│
├── Dockerfile
├── docker-compose.yml
├── README.md
└── .gitignore
```

> Adjust the structure above to match the actual folders and files in your repository.

---

## ⚙️ Basic Setup

### Prerequisites

Make sure the following are installed:

* Python
* Git
* Docker
* Node.js and npm
* Linux/Ubuntu environment
* Ngrok account/application

### Clone the Repository

```bash
git clone <your-repository-url>
cd <your-repository-name>
```

### Backend Setup

Create a Python virtual environment:

```bash
python3 -m venv venv
```

Activate it:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Start Flask Orchestrator

```bash
python app.py
```

The orchestrator runs on:

```text
http://localhost:5001
```

### Start Ngrok

Expose the Flask server:

```bash
ngrok http 5001
```

Use the generated public URL as the GitHub webhook endpoint.

---

## 🔗 GitHub Webhook Configuration

In the GitHub repository:

```text
Settings
   ↓
Webhooks
   ↓
Add webhook
```

Configure the webhook URL using your Ngrok endpoint.

For example:

```text
https://<ngrok-url>/webhook
```

The webhook should be configured to trigger when code is pushed.

---

## 📊 Deployment Status

The dashboard provides real-time deployment information.

| Status        | Meaning                           |
| ------------- | --------------------------------- |
| `READY`       | System is ready for deployment    |
| `IN_PROGRESS` | Deployment is currently running   |
| `SUCCESS`     | Deployment completed successfully |
| `FAILED`      | Deployment encountered an error   |

---

## 🔐 Security Considerations

The current project is a proof-of-concept implementation.

For production usage, additional security mechanisms should be implemented, including:

* GitHub webhook signature verification
* Dashboard authentication
* Authorization and role management
* Secure environment variables
* HTTPS
* Restricted Docker permissions
* Server firewall configuration
* Secure secret management

---

## 🚀 Future Scope

The project can be extended into a production-ready CI/CD platform.

### Multi-Repository Support

Allow users to add and manage multiple GitHub repositories directly from the dashboard.

### Persistent Deployment History

Add a database such as SQLite or PostgreSQL to store:

* Deployment status
* Timestamps
* Commit information
* Deployment history
* Rollback information

### User Authentication

Add authentication and authorization to control access to the dashboard and deployment functionality.

### Cloud Deployment

Move the platform from the local virtual machine to a cloud provider such as AWS EC2 or DigitalOcean.

A static public IP can eliminate the dependency on Ngrok and provide a stable webhook endpoint.

---

## 🎯 Project Objectives

The main objectives of Helios are:

1. Automate application deployment.
2. Reduce manual deployment steps.
3. Use Docker for consistent application environments.
4. Implement event-driven deployment using GitHub Webhooks.
5. Provide real-time deployment monitoring.
6. Demonstrate practical cloud and DevOps concepts.
7. Build a foundation that can be extended into a production CI/CD platform.

---

## 📸 Screenshots

Add your project screenshots here:

```text
docs/
├── dashboard.png
├── deployment-success.png
├── github-webhook.png
└── docker-container.png
```

Example:

```markdown
![Helios Dashboard](docs/dashboard.png)
```

---

## 👩‍💻 Author

**Shruti Dubey**

GitHub:
`https://github.com/ShrutiDubeyy`

---

## ⭐ Conclusion

Helios demonstrates how modern DevOps practices can automate the journey from **source code to a running application**.

The project combines:

```text
GitHub
   +
Webhooks
   +
Flask
   +
Docker
   +
React
   +
Linux
   +
Ngrok
   =
Automated CI/CD Deployment
```

It provides a practical foundation for understanding **CI/CD, containerization, event-driven architecture, IaaS, CaaS, and cloud-native deployment practices**.
