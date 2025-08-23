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

Here’s a **complete Dockerfile example** demonstrating all instructions used in this repository, with explanations:

```dockerfile
# Use a base image
FROM almalinux:9
# FROM sets the starting point for the image, using an official Linux image here.

# Install nginx
RUN dnf install -y nginx
# RUN executes commands during the image build; here it installs nginx.

# Remove default index.html (optional)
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
