# Docker Configuration Management

## Objective
Learn how to manage application configuration using environment variables, `.env` files, and Docker Compose.

## Environment
- Ubuntu 24.04 on WSL 2
- Docker Engine
- Docker Compose
- Nginx
- Python
- MySQL

## Hands-on Exercises

1. Passed environment variables through Docker CLI.
2. Created and used `.env` files.
3. Configured environment variables in Docker Compose.
4. Used the `env_file` option in Compose.
5. Created an `.env.example` file to document required variables.
6. Added `.env` files to `.gitignore`.
7. Updated application configuration without rebuilding the Docker image.
8. Changed the application version from 2.0 to 3.0 using configuration.

## Key Learnings

- Environment variables in Docker.
- Managing configuration separately from application code.
- Using `.env` files.
- Docker Compose environment configuration.
- Protecting sensitive configuration from Git.
- Difference between application code and runtime configuration.

## Security Notes

- Do not commit actual passwords, API keys, or secrets.
- Keep sensitive `.env` files out of GitHub.
- Use `.env.example` to show the required variable names without exposing real values.

## Outcome

Successfully managed application configuration using Docker environment variables and Docker Compose.
