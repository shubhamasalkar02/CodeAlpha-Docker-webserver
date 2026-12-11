# CodeAlpha DevOps Internship Project
# Dockerized Nginx Web Server

## 📌 Project Overview

This project demonstrates how to build and deploy a static website using Docker and Nginx.

The website is hosted inside a lightweight Nginx Alpine Docker container. This project demonstrates containerization, web server deployment, and basic DevOps practices.

## 🛠️ Technologies Used

- Docker
- Dockerfile
- Nginx Alpine
- HTML
- Git & GitHub
- Ubuntu WSL
- VS Code

## 🏗️ Project Architecture

              User Browser
                   |
                   | HTTP Request
                   v
             localhost:8085
                   |
                   | Port Mapping
                   v
             Docker Container
                   |
                   v
              Nginx Server
                   |
                   v
             Static HTML Website
## 📂 Project Structure

    CodeAlpha-Docker-WebServer/
    |
    |-- Dockerfile
    |
    |-- index.html
    |
    |-- README.md
    |
    |-- screenshots/
        |
        |-- 01-docker-container.png
        |-- 02-docker-image.png
        |-- 03-terminal-build.png
        |-- 04-terminal-curl.png
        |-- 05-website.png
## ⚙️ Project Implementation

### 1. Create Docker Image

docker build -t codealpha-nginx .
### 2. Run Docker Container

docker run -d -p 8085:80 --name codealpha-web codealpha-nginx
### 3. Verify Running Container

docker ps
### 4. Access Website

Open the browser and visit:

http://localhost:8085

## 🐳 Dockerfile Explanation

- Uses Nginx Alpine as the base image.
- Copies the HTML website into the Nginx web directory.
- Runs the Nginx web server inside a Docker container.

## 🎯 Learning Outcomes

- Understanding Docker containerization.
- Creating custom Docker images.
- Writing and understanding Dockerfiles.
- Deploying an Nginx web server.
- Mapping container ports to host ports.
- Managing Docker containers.
- Using Git and GitHub for project documentation.
## 📸 Project Screenshots

### 1. Docker Container
![Docker Container](screenshots/Docker-Container.png)

### 2. Docker Image
![Docker Image](screenshots/Docker-Image.png)

### 3. Terminal Build
![Terminal Build](screenshots/Terminal-build.png)

### 4. Terminal CURL Output
![Terminal CURL](screenshots/Terminal-curl.png)

### 5. Website Preview
![Website](screenshots/website.png)
## 🔍 Troubleshooting

### Container is not starting

docker ps -a
docker logs codealpha-web
### Check Docker Images

docker images
### Stop Container

docker stop codealpha-web
### Remove Container

docker rm codealpha-web
## 💡 Key Highlights

- Successfully created a Docker image.
- Deployed a static website using Nginx.
- Ran the application inside a Docker container.
- Accessed the website through port mapping.
- Documented the implementation using GitHub.

## 👨‍💻 Internship Details

Organization: CodeAlpha

Role: DevOps Intern

Project: Dockerized Nginx Web Server

Internship Mode: Virtual / Remote

## 🚀 Future Improvements

- Automate Docker image builds using Jenkins.
- Push Docker images to Docker Hub.
- Deploy the application on AWS EC2.
- Implement CI/CD automation.

## 👨‍🎓 Author

Shubham Asalkar

GitHub: [shubhamasalkar02](https://github.com/shubhamasalkar02)

LinkedIn: [Connect with me](https://www.linkedin.com/in/shubham-asalkar-223281285/)

---

⭐ If you find this project useful, feel free to explore the repository!
