
# Docker Fundamentals

## Objective
Understand Docker installation, images, containers, and basic container lifecycle operations.

## Environment
- Ubuntu 24.04 on WSL 2
- Docker Engine
- Docker CLI
- Docker Hub

## Hands-on Exercises

### 1. Docker Installation and Verification
- Installed Docker Engine on Ubuntu using WSL 2.
- Verified Docker installation using `docker run hello-world`.
- Explored communication between Docker CLI and Docker daemon.

### 2. Docker Images
- Downloaded Ubuntu and Hello World images.
- Inspected locally available images using `docker images`.
- Explored Docker image tags.

### 3. Container Fundamentals
- Created interactive Ubuntu containers.
- Executed Linux commands inside containers.
- Practiced `docker run`, `docker exec`, `docker stop`, and `docker start`.
- Inspected containers using `docker ps` and `docker ps -a`.

### 4. Linux Commands Inside Containers
Practiced:
- `whoami`
- `pwd`
- `ls`
- `cat /etc/os-release`

## Key Learnings

- Docker Engine and Docker daemon.
- Docker images versus containers.
- Container creation and execution.
- Interactive container management.
- Container lifecycle operations.
- Linux command execution inside containers.
- Docker image downloading and management.

## Verification

Successfully executed Hello World and Ubuntu containers and verified their lifecycle using Docker CLI commands.

## Important Observation

Docker images act as templates, while containers are running instances created from those images.

Containers can be stopped and restarted, and their writable-layer data behaves differently from persistent storage.

## Outcome

Established the foundation for working with Docker containers and Linux environments.
