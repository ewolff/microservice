# Docker Daemon Connectivity Troubleshooting

## Purpose
Diagnose Docker CLI failures to connect to the Docker Engine on macOS without changing Docker configuration or deleting data.

## Safe diagnostic sequence
Run these commands in order and record the exact error output:

1. `docker desktop status` — when supported, reports Docker Desktop's state.
2. `docker context show` and `docker context ls` — identify the selected context and available endpoints.
3. `docker version` — compare client output with server output; a connection failure normally identifies the daemon endpoint problem.
4. `docker info` — request Engine details and capture the exact connectivity error.
5. `printf 'DOCKER_HOST=%s\nDOCKER_CONTEXT=%s\n' "${DOCKER_HOST-}" "${DOCKER_CONTEXT-}"` — check environment overrides that may point the CLI away from the expected context.
6. `ls -ld "$HOME/.docker/run" "$HOME/.docker/run/docker.sock"` — inspect the default Docker Desktop socket and its filesystem permissions without changing them.
7. `pgrep -fl 'Docker|com.docker'` — check whether Docker Desktop processes are present.

If an endpoint from the selected context differs from the socket or endpoint in the error, first confirm the context/override mismatch. If the expected socket is absent or inaccessible, report that observation and check Desktop state. When sandbox restrictions may be involved, repeat only the read-only status/connectivity check outside the sandbox after approval. Do not use `sudo`, change socket permissions, restart Desktop, switch contexts, or edit Docker configuration without user approval.

## Findings for this incident
- Baseline from the prior Compose phase: Docker CLI 29.9.3 and Docker Compose v5.7.1.
- `docker version` printed the client version but could not access `unix:///Users/alfadio/.docker/run/docker.sock` due to a permission error.
- `docker context show` selected `desktop-linux`; `docker context ls` maps it to `unix:///Users/alfadio/.docker/run/docker.sock`.
- `DOCKER_HOST` and `DOCKER_CONTEXT` were empty.
- The socket exists at that path and is owned by the current user (`alfadio`) with displayed mode `srwxr-xr-x`; its parent directory is also owned by that user.
- In the sandbox, both `docker version` and `docker info` fail with permission denied for the Docker API socket.
- In the sandbox, `docker desktop status` cannot create its log under `~/Library/Containers/com.docker.docker/Data/log/host`; `pgrep` cannot access the macOS process list. These are sandbox access failures, not evidence that Desktop is stopped.
- Outside the sandbox, `docker desktop status` reported `Status running`.
- Outside the sandbox, `docker version` successfully returned Docker Desktop 4.100.1 and Engine 29.9.3. This confirms that the earlier socket error was caused by the sandbox's host socket access restriction, not a stopped daemon or incorrect context.

## Verification
After any approved remediation, verify with `docker version` and `docker info`. Record whether the server section is returned. For this incident, outside-sandbox `docker version` returned the Engine server section successfully; no Docker configuration or data remediation was needed or performed.
