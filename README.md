# Basics-docker 🚀

[![Docker](https://img.shields.io/badge/Docker-Container-blue)](https://www.docker.com/)

This repository contains **basic Docker commands** and examples of Dockerfile instructions used to build containers.  
It demonstrates how to create Docker images, run containers, and manage Docker environments with practical examples.

---

## Overview

Docker allows developers to package applications and dependencies into **containers**, ensuring portability and consistency across environments.  
This repository provides examples of Dockerfiles and Docker commands for beginners.

---

## Dockerfile with Explanations and Docker Commands 🐳💻

Below is a **complete Dockerfile example** with line-by-line explanations, followed by **all the Docker CLI commands** you need to build, run, and manage containers.

```dockerfile
# Use a base image
FROM almalinux:9
# FROM sets the starting point for the image, using an official Linux image.

# Install nginx
RUN dnf install -y nginx
# RUN executes commands during the image build; here it installs nginx.

# Remove default index.html
RUN rm -rf /usr/share/nginx/html/index.html
# Removes the default nginx page so we can add a custom one.

# Copy custom index.html to container
COPY index.html /usr/share/nginx/html/index.html
# COPY transfers files from host machine to container.

# Set metadata
LABEL maintainer="Mohammad Syed" version="1.0"
# LABEL adds metadata like maintainer and version information.

# Set environment variable
ENV APP_ENV=production
# ENV sets environment variables inside the container.

# Set working directory
WORKDIR /app
# WORKDIR sets the directory for subsequent commands.

# Expose port
EXPOSE 80
# EXPOSE declares the port the container will listen on (documentation purpose only).

# Define default command
CMD ["nginx", "-g", "daemon off;"]
# CMD specifies the default command to run when container starts.

# Set entrypoint
ENTRYPOINT ["nginx"]
# ENTRYPOINT defines the executable that always runs in the container.

# Build-time argument
ARG VERSION=1.0
# ARG defines a variable that can be passed at build time.

# Instructions for child images
ONBUILD COPY . /app
# ONBUILD executes instructions when this image is used as a base for another image.

# Set user
USER nginx
# USER sets which user will run the container processes.
# Build Docker image
docker build -t basics-docker .

# List all images
docker images

# Run a container in detached mode, mapping host port 8080 to container port 80
docker run -d -p 8080:80 basics-docker

# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# View container logs
docker logs <container_id>

# Open an interactive shell inside a running container
docker exec -it <container_id> /bin/bash

# Inspect detailed metadata of a container
docker inspect <container_id>

# Stop a running container
docker stop <container_id>

# Start a stopped container
docker start <container_id>

# Restart a container
docker restart <container_id>

# Remove a container
docker rm <container_id>

# Remove an image
docker rmi <image_id>

# List Docker networks
docker network ls

# List Docker volumes
docker volume ls

# Clean up unused Docker resources
docker system prune
