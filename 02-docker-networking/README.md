# Docker Networking

## Objective
Understand how Docker containers communicate with each other and external networks.

## Environment
- Ubuntu 24.04 on WSL 2
- Docker Engine
- BusyBox containers
- Custom Docker bridge networks

## Hands-on Exercises

1. Explored Docker default networks:
   - Bridge
   - Host
   - None
2. Created a custom bridge network named `my-network`.
3. Connected two BusyBox containers to the custom network.
4. Tested container-to-container communication using ping.
5. Inspected container IP addresses and network configuration.
6. Created a second bridge network named `isolated-network`.
7. Verified network isolation between containers on different networks.
8. Connected an existing container to multiple networks.
9. Tested communication across both networks.
10. Explored Docker embedded DNS and container-name resolution.

## Key Learnings

- Docker bridge networking.
- Container IP addressing.
- Network isolation.
- Container-to-container communication.
- Docker embedded DNS.
- Connecting containers to multiple networks.

## Verification

Successfully tested connectivity between containers using both container names and IP addresses.

Verified that containers on separate user-defined networks could not communicate until network connectivity was explicitly established.

## Important Observation

User-defined bridge networks provide automatic DNS resolution between containers and help establish controlled communication boundaries.
