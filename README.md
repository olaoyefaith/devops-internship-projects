# DevOps Internship Projects — Reproducible Implementation Guide

This repository documents two hands-on projects built in a local DevOps lab. It is intended to be a reproducible guide: follow the chapters in order, verify each checkpoint, and compare your results with the expected outcomes.


## Projects

1. **Jenkins Remoting Infrastructure** — a Jenkins controller with two Docker-based inbound agents: a build agent for Java/Gradle work and a Docker agent for image/container operations.
2. **Java Gradle CI/CD** — a Java inventory service built and tested on the build agent, packaged as a JAR, then containerized and deployed by the Docker agent through Jenkins.

## Lab environment used

- Windows 11 host
- VirtualBox
- Vagrant
- Ubuntu 22.04 guest
- Docker Engine and Docker Compose plugin in the guest
- Jenkins controller container
- Jenkins inbound agents using WebSocket
- Java 21 and Gradle 8.14.3 for the application build

Versions may change over time. Where versions are pinned, use the version shown in this guide or confirm a compatible release before substituting it.

## Documentation navigation

- [00 — Lab setup](docs/00-lab-setup.md)
- [01 — Jenkins remoting infrastructure](docs/01-jenkins-remoting.md)
- [02 — Java Gradle CI/CD pipeline](docs/02-java-gradle-cicd.md)
- [03 — Troubleshooting and recovery](docs/03-troubleshooting.md)
- [04 — Evidence and screenshots](docs/04-evidence-checklist.md)

## Architecture overview

```mermaid
flowchart TD
    W[Windows 11 Host] --> V[VirtualBox VM managed by Vagrant]
    V --> D[Docker Engine]
    D --> J[Jenkins Controller Container]
    D --> B[Build Agent Container]
    D --> A[Docker Agent Container]
    GH[GitHub: application repository] --> J
    J --> B
    J --> A
    B -->|build, tests, JAR| A
    A -->|build image and deploy| D
    D --> APP[Inventory service container]
```

## Important status note

This guide includes the implementation and debugging paths from the lab. Some later checkpoints (Docker CLI verification inside the recreated Docker agent, both nodes online, and a fully green deployment pipeline) were not yet confirmed in the recorded session. Do not mark them complete until you run the verification commands and capture your own evidence.


## Submission guidance

Keep application source code, infrastructure configuration, documentation, and evidence clearly organized. Never commit agent secrets, private keys, access tokens, `.env` files, or credentials. If a secret has been exposed, rotate it before continuing.
