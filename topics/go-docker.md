# Docker & Containers interview questions

Images, layers and the build cache, multi-stage Dockerfiles for Go, scratch and distroless, Compose for local development, volumes and networking, signals and PID 1, image security, multi-arch builds. Middle · 18 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-docker/)** · [All Go topics](../README.md#all-topics)

### 1. What is a container, how does it differ from a virtual machine, and what do namespaces and cgroups give it?

A container is an ordinary Linux process that the kernel isolates: namespaces give it its own view of the system, and cgroups limit how much CPU and memory it may use. A virtual machine boots a whole guest kernel on virtual hardware; all containers on a host share the host's kernel.

[Full answer →](https://irbisa.com/topic/go-docker/#q-71818)

### 2. What is the difference between an image, a container and a registry, and what is an image layer?

An image is a read-only stack of filesystem layers plus a config (command, environment, user); a container is a running instance of an image with a thin writable layer on top; a registry stores images by name and tag. A layer holds the file changes of one build step.

[Full answer →](https://irbisa.com/topic/go-docker/what-is-the-difference-between-an-image-a-container-and-a-registry/)

### 3. What do `RUN`, `CMD` and `ENTRYPOINT` do in a Dockerfile, and why does the exec form `["/api"]` matter?

`RUN` executes at build time and saves a layer; `ENTRYPOINT` (the program) and `CMD` (its default arguments, replaced by whatever follows the image name in `docker run`) act when the container starts. Use the exec form `["/api"]`: the binary becomes PID 1, with no `/bin/sh -c` in front.

[Full answer →](https://irbisa.com/topic/go-docker/#q-76802)

### 4. What is the difference between `EXPOSE` and `-p 8080:8080`, and why is a Go server listening on `127.0.0.1:8080` unreachable through a published port?

`EXPOSE` only documents the port the app listens on; it opens nothing. `-p 8080:8080` publishes it: Docker forwards port 8080 of the host to port 8080 of the container. That traffic arrives on the container's network interface, not on its loopback, so the server has to listen on `:8080`.

[Full answer →](https://irbisa.com/topic/go-docker/#q-76803)

### 5. What is the difference between a named volume and a bind mount, where should Postgres keep its data in Compose, and what does `docker compose down -v` delete?

Both keep data outside the container's writable layer, so it survives `docker rm`. A named volume is storage Docker manages, the place for Postgres data; a bind mount maps a host directory into the container, for code, config and fixtures. `down -v` deletes the named volumes.

[Full answer →](https://irbisa.com/topic/go-docker/#q-76804)

### 6. How do you write a production Dockerfile for a Go service, and what breaks when the binary runs on `scratch`?

Use a multi-stage build: compile a static binary with `CGO_ENABLED=0` in a `golang` image, then copy only that binary into `distroless/static` or `scratch`. On `scratch` what breaks is usually not the binary but the files it reads at runtime: CA certificates and timezone data.

[Full answer →](https://irbisa.com/topic/go-docker/#q-71214)

### 7. Find the bug: after a one-line change in a handler, `docker build` downloads every module again and recompiles the whole dependency tree.

```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.25 AS build
WORKDIR /src
COPY . .
RUN go mod download
RUN CGO_ENABLED=0 go build -o /out/api ./cmd/api

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/api /api
ENTRYPOINT ["/api"]
```

`COPY . .` comes before `go mod download`, so a change to any file invalidates that layer and every layer after it, the download included. Copy only `go.mod` and `go.sum` first, download, then copy the source; cache mounts keep the compiled packages between builds.

[Full answer →](https://irbisa.com/topic/go-docker/#q-76805)

### 8. What is the Docker build context, and what goes wrong when a Go repository has no `.dockerignore`?

The build context is the directory passed to `docker build` (the final `.`), and the only host files `COPY` can read. Without a `.dockerignore`, `COPY . .` copies all of it, `.git` and `.env` files included, so secrets reach image layers and unrelated changes break the cache.

[Full answer →](https://irbisa.com/topic/go-docker/#q-76806)

### 9. An image built on an Apple Silicon Mac fails on an amd64 server with `exec /api: exec format error`. Why, and how do you build one image for both architectures?

A Go binary is machine code for one CPU architecture, and on an M-series Mac `docker build` produces a `linux/arm64` image by default, which an amd64 kernel cannot run. Build both with `docker buildx build --platform linux/amd64,linux/arm64`, and let Go cross-compile instead of emulating.

[Full answer →](https://irbisa.com/topic/go-docker/#q-76807)

### 10. Why is deploying `:latest` a bad idea, and what is the difference between an image tag and a digest?

A tag is a movable name in the registry, and `latest` is just the default tag, not "the newest": what it points to can change between two pulls. A digest (`@sha256:...`) is the hash of the image manifest itself, so it always means exactly the same bytes.

[Full answer →](https://irbisa.com/topic/go-docker/#q-76808)

### 11. The Alpine-based container starts via `entrypoint.sh`, which reads a secret and runs `/app/server`. Pods now take the full 30 s to stop and never log a shutdown. Why?

The script is PID 1 and the Go binary is its child, so the kubelet's `SIGTERM` goes to `sh`, which neither forwards it nor, as PID 1 without a handler, even dies of it. Go never sees the signal, and after 30 s everything gets `SIGKILL`.

[Full answer →](https://irbisa.com/topic/go-docker/#q-71805)

### 12. Why should a Go container run as a non-root user, and how do you set that up on `scratch` or distroless?

Without user namespaces, UID 0 in a container is UID 0 on the host, held back only by dropped capabilities and seccomp, so a compromised root process is one kernel or runtime bug from the node. A Go binary needs no privileges: set a numeric `USER` in the image and enforce it with `runAsNonRoot`.

[Full answer →](https://irbisa.com/topic/go-docker/#q-71804)

### 13. Why must secrets never be baked into a container image, and how should a Go service get them instead, at build time and at runtime?

Every layer of an image is readable by anyone who can pull it, and deleting a file or overriding a variable in a later layer does not remove it from the earlier one. Build-time secrets go through BuildKit secret mounts; runtime secrets come from the platform as env vars or mounted files.

[Full answer →](https://irbisa.com/topic/go-docker/#q-71806)

### 14. How do you set up local development for a Go service with Postgres and Redis in Docker Compose, and how do you make the service wait until the database is ready?

One `compose.yaml`: the service built from its Dockerfile, Postgres and Redis from official images, a named volume for the data. A plain `depends_on` waits only for the Postgres container to start; `condition: service_healthy` with a `pg_isready` healthcheck waits until it accepts connections.

[Full answer →](https://irbisa.com/topic/go-docker/#q-76809)

### 15. Find the bug: the API reaches Postgres when started with `go run`, but in Compose it exits with `dial tcp 127.0.0.1:5432: connect: connection refused`.

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      DATABASE_URL: postgres://app:app@localhost:5432/app?sslmode=disable
    depends_on:
      postgres:
        condition: service_healthy
  postgres:
    image: postgres:17-alpine
    environment: {POSTGRES_USER: app, POSTGRES_PASSWORD: app, POSTGRES_DB: app}
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 2s
```

Inside a container `localhost` is the container itself, and nothing in the `api` container listens on 5432. Compose puts both services on one network where every service name resolves to its container, so the address is `postgres:5432`.

[Full answer →](https://irbisa.com/topic/go-docker/#q-76810)

### 16. How do you secure a Go service's container image beyond running as non-root: scanning, SBOMs, signing and runtime restrictions?

Ship as little as possible, know what is inside, keep it patched, prove where it came from, and limit what the running container may do. For Go that means a static binary on distroless, a scanner and an SBOM in CI, digest-pinned bases rebuilt often, signed images and a locked-down runtime.

[Full answer →](https://irbisa.com/topic/go-docker/#q-76811)

### 17. The service runs on distroless, so `docker exec -it api sh` fails with `executable file not found`. How do you debug the running container?

Bring the tools from outside instead of shipping them in the image: a debug container that joins the target's process and network namespaces. In Docker that is `--pid` and `--network` set to `container:api`, or `docker debug`; in Kubernetes, an ephemeral container from `kubectl debug --target`.

[Full answer →](https://irbisa.com/topic/go-docker/#q-76812)

### 18. What is the difference between Docker, containerd, runc and Podman, and what changed for your images when Kubernetes removed dockershim in 1.24?

They are layers of one stack: `dockerd` builds and manages, containerd pulls images and runs containers, runc creates the process with namespaces and cgroups. Images follow the OCI specs, so a Docker-built image runs unchanged on containerd or CRI-O: dropping dockershim did not touch images.

[Full answer →](https://irbisa.com/topic/go-docker/#q-76813)
