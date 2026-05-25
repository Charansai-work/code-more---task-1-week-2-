# Flask Docker App — Task 1

A simple Python Flask application containerized using Docker.

## Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running

## Steps to Run

### 1. Build the Docker Image
```bash
docker build -t flask-docker-app .
```

### 2. Run the Container
```bash
docker run -p 5000:5000 flask-docker-app
```

### 3. Visit in Browser
Open: http://localhost:5000

## Useful Docker Commands

| Command | Description |
|---|---|
| `docker ps` | List running containers |
| `docker images` | List built images |
| `docker stop <id>` | Stop a container |
| `docker logs <id>` | View container logs |
| `docker rm <id>` | Remove a container |

## Project Structure
```
flask-docker-app/
├── app.py            # Flask application
├── requirements.txt  # Python dependencies
├── Dockerfile        # Docker build instructions
├── .dockerignore     # Files to exclude from image
└── README.md         # This file
```
