# Lab 10: The Minimal Container
## CS 411: Computing Paradigms (Fall 2026)

**Starter Repo:** https://github.com/cwillpinto/cs411-lab10-minimal-container

### ⚡ The Mission
Imagine deploying the provided Go API to many machines. A single-stage image can carry the Go compiler and source into the runtime image even though the service only needs its compiled binary. In class, you traced the source, build context, image layers, running container, and `/healthz` request. Now use a multi-stage build to keep build tools in the builder stage and inspect what actually reaches the runtime image. The sizes in Part A are illustrative; report your own measured sizes for Part B.

---

### Part A: The Systems Analyst (50 Points)
**Instructions:** Answer the following questions in a separate document (PDF or Markdown).

1. Explain, in terms of Linux namespaces and cgroups, why a container is not a lightweight virtual machine - what kernel resource is actually shared between the container and the host that is *not* shared in a VM?
2. Given this single-stage Dockerfile:
   ```dockerfile
   FROM golang:1.22
   WORKDIR /app
   COPY . .
   RUN go mod download
   RUN go build -o main .
   CMD ["./main"]
   ```
   Identify which instruction's layer gets invalidated (forcing a rebuild of everything below it) every time a single source file changes, even if `go.mod`/`go.sum` haven't changed at all. Explain specifically why `COPY . .` placed before `go mod download` breaks Docker's build cache for the dependency-download step, and rewrite the instruction order to fix it.
3. A naive image built `FROM golang:1.22` (base image ≈ 900MB uncompressed, including the full Go toolchain, compiler, and standard library source) plus a compiled application layer adds roughly 15MB. A multi-stage build's final stage, built `FROM scratch`, contains only a statically linked 12MB Go binary plus ~200KB of CA certificates. Compute the approximate total naive image size, the approximate total multi-stage image size, and the percentage reduction.
4. Your final production image (Part B) copies only the compiled static binary into a `scratch` base. What OS-level tooling (shell, package manager, `curl`, `ca-certificates`) is now missing from the container, and what operational tradeoff does that create the next time you need to debug a running container in production?

---

### Part B: The Implementation (50 Points)
**Instructions:** Author a **multi-stage Dockerfile** for the provided Go API (`api-service/`) that compiles the binary in a full Go build environment and ships only the compiled artifact in a minimal runtime image.

**Requirements:**
1. **Builder stage:** `FROM golang:1.22-alpine AS builder`. Copy `go.mod` first (and `go.sum` if one exists), then run `go mod download` before copying the rest of the source, so dependency layers cache independently of source-code edits. The provided starter has no `go.sum` or external dependencies, so the download step may do no work here; the ordering still shows the cache boundary. Compile a statically linked binary with `CGO_ENABLED=0 go build -o main .`.
2. **Final stage:** `FROM scratch` (or `alpine:3.19` if you need a shell for debugging - justify your choice in the theory doc, tying it to your answer for Part A, Question 4). Copy only the compiled `main` binary and any required `ca-certificates`. `EXPOSE 8080` and set `ENTRYPOINT ["/main"]`.
3. The running container must serve `GET /healthz` on port 8080, returning JSON containing a `token` field.
4. In your theory doc, record the output of `docker history api-service:latest` and report the size of each layer plus the final total image size, compared against a naive single-stage `FROM golang:1.22` build of the same app.
5. **Verification:** Run `docker build -t api-service:latest .`, then `docker run -d -p 8080:8080 api-service:latest` and request `http://localhost:8080/healthz` (PowerShell: `curl.exe http://localhost:8080/healthz`). The JSON **Success Token** `"token":"CONTAINER_MINIMAL_OK"` shows the endpoint is reachable. It does **not** prove the image is minimal; use `docker history` and the measured image size for that evidence.

---

### 🚀 Submission
1. `Lab10_Theory.pdf` (or `.md`, including your `docker history` layer table)
2. `Dockerfile`
3. The **Success Token** (`CONTAINER_MINIMAL_OK`) captured from the `curl` response
