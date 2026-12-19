
# Docker Storage: Volumes and Bind Mounts

## Objective

Understand Docker persistent storage and how data can be shared between the host machine and containers.

## Environment

- Ubuntu on WSL 2
- Docker Engine
- Ubuntu Docker image
- Docker CLI

## 1. Docker Volumes

### Hands-on Exercises

- Created a named Docker volume.
- Inspected volume configuration.
- Mounted the volume inside an Ubuntu container.
- Created files inside the mounted volume.
- Removed the original container.
- Created another container using the same volume.
- Verified that previously stored data was available.

### Key Learnings

- Docker volume creation and inspection.
- Volume mounting.
- Data persistence.
- Container-independent storage.
- Reusing volumes across containers.

## 2. Docker Bind Mounts

### Hands-on Exercises

- Created a directory on the Ubuntu host.
- Mounted the host directory inside a Docker container.
- Accessed host files from inside the container.
- Created files inside the container.
- Verified those files from the Ubuntu host.
- Modified host files and checked the changes inside the running container.

### Key Learnings

- Host-to-container file sharing.
- Container-to-host file sharing.
- Bind mount configuration.
- Real-time synchronization of shared files.

## Important Observations

Docker containers are disposable, but application data does not have to be.

Named volumes provide Docker-managed persistent storage, while bind mounts connect specific host directories to containers.

## Outcome

Successfully implemented and verified Docker volumes and bind mounts through practical exercises.

