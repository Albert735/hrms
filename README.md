# Install Frappe HRMS from the command line

This guide installs a local development copy of Frappe HRMS. It was tested on a Mac with an Intel processor. Follow the section for your computer, then copy the project commands below.

You need an internet connection and free disk space. You do not need to install Python, Node.js, MariaDB, Redis, Frappe, or ERPNext separately; Docker sets those up for this project.

## 1. Install the required tools

### Mac with an Intel processor

Open **Terminal** and check whether Git is already installed:

```sh
git --version
```

If macOS asks to install developer tools, accept the prompt and wait for it to finish. If Git is still unavailable, run:

```sh
xcode-select --install
```

To install Docker Desktop from Terminal, download the Intel Mac installer and install it:

```sh
curl -fL https://desktop.docker.com/mac/main/amd64/Docker.dmg -o /tmp/Docker.dmg
sudo hdiutil attach /tmp/Docker.dmg
sudo /Volumes/Docker/Docker.app/Contents/MacOS/install --accept-license
sudo hdiutil detach /Volumes/Docker
open -a Docker
```

The `--accept-license` option accepts Docker's terms. Run it only if you agree to them. When Terminal asks for your Mac password, type your normal sign-in password and press Return; the letters will not appear as you type. Wait for Docker to start, then check it:

```sh
docker info
docker compose version
```

### Windows 10 or 11

Open **PowerShell as Administrator** and install the Windows Linux support required by Docker Desktop:

```powershell
wsl --install --no-distribution
wsl --update
```

Restart Windows if asked. Then open PowerShell and install Git and Docker Desktop:

```powershell
winget install --id Git.Git --exact --accept-source-agreements --accept-package-agreements
winget install --id Docker.DockerDesktop --exact --accept-source-agreements --accept-package-agreements
```

If Windows asks you to approve the installation or accept Docker's terms, follow the prompt. Start Docker Desktop from PowerShell and wait for it to finish starting:

```powershell
$dockerDesktop = "$env:ProgramFiles\Docker\Docker\Docker Desktop.exe"
if (-not (Test-Path $dockerDesktop)) { $dockerDesktop = "$env:LOCALAPPDATA\Programs\DockerDesktop\Docker Desktop.exe" }
Start-Process $dockerDesktop
```

Then check it:

```powershell
docker info
docker compose version
```

If `winget` is unavailable or an installation fails, follow Microsoft's [WSL setup](https://learn.microsoft.com/windows/wsl/install) and Docker's [Windows installation guide](https://docs.docker.com/desktop/setup/install/windows-install/).

### Ubuntu or Debian Linux

These commands install Git and Docker Engine using Docker's convenience installer, intended for development and test machines:

```sh
sudo apt-get update
sudo apt-get install -y git curl
curl -fsSL https://get.docker.com | sudo sh
sudo docker run hello-world
sudo docker compose version
```

For another Linux distribution, use Docker's [Linux installation instructions](https://docs.docker.com/engine/install/).

## 2. Download and start HRMS

Open Terminal, PowerShell, or your Linux terminal. Copy and run these commands one at a time:

```sh
git clone --branch local-docker-setup https://github.com/Albert735/hrms.git
cd hrms/docker
docker compose up -d
```

On Linux, add `sudo` before the Docker commands:

```sh
sudo docker compose up -d
```

The first startup downloads the app and database images, creates the Frappe site, and installs ERPNext and HRMS. It can take several minutes. To view the setup messages, run this from the same `docker` folder:

```sh
docker compose logs -f frappe
```

On Linux, use `sudo docker compose logs -f frappe`. Press **Ctrl+C** to stop watching the messages; this does not stop HRMS.

When setup finishes, open [http://localhost:8000](http://localhost:8000) and sign in:

- **Username:** `Administrator`
- **Password:** `admin`

These credentials are for local development only.

## 3. Start or stop HRMS later

From the project's `docker` folder, start HRMS with:

```sh
docker compose up -d
```

On Linux, use `sudo docker compose up -d`.

Stop HRMS with:

```sh
docker compose down
```

On Linux, use `sudo docker compose down`. Your local site and database remain saved in Docker's `mariadb-data` volume. Do not add `-v` unless you intend to delete that data.

If you see a warning that the Compose `version` field is obsolete, it is harmless and can be ignored. If another command reports an error, stop and share the full error message with the person helping you.
