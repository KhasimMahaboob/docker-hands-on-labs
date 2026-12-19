# Dockerfiles and Custom Images

## Objective
Learn how to create custom Docker images using Dockerfiles and deploy applications using those images.

## Environment
- Ubuntu on WSL 2
- Docker Engine
- Nginx
- Docker CLI

## Hands-on Exercises

1. Created a custom project directory.
2. Created an HTML page for a custom Nginx application.
3. Created a Dockerfile using:
   - `FROM`
   - `COPY`
   - `EXPOSE`
4. Built a custom Docker image using `docker build`.
5. Created multiple image versions using custom tags.
6. Started containers from custom images.
7. Configured host-to-container port mapping.
8. Verified the application using a browser and curl.
9. Inspected images and containers using Docker commands.
10. Explored image layers and build caching.
11. Compared changes inside containers with the original image.

## Key Learnings

- Dockerfile instructions.
- Custom image creation.
- Image tagging and versioning.
- Docker image layers.
- Build caching.
- Container deployment using custom images.
- Difference between images and running containers.

## Verification

Successfully built and deployed custom Nginx images and verified the application through the mapped host port.

## Important Observation

Changes made inside a running container do not automatically modify its original Docker image. Rebuilding an image is necessary to include application changes in a new image version.
