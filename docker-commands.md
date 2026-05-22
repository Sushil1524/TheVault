# 🐳 Docker & Docker Compose commands
This sheet Contains commands for docker and other information that i can anytime just come and copy. detailed guide can be found anywhere on internet

[These are also credits: ]
- [Official Docker](https://docs.docker.com/get-started/docker_cheatsheet.pdf)
- [Docker How](https://docker.how/)
- [DevSheets](https://devsheets.io/sheets/docker-commands)
- [Another Github](https://github.com/wsargent/docker-cheat-sheet)

# Table of Contents
* [Core Concepts](#-core-docker-concepts)
* [Build & Run](#-building-images)
* [Debugging](#-inspecting--debugging)
* [Volumes & Data](#-volumes--data-persistence)
* [Networking](#-networking)
* [Dockerfile](#-dockerfile-essentials)
* [Docker Compose](#-docker-compose-basics)
* [Deployment & Production](#-deployment-tips)
* [Workflows](#-common-workflows)
* [Troubleshooting](#-troubleshooting)

---

# 1. 📦 Core Docker Concepts
<details>
<summary>Click to expand</summary>

* **Image**: Blueprint for containers
* **Container**: Running instance of an image
* **Dockerfile**: Instructions to build an image
* **Volume**: Persistent storage
* **Network**: Communication layer between containers

</details>

---

# 1. Core Docker Concepts
* **Image**: Blueprint for containers
* **Container**: Running instance of an image
* **Dockerfile**: Instructions to build an image
* **Volume**: Persistent storage
* **Network**: Communication layer between containers
---

# 2. Docker Installation & Setup
```bash
# Check installation
docker --version

docker info
```

---

# 3. Building Images
<details>
<summary>Click to expand</summary>

```bash
# Build image
docker build -t my-app:latest .

# Build with custom Dockerfile
docker build -f Dockerfile.dev -t my-app:dev .

# Build without cache
docker build --no-cache -t my-app:latest .
```

</details>

---

# 4. ▶Running Containers
<details>
<summary>Click to expand</summary>

```bash
# Run container
docker run -d -p 3000:3000 --name my-container my-app

# Run with env vars
docker run -d -e MONGODB=mongo+srv my-app
docker run --env-file .env node  

# Run interactive
docker run -it ubuntu bash

# Auto-remove
docker run --rm my-app
```

</details>

---

# 5. Inspecting & Debugging
<details>
<summary>Click to expand</summary>

```bash
# List containers
docker ps
docker ps -a

# Logs
docker logs <container>
docker logs -f <container>

# Exec into container
docker exec -it <container> sh

# Inspect details
docker inspect <container>

# Resource usage
docker stats
```

</details>

---

# 6. Cleanup Commands
```bash
# Stop container
docker stop <container>

# Remove container
docker rm <container>

# Remove image
docker rmi <image>

# Remove unused
docker system prune -a
```

---

# 7. Volumes & Data Persistence
<details>
<summary>Click to expand</summary>

```bash
# Create volume
docker volume create my-volume

# List volumes
docker volume ls

# Inspect volume
docker volume inspect my-volume

# Remove volume
docker volume rm my-volume
```

### Mounting Volumes
```bash
# Named volume
docker run -v my-volume:/app/data my-app

# Bind mount
docker run -v $(pwd):/app my-app
```

### Backup & Restore Volume
```bash
# Backup
docker run --rm -v my-volume:/data -v $(pwd):/backup ubuntu tar czf /backup/backup.tar.gz /data

# Restore
docker run --rm -v my-volume:/data -v $(pwd):/backup ubuntu tar xzf /backup/backup.tar.gz -C /
```

</details>

### Mounting Volumes
```bash
# Named volume
docker run -v my-volume:/app/data my-app

# Bind mount
docker run -v $(pwd):/app my-app
```

### Backup & Restore Volume
```bash
# Backup
docker run --rm -v my-volume:/data -v $(pwd):/backup ubuntu tar czf /backup/backup.tar.gz /data

# Restore
docker run --rm -v my-volume:/data -v $(pwd):/backup ubuntu tar xzf /backup/backup.tar.gz -C /
```

---

# 8. Networking
```bash
# List networks
docker network ls

# Create network
docker network create my-network

# Connect container
docker network connect my-network my-container

```
---

# 9. Dockerfile Essentials
```Dockerfile
FROM node:18

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

---

# 10. Docker Compose Basics
<details>
<summary>Click to expand</summary>

```yaml
version: '3.8' #latest version says this line not needed ;-;

services:
  app:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - .:/app
    environment:
      - DB_URL=db.url

  db:
    image: postgres:15
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

</details>

---

# 11. ▶Docker Compose Commands
<details>
<summary>Click to expand</summary>

```bash
# Start services
docker compose up

# Detached
docker compose up -d

# Build and start
docker compose up --build

# Stop
docker compose down

# Stop + remove volumes
docker compose down -v

# Logs
docker compose logs
docker compose logs -f

# Exec
docker compose exec app sh
```

</details>

---

# 12. Compose Options (Important Fields)
## Service Options
* build
* image
* container_name
* command
* entrypoint
* ports
* expose
* volumes
* environment
* env_file
* depends_on
* restart
* networks
* deploy
* healthcheck

## Volume Options
```yaml
volumes:
  my-volume:
    driver: local
```

## Network Options
```yaml
networks:
  my-network:
    driver: bridge
```

---

# 13. Migrations & Data Handling(needs more studying)
### Run migrations inside container
```bash
docker exec -it <container> npm run migrate
```

### One-off migration container
```bash
docker run --rm my-app npm run migrate
```

### Compose migration pattern
```yaml
migrate:
  build: .
  command: npm run migrate
  depends_on:
    - db
```

---

# 14. Deployment Tips
* Use `.env` files for secrets
* Avoid mounting source in production
* Use multi-stage builds
* Tag images properly
* Use healthchecks

---

# 15. Environment Variables
```bash
# .env file
DB_HOST=localhost
DB_USER=user
```

```yaml
environment:
  - DB_HOST=${DB_HOST}
```

---

# 16. Monitoring & Logs
```bash
# Follow logs
docker logs -f <container>

# Compose logs
docker compose logs -f

# Limit logs
docker logs --tail 100 <container>
```

---

# 17.  Tips
* Use `.dockerignore`
* Keep images small
* Prefer Alpine images
* Avoid running as root
* Use named volumes for DBs

---

# 18. Common Workflows
<details open>
<summary>Click to expand</summary>

### Rebuild everything
```bash
docker compose down -v
docker compose up --build
```

### Debug container
```bash
docker exec -it <container> sh
```

### Clean system
```bash
docker system prune -a --volumes
```

</details>

---

# 19. Useful Aliases
```bash
alias dcu='docker compose up -d'
alias dcd='docker compose down'
alias dcl='docker compose logs -f'
```

---

# 20. Troubleshooting
<details>
<summary>Click to expand</summary>

* Port already in use → change ports
* Container exits immediately → check logs
* Permission issues → check user & volumes
* DB not connecting → depends_on is not enough → add retries

</details>

---
