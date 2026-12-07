# End-to-End CI/CD Pipeline for a Dockerized Web Application

## Project Overview
This project demonstrates an automated CI/CD pipeline using Jenkins and Docker to build, deploy, and verify a web application.

## Technologies Used
- Linux (Ubuntu / WSL)
- Git and GitHub
- Jenkins
- Docker
- Nginx
- Bash
- HTML

## CI/CD Workflow
1. Developer pushes code to GitHub.
2. Jenkins detects changes using SCM polling.
3. Jenkins builds the Docker image.
4. Jenkins verifies the Docker image.
5. Jenkins deploys the application in a Docker container.
6. Jenkins checks the application using curl.

## Project Structure
```text
devops-practice/
├── app/
│   └── index.html
├── Dockerfile
├── Jenkinsfile
└── README.md
```

## Run the Application Locally

Build the Docker image:
```bash
docker build -t aira-devops-web:1.0 .
docker run -d --name devops-web -p 8081:80 aira-devops-web:1.0
```

The final three backticks close the code block. Then save `README.md`.

**Next:** We can check the README on GitHub after saving and pushing it.
