# Docker Container Security

## Objective
Understand basic Docker container security practices and learn how to reduce container privileges.

## Environment
- Ubuntu 24.04 on WSL 2
- Docker Engine
- Docker CLI
- Nginx
- Ubuntu container image

## Hands-on Exercises

1. Compared root and non-root user execution inside containers.
2. Inspected container user configuration.
3. Used `docker top` to examine container processes.
4. Checked container user identity using the `id` command.
5. Compared Linux capabilities in normal and restricted containers.
6. Used `--cap-drop=ALL` to remove Linux capabilities.
7. Used `--security-opt no-new-privileges:true`.
8. Used read-only container filesystems with `--read-only`.
9. Tested filesystem write restrictions.
10. Combined multiple security restrictions in a container.

## Important Security Commands

```bash
docker top CONTAINER_NAME
docker exec -it CONTAINER_NAME id
docker inspect CONTAINER_NAME
docker run --cap-drop=ALL ubuntu
docker run --security-opt no-new-privileges:true ubuntu
docker run --read-only --cap-drop=ALL --security-opt no-new-privileges:true ubuntu
```

## Key Learnings

- Root and non-root container users.
- Linux capabilities.
- Dropping unnecessary capabilities.
- Read-only container filesystems.
- No-new-privileges security option.
- Basic container privilege reduction.

## Important Observation

A container can still report UID 0 even when Linux capabilities have been dropped. Dropping capabilities reduces privileges but does not automatically change the container user to a non-root user.

## Outcome

Successfully explored Docker container security controls and practiced reducing unnecessary container privileges.
