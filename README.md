# 🚀 Two-Tier Flask App — Full DevOps CI/CD Pipeline on AWS

> A production-style DevOps project that deploys a Two-Tier Flask + MySQL web application on AWS EC2 with a fully automated CI/CD pipeline using Jenkins, Docker, and GitHub Webhooks.

---

## 📌 Table of Contents

- [What This Project Does](#what-this-project-does)
- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How the CI/CD Pipeline Works](#how-the-cicd-pipeline-works)
- [Phase-by-Phase Setup Guide](#phase-by-phase-setup-guide)
  - [Phase 1 — AWS EC2 Setup](#phase-1--aws-ec2-setup)
  - [Phase 2 — Install Dependencies](#phase-2--install-dependencies)
  - [Phase 3 — Install Jenkins](#phase-3--install-jenkins)
  - [Phase 4 — Configure GitHub Repo](#phase-4--configure-github-repo)
  - [Phase 5 — Jenkins Pipeline](#phase-5--jenkins-pipeline)
  - [Phase 6 — GitHub Webhook](#phase-6--github-webhook)
- [Key Files Explained](#key-files-explained)
- [Environment Variables](#environment-variables)
- [Common Errors & Fixes](#common-errors--fixes)
- [What I Changed from the Original](#what-i-changed-from-the-original)
- [Credits](#credits)

---

## What This Project Does

This project runs a simple Flask web application where users can submit and view messages. The app stores data in a MySQL database. Both services run in separate Docker containers on an AWS EC2 instance.

The highlight is the **CI/CD pipeline** — every time you push code to GitHub, Jenkins automatically pulls the latest code, rebuilds the Docker image, and redeploys the app. Zero manual steps after the initial setup.

---

## Architecture Overview

```
Developer Machine
      │
      │  git push
      ▼
  GitHub Repo
      │
      │  webhook (POST to Jenkins on every push)
      ▼
  Jenkins on EC2 (port 8080)
      │
      ├── Stage 1: Clone latest code from GitHub
      ├── Stage 2: docker build -t flask-app:latest .
      └── Stage 3: docker compose down → docker compose up -d
                          │
               ┌──────────┴──────────┐
               ▼                     ▼
     Flask Container           MySQL Container
     (port 5000)               (port 3306)
               │                     │
               └──────────┬──────────┘
                    two-tier network
                    (containers talk to
                     each other by name)
                          │
                          ▼
              http://<ec2-public-ip>:5000
                    (Live App)
```

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| AWS EC2 (Ubuntu 22.04) | Cloud server to host everything |
| Docker | Containerize the Flask app |
| Docker Compose | Run Flask + MySQL together |
| Jenkins | Automation server — the CI/CD brain |
| Python 3.9 / Flask | The web application |
| MySQL | Database to store messages |
| GitHub | Source code + version control |
| GitHub Webhooks | Auto-trigger Jenkins on every push |

---

## Project Structure

```
Two-Tier-Flask-App/
│
├── app.py                  # Flask application — routes, DB connection
├── requirement.txt         # Python packages (Flask, mysql-connector)
├── Dockerfile              # How to build the Flask container image
├── docker-compose.yml      # Runs Flask + MySQL as a system
├── Jenkinsfile             # CI/CD pipeline definition (3 stages)
├── message.sql             # SQL script to create the messages table
│
└── templates/
    └── index.html          # Frontend — rebuilt with modern dark UI
```

---

## How the CI/CD Pipeline Works

The `Jenkinsfile` defines 3 stages that Jenkins runs automatically on every push:

```groovy
pipeline {
    agent any
    stages {

        stage('Clone Code') {
            // Pulls latest code from GitHub onto EC2
            steps {
                git branch: 'main', url: 'https://github.com/CH-Nithin-Reddy/Two-Tier-Flask-App.git'
            }
        }

        stage('Build Docker Image') {
            // Builds a fresh Flask container image from Dockerfile
            steps {
                sh 'docker build -t flask-app:latest .'
            }
        }

        stage('Deploy with Docker Compose') {
            // Stops old containers, starts fresh ones
            steps {
                sh 'docker compose down || true'
                sh 'docker compose up -d --build'
            }
        }

    }
}
```

**Full automated flow:**
1. You push code → GitHub detects it
2. GitHub fires a webhook POST to `http://<ec2-ip>:8080/github-webhook/`
3. Jenkins receives it and auto-triggers a new build
4. Stage 1 clones the latest code onto EC2
5. Stage 2 builds a new Docker image using the Dockerfile
6. Stage 3 stops old containers and starts fresh ones via Docker Compose
7. App is live at `http://<ec2-ip>:5000` within ~2 minutes

---

## Phase-by-Phase Setup Guide

If you're setting this up from scratch, follow these phases in order.

---

### Phase 1 — AWS EC2 Setup

1. Launch an EC2 instance — Ubuntu 22.04 LTS, t2.micro
2. Create a key pair (.pem file) and save it
3. Configure Security Group inbound rules:

| Port | Purpose |
|------|---------|
| 22 | SSH access |
| 80 | HTTP |
| 5000 | Flask app |
| 8080 | Jenkins UI |

4. SSH into EC2:
```bash
chmod 400 /path/to/key.pem
ssh -i /path/to/key.pem ubuntu@<ec2-public-ip>
```

---

### Phase 2 — Install Dependencies

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Git, Docker, Docker Compose
sudo apt install git docker.io docker-compose-v2 -y

# Start and enable Docker
sudo systemctl start docker
sudo systemctl enable docker

# Add ubuntu user to docker group (no sudo needed for docker commands)
sudo usermod -aG docker $USER
newgrp docker
```

---

### Phase 3 — Install Jenkins

> ⚠️ Use the 2025 method below. The old guides use outdated GPG keys and Java versions that no longer work.

```bash
# Install fontconfig + Java 21 (Jenkins now requires Java 21)
sudo apt install fontconfig openjdk-21-jdk -y

# Verify Java
java -version   # should show openjdk 21

# Add the updated Jenkins GPG key (2026 key — not the old 2023 one)
curl -fsSL https://pkg.origin.jenkins.io/debian-stable/jenkins.io-2026.key | \
  sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null

# Add Jenkins repository
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.origin.jenkins.io/debian-stable/ binary/" | \
  sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

# Install Jenkins
sudo apt update
sudo apt install jenkins -y

# Start and enable Jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins

# Give Jenkins permission to run Docker
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins

# Get the initial unlock password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open browser → `http://<ec2-ip>:8080` → paste the password → Install suggested plugins → Create admin user.

---

### Phase 4 — Configure GitHub Repo

1. Clone or fork this repo to your GitHub account
2. Open `Jenkinsfile` and update the git URL to your own repo:

```groovy
git branch: 'main', url: 'https://github.com/YOUR-USERNAME/Two-Tier-Flask-App.git'
```

3. Commit the change to `main`

---

### Phase 5 — Jenkins Pipeline

1. Jenkins Dashboard → New Item → name it → select **Pipeline** → OK
2. Scroll to Pipeline section:
   - Definition: `Pipeline script from SCM`
   - SCM: `Git`
   - Repository URL: your GitHub repo URL
   - Branch: `*/main`
   - Script Path: `Jenkinsfile`
3. Click Save → click **Build Now**
4. Watch the Stage View — all 3 stages should go green ✅

Verify containers are running on EC2:
```bash
docker ps
# Should show: two-tier-app (Flask) and mysql both running
```

Open `http://<ec2-ip>:5000` — app is live 🎉

---

### Phase 6 — GitHub Webhook

This makes Jenkins build automatically on every git push.

**Jenkins side:**
- Go to your pipeline job → Configure → Build Triggers
- ✅ Check: `GitHub hook trigger for GITScm polling`
- Save

**GitHub side:**
- Your repo → Settings → Webhooks → Add webhook
- Payload URL: `http://<ec2-ip>:8080/github-webhook/`
- Content type: `application/json`
- Events: `Just the push event`
- Click Add webhook

A green tick ✅ next to the webhook = Jenkins received the test ping successfully.

---

## Key Files Explained

### `Dockerfile`
Builds the Flask container image from `python:3.9-slim`. Installs system dependencies needed for `mysql-connector`, copies the app code, and starts Flask on port 5000.

### `docker-compose.yml`
Defines two services:
- **mysql** — uses the official MySQL image, creates the `devops` database, persists data via a named volume so data survives container restarts
- **flask** — builds from the Dockerfile, connects to MySQL using environment variables, depends on MySQL starting first

Both services share a custom `two-tier` Docker network so they can reach each other by service name (`mysql`) instead of IP address.

### `Jenkinsfile`
Three-stage pipeline: Clone → Build → Deploy. Lives in the repo so the CI/CD definition is version-controlled alongside the application code (Pipeline as Code).

### `app.py`
Flask app with two routes:
- `GET /` — fetches all messages from MySQL and renders `index.html`
- `POST /` — receives form submission, saves message to MySQL, redirects back

Database credentials are read from environment variables injected by Docker Compose — never hardcoded.

---

## Environment Variables

These are set in `docker-compose.yml` and injected into the Flask container at runtime:

| Variable | Value | Description |
|----------|-------|-------------|
| `MYSQL_HOST` | `mysql` | Hostname — resolves to MySQL container on the two-tier network |
| `MYSQL_USER` | `root` | MySQL username |
| `MYSQL_PASSWORD` | `root` | MySQL password |
| `MYSQL_DB` | `devops` | Database name |

---

## Common Errors & Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `Got permission denied while trying to connect to the Docker daemon` | Jenkins user not in docker group | `sudo usermod -aG docker jenkins && sudo systemctl restart jenkins` |
| `NO_PUBKEY` during apt update | Outdated Jenkins GPG key | Use the 2026 key from `pkg.origin.jenkins.io` (see Phase 3) |
| Jenkins fails to start | Wrong Java version | Install `openjdk-21-jdk`, not 17 |
| `fatal: repository not found` in pipeline | Wrong URL in Jenkinsfile | Update git URL to your own repo |
| `fatal: detected dubious ownership` | Accessing jenkins workspace as ubuntu user | `git config --global --add safe.directory /var/lib/jenkins/workspace/<job-name>` |
| `Authentication failed` on git push | Using password instead of PAT | Generate a Personal Access Token on GitHub and use it as the password |
| Webhook shows red ✗ on GitHub | Port 8080 not open in EC2 security group | Add inbound rule for port 8080 in AWS Security Group |

---

## What I Changed from the Original

This project is based on the original work by [Prashant Gohel](https://github.com/prashantgohel321/DevOps-Project-Two-Tier-Flask-App). Here's what I added and changed:

- **Rebuilt the entire frontend** (`templates/index.html`) from scratch with a modern dark-themed UI — hero section, about me card, tech stack grid, CI/CD pipeline flow visualization, and a styled message form
- **Set up the full Jenkins CI/CD pipeline** from scratch on a fresh AWS EC2 instance
- **Configured GitHub Webhooks** for zero-touch auto-deployment on every push
- **Debugged and fixed** Jenkins installation issues caused by outdated official documentation (wrong Java version + expired GPG key)
- **Personalized** all app content with my own details

---

## Credits

Original project by **Prashant Gohel** → [github.com/prashantgohel321](https://github.com/prashantgohel321)

Built and extended by **CH Nithin Reddy** — Student | Aspiring Cloud & DevOps Engineer
