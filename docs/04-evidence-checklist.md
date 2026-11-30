# 04 — Evidence and screenshot checklist

Capture screenshots from your own running lab. Screenshots should show genuine output, be readable, and must not reveal passwords, tokens, agent secrets, private keys, or personal information.


## Suggested image directory
```text
images/
├── architecture/
├── project-1/
└── project-2/
```
Use descriptive filenames. Add the image using relative Markdown links, for example:
```markdown
![Jenkins nodes showing both agents online](../images/project-1/03-agents-online.png)
```
Relative links may need adjusting depending on the Markdown file's location.

## Project 1 evidence
- [ ] VirtualBox VM running / Vagrant status
- [ ] Ubuntu version and network
- [ ] Docker Engine and Compose versions
- [ ] Jenkins dashboard
- [ ] Jenkins node list with Build Agent online
- [ ] Jenkins node list with Docker Agent online
- [ ] Build Agent Java and Gradle verification
- [ ] Docker Agent `docker --version`
- [ ] Docker Agent `docker info` (remove sensitive host details if needed)
- [ ] Docker Compose services running

## Project 2 evidence
- [ ] GitHub repository and project tree
- [ ] Jenkins job configuration (hide credentials)
- [ ] Pipeline stage view
- [ ] Successful Gradle build
- [ ] JUnit test report
- [ ] JAR in build output
- [ ] Docker image in `docker images`
- [ ] Running `inventory-web` container and port mapping
- [ ] Application logs
- [ ] Successful `/health` response
- [ ] Application response in browser

## Image insertion examples
```markdown
![Build agent online](../images/project-1/02-build-agent-online.png)

*Figure 1: Jenkins Build Agent connected and online.*
```
Add screenshots next to the relevant chapter step, not only at the end. Explain in the caption what the image proves.

## Final submission review
- [ ] README describes the projects, goals, architecture, and links to chapters.
- [ ] Commands are copied and checked for the actual environment.
- [ ] Screenshots match the final state.
- [ ] Secrets and private data have been removed.
- [ ] Pending/unverified steps are not described as successful.
- [ ] Repository is public if the submission reviewer needs access.
- [ ] The repository URL opens without authentication.
