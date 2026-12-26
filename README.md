# 🚀 Company Website – Jenkins CI/CD Project

## 📌 Project Overview

This project demonstrates an automated **CI/CD (Continuous Integration and Continuous Deployment) pipeline** using Jenkins, Docker, GitHub, Docker Hub, and AWS EC2.

The pipeline automatically fetches source code from GitHub, builds a Docker image, pushes the image to Docker Hub, and deploys the website on a separate AWS EC2 deployment server.

The project uses a three-server architecture consisting of a Jenkins Controller, Build Server, and Deployment Server.

## 🛠️ Technologies Used

- **AWS EC2** – Cloud infrastructure
- **Ubuntu Linux** – Operating system
- **Jenkins** – CI/CD automation
- **GitHub** – Source code management
- **Docker** – Containerization
- **Docker Hub** – Docker image registry
- **Nginx** – Web server
- **HTML & CSS** – Website development

## 🏗️ Project Architecture

### Three-Server Architecture

1. **Jenkins Controller**
   - Manages Jenkins jobs and pipeline execution.
   - Connects to the build and deployment agents.
   - Coordinates the CI/CD workflow.

2. **Build Server**
   - Fetches source code from GitHub.
   - Builds the Docker image.
   - Pushes the image to Docker Hub.

3. **Deployment Server**
   - Pulls the Docker image from Docker Hub.
   - Removes the old container.
   - Runs the new website container.
   - Verifies the website deployment.

### Architecture Diagram

```text
             DEVELOPER
                 |
                 v
          GITHUB REPOSITORY
                 |
                 v
        JENKINS CONTROLLER
          (Pipeline Manager)
                 |
          +------+------+
          |             |
          v             v
     BUILD SERVER   DEPLOY SERVER
          |             ^
          v             |
     Docker Build       |
          |             |
          v             |
     Docker Push        |
          |             |
          v             |
       DOCKER HUB -------+
          |
          v
      Docker Pull
          |
          v
    RUN CONTAINER
          |
          v
     LIVE WEBSITE
      PORT 9090
```

## ☁️ AWS EC2 Server Configuration

| Server | Private IP | Role |
|---|---|---|
| Jenkins Controller | 172.31.0.228 | Pipeline management |
| Build Server | 172.31.5.230 | Docker build and push |
| Deployment Server | 172.31.0.70 | Docker deployment |

**Jenkins Agent Labels:**
- `build-server`
- `deploy-server`

## 📂 GitHub Repository Structure

```text
company-website/
│
├── index.html
├── style.css
├── Dockerfile
├── Jenkinsfile
└── README.md
```

## 🐳 Docker Configuration

The Dockerfile packages the static website using Nginx.

Example Dockerfile:

```dockerfile
FROM nginx:alpine

COPY . /usr/share/nginx/html/

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Explanation

- `FROM nginx:alpine` – Uses lightweight Nginx as the base image.
- `COPY` – Copies website files into the Nginx web directory.
- `EXPOSE 80` – Documents the container's HTTP port.
- `CMD` – Starts the Nginx web server.

## ⚙️ Jenkins CI/CD Pipeline

The Jenkins pipeline automates the complete deployment process.

### Pipeline Stages

**1. Fetch Repository**
- Connects to GitHub.
- Checks out the `main` branch.

**2. Build Image**
- Builds the Docker image.
- Creates build-number and latest tags.

**3. Push Image**
- Authenticates with Docker Hub using Jenkins Credentials.
- Pushes the Docker images to Docker Hub.

**4. Pull Image**
- Deployment server downloads the latest build-number image.

**5. Remove Old Container**
- Stops and removes the existing website container.

**6. Run New Container**
- Starts the updated website container.
- Maps host port 9090 to container port 80.

**7. Verify Deployment**
- Checks the website HTTP response.
- Confirms successful deployment when HTTP status 200 is returned.

## 🐋 Docker Hub Configuration

**Docker Hub Username:** `snehasathya`

**Repository:** `websitee`

**Image Name:**

```text
snehasathya/websitee
```

**Image Tags:**

```text
snehasathya/websitee:latest
snehasathya/websitee:<BUILD_NUMBER>
```

Docker Hub Repository:

https://hub.docker.com/r/snehasathya/websitee

## 🔐 Jenkins Credentials Configuration

Create a Docker Hub credential in Jenkins:

- Kind: Username with password
- Username: Docker Hub username
- Password: Docker Hub access token
- ID: `dockerhub-credentials` (or the exact ID configured in your Jenkinsfile)

Use Jenkins Credentials Binding to securely authenticate with Docker Hub.

**Important:** Never upload passwords, access tokens, private keys, or Jenkins agent secrets to GitHub.

## 🚀 Deployment Configuration

The deployment server runs the Docker container using:

```bash
docker run -d \
  --name company-website \
  --restart unless-stopped \
  -p 9090:80 \
  snehasathya/websitee:latest
```

### Verify Running Container

```bash
docker ps
```

### Check Container Logs

```bash
docker logs company-website
```

### Test Website

```bash
curl -I http://localhost:9090
```

Expected HTTP response:

```text
HTTP/1.1 200 OK
```

## 🌐 Access the Website

Open the following URL in your browser:

```text
http://<DEPLOYMENT_SERVER_PUBLIC_IP>:9090
```

Replace the placeholder with your deployment EC2 instance's public IPv4 address.

Make sure the EC2 security group allows inbound TCP traffic on port `9090` from the intended client IP.

## 🔄 CI/CD Workflow

1. Developer updates website source code.
2. Changes are pushed to GitHub.
3. Jenkins starts the pipeline.
4. Build server fetches the latest source code.
5. Docker image is built.
6. Image is pushed to Docker Hub.
7. Deployment server pulls the new image.
8. Old container is replaced with the new container.
9. Jenkins verifies the website response.
10. Updated website becomes available.

## 🧪 Update Testing

To test automated deployment:

1. Open `index.html`.
2. Change the website heading or content.
3. Commit and push the changes to the `main` branch.
4. Run the Jenkins pipeline again.
5. Confirm that a new Docker image tag is created.
6. Verify that the updated website appears in the browser.

## 🛠️ Troubleshooting

| Problem | Possible Solution |
|---|---|
| Jenkins agent offline | Check Java installation and agent connection |
| Docker permission denied | Verify agent user and Docker group membership; restart agent |
| Docker Hub login failed | Verify Jenkins credential ID and access token |
| Docker image pull failed | Check repository name, tag and registry permissions |
| Container not running | Check `docker ps -a` and `docker logs` |
| Website inaccessible | Check port mapping and EC2 security group |

## 🎯 Project Outcomes

- Implemented a Jenkins CI/CD pipeline.
- Configured separate Jenkins build and deployment agents.
- Automated Docker image creation and publishing.
- Used Docker Hub as a container image registry.
- Deployed a website on AWS EC2 using Docker.
- Implemented deployment verification using HTTP response checks.

## 📚 Conclusion

This project demonstrates an end-to-end DevOps workflow by integrating GitHub, Jenkins, Docker, Docker Hub, and AWS EC2.

It provides practical experience in CI/CD automation, containerization, cloud deployment, Jenkins agent configuration, and troubleshooting.

---

**Project Name:** Company Website CI/CD Pipeline  
**Developed by:** Sneha K P  
**GitHub:** https://github.com/Snehasathyaa/company-website.git  
**Docker Hub:** https://hub.docker.com/r/snehasathya/websitee
