# Containers

Container builds and Compose work done with Docker and Compose.

## Contents

| Directory | Project | What it does |
| --- | --- | --- |
| [joke-dashboard](joke-dashboard/) | Two service Compose stack | A producer and a consumer sharing a volume, fetching a dad joke from [icanhazdadjoke.com](https://icanhazdadjoke.com) every 30 seconds, served at `localhost:8080`, running as non-root |
| [status-page](status-page/) | Multistage image | A static page showing the hostname and date, generated in a build stage, served by unprivileged nginx (runs as non-root), with a health check |

## Requirements

Docker Engine with the Compose plugin. No credentials are needed: the dad joke API is public and keyless.

## Running

The Compose stack:

    cd joke-dashboard
    docker compose up --build

The `status-page` image:

    cd status-page
    docker build -t status-server:1.0.0 .
    docker run -d --rm -p 8080:8080 --name status status-server:1.0.0

Open `http://localhost:8080` or check with `curl -s localhost:8080`.
`docker ps` shows the health status after the first check, and
`docker logs status` shows the access log.
