# Git Workflow Documentation

## 1. Project Overview

This project demonstrates a production-style Git workflow using Git and GitHub.

## 2. Branching Strategy

- main: Production-ready code.
- dev: Development and integration branch.
- feature/homepage: Homepage development.
- feature/docker-support: Docker integration.

## 3. Docker Integration

Docker is used to containerize the web application.

### Dockerfile

The Dockerfile uses Nginx Alpine as the base image and copies the application files into the Nginx web directory.

### Build Docker Image

```bash
docker build -t git-workflow-app:v1 .
```

### Run Docker Container

```bash
docker run -d -p 8080:80 --name git-workflow-container git-workflow-app:v1
```

### Verify Application

Open http://localhost:8080 in your browser.

### Check Running Containers

```bash
docker ps
```

### Stop Container

```bash
docker stop git-workflow-container
```

### Remove Container

```bash
docker rm git-workflow-container
```

## 4. Git Commands Used

```bash
git branch
git switch
git add
git commit
git push
git pull
git merge
git log
```

## 5. Pull Request Workflow

1. Create a feature branch from dev.
2. Implement changes.
3. Commit changes.
4. Push feature branch to GitHub.
5. Create a Pull Request.
6. Review changes.
7. Merge into dev.
8. Promote tested changes to main.

## 6. Conclusion

This project demonstrates Git version control, branching, commits, Docker integration and Pull Request management.