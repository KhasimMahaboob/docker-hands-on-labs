# Docker Compose

## Objective
Learn how to manage and run multiple Docker containers together using Docker Compose.

## Environment
- Ubuntu on WSL 2
- Docker Engine
- Docker Compose
- Nginx
- MySQL

## Hands-on Exercises

1. Created a Docker Compose YAML configuration file.
2. Configured Nginx and MySQL as separate services.
3. Defined service names and container configurations.
4. Configured environment variables for MySQL.
5. Used a `.env` file to manage configuration values.
6. Configured a named volume for MySQL data persistence.
7. Started multiple services using Docker Compose.
8. Verified that services could communicate using service names.
9. Tested MySQL database connectivity.
10. Managed containers using Docker Compose commands.

## Key Learnings

- Docker Compose fundamentals.
- YAML configuration.
- Multi-container service management.
- Environment variables and `.env` files.
- Named volumes and data persistence.
- Service-to-service communication.
- Docker Compose lifecycle commands.

## Verification

Successfully started and managed Nginx and MySQL services using Docker Compose and verified database connectivity.

## Important Observation

Docker Compose allows multiple related containers to be defined and managed through a single YAML configuration file. Named volumes help preserve database data beyond the container lifecycle.
