# 🎮 Tic Tac Toe - CI/CD Pipeline with Jenkins, Docker & AWS EC2

## 📌 Project Overview

This project demonstrates a complete Continuous Integration and Continuous Deployment (CI/CD) pipeline for a Tic Tac Toe web application using Jenkins, Docker, Docker Hub, and AWS EC2.

The application consists of:

- 🎨 Frontend (HTML, CSS, JavaScript)
- ⚙️ Backend (Flask REST API)

The application is containerized using Docker and automatically deployed to an AWS EC2 instance through a Jenkins pipeline whenever new changes are pushed to the GitHub repository.

---

# 🏗️ Architecture

```text
Developer
    │
    ▼
GitHub Repository
    │
    ▼
GitHub Webhook
    │
    ▼
Jenkins Pipeline
    │
    ├── Pull Latest Code
    ├── Build Docker Images
    ├── Push Images to Docker Hub
    └── Deploy Application on AWS EC2
            │
            ▼
       Docker Containers
            │
            ▼
          Browser
```

---

# 🚀 Technologies Used

- AWS EC2
- Jenkins
- Docker
- Docker Hub
- Git & GitHub
- GitHub Webhooks
- Python
- Flask
- HTML
- CSS
- JavaScript
- Linux (Ubuntu)

---

# ✨ Features

- Interactive Tic Tac Toe Game
- Flask REST API
- Dockerized Application
- Jenkins CI/CD Pipeline
- GitHub Webhook Integration
- Automated Docker Image Build
- Docker Hub Integration
- Automated Deployment on AWS EC2

---

# 📂 Project Structure

```text
tic-tac-toe/
│
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   └── Dockerfile
│
├── docker-compose.yml
├── Jenkinsfile
└── README.md
```

---

# 🔄 CI/CD Workflow

1. Developer pushes code to GitHub.
2. GitHub Webhook triggers the Jenkins pipeline.
3. Jenkins pulls the latest source code.
4. Docker images are built automatically.
5. Docker images are pushed to Docker Hub.
6. Jenkins deploys the latest application on the AWS EC2 instance.
7. Users can access the updated application through the browser.

---

# 📸 Screenshots

## Home Screen 

![Home](screenshots/game-homepage.png)

---

## Jenkins Pipeline

![Jenkins Pipeline](screenshots/jenkins-pipeline.png)

---

## Docker Containers

![Docker Container](screenshots/container-running.png)

--- 
## Images 

![Docker Images](screenshots/game-images.png)

---

## Running Docker Containers

```bash
docker ps
```

--- 

# ⚙️ Deployment Steps

Clone the repository

```bash
git clone https://github.com/your-username/tic-tac-toe.git
cd tic-tac-toe
```

Build Docker Images

```bash
docker build -t your-dockerhub/frontend ./frontend
docker build -t your-dockerhub/backend ./backend
```

Run Containers

```bash
docker-compose up -d
```

---

# 📚 Learning Outcomes

- Building CI/CD pipelines using Jenkins
- Docker image creation and management
- Docker Hub integration
- GitHub Webhook automation
- Deploying containerized applications on AWS EC2
- Continuous Integration and Continuous Deployment best practices

---

# 🔮 Future Improvements

- Deploy using Kubernetes
- Add HTTPS with Nginx Reverse Proxy
- Integrate Prometheus & Grafana
- Implement Blue-Green Deployment

---

## ☸️ Kubernetes Deployment

Along with Docker-based deployment, this project was also deployed locally on Kubernetes using Minikube with the Docker driver.

The application was deployed using Kubernetes Deployments, Services, and Ingress to manage communication between the frontend and backend.

### Kubernetes Components Used

- **Minikube:** Local Kubernetes cluster.
- **Docker Driver:** Runs Minikube using Docker.
- **Deployments:** Manages frontend and backend pods.
- **Services:** Provides network communication to the application components.
- **ConfigMaps / Secrets:** Kubernetes configuration and sensitive configuration management.
- **Ingress:** Routes incoming HTTP traffic to the frontend and backend services.

### Kubernetes Architecture

```text
                 Browser
                    |
                    v
             NGINX Ingress
                    |
          +---------+---------+
          |                   |
          v                   v
    Frontend Service     Backend Service
          |                   |
          v                   v
    Frontend Pods         Backend Pods
    (HTML/CSS/JS)         (Flask API)
                              |
                              v
                         /move API
```

### Kubernetes Deployment Steps

**1. Start Minikube**

Start a local Kubernetes cluster using Docker as the driver.

```bash
minikube start --driver=docker
```

**2. Check Kubernetes Nodes**

```bash
kubectl get nodes
```

**3. Deploy the Application**

Apply the Kubernetes configuration files.

```bash
kubectl apply -f k8s/
```

**4. Check Deployments and Pods**

```bash
kubectl get deployments
kubectl get pods
```

**5. Check Kubernetes Services**

```bash
kubectl get services
```

**6. Configure Ingress**

NGINX Ingress was used to route requests based on the application URL.

```bash
kubectl get ingress
```

The Ingress routes:
- `/` → Frontend Service
- `/move` → Backend Service

**7. Access the Application Locally**

Since Minikube was running with the Docker driver on Windows, I used port forwarding to access the Ingress controller.

```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

For local testing, the Windows hosts file was configured with:

```text
127.0.0.1 samidhawani.in
```

The application was then accessed through:

```text
http://samidhawani.in:8080/
```

### Testing Backend API

I tested the Flask backend API through the Ingress route using PowerShell.

```powershell
$body = '{"board":["X","","","","X","","","","X"]}'

Invoke-RestMethod `
  -Uri "http://127.0.0.1:8080/move" `
  -Method POST `
  -Headers @{Host="samidhawani.in"} `
  -ContentType "application/json" `
  -Body $body
```

The API returned the winner successfully, confirming that the Ingress routing and backend API were working.

### Kubernetes Screenshots

Add your actual project screenshots here:

**1. Kubernetes Pods**

![Kubernetes Pods](screenshots/kubernetes-pods.png)

**2. Kubernetes Services**

![Kubernetes Services](screenshots/kubernetes-services.png)

**3. Ingress Configuration**

![Kubernetes Ingress](screenshots/kubernetes-ingress.png)

**4. Application Running**

![Kubernetes Application](screenshots/application-ui.png)


### Challenges Faced and Troubleshooting

During Kubernetes deployment, I faced an issue where the frontend was accessible but the backend API was returning a 404 error.

I investigated the issue by checking:

- Kubernetes pod status.
- Frontend and backend Services.
- Service endpoints.
- Ingress configuration and routing rules.
- Host-based routing and local network access.

I used `kubectl port-forward` to access the NGINX Ingress controller locally and tested the backend API using PowerShell.

After configuring the local hostname and using the correct Ingress route, both frontend and backend communication worked successfully.

### What I Learned from Kubernetes Deployment

- Deploying multi-container applications on Kubernetes.
- Creating and managing Deployments and Services.
- Understanding Kubernetes networking and service endpoints.
- Configuring NGINX Ingress for path-based routing.
- Debugging frontend and backend connectivity issues.
- Testing REST APIs through Kubernetes Ingress.
- Running and accessing a local Kubernetes cluster using Minikube and Docker.
# 👩‍💻 Author

**Samidha Nitin Wani**

Aspiring Cloud & DevOps Engineer

⭐ If you found this project useful, consider giving it a ⭐ on GitHub!
