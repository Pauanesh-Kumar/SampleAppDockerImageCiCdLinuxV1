# SampleAppDockerImageCiCdLinuxV1

A sample **ASP.NET Core MVC (Model-View-Controller)** web application on **.NET 9**, packaged as a **Linux Docker image** and delivered through a **GitHub Actions CI/CD (Continuous Integration / Continuous Delivery)** pipeline.

The project demonstrates a complete delivery loop:

1. A `git push` triggers a **build** of the Docker image and **publishes** it to Docker Hub.
2. A **self-hosted runner** on a local machine **pulls and runs** the new image automatically.
3. A manual **rollback** workflow restarts the container from the `previous` image tag.

> Architecture and diagrams: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

[![Build and Publish](https://github.com/Pauanesh-Kumar/SampleAppDockerImageCiCdLinuxV1/actions/workflows/build-docker.yaml/badge.svg)](https://github.com/Pauanesh-Kumar/SampleAppDockerImageCiCdLinuxV1/actions/workflows/build-docker.yaml)

---

## 1. Table of contents

1. [Overview](#2-overview)
2. [Tech stack](#3-tech-stack)
3. [Pipeline at a glance](#4-pipeline-at-a-glance)
4. [Repository structure](#5-repository-structure)
5. [Workflows](#6-workflows)
6. [Getting started (PowerShell)](#7-getting-started-powershell)
7. [GitHub and runner setup](#8-github-and-runner-setup)
8. [Rollback](#9-rollback)
9. [Configuration](#10-configuration)
10. [Operational notes](#11-operational-notes)

---

## 2. Overview

| Item | Description |
|---|---|
| **Problem** | Building, pushing and starting a container by hand after every change is slow and error-prone. |
| **Task** | Automate build, publish and local deployment of a containerised .NET web application. |
| **Solution** | Two chained GitHub Actions workflows (build and publish, then deploy) plus a manual rollback workflow. The application is the standard ASP.NET Core MVC template (Home, Privacy and Error pages). |
| **Use case** | Learning and demonstrating the full path from `git push` to a running container on a published host port. |

---

## 3. Tech stack

| Area | Technology | Detail (from the repository) |
|---|---|---|
| Runtime / SDK (Software Development Kit) | .NET | `net9.0` |
| Web framework | ASP.NET Core MVC | Controllers, Razor views, `MapStaticAssets` |
| UI (User Interface) | Bootstrap, jQuery, jQuery Validation | Bundled in `wwwroot/lib` |
| Container images | `mcr.microsoft.com/dotnet/sdk:9.0` (build), `mcr.microsoft.com/dotnet/aspnet:9.0` (runtime) | Multi-stage `Dockerfile` |
| Image registry | Docker Hub | `pavnesht24/sampleappdockerimagecicdlinuxv1` |
| CI (Continuous Integration) | GitHub Actions on `ubuntu-latest` | `actions/checkout@v4`, `docker/login-action@v3` |
| CD (Continuous Delivery) | GitHub Actions on a **self-hosted** runner | PowerShell steps and Docker CLI (Command-Line Interface) |
| Tooling package | `Microsoft.VisualStudio.Azure.Containers.Tools.Targets` 1.22.1 | Visual Studio container support |

---

## 4. Pipeline at a glance

```mermaid
flowchart LR
    Dev["Developer<br/>git push"] --> GH["GitHub repository<br/>branch master"]
    GH -->|"push event"| CI["Workflow 1: Build and Publish<br/>ubuntu-latest"]
    CI -->|"docker push :latest"| DH[("Docker Hub<br/>pavnesht24/sampleappdockerimagecicdlinuxv1")]
    CI -->|"workflow_run completed + success"| CD["Workflow 2: CD Deploy<br/>self-hosted runner"]
    DH -->|"docker pull"| CD
    CD -->|"docker run -p 8080"| C["Container: sampleapp<br/>ASP.NET Core MVC"]
    U(["Browser"]) -->|"http://localhost:assigned-port"| C
```

---

## 5. Repository structure

```text
SampleAppDockerImageCiCdLinuxV1/
├── .github/workflows/
│   ├── build-docker.yaml        # Workflow 1: build and push the image
│   ├── deploy-local.yml         # Workflow 2: deploy on the self-hosted runner
│   └── rollback.yml             # Workflow 3: manual rollback
├── SampleAppDockerImageCiCdLinuxV1.sln
├── SampleAppDockerImageCiCdLinuxV1/        # Web application and Docker build context
│   ├── Dockerfile                          # Multi-stage build
│   ├── Program.cs                          # Host, middleware, routing
│   ├── Controllers/HomeController.cs       # Index, Privacy, Error actions
│   ├── Models/ErrorViewModel.cs
│   ├── Views/                              # Razor views and shared layout
│   ├── wwwroot/                            # Static files (css, js, lib)
│   ├── appsettings*.json
│   └── Properties/launchSettings.json      # http://localhost:5019, https://localhost:7055
├── actions-runner/                         # Local self-hosted runner files
├── .dockerignore
└── .gitattributes
```

---

## 6. Workflows

| File | Name | Trigger | Runs on | What it does |
|---|---|---|---|---|
| `build-docker.yaml` | Build and Publish Docker Image to Docker Hub | `push`, `workflow_dispatch` | `ubuntu-latest` | Checkout, log in to Docker Hub, `docker build --no-cache`, `docker push :latest`, pull to verify |
| `deploy-local.yml` | CD - Deploy to Local Machine | `workflow_run` of the build workflow, only when its conclusion is `success` | `self-hosted` | Pull the image, remove `sampleapp`, and run it with a published host port and `--restart unless-stopped` |
| `rollback.yml` | Emergency Rollback | `workflow_dispatch` (manual) | `self-hosted` | Remove `sampleapp`, run image tag `:previous` |

Required repository secrets (Settings, Secrets and variables, Actions):

| Secret | Purpose |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub account name |
| `DOCKERHUB_TOKEN` | Docker Hub access token |

---

## 7. Getting started (PowerShell)

### Option A: run the published image

```powershell
docker pull pavnesht24/sampleappdockerimagecicdlinuxv1:latest
docker run -d --name sampleapp -p 8080:8080 pavnesht24/sampleappdockerimagecicdlinuxv1:latest
Start-Process "http://localhost:8080"
```

Stop and remove:

```powershell
docker rm -f sampleapp
```

### Option B: build the image locally

```powershell
git clone https://github.com/Pauanesh-Kumar/SampleAppDockerImageCiCdLinuxV1.git
Set-Location .\SampleAppDockerImageCiCdLinuxV1
docker build -t sampleapp:local .\SampleAppDockerImageCiCdLinuxV1
docker run -d --name sampleapp-local -p 8080:8080 sampleapp:local
```

### Option C: run without Docker

```powershell
dotnet run --project .\SampleAppDockerImageCiCdLinuxV1\SampleAppDockerImageCiCdLinuxV1.csproj --launch-profile http
```

Open `http://localhost:5019`.

### Inspect a running container

```powershell
docker ps --filter "name=sampleapp"
docker logs sampleapp --tail 50
```

---

## 8. GitHub and runner setup

### Step 1: Add the Docker Hub secrets

Repository, Settings, Secrets and variables, Actions, **New repository secret**: add `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`.

### Step 2: Register the self-hosted runner

Repository, Settings, Actions, Runners, **New self-hosted runner** (Windows). Extract the runner to a folder such as `C:\actions-runner`, then:

```powershell
Set-Location C:\actions-runner
.\config.cmd --url https://github.com/Pauanesh-Kumar/SampleAppDockerImageCiCdLinuxV1 --token <TOKEN_FROM_GITHUB_PAGE> --runasservice
```

Docker Desktop must be running on that machine in Linux containers mode.

### Step 3: Trigger the pipeline

```powershell
git commit --allow-empty -m "ci: trigger pipeline"
git push
```

Follow the run under the repository **Actions** tab.

---

## 9. Rollback

Run the **Emergency Rollback** workflow from the Actions tab (Run workflow). It removes the `sampleapp` container and starts `pavnesht24/sampleappdockerimagecicdlinuxv1:previous`.

The workflow needs the tag `previous` to exist in Docker Hub. To create it from the current `latest` image:

```powershell
docker pull pavnesht24/sampleappdockerimagecicdlinuxv1:latest
docker tag  pavnesht24/sampleappdockerimagecicdlinuxv1:latest pavnesht24/sampleappdockerimagecicdlinuxv1:previous
docker push pavnesht24/sampleappdockerimagecicdlinuxv1:previous
```

---

## 10. Configuration

| Setting | Where | Value |
|---|---|---|
| Container port | `docker run -p` | `8080` (the default port of the .NET aspnet images) |
| Host port | Actions repository variable `DEPLOY_HOST_PORT` | Unset: Docker assigns an available port; set to 1–65535 for a fixed port |
| Container name | `deploy-local.yml`, `rollback.yml` | `sampleapp` |
| Restart policy | `deploy-local.yml` | `unless-stopped` |
| Local development URLs | `launchSettings.json` | `http://localhost:5019`, `https://localhost:7055` |
| Image name | workflows | `pavnesht24/sampleappdockerimagecicdlinuxv1` |
| Image tags | build workflow | `latest` |

Set `DEPLOY_HOST_PORT` under **Settings → Secrets and variables → Actions → Variables** if a stable host port is needed. It must be free on the self-hosted runner; for example, set it to `8080` to use `http://localhost:8080`. If unset, Docker assigns an available port on each deployment or rollback, so the URL can change. Both workflows print the URL, and `docker port sampleapp 8080/tcp` also shows the current mapping.

---

## 11. Operational notes

- The build workflow runs on every `push` event, and the deploy workflow follows each successful build.
- Only the `latest` tag is published by the build workflow; `previous` is used by the rollback workflow.
- The container serves HTTP on port 8080. `UseHttpsRedirection()` is present in `Program.cs`, but no HTTPS port is published for the container; use the HTTP URL printed by the workflow.
- The build context is the `SampleAppDockerImageCiCdLinuxV1/` project folder; GitHub reads workflows only from the repository-root `.github/workflows` folder.
