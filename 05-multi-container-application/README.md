# Multi-Container Application Using Docker

## Objective
Build and run a multi-container application using Docker. Understand how frontend, backend, and database services communicate with each other.

## Environment
- Ubuntu 24.04 on WSL 2
- Docker Engine
- Docker CLI
- Nginx
- Python
- MySQL
- Docker bridge network

## Application Architecture

The application contains three main services:

1. **Frontend:** Nginx serves the frontend application.
2. **Backend:** Python handles API requests and application logic.
3. **Database:** MySQL stores application data.

## Hands-on Exercises

1. Created a custom Docker network for application communication.
2. Created a custom Nginx frontend image.
3. Created a Python backend application.
4. Connected the backend application to MySQL.
5. Configured Nginx as a reverse proxy.
6. Used JavaScript Fetch API to communicate with backend API endpoints.
7. Implemented API endpoints:
   - `/api/`
   - `/api/students`
   - `/api/health`
8. Used PyMySQL for Python-to-MySQL communication.
9. Created and retrieved student records.
10. Tested database connectivity and application health.

## Key Learnings

- Multi-container application architecture.
- Communication between Docker containers.
- Docker custom bridge networking.
- Nginx reverse proxy configuration.
- Frontend and backend communication.
- Python API development.
- MySQL database integration.
- API testing using curl.

## Verification

Tested application endpoints using curl and verified that the frontend, backend, and database services communicated successfully.

## Outcome

Successfully built and tested a multi-container application using Docker, Nginx, Python, and MySQL.
