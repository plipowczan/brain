---
title: "Docker"
date: 2026-04-09
enableToc: true
openToc: true
tags: ["tool", "devops", "containers"]
type: tool
agent-created: true
summary: "Container platform for packaging and deploying applications"
homepage: "https://www.docker.com/"
sources: ["_raw/processed/2026-12-04_mutagen-synchronization.md"]
---
# Docker

Container platform for packaging, distributing, and running applications in isolated environments.

## Links
### Description
Docker enables consistent development and deployment environments through containerization.
### Download or use
[docker.com](https://www.docker.com/products/docker-desktop/)

## Reasoning for
Essential infrastructure tool. Used for:
- Local development environments
- Deploying [[Qamera AI]] services
- Running [[NemoClaw]] (k3s-based setup)
- Isolating services and dependencies

Docker Inc. also owns [[Mutagen]], file synchronization and network forwarding for working against code in containers or on remote hosts.

## Alternatives considered
- Podman — Docker-compatible, daemonless. Good alternative but Docker has broader ecosystem.

## Resources
[Docker Documentation](https://docs.docker.com)

---
Template: [[templates/tool]]
