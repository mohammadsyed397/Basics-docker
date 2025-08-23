# Basics-docker

This module contains the basic commands of Docker which were used to build Dockerfiles.  
It demonstrates **fundamental Docker concepts**, Dockerfile instructions, and container management commands with practical examples.

---

## Table of Contents

- [Overview](#overview)
- [Dockerfile Example](#dockerfile-example)
- [Docker CLI Commands](#docker-cli-commands)
- [How to Build and Run](#how-to-build-and-run)
- [Additional Resources](#additional-resources)

---

## Overview

Docker allows developers to package applications and dependencies into **containers**, ensuring portability and consistency across environments.  
This repository provides examples of Dockerfiles and Docker commands for beginners.

---

## Dockerfile Example

Here’s a **complete example Dockerfile** demonstrating all the instructions used in this repository:

```dockerfile
# Use a base image
FROM almalinux:9

# Install nginx
RUN dnf install -y nginx

# Remove default index.html (optional)
RUN rm -rf /usr/share/nginx/html/index.html

# Copy custom index.html to container
COPY index.html /usr/share/nginx/html/index.html

# Set metadata
LABEL maintainer="Mohammad Syed" version="1.0"

# Set environment variable
ENV APP_ENV=production

# Set working directory
WORKDIR /app

# Expose port
EXPOSE 80

# Define default command
CMD ["nginx", "-g", "daemon off;"]

# Set entrypoint
ENTRYPOINT ["nginx"]

# Build-time argument
ARG VERSION=1.0

# Instructions for child images
ONBUILD COPY . /app

# Set user
USER nginx
