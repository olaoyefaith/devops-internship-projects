# 01 — Jenkins Remoting Infrastructure

## Objective
Run Jenkins in a container and distribute work across two inbound agents. The build agent is intended for Java/Gradle work; the Docker agent is intended for Docker image and container operations.

## Architecture
```mermaid
flowchart TD
  C[Windows host browser] -->|localhost:8081| J[Jenkins controller container]
  J -->|WebSocket inbound connection| B[Build Agent]
  J -->|WebSocket inbound connection| D[Docker Agent]
  B[Build Agent: Java and Gradle]
  D[Docker Agent: Docker CLI]
  D -->|mounted Docker socket| E[Docker Engine on Ubuntu VM]
```
Jenkins agents initiate WebSocket connections to the controller, so the agent container needs the controller URL, node name, and node secret. WebSocket remoting uses the Jenkins HTTP(S) endpoint; it does not require exposing the separate inbound TCP port.

## 1. Create infrastructure directories
Inside Ubuntu:
```bash
mkdir -p ~/internship-projects/01-jenkins-remoting/infra/jenkins/agent
cd ~/internship-projects/01-jenkins-remoting/infra/jenkins
```

Use this directory to hold Compose configuration, agent Dockerfiles, and build context files. Avoid committing `.env` files containing credentials.


## 2. Compose configuration concept
Create `docker-compose.yml` in the Jenkins infrastructure folder. This is a template: use the exact image names and paths you have built in your lab, and keep secrets in a local `.env` file that is excluded from Git.

```yaml
services:
  jenkins:
    image: jenkins/jenkins:lts-jdk21
    container_name: internship-jenkins
    restart: unless-stopped
    ports:
      - "8081:8080"
    volumes:
      - jenkins_home:/var/jenkins_home

  build-agent:
    build:
      context: ./agent
      dockerfile: Dockerfile
    container_name: internship-build-agent
    restart: unless-stopped
    depends_on:
      - jenkins
    environment:
      JENKINS_URL: http://jenkins:8080
      JENKINS_AGENT_NAME: build-agent
      JENKINS_AGENT_SECRET: ${BUILD_AGENT_SECRET}
      JENKINS_WEB_SOCKET: "true"
    volumes:
      - build_agent_work:/home/jenkins/agent

  docker-agent:
    build:
      context: ./agent
      dockerfile: Dockerfile.docker
    container_name: internship-docker-agent
    restart: unless-stopped
    depends_on:
      - jenkins
    environment:
      JENKINS_URL: http://jenkins:8080
      JENKINS_AGENT_NAME: docker-agent
      JENKINS_AGENT_SECRET: ${DOCKER_AGENT_SECRET}
      JENKINS_WEB_SOCKET: "true"
    volumes:
      - docker_agent_work:/home/jenkins/agent
      - /var/run/docker.sock:/var/run/docker.sock

volumes:
  jenkins_home:
  build_agent_work:
  docker_agent_work:
```
**Configuration caveat:** Environment variable names supported by inbound-agent image versions may differ. Validate the image's documented entrypoint parameters and your actual Compose file. In the lab, agents were started using inbound-agent command arguments including controller URL, WebSocket mode, node name, secret, and work directory. Do not paste real node secrets into documentation or source control.



The Jenkins controller is running and accessible through the web interface.

![Jenkins Dashboard](../images/project-1/01-jenkins-dashboard.png)


## 3. Jenkins controller
The controller stores Jenkins configuration and orchestrates jobs; it should not execute builds in this lab. The named volume `jenkins_home` persists configuration across container recreation.

Start the controller first:
```bash
sudo docker compose up -d jenkins
sudo docker ps
sudo docker logs --tail 100 internship-jenkins
```
Open `http://localhost:8081` on the Windows host. Complete the unlock and initial setup wizard. If the initial password is required, retrieve it from the controller container's initial setup file as instructed by the Jenkins setup screen; do not publish the password.

After setup, navigate to **Manage Jenkins → Nodes** (menu wording may vary).

## 4. Create the Build Agent node
In Jenkins, create a permanent node named `build-agent`.
Suggested configuration:
- Remote root directory: `/home/jenkins/agent`
- Labels: `build`
- Executors: `1`
- Launch method: launch agent by connecting it to the controller (inbound)
- WebSocket: enabled when using the inbound-agent container command

Save the node. Jenkins will display its agent secret/connection instructions. Store the secret in your local environment file; never commit it.

## 5. Build Agent image
The build agent needs a compatible Java runtime and Gradle. Example Dockerfile outline:
```dockerfile
FROM jenkins/inbound-agent:latest-jdk21
USER root
# Install only required tools. Package installation requires working network/repositories.
RUN apt-get update && apt-get install -y --no-install-recommends git curl unzip && rm -rf /var/lib/apt/lists/*
USER jenkins
```
Install Gradle using a versioned Gradle distribution only if network access is available; verify the download checksum in a production-quality image. Lab version used: Gradle 8.14.3.
Verify from inside the agent after it connects:
```bash
java -version
gradle --version
```

### Evidence — Build Agent Connected

The build-agent node is registered in Jenkins and is online and available to execute pipeline stages assigned to the build label.

![Build Agent Online](../images/project-1/02-build-agent-online.png.png)

## 6. Create Docker Agent node
Create another permanent Jenkins node:
- Name: `docker-agent`
- Remote root: `/home/jenkins/agent`
- Label: `docker`
- Executors: `1`
- Launch method: inbound agent
- WebSocket connection enabled

This agent is built separately because its responsibility is Docker operations, not Java builds.
### Evidence — Docker Agent Connected

The docker-agent node is connected to Jenkins and is available to execute Docker-related pipeline stages.

![Docker Agent Online](../images/project-1/03-docker-agent-online.png.png)

## 7. Docker Agent CLI and socket
Docker CLI and Docker Engine are different components:
- **CLI**: executable (`docker`) that sends requests to an engine.
- **Engine**: server/daemon that builds images and runs containers.
- **Socket**: local communication endpoint the CLI can use to reach the Engine.

The Docker Agent image needs the CLI, and its container must mount the Ubuntu VM socket:
```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
```
This gives the agent powerful control over the VM Docker Engine. Anyone able to use that socket can effectively obtain root-level control of the host/VM; this is a lab-only pattern and should not be exposed to untrusted jobs.

In this lab, package installation inside the agent image failed because package repositories were unreachable. The workaround was to copy the host Docker CLI binary into the build context. Example Dockerfile:
```dockerfile
FROM jenkins/inbound-agent:latest-jdk21
USER root
COPY docker-cli /usr/local/bin/docker
RUN chmod +x /usr/local/bin/docker && docker --version
USER jenkins
```
On the Ubuntu VM, from the agent build directory, copy the binary into the context (the file must be named `docker-cli`):
```bash
cp /usr/bin/docker ./docker-cli
```
Then build/recreate the agent using Compose:
```bash
sudo docker compose build docker-agent
sudo docker compose up -d --force-recreate docker-agent
sudo docker ps
```
Check CLI in the agent container:
```bash
sudo docker exec -it internship-docker-agent docker --version
sudo docker exec -it internship-docker-agent docker info
```
If the CLI errors about missing shared libraries, inspect it on the Ubuntu host (`ldd /usr/bin/docker`) and inside the agent. Copying binaries between different Linux distributions can be fragile; use a compatible image/package route or a static CLI build if needed.

### Evidence — Docker Compose Services

Docker Compose is used to manage the Jenkins controller and its agent containers.

![Docker Compose Services](../images/project-1/04-docker-compose-services.png.png)

## 8. Connect and verify agents
Confirm both nodes show **Online** in Jenkins. Check agent logs:
```bash
sudo docker logs --tail 100 internship-build-agent
sudo docker logs --tail 100 internship-docker-agent
```
### Evidence — Custom Docker Agent Image

A custom image was built for the Docker Agent to provide the required Docker CLI functionality.

![Custom Docker Agent Image](../images/project-1/05-docker-agent-image-build.png.png)

Run a simple pipeline to prove label scheduling:
```groovy
pipeline {
  agent none
  stages {
    stage('Build agent check') {
      agent { label 'build' }
      steps {
        sh 'hostname'
        sh 'java -version'
        sh 'gradle --version'
      }
    }
    stage('Docker agent check') {
      agent { label 'docker' }
      steps {
        sh 'hostname'
        sh 'docker --version'
        sh 'docker info'
      }
    }
  }
}
```
**Checkpoint:** Both agents are online, build tools work on `build-agent`, and Docker CLI plus Engine access work on `docker-agent`.

### Evidence — Docker CLI Inside the Agent

The Docker CLI is installed and accessible inside the Docker Agent container.

![Docker CLI Version Inside Agent](../images/project-1/06-agent-docker-version.png.png)

### Evidence — Docker Engine Connectivity

The Docker Agent can communicate with the Docker Engine through the mounted Docker socket.

![Docker Info From Agent](../images/project-1/07-agent-docker-info.png.png)

## 9. Useful operations
```bash
sudo docker compose ps
sudo docker compose logs -f jenkins
sudo docker compose logs -f build-agent
sudo docker compose logs -f docker-agent
sudo docker compose restart
sudo docker compose down
```
`docker compose down` removes containers and network but does not remove named volumes by default. Do not use `docker compose down -v` unless intentionally deleting persisted Jenkins data.
