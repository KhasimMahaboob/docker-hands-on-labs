# Docker Fundamentals

## Objective
Understand Docker installation, images, containers, and basic container lifecycle operations.

## Environment
- Ubuntu on WSL 2
- Docker Engine
- Ubuntu Docker image
- Hello World Docker image

## Hands-on Exercises

1. Verified Docker installation using `hello-world`.
2. Pulled the Ubuntu image from Docker Hub.
3. Inspected available Docker images using `docker images`.
4. Created and accessed an interactive Ubuntu container.
5. Practised Linux commands inside the container:
   - `whoami`
   - `pwd`
   - `ls`
   - `cat /etc/os-release`
6. Exited the interactive container.
7. Inspected running containers using `docker ps`.
8. Inspected all containers using `docker ps -a`.

## Key Learnings

- Difference between Docker images and containers.
- Docker image downloading and local image management.
- Interactive container execution.
- Container lifecycle and exit status.
- Basic Linux command execution inside containers.

## Verification

Successfully executed the Hello World container and an interactive Ubuntu container.

## Important Observation

The `ubuntu:latest` image reported Ubuntu 26.04.1 in this exercise. The `latest` tag can change over time, so specifying an explicit version is preferable for reproducible labs.
