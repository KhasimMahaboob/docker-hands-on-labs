# Docker Storage and Volumes

## Objective
Understand Docker storage concepts and learn how to persist and share data using volumes and bind mounts.

## Environment
- Ubuntu 24.04 on WSL 2
- Docker Engine
- Docker CLI
- Ubuntu container image

## Hands-on Exercises

1. Created and managed Docker named volumes.
2. Mounted a named volume inside a container.
3. Created files inside a mounted volume.
4. Removed and recreated containers to test data persistence.
5. Used bind mounts to share files between the host and container.
6. Tested two-way file sharing between the host and container.
7. Compared named volumes and bind mounts.

## Important Commands

```bash
docker volume create my-volume
docker volume ls
docker volume inspect my-volume
docker run -it --name storage-test -v my-volume:/data ubuntu
docker volume rm my-volume
```

Example bind mount:

```bash
docker run -it --name bind-test -v /home/shaik/docker-data:/data ubuntu
```

## Key Learnings

- Docker storage fundamentals.
- Named volumes.
- Bind mounts.
- Container data persistence.
- Host-to-container file sharing.
- Difference between container storage and persistent storage.

## Outcome

Successfully practiced Docker volumes and bind mounts and understood how to preserve data independently of container lifecycle.
