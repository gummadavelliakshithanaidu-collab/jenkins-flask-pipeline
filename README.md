# Jenkins CI/CD Pipeline for Dockerized Flask Application

## Purpose

This project demonstrates how to automate the build and deployment of a Dockerized Flask application using Jenkins Pipeline.

## Technologies Used

* Python
* Flask
* Docker
* Jenkins
* GitHub

## Project Files

```text
jenkins-flask-pipeline/
├── app.py
├── requirements.txt
├── Dockerfile
└── Jenkinsfile
```

## Features

* Simple Flask web application
* Dockerfile to containerize the Flask app
* Jenkinsfile to automate CI/CD steps
* Jenkins pipeline builds Docker image
* Removes old running container
* Runs updated Flask container automatically

## Pipeline Flow

```text
GitHub Repository
        ↓
Jenkins Pipeline
        ↓
Build Docker Image
        ↓
Remove Old Container
        ↓
Run New Container
        ↓
Application Available in Browser
```

## How to Run

### Build using Jenkins

1. Push this project to GitHub.
2. Create a Jenkins Pipeline job.
3. Select **Pipeline script from SCM**.
4. Add the GitHub repository URL.
5. Set script path as:

```text
Jenkinsfile
```

6. Click **Build Now**.

## Docker Commands Used by Jenkins

```bash
docker build -t jenkins-flask-app .
docker rm -f jenkins-flask-container || true
docker run -d -p 5000:5000 --name jenkins-flask-container jenkins-flask-app
```

## Expected Output

After a successful Jenkins build, the Flask application runs inside a Docker container and can be accessed at:

```text
http://localhost:5000
```

## Learning Outcomes

* Understanding Jenkins CI/CD pipeline basics
* Writing a Jenkinsfile
* Automating Docker image build
* Automating Docker container deployment
* Connecting GitHub with Jenkins
* Running a Flask application through Jenkins and Docker
