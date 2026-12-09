# Lab 10: The Minimal Container

## Starter Repo
https://github.com/CS-USI/cs411-2026fa-lab10-minimal-container

Make your own copy before you change anything. Don't push your completed work to this
instructor starter repository. Submit the items below through Blackboard.

Full assignment: `Lab_10_The_Minimal_Container.md`.

This folder contains the Go API and an incomplete Dockerfile. Work through
the builder stage, final stage, and run checks in the Week 12 slides, then
complete the Dockerfile. The provided `api-service/` has `go.mod` and
`main.go`; it has no `go.sum` because it has no external dependencies.

## Run
```bash
docker build -t api-service:latest .
docker run -d -p 8080:8080 api-service:latest
curl.exe http://localhost:8080/healthz
docker history api-service:latest
```
Complete the TODOs in `Dockerfile`. The `/healthz` JSON response contains
`"token":"CONTAINER_MINIMAL_OK"` when the service is reachable. Record
`docker history` and the image size as separate evidence of the image contents.

## Submit
1. `Lab10_Theory.pdf` (or `.md`, including your `docker history` layer table)
2. `Dockerfile`
3. The Success Token from the `curl` response
