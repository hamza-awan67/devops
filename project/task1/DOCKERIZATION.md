# Task 1 - Dockerization of GoatCounter

## Objective
The objective of this task is to containerize the GoatCounter application using Docker.

## Application
GoatCounter is an open-source web analytics application used to track website visitors.

## Dockerfile
The project includes a Dockerfile that uses a multi-stage build:

1. Uses the Golang image to compile the application.
2. Builds the GoatCounter executable.
3. Copies the executable into a lightweight Alpine Linux image.
4. Exposes the required application ports.
5. Creates a persistent data directory.

## Docker Image

Docker Hub repository:

`hamza1975/goatcounter`

Image tag:

`v1`

## Build Image

```bash
docker build -t goatcounter:v1 .
