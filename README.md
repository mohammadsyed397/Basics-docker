# Basics-docker
This module contains the basic commands of docker which were used to build docker files
# Basics-docker

This repository demonstrates **fundamental Docker concepts**, Dockerfile instructions, and container management commands with practical examples.

---

## Table of Contents

- [Overview](#overview)
- [Dockerfile Instructions](#dockerfile-instructions)
- [Docker CLI Commands](#docker-cli-commands)
- [How to Build and Run](#how-to-build-and-run)
- [Additional Resources](#additional-resources)

---

## Overview

Docker allows developers to package applications and dependencies into **containers**, ensuring portability and consistency across environments. This repository provides examples of Dockerfiles and Docker commands for beginners.

---

## Dockerfile Instructions

Below are the common Dockerfile instructions demonstrated in this repository:

### `FROM`
Specifies the base image:
```dockerfile
FROM almalinux:9
RUN

Executes commands during image build:

RUN dnf install -y nginx

COPY

Copies files from host to container:

COPY index.html /usr/share/nginx/html/index.html

CMD

Specifies default container command:

CMD ["nginx", "-g", "daemon off;"]

LABEL

Adds metadata to the image:

LABEL maintainer="Mohammad Syed" version="1.0"

EXPOSE

Declares container ports:

EXPOSE 80

ENV

Sets environment variables:

ENV APP_ENV=production

WORKDIR

Sets working directory for subsequent commands:

WORKDIR /app

ENTRYPOINT

Defines container executable:

ENTRYPOINT ["nginx"]

ARG

Defines build-time variables:

ARG VERSION=1.0

ONBUILD

Instructions to run when this image is used as a base:

ONBUILD COPY . /app

USER

Sets the user for container processes:

USER nginx

