# CodeAlpha DevOps Internship Project
## Dockerized Nginx Web Server

### Project Overview
This project demonstrates how to build and deploy
a static website using Docker and Nginx.

### Technologies Used
- Docker
- Dockerfile
- Nginx Alpine
- HTML
- Git & GitHub
- Ubuntu WSL

### Project Architecture
Developer → Dockerfile → Docker Image
→ Docker Container → Nginx Web Server

### Deployment Steps
1. Created a custom Dockerfile.
2. Built a Docker image.
3. Started an Nginx container.
4. Mapped host port 8085 to container port 80.
5. Tested the website using curl.

### Run the Project

docker build -t codealpha-devops:v1 .

docker run -d -p 8085:80 --name codealpha-web codealpha-devops:v1

### Access Website
http://localhost:8085

### Author
Shubham Asalkar

### Internship
CodeAlpha - DevOps Internship
