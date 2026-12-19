# Docker Monitoring and Troubleshooting

## Objective
Learn how to monitor Docker containers, inspect their status, analyze logs, and troubleshoot common issues.

## Environment
- Ubuntu 24.04 on WSL 2
- Docker Engine
- Docker CLI
- Docker Compose

## Hands-on Exercises

1. Used `docker ps` to monitor running containers.
2. Used `docker ps -a` to view all containers.
3. Used `docker inspect` to examine container configuration.
4. Used `docker logs` to analyze application logs.
5. Used `docker exec` to access running containers.
6. Used `docker top` to view container processes.
7. Used `docker stats` to monitor resource usage.
8. Practiced restarting and stopping containers.
9. Checked Docker Compose service status.
10. Tested application endpoints using curl.

## Important Commands

```bash
docker ps
docker ps -a
docker inspect CONTAINER_NAME
docker logs CONTAINER_NAME
docker exec -it CONTAINER_NAME sh
docker top CONTAINER_NAME
docker stats
docker restart CONTAINER_NAME
docker stop CONTAINER_NAME
```

## Key Learnings

- Container monitoring.
- Log analysis.
- Container inspection.
- Process monitoring.
- CPU and memory usage.
- Troubleshooting application connectivity.
- Docker Compose service monitoring.

## Outcome

Successfully practiced Docker container monitoring and basic troubleshooting techniques.
