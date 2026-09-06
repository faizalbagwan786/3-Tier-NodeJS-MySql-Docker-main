# 3-Tier Web Application with Docker Compose & Nginx

A fully containerized web application with separate frontend, backend (Node.js + Express), and database (MySQL) tiers — all orchestrated with Docker Compose and fronted by an Nginx reverse proxy.

## What This Does

One command spins up the entire application stack:

```bash
docker-compose up -d
```

This starts 3 containers:

```
                    ┌─────────────────────────────────────────┐
                    │           Docker Network (bridge)        │
                    │                                          │
┌──────────┐       │  ┌─────────┐    ┌──────────┐    ┌──────┐│
│  Client   │──────│→ │  Nginx  │───→│ Node.js  │───→│MySQL ││
│ (Browser) │      │  │ :80     │    │ :3000    │    │:3306 ││
└──────────┘       │  └─────────┘    └──────────┘    └──────┘│
                    │  (public)       (internal)    (internal) │
                    └─────────────────────────────────────────┘
```

- **Nginx** — Reverse proxy, only container exposed to the outside (port 80)
- **Node.js API** — Backend server, only accessible within Docker network
- **MySQL** — Database, isolated in internal network, data persisted via Docker volume

## Tech Stack
- **Docker & Docker Compose** — Container orchestration
- **Node.js + Express** — Backend REST API
- **MySQL** — Relational database
- **Nginx** — Reverse proxy & load balancer

## Project Structure
```
.
├── docker-compose.yml      # Defines all 3 services + networks + volumes
├── backend/
│   ├── Dockerfile          # Node.js container build
│   ├── server.js           # Express API server
│   ├── package.json
│   └── ...
├── nginx/
│   └── nginx.conf          # Reverse proxy configuration
└── README.md
```

## Setup & Run

### Prerequisites
- Docker and Docker Compose installed

### Quick Start
```bash
# Clone the repo
git clone https://github.com/faizalbagwan786/3-Tier-NodeJS-MySql-Docker-main.git
cd 3-Tier-NodeJS-MySql-Docker-main

# Start all containers
docker-compose up -d

# Check running containers
docker ps

# Open in browser
# http://localhost
```

### Stop & Clean Up
```bash
# Stop containers
docker-compose down

# Stop and remove volumes (deletes database data)
docker-compose down -v
```

## Key Docker Concepts Used

| Concept | How It's Used |
|---------|---------------|
| **Multi-container orchestration** | `docker-compose.yml` defines 3 services that start together |
| **Bridge networking** | Containers communicate internally by service name (e.g., `mysql:3306`) |
| **Port mapping** | Only Nginx exposes port 80 to the host machine |
| **Volume persistence** | MySQL data survives container restarts via named volume |
| **Environment variables** | Database credentials passed via `environment:` in compose file |
| **Depends_on** | Backend waits for MySQL; Nginx waits for backend |

## Nginx Reverse Proxy Config
```nginx
server {
    listen 80;

    location / {
        proxy_pass http://backend:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## What I Learned
- How Docker Compose orchestrates multi-container applications
- Isolating database containers in internal networks for security
- Configuring Nginx as a reverse proxy (proxy_pass, upstream)
- Managing persistent data with Docker volumes
- Debugging container networking issues (`docker network inspect`, `docker logs`)

## Author
**Faizal Bagwan** — [LinkedIn](https://www.linkedin.com/in/faizalbagwan/) | [GitHub](https://github.com/faizalbagwan786/)
