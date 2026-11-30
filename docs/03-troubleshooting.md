# 03 — Troubleshooting and recovery record

Use the following format for future incidents: symptom → evidence → investigation → root cause → fix → verification → lesson. These are issues encountered during the lab; some are recorded as workarounds or unresolved symptoms rather than confirmed final resolutions.

## 1. `VBoxManage` not recognized in PowerShell
**Symptom:** PowerShell reports the command is not recognized.  
**Investigate:** Check VirtualBox installation and PATH; open a new terminal after changes. Use the executable from its install directory if PATH is not configured.  
**Lesson:** A missing PATH entry does not necessarily mean the program is absent.

## 2. VirtualBox inaccessible VM / `E_ACCESSDENIED`
**Symptom:** `VBoxManage showvminfo` returned `E_ACCESSDENIED (0x80070005)` and VM list showed an inaccessible entry.  
**Investigate:** Run `VBoxManage list vms`, `VBoxManage list vms --long`, inspect VirtualBox Manager, and identify the exact VM registration and disk files. Do not delete VM files blindly.  
**Recovery principle:** Back up the VM folder and Vagrant project first. Reconcile the stale registered VM with VirtualBox Manager/Vagrant metadata only after identifying which files are valid. The final recovery outcome was not confirmed in the recorded session.

## 3. Vagrant `VERR_ALREADY_EXISTS` during VM folder rename
**Symptom:** Vagrant/VirtualBox attempted to rename a cloud image directory into the VM folder but target already existed.  
**Investigate:** `vagrant status`, VirtualBox VM list, target directory contents, and whether a previous partial VM exists.  
**Do not:** Delete the target folder without confirming it is a stale partial folder and without backup.  
**Lesson:** A failed VM provisioning attempt can leave artifacts that affect the next run.

## 4. Running Vagrant commands inside `vagrant ssh`
**Symptom:** `vagrant suspend` did not work from the Ubuntu guest shell.  
**Root cause:** Vagrant controls the VM from the host; commands like `vagrant suspend`, `halt`, `resume`, and `status` should be run in host PowerShell from the Vagrant project directory.  
**Fix:** Exit the guest with `exit`, then run the Vagrant command in PowerShell.

## 5. `set: Illegal option -o pipefail`
**Symptom:** Provisioning script reports `./provision.sh: 5: set: Illegal option -o pipefail`.  
**Root cause:** Script was interpreted by `/bin/sh`, which may not support Bash's `pipefail`.  
**Fix:** Use a Bash shebang (`#!/usr/bin/env bash`) and run it with Bash, or use POSIX-compatible options if it must run under `sh`.  
**Verify:** `head -1 provision.sh`, then run `bash -n provision.sh` for syntax validation.

## 6. Git SSH command/identity path problems
**Symptom:** SSH test was attempted with a malformed host/user string, and `ssh-keygen` failed because the intended key path was already a directory.  
**Correct GitHub SSH test:**
```bash
ssh -T git@github.com
```
**Investigate:** Inspect `~/.ssh` carefully; use a distinct filename if the intended path exists as a directory. Never share private keys. Add the public key (`.pub`) to GitHub, not the private key.

## 7. Jenkins Docker stage: `docker: not found` (exit 127)
**Symptom:** Pipeline reached the Docker stage but shell could not find the Docker command.  
**Root cause:** Docker CLI was missing in the agent container. A socket mount alone does not install the CLI.  
**Fix path in lab:** Build a dedicated Docker Agent image, add the Docker CLI, and mount the VM Docker socket. Package installation from Debian repositories was attempted but network access failed; copying the host CLI into the build context was used as an alternative.  
**Verify inside the agent:**
```bash
docker --version
docker info
```
The first command checks the CLI. The second checks access to the Engine. Both must work for the intended pipeline.

## 8. APT repository connection refused / Gradle download reset
**Symptom:** Package installation failed with connection refused from Debian repositories; Gradle download had a connection reset.  
**Investigate:** DNS, route, proxy, firewall, outbound network, and repository availability. Try a controlled connectivity check from the same build context; avoid repeatedly changing Dockerfiles to mask a network problem.  
**Lesson:** A build failure caused by outbound network access is not automatically a Dockerfile syntax or application defect.

## 9. Jenkins Git messages: default Git installation / no credentials
**Symptom:** Jenkins reported a selected Git installation was unavailable and used Default; checkout also said no credentials were specified.  
**Interpretation:** A public repo may be checked out anonymously; the Git installation warning may be informational if checkout succeeds. For a private repo, configure credentials. Verify the actual checkout result and commit hash in the console.

## 10. Docker build appears to hang
**Symptom:** `docker build` did not appear to progress.  
**Investigate:** In another terminal, check `docker ps`, `docker stats`, disk usage (`df -h`), image layers (`docker images`), daemon logs, and whether the build is waiting on network downloads. Run with plain progress for clearer logs: `sudo docker build --progress=plain -t test-image .`.  
**Status:** The original hang was not confirmed as resolved in the session notes.

## 11. Compose template error about `.Config.Image`
**Symptom:** A Docker inspection template reported `.Config.Image` was missing.  
**Interpretation:** The command/template may have been applied to the wrong object or an incomplete result. Inspect the actual object using `docker ps -a`, `docker inspect <container>`, or `docker image inspect <image>` rather than assuming the container exists.

## 12. Secrets exposed in terminal output/chat
Agent secrets were visible in a prior troubleshooting output. Rotate the affected Jenkins agent secret in node configuration, update local environment values, recreate the agent container, and avoid screenshots/logs containing secrets. Do not put secrets in Git, documentation, Jenkinsfile, or issue reports.

## General diagnostic sequence
When a pipeline stage fails:
1. Read the first meaningful error, not only the final failure line.
2. Identify which agent executed the stage (`build` or `docker`).
3. Run the failing command manually on that agent.
4. Check tools, permissions, network, files, environment, and connectivity independently.
5. Make one change at a time.
6. Re-run and compare the result.
7. Document the evidence and fix.
