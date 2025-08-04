# Dockerized Node.js App with GitLab CI/CD

This is a sample Node.js application that demonstrates how to build, test, and deploy using **GitLab CI/CD** and **Docker**. The app is packaged as a Docker image and pushed to **Docker Hub** on every successful pipeline run.

> 📎 [View GitLab Repository](https://gitlab.com/rudran212-group/rudran212-project)  
> 📦 [Docker Hub Image](https://hub.docker.com/repository/docker/rudra72/gitlab-ci-demo)

---

## 🚀 Features

- ✅ Node.js Express app with simple HTTP server
- ✅ Dockerfile to containerize the application
- ✅ `.gitlab-ci.yml` for CI/CD automation
- ✅ Docker image automatically built and pushed to Docker Hub
- ✅ Uses GitLab runners for building/testing
- ✅ Docker Compose setup (if any)
- ✅ Runs on `localhost:3000`

---

## 🧪 Tech Stack

| Tool/Tech         | Purpose                            |
|-------------------|-------------------------------------|
| Node.js           | Backend Runtime                     |
| Express.js        | HTTP Server Framework               |
| GitLab CI/CD      | Continuous Integration & Deployment |
| Docker            | Containerization                    |
| Docker Hub        | Container Registry                  |
| GitHub            | Public Code Sharing (This Repo)     |

---

## 📂 Project Structure


---

## 🐳 How to Run Locally Using Docker

```bash
# Pull from Docker Hub
docker pull yourdockerhubusername/yourimagename

# Run the container on port 3000
docker run -p 3000:3000 yourdockerhubusername/yourimagename

# Visit http://localhost:3000
