# 00 — Lab setup: Windows, VirtualBox, Vagrant, and Ubuntu

## Goal
Create a repeatable Linux VM so Docker and Jenkins work in an isolated Ubuntu environment.

## 1. Install host tools
Install VirtualBox, Vagrant, Git for Windows, and optionally VS Code. Open a new PowerShell terminal and verify:
```powershell
vagrant --version
VBoxManage --version
git --version
```
If `VBoxManage` is not recognized, check the VirtualBox installation directory and PATH, then open a new terminal.

## 2. Create the lab folder and Vagrantfile
```powershell
mkdir $HOME\devops-lab
cd $HOME\devops-lab
```
Create `Vagrantfile`:
```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.hostname = "internship-lab"
  config.vm.network "private_network", ip: "192.168.56.10"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 8192
    vb.cpus = 4
  end

  config.vm.synced_folder ".", "/vagrant"
end
```
The private IP is an example and must be available on your host-only network. If accessing Jenkins from Windows through a forwarded port, add a suitable `forwarded_port` mapping and avoid conflicts with Compose port publishing. The lab used Jenkins at `http://localhost:8081`.


## 3. Start and connect
Run these from PowerShell in the Vagrantfile folder:
```powershell
vagrant up
vagrant status
vagrant ssh
```
Vagrant lifecycle commands are run on the Windows host, not inside the Ubuntu guest. Linux package commands run in the VM shell.

## 4. VM lifecycle
On Windows, in the Vagrantfile folder:
```powershell
vagrant suspend   # save state for resume
vagrant resume    # resume a suspended VM
vagrant halt      # gracefully shut down
vagrant up        # start a halted VM
vagrant status
```
Suspension is convenient but is not a backup. Commit code to Git and keep important files in persistent storage.

## 5. Update Ubuntu and install prerequisites
Inside the VM:
```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y ca-certificates curl git unzip gnupg lsb-release
cat /etc/os-release
hostname
ip -brief address
```
Confirm Ubuntu 22.04 and the expected network interface/IP.

## 6. Install Docker Engine and Compose
Use Docker's current official Ubuntu installation instructions if repository setup differs. Typical repository setup:
```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo ${UBUNTU_CODENAME:-$VERSION_CODENAME}) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
Verify:
```bash
sudo docker version
sudo docker compose version
sudo docker info
```
Optional convenience for the VM user:
```bash
sudo usermod -aG docker "$USER"
```
Log out and back in before relying on group membership. Docker-group access is effectively root access.

## 7. Create the workspace
```bash
mkdir -p ~/internship-projects
cd ~/internship-projects
```
Suggested layout:
```text
~/internship-projects/
├── 01-jenkins-remoting/
└── 02-java-gradle/
```
**Checkpoint:** Ubuntu is updated, Docker Engine and Compose are installed, and `sudo docker info` succeeds.
