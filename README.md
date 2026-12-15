# Task 4 – Version-Controlled DevOps Project Using Git

## 1. Project Overview

The objective of this project was to manage a DevOps project using Git and GitHub best practices.

This project demonstrates repository management, branching strategies, feature development, commits, Pull Requests, merging, version tagging and project documentation.

## 2. Tools Used

- Git – Version control
- GitHub – Remote repository and collaboration
- VS Code – Code editing
- Git Bash – Executing Git commands
- Docker – Containerization
- Nginx – Web application server

## 3. Repository Information

**GitHub Repository:** T4-VC-DevOps-Project-Git

**Repository URL:** https://github.com/saiseeram23/T4-VC-DevOps-Project-Git

## 4. Project Structure

```text
T4-VC-DevOps-Project-Git/
│
├── app/
│   └── index.html
│
├── docs/
│   └── git-workflow.md
│
├── Dockerfile
├── README.md
└── .gitignore
```

## 5. Tasks Completed – Step by Step

### Step 1: Git Repository Initialization

- Created a local project directory.
- Initialized the Git repository.
- Created README.md and .gitignore.
- Created the initial commit.
- Connected the local repository to GitHub.
- Pushed the project to the remote repository.

Commands:

```bash
git init
git add .
git commit -m "chore: initialize project with README and gitignore"
git branch -M main
git remote add origin <repository-url>
git push -u origin main
```

### Step 2: Branch Creation

Created separate branches to organize development.

Main branches:
- main – Final stable project branch.
- dev – Development integration branch.

Feature branches:
- feature/homepage
- feature/docker-support
- feature/update-homepage

Commands:

```bash
git switch -c dev
git push -u origin dev

git switch -c feature/homepage
```

### Step 3: Application Development

- Created an app directory.
- Developed the homepage using HTML.
- Updated the homepage content.
- Committed the application changes.

Example:

```bash
git add app/index.html
git commit -m "feat: add application homepage"
git push
```

### Step 4: Dockerfile Creation

Created a Dockerfile to containerize the HTML web application using Nginx.

Dockerfile:

```dockerfile
FROM nginx:alpine
COPY app/ /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Docker build command:

```bash
docker build -t git-workflow-app:v1 .
```

Docker run command:

```bash
docker run -d -p 8080:80 --name git-workflow-container git-workflow-app:v1
```

### Step 5: Git Commits and Push

Used meaningful commit messages to maintain a clear development history.

Examples:

```bash
git add .
git commit -m "feat: add Dockerfile for web application"
git commit -m "docs: add Docker build and deployment instructions"
git push
```

### Step 6: Pull Request Workflow

Used GitHub Pull Requests to integrate feature branches into the development branch.

Process:

1. Created feature branches from dev.
2. Implemented application and Docker changes.
3. Committed and pushed changes.
4. Created Pull Requests on GitHub.
5. Reviewed the changed files.
6. Merged approved Pull Requests into dev.

### Step 7: Documentation

Created Markdown documentation under the docs directory.

File:

`docs/git-workflow.md`

Documented Git workflow, important commands, Docker build instructions and deployment information.

### Step 8: Final Integration

After completing development, created a Pull Request from dev to main.

Reviewed the changes and merged the Pull Request into main.

### Step 9: Git Tagging

Created a version tag to identify the project release.

```bash
git tag -a v1.0.0 -m "DevOps Git Workflow Project Release v1.0.0"
git push origin v1.0.0
```

Release version: **v1.0.0**

## 6. Git Commands Practised

| Command | Purpose |
|---|---|
| git init | Initialize repository |
| git status | Check working tree |
| git add | Stage changes |
| git commit | Save changes |
| git branch | List branches |
| git switch | Change branches |
| git merge | Merge branches |
| git push | Push changes to GitHub |
| git pull | Update local branch |
| git log | View commit history |
| git tag | Create version tags |

## 7. Key Learning Outcomes

- Understanding Git version control.
- Managing multiple branches.
- Working with feature branches.
- Creating meaningful commits.
- Using GitHub Pull Requests.
- Integrating development changes into main.
- Maintaining project documentation.
- Creating and publishing Git tags.
- Understanding Dockerfile basics.

## 8. Project Outcome

Successfully created and published a GitHub-based DevOps project demonstrating Git version control, branch management, Pull Request workflow, Dockerfile creation, documentation and version tagging.

**Project Status: Completed**
