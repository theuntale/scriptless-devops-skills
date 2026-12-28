---
name: containers-docker
description: "Build and run small, safer container images: multi-stage builds, pinned base images, non-root user, .dockerignore, build secrets, healthchecks, resource limits, compose basics, debugging a container that exits. Use when writing or reviewing a Dockerfile or compose file, or diagnosing a failing container. Not for Kubernetes (kubernetes-ops) or image vulnerability management."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Containers with Docker

Checked: 2026-12. Docker build best practices page (multi-stage, digest pinning, `USER`, `.dockerignore`). `HEALTHCHECK` per https://docs.docker.com/reference/dockerfile/ (`HEALTHCHECK [OPTIONS] CMD command`, `HEALTHCHECK NONE`; options `--interval`, `--timeout`, `--start-period`, `--retries`, `--start-interval`; only the last one in a Dockerfile counts). Build secrets per https://docs.docker.com/build/building/secrets/ (`docker build --secret id=NAME,src=FILE`, then `RUN --mount=type=secret,id=NAME` in the Dockerfile; the secret exists only during that step). Compose `depends_on` conditions (`service_started`, `service_healthy`, `service_completed_successfully`), the 10 second default `docker stop` grace period and exec-form versus shell-form signal handling were checked in the Docker documentation sources.

## Purpose and boundaries
Small, reproducible images that run without privilege and fail loudly. Podman and other runtimes follow the same Dockerfile concepts; flags may differ.

## Inputs to ask for
Language and build tool, where the image runs, registry, whether it needs root or special devices, how secrets reach it at runtime.

## Steps
1. **Read first.** The Dockerfile, `.dockerignore`, compose file, and `docker image ls` / `docker history <image>` for size and layers.
2. **Pin the base image. (edit)** Tags are mutable. Pin by digest for reproducibility (with a comment holding the readable tag) and plan how digests are updated. Use a minimal official base suited to the runtime.
3. **Multi-stage build. (edit)** Build tools and compilers in the build stage; the final stage copies only the artefact. Order layers from least to most frequently changing so dependency installs stay cached.
4. **Run without privilege. (edit)** Create a user with a fixed UID and set `USER`; no `sudo`. Mounted volumes need matching ownership. Do not run containers `--privileged` or mount the Docker socket unless that is the explicit purpose and approved.
5. **Keep secrets out of the image. (edit)** Anything in `ENV`, `ARG` or a copied file stays in layers, even if removed later. Use build secrets for build-time needs and runtime injection (environment or mounted files from the platform) for runtime. Add `.dockerignore` for `.git`, `.env`, local keys and build output.
6. **Make it observable and stoppable. (edit)** Log to stdout and stderr; handle SIGTERM (use the exec form of `CMD` so the app is PID 1 and receives signals, or an init process); define a `HEALTHCHECK` for long-running services.
6b. Patch by rebuilding and redeploying the image, never the live container; watch the age of running containers.
7. **Set limits and restart policy** at run time: memory and CPU limits, a restart policy that does not hide crash loops.
8. **Compose. (edit)** One file per environment concern, named volumes for data, health-based `depends_on` conditions instead of sleep, no secrets in the file.
9. **Debug an exiting container (read-only).** `docker ps -a` (exit code), `docker logs --tail 100 <name>`, `docker inspect <name>` (State, OOMKilled, mounts), `docker events --since 10m`. Exit 137 usually means killed (often out of memory); 139 a crash. Then reproduce interactively with a shell as a new container, not by editing the running one.
10. **Mutating, after the above:** `docker build`, `docker push`, `docker rm`, `docker system prune`. Check what prune would remove before running it; never chain with `;`.

Stop if the image will be pushed to a shared registry and nobody approved it.

## Verify
`docker image ls` shows the expected size drop; `docker image inspect -f '{{.Config.User}}' <image>` shows a non-root user (empty means root), and `docker run --rm --entrypoint id <image>` confirms it when the image has `id` (a plain `docker run <image> id` passes `id` to the entrypoint instead); `docker history --no-trunc <image>` shows no secret in build arguments or commands (it does not show files copied into layers: scan the image with a secret scanner as well); `docker inspect` shows healthy status; stop returns within the grace period.

## Failure modes
- Floating `latest` tag: a rebuild or a pull silently changes what runs.
- Secret removed in a later layer but still readable in history.
- Shell-form `CMD` swallows SIGTERM so stops take 10 seconds then kill.
- Data written inside the container is lost on removal.
- Pruning on a shared host removes images or volumes someone needs.

## Human gate
Ask before: pushing images to a shared registry or overwriting a tag, `docker system prune` or volume removal on a shared host, privileged mode, host network, mounting the Docker socket or host paths, changing a production container's limits.

## Ask your AI
"Review this Dockerfile and compose file for pinning, user, secrets, layer order, signals and healthcheck, and return a corrected version as a diff with a one-line reason per change. Do not build or push anything."
