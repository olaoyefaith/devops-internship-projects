# 02 — Java Gradle CI/CD: build, test, containerize, deploy

## Objective
Automate the path from a Git commit to a running container. Jenkins checks out the application, builds and tests it on `build-agent`, preserves the source/JAR for the next stage, then runs Docker operations on `docker-agent`.

## Pipeline flow
```mermaid
flowchart TD
  P[Commit and push to GitHub] --> T[Jenkins trigger]
  T --> C[Checkout source]
  C --> B[Build Agent: Java / Gradle]
  B --> U[Unit tests]
  U --> K[Package JAR]
  K --> S[Stash source and JAR]
  S --> R[Docker Agent: unstash]
  R --> I[Build image]
  I --> D[Replace inventory container]
  D --> H[Health check]
  H --> F[Pipeline result]
```

## 1. Prepare the application repository
The lab application repository is `02-java-gradle`. It contains the Java source, Gradle build files, tests, and Dockerfile. Clone it or create your own application repository before proceeding.

```bash
git clone https://github.com/olaoyefaith/02-java-gradle.git
cd 02-java-gradle
```
### Evidence — Java Gradle GitHub Repository

The Java Gradle application source code and CI/CD configuration are maintained in GitHub.

![Java Gradle GitHub Repository](../images\project-2\01-github-repository.png.png)

### Evidence — Jenkins Pipeline Execution

The Jenkins pipeline executes the configured stages to build, test, package, and deploy the application.

![Jenkins Pipeline Stages](../images\project-2\02-jenkins-pipeline-stages.png.png)

Review the source and build configuration. The application in this lab uses Java 21 and Gradle 8.14.3. If using a different application, adapt the JAR name, runtime port, health URL, and Docker build context.

## 2. Understand the Gradle build
Typical tasks:
```bash
gradle --version
gradle tasks
gradle clean
gradle test
gradle jar
```
- `clean` removes prior build outputs.
- `test` compiles and runs automated tests.
- `jar` packages compiled application classes and resources.
- `clean test jar` runs the build tasks in the requested order, including task dependencies.

### Evidence — Gradle Build and Test

The Java application is compiled, tested, and packaged using Gradle.

![Gradle Build Success](../images\project-2\03-gradle-build-success.png.png)

### Evidence — JUnit Test Results

Jenkins publishes the automated test results generated during the Gradle build.

![JUnit Test Results](../images\project-2\04-junit-test-results.png.png)
A CI build should fail when tests fail; it should not proceed to deploy a broken build.

## 3. Verify the app locally on the Build Agent
Create a Jenkins pipeline or use the build stage in the final pipeline to run:
```bash
java -version
gradle --version
gradle clean test jar
```
Expected artifact in the recorded lab:
```text
build/libs/inventory-service-1.0.0.jar
```
Confirm the actual artifact filename with:
```bash
ls -lh build/libs/
```
If the name differs, update the Dockerfile and pipeline paths to match the produced file.

## 4. Dockerize the application
Example application Dockerfile (adjust JAR filename and port to your app):
```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY build/libs/inventory-service-1.0.0.jar app.jar
EXPOSE 8080
USER 10001
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```
Build and run manually once before Jenkins deployment:
```bash
sudo docker build -t inventory-service:local .
sudo docker run -d --name inventory-web -p 8080:8080 --restart unless-stopped inventory-service:local
sudo docker ps
sudo docker logs --tail 100 inventory-web
```
### Evidence — Inventory Application Docker Image

The inventory application is packaged into a Docker image as part of the deployment workflow.

![Inventory Docker Image](../images\project-2\05-docker-image.png.png)

### Evidence — Inventory Application Container

The inventory-web container is running on the Docker host.

![Inventory Container Running](../images\project-2\06-inventory-container-running.png.png)

Verify endpoints (assuming the app exposes these paths):
```bash
curl -i http://localhost:8080/
curl -i http://localhost:8080/health
curl -i http://localhost:8080/api/products
```
### Evidence — Application Health Check

The deployed application responds successfully to its health endpoint.

![Inventory Health Check](../images\project-2\07-health-check.png.png)

### Evidence — Inventory Application Response

The deployed inventory application is accessible and responds to HTTP requests.

![Inventory Application Response](../images\project-2\08-application-response.png.png)

If you get a connection failure, check container state, port mapping, logs, and whether the application binds to `0.0.0.0` rather than only loopback inside the container.

## 5. Add a Jenkinsfile to the application root
The Jenkinsfile is a Pipeline-as-Code file. This example reflects the lab's split-agent design and assumes the application Dockerfile and source are in the repository root. Confirm the JAR filename and health path for your application before using it.
```groovy
pipeline {
    agent none

    options {
        timestamps()
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Build and Test') {
            agent { label 'build' }
            steps {
                checkout scm
                sh 'java -version'
                sh 'gradle --version'
                sh 'gradle clean test jar'
                junit allowEmptyResults: false, testResults: 'build/test-results/test/*.xml'
                stash name: 'application-source', includes: '**/*', excludes: '.git/**'
                stash name: 'application-jar', includes: 'build/libs/*.jar'
            }
        }

        stage('Build Image and Deploy') {
            agent { label 'docker' }
            steps {
                unstash 'application-source'
                unstash 'application-jar'
                sh 'docker version'
                sh 'docker info'
                sh 'docker build -t internship-inventory:${BUILD_NUMBER} .'
                sh 'docker rm -f inventory-web || true'
                sh 'docker run -d --name inventory-web --restart unless-stopped -p 8080:8080 internship-inventory:${BUILD_NUMBER}'
                sh '''
                    for attempt in $(seq 1 30); do
                      if docker exec inventory-web sh -c 'true' >/dev/null 2>&1; then
                        if curl -fsS http://localhost:8080/health >/dev/null; then
                          echo 'Health check passed'
                          exit 0
                        fi
                      fi
                      sleep 2
                    done
                    docker logs inventory-web
                    exit 1
                '''
            }
        }
    }
}
```
### Pipeline notes
- `agent none` prevents the whole pipeline from occupying one agent. Each stage selects its own node label.
- `checkout scm` checks out the repository configured in the Jenkins job.
- `stash` and `unstash` transfer build outputs between stages/agents within the same pipeline run.
- `junit` publishes test reports in Jenkins. If no XML files are produced, the stage should fail or be adjusted to the actual test framework output.
- `BUILD_NUMBER` provides a build-specific Docker image tag.
- The example replaces the running container after building the image. This is a simple lab deployment, not a zero-downtime deployment strategy.
- The health check assumes `curl` is available on the Docker agent and `/health` returns a success status. If the agent does not have curl, add it to the agent image or use a different check.
- `docker exec ... sh -c 'true'` only confirms the container can execute a command; the HTTP health check is the meaningful application test.
- `pollSCM` checks periodically for new commits; it is not an instant webhook. GitHub webhooks are a common alternative.

## 6. Configure the Jenkins job
1. In Jenkins, create a Pipeline job (or configure the existing job).
2. Under Pipeline, choose **Pipeline script from SCM**.
3. Select Git and enter the repository URL, for example `https://github.com/olaoyefaith/02-java-gradle.git`.
4. Branch specifier: `*/main` (use the actual default branch).
5. Script path: `Jenkinsfile`.
6. Save, then click **Build Now** for the first run.

For a public repository, anonymous checkout may work. For a private repository, add Jenkins credentials and select them in the job. The Git warning about an unconfigured Git installation can be harmless if Jenkins uses its default Git executable and checkout succeeds; verify the console output instead of assuming.

## 7. Run the first pipeline and inspect each stage
Open the build's Console Output. Verify:
- Repository checkout succeeds.
- Build runs on the `build` label.
- Java and Gradle versions are printed.
- Tests pass and reports are published.
- The JAR is created and stashed.
- Docker stage runs on the `docker` label.
- `docker version` shows client and server.
- `docker info` reaches the VM Engine.
- Image build succeeds.
- Container starts and health check succeeds.

### Evidence — Jenkinsfile Build and Test Stages

The Jenkins pipeline assigns the build and testing workload to the Build Agent.

![Jenkinsfile Build and Test](../images\project-2\14a-jenkinsfile-build-test.png.png)
Do not skip a failed stage; investigate it before proceeding.

## 8. Commit/push-driven execution
A new commit to the monitored branch can be detected by SCM polling. To test that behavior:
```bash
git status
git add <changed-file>
git commit -m "test: trigger CI pipeline"
git push origin main
```
Use a real changed file; Git does not create a commit for an empty change unless you explicitly create an empty commit. Alternatively, use Jenkins **Build Now** to test the pipeline without a new push.

### Evidence — Application Container Logs

The container logs provide visibility into application startup and runtime behavior.

![Application Container Logs](../images\project-2\09-application-container-logs.png.png)

## 9. Verify deployment
On the Ubuntu VM:
```bash
sudo docker ps
sudo docker images
sudo docker logs --tail 100 inventory-web
curl -i http://localhost:8080/health
curl -i http://localhost:8080/api/products
```
From Windows, open `http://192.168.56.10:8080` if the VM IP is configured and reachable. If it is not, confirm the VM IP and firewall/port access. Do not assume the address remains the same if the Vagrant network changes.

**Checkpoint:** The build/test stage and Docker deployment stage both succeed; `inventory-web` is running; the health endpoint responds successfully; and the app can be reached from the host.
