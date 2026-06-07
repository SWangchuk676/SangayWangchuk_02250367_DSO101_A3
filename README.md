# Todo App — CI/CD with GitHub Actions, Docker & Render

## Student Information
- **Name:** Sangay Wangchuk
- **Student ID:** 02250367
- **Module:** DSO101

## Objective
Configure a GitHub Actions workflow to automate:
1. Building a Docker container for the Node.js to-do application
2. Pushing the container to DockerHub
3. Deploying the container on Render.com

## Tools & Technologies
| Tool | Purpose |
|------|---------|
| GitHub | Hosting source code |
| GitHub Actions | CI/CD automation |
| Docker | Containerization |
| DockerHub | Container registry |
| Render.com | Cloud deployment |
| Node.js & npm | Backend runtime & package management |

## Steps Taken
1. Created a new Node.js Express to-do application from scratch
2. Wrote a Dockerfile to containerize the application
3. Tested the Docker image locally
4. Created a public GitHub repository and pushed the code
5. Created a DockerHub account and pushed the Docker image
6. Deployed the app on Render.com using the DockerHub image
7. Added GitHub Secrets for DockerHub and Render credentials
8. Created a GitHub Actions workflow (deploy.yml) to automate
   building, pushing, and deploying on every push to main

## Challenges Faced
- **Docker daemon error** — Docker Desktop was not running. Fixed by starting Docker Desktop and waiting for it to fully load.
- **git push typo** — Used `-U` (uppercase) instead of `-u` (lowercase) and `oigin` instead of `origin`. Fixed the typos and pushed successfully.
- **Wrong branch name** — Local branch was `master` but GitHub expected `main`. Fixed using `git branch -M main`.
- **Remote origin not set** — Got fatal error as remote was not configured. Fixed using `git remote add origin` and `git remote set-url origin`.
- **Finding Deploy Hook** — Confused between global Render account settings and the service-specific Settings tab. Found it inside the todo-app service page.


## Learning Outcomes
- Understood how CI/CD pipelines work end-to-end
- Learned to containerize a Node.js app using Docker
- Learned to use GitHub Actions to automate deployments
- Learned to securely store credentials using GitHub Secrets
- Successfully deployed a live cloud application

## Screenshots

### 1. DockerHub — Image Pushed
![DockerHub](screenshots/img2.png)

### 2. Render.com — Live Deployment
![Render](screenshots/img3.png)


## Live Deployment
[Click here to view the app](https://todo-app-1qjf.onrender.com)

## git repo link
https://github.com/SWangchuk676/SangayWangchuk_02250367_DSO101_A3.git