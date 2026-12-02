# gVisor in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [google/gvisor](https://github.com/google/gvisor) by Google · License: Apache-2.0 (see LICENSE).

**Layer:** Guards — How you keep a swarm safe: tests, red-teaming, tracing, sandboxing and secret scanning.

## What it is

gVisor implements the Linux system-call surface in a memory-safe user-space kernel (the Sentry). Containers run with runsc instead of runc, so code that escapes the app still hits gVisor, not your host kernel. Used by Cloud Run and GKE Sandbox.

## Its job in a swarm

The sandbox. Any code an agent writes or downloads runs under runsc before it touches anything real.

## Install

```bash
# Linux: install runsc from https://gvisor.dev/docs/user_guide/install/
```

## Quick start

```bash
sudo runsc install            # registers the runtime with Docker
sudo systemctl restart docker
docker run --rm --runtime=runsc python:3.12 \
  python -c "print('hello from the sandbox')"
```

## Wiring it in, step by step

1. Install runsc on a Linux host.
2. Register it as a Docker runtime.
3. Run agent code with --runtime=runsc, no host mounts, no network if possible.
4. On macOS, use a Linux VM.

## Works well with

- **Magika** — AI file-type detection that knows what a file really is, even when the name lies. ([mirror](https://github.com/chaitu0608/magika))
- **Cloud Run MCP** — Lets agents deploy what they build straight to Cloud Run. ([mirror](https://github.com/chaitu0608/cloud-run-mcp))

## Check it is connected

Run `npx github:chaitu0608/agent-stack doctor` — it runs `runsc --version` and reports this tool on the Agent Stack dashboard.

## Official documentation

https://gvisor.dev/docs/
