# SampleAppDockerImageCiCdLinuxV1: Architecture Document

| Field | Value |
|---|---|
| System | ASP.NET Core MVC (Model-View-Controller) web app on .NET 9 with a Docker-based CI/CD (Continuous Integration / Continuous Delivery) pipeline |
| Style | Containerised monolith, three GitHub Actions workflows, one self-hosted deployment target |
| Repository | `Pauanesh-Kumar/SampleAppDockerImageCiCdLinuxV1` (branch `master`) |
| Image | `pavnesht24/sampleappdockerimagecicdlinuxv1` on Docker Hub |
| Purpose | Sample project demonstrating an end-to-end CI/CD flow from `git push` to a running container |
| Document status | Describes the project as it is implemented today |

**Abbreviations used** (full forms are also given at first use): CI/CD (Continuous Integration / Continuous Delivery), MVC (Model-View-Controller), SDK (Software Development Kit), CLI (Command-Line Interface), HTTP (Hypertext Transfer Protocol), HTTPS (HTTP Secure), YAML (YAML Ain't Markup Language), OS (Operating System), UI (User Interface).

---

## 1. System context

```mermaid
flowchart TB
    Dev(["Developer"]) -->|"git push"| GH["GitHub<br/>repository + Actions"]
    GH -->|"job on hosted runner"| HR["ubuntu-latest runner<br/>(GitHub-managed)"]
    HR -->|"docker login / push / pull"| DH[("Docker Hub<br/>image registry")]
    GH -->|"job on registered runner"| SR["Self-hosted runner<br/>Windows machine with Docker Desktop"]
    SR -->|"docker pull"| DH
    SR -->|"docker run"| APP["Container sampleapp<br/>port 8080"]
    User(["Browser user"]) -->|"http://localhost:host-port"| APP
    Sec[/"GitHub Secrets<br/>DOCKERHUB_USERNAME, DOCKERHUB_TOKEN"/] -.-> HR
```

**Explanation.** The image is built in the cloud (hosted runner) and run on the developer's own machine (self-hosted runner). Docker Hub is the hand-over point between the two.

---

## 2. Runtime view

```mermaid
flowchart TB
    subgraph Host["Windows host with Docker Desktop (Linux containers)"]
        subgraph Container["Container sampleapp (image based on aspnet 9.0)"]
            K["Kestrel web server<br/>port 8080"]
            MW["Middleware pipeline<br/>ExceptionHandler, HSTS, HttpsRedirection,<br/>Routing, Authorization, StaticAssets"]
            CTRL["HomeController<br/>Index / Privacy / Error"]
            VIEW["Razor views<br/>_Layout, Index, Privacy, Error"]
            STAT["wwwroot<br/>Bootstrap, jQuery, site.css, site.js"]
            K --> MW --> CTRL --> VIEW
            MW --> STAT
        end
    end
    Browser(["Browser"]) -->|"host port mapped to container 8080"| K
```

### 2.1 MVC request flow

1. Kestrel receives the request on port 8080.
2. Routing matches the default route `{controller=Home}/{action=Index}/{id?}`.
3. `HomeController` runs the action (`Index`, `Privacy` or `Error`).
4. A Razor view renders inside `_Layout.cshtml`.
5. Static files (CSS, JavaScript, Bootstrap) are served through `MapStaticAssets`.
6. Outside the Development environment, unhandled errors are routed to `/Home/Error`.

---

## 3. Architectural concepts

Each concept follows the same order: **Definition, Problem, Task, Explanation, Solution, Use case, Code example**.

### 3.1 Continuous Integration and Continuous Delivery

- **Definition.** CI automatically builds every change; CD automatically delivers the built artifact to an environment.
- **Problem.** Manual build, push and start steps are slow, inconsistent and easy to forget.
- **Task.** Turn `git push` into a running container without manual steps.
- **Explanation.** Workflow 1 is CI (build and publish). Workflow 2 is CD (deploy). They are chained with the `workflow_run` event, so deployment starts only after a successful build.
- **Solution.** Two YAML (YAML Ain't Markup Language) files in `.github/workflows/`.
- **Use case.** Edit `Index.cshtml`, push, and open the URL printed by the deploy job once the pipeline finishes.
- **Code example** (`deploy-local.yml`, trigger section):

```yaml
on:
  workflow_run:
    workflows: ["Build and Publish Docker Image to Docker Hub"]
    types:
      - completed

jobs:
  deploy:
    runs-on: self-hosted
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
```

### 3.2 Multi-stage Docker build

- **Definition.** A multi-stage `Dockerfile` uses several `FROM` stages and copies only the required output into the final image.
- **Problem.** The .NET SDK (Software Development Kit) image is large; shipping it would enlarge the final image and add unnecessary tooling.
- **Task.** Compile with the SDK image and run on the smaller ASP.NET runtime image.
- **Explanation.** Stage `build` restores and publishes the application. Stage `final` starts from `aspnet:9.0` and copies `/app/publish`. Copying the `.csproj` first lets Docker cache the `dotnet restore` layer.
- **Solution.** The `Dockerfile` in the project folder.
- **Use case.** Building the image on any machine produces the same runnable artifact.
- **Code example:**

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS base
WORKDIR /app
EXPOSE 8080

FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY *.csproj ./
RUN dotnet restore
COPY . ./
RUN dotnet publish -c Release -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=build /app/publish ./
ENTRYPOINT ["dotnet", "SampleAppDockerImageCiCdLinuxV1.dll"]
```

```mermaid
flowchart LR
    subgraph S1["Stage base"]
        B["aspnet:9.0<br/>WORKDIR /app, EXPOSE 8080"]
    end
    subgraph S2["Stage build"]
        SDK["sdk:9.0"] --> R["COPY *.csproj<br/>dotnet restore"] --> P["COPY . and<br/>dotnet publish -c Release"]
    end
    subgraph S3["Stage final"]
        F["FROM base<br/>COPY --from=build /app/publish"] --> E["ENTRYPOINT dotnet app.dll"]
    end
    B --> F
    P -->|"/app/publish"| F
    E --> IMG[["Image :latest"]]
```

### 3.3 Container registry as the hand-over point

- **Definition.** A container registry stores images that any machine can pull by name and tag.
- **Problem.** The machine that builds (a cloud runner) is not the machine that runs the app (a local PC).
- **Task.** Move the exact same artifact from the build machine to the run machine.
- **Explanation.** The hosted runner pushes to Docker Hub; the self-hosted runner pulls from it. Credentials are stored as GitHub Secrets and consumed through `docker/login-action`.
- **Solution.** Image `pavnesht24/sampleappdockerimagecicdlinuxv1:latest`.
- **Use case.** Any machine with Docker can run the same version with one `docker run` command.
- **Code example:**

```yaml
- name: Log in to Docker Hub
  uses: docker/login-action@v3
  with:
    username: ${{ secrets.DOCKERHUB_USERNAME }}
    password: ${{ secrets.DOCKERHUB_TOKEN }}

- name: Build and push (FINAL)
  run: |
    cd SampleAppDockerImageCiCdLinuxV1
    docker build . --no-cache -t pavnesht24/sampleappdockerimagecicdlinuxv1:latest
    docker push pavnesht24/sampleappdockerimagecicdlinuxv1:latest
```

### 3.4 Self-hosted runner as the deployment agent

- **Definition.** A self-hosted runner is your own machine registered with GitHub to execute workflow jobs.
- **Problem.** GitHub-hosted runners cannot reach the Docker engine on a local machine.
- **Task.** Run the deployment on the machine that hosts the container.
- **Explanation.** The runner receives the `deploy` job from GitHub and executes PowerShell steps (`shell: powershell`) against the local Docker engine.
- **Solution.** A runner registered for this repository with the `self-hosted` label.
- **Use case.** Local deployment for learning and demos without a cloud hosting cost.
- **Code example:**

```powershell
docker pull pavnesht24/sampleappdockerimagecicdlinuxv1:latest
docker rm -f sampleapp 2>$null
docker run -d `
  --name sampleapp `
  -p 8080 `
  --restart unless-stopped `
  pavnesht24/sampleappdockerimagecicdlinuxv1:latest
```

### 3.5 Rollback through an image tag

- **Definition.** An image tag is a movable label on an image; a rollback restarts a previously known version.
- **Problem.** After a deployment of a faulty build, the previous version must be started quickly.
- **Task.** Provide a one-click way to run the previous version.
- **Explanation.** The `Emergency Rollback` workflow is started manually, removes the running container and starts the image tagged `previous`. The `previous` tag must exist in Docker Hub (see the README, section 9).
- **Solution.** `rollback.yml`.
- **Use case.** A new version misbehaves; run the workflow and the earlier image is running again.
- **Code example:**

```powershell
docker rm -f sampleapp
docker run -d --name sampleapp -p 8080 pavnesht24/sampleappdockerimagecicdlinuxv1:previous
```

```mermaid
flowchart LR
    A["Run Emergency Rollback<br/>(workflow_dispatch)"] --> B["Self-hosted runner"]
    B --> C["docker rm -f sampleapp"]
    C --> D["docker run -d --name sampleapp<br/>-p 8080 image :previous"]
    D --> E["Container serves<br/>previous version on assigned host port"]
```

---

## 4. CI/CD pipeline (end-to-end sequence)

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant GH as GitHub
    participant R1 as Hosted runner (ubuntu-latest)
    participant DH as Docker Hub
    participant R2 as Self-hosted runner (Windows)
    participant DE as Docker engine
    participant C as Container sampleapp

    Dev->>GH: git push
    GH->>R1: start Build and Publish (push event)
    R1->>R1: actions/checkout@v4
    R1->>DH: docker login using secrets
    R1->>R1: cd project folder, docker build --no-cache
    R1->>DH: docker push :latest
    R1->>DH: docker pull :latest (verify)
    R1-->>GH: workflow completed with conclusion success
    GH->>R2: workflow_run completed, run deploy job
    R2->>DE: docker pull :latest
    DE->>DH: download image layers
    R2->>DE: docker rm -f sampleapp
    R2->>DE: docker run -d -p 8080 --restart unless-stopped
    DE->>C: start container
    Dev->>C: open URL printed by deploy job
```

### 4.1 Workflow inventory

| File | Trigger | Runner | Key steps |
|---|---|---|---|
| `.github/workflows/build-docker.yaml` | `push`, `workflow_dispatch` | `ubuntu-latest` | checkout, login, build, push, verify |
| `.github/workflows/deploy-local.yml` | `workflow_run` completed with conclusion `success` | `self-hosted` | pull, remove old container, run |
| `.github/workflows/rollback.yml` | `workflow_dispatch` | `self-hosted` | remove container, run `:previous` |

GitHub executes only the workflows located in the repository-root `.github/workflows` folder.

---

## 5. Source layout and responsibilities

| Path | Responsibility |
|---|---|
| `SampleAppDockerImageCiCdLinuxV1.sln` | Solution containing the web project |
| `SampleAppDockerImageCiCdLinuxV1/Program.cs` | Composition root: `AddControllersWithViews`, middleware, default route, `MapStaticAssets` |
| `Controllers/HomeController.cs` | Three actions: `Index`, `Privacy`, `Error` (response caching disabled on `Error`) |
| `Models/ErrorViewModel.cs` | Request identifier shown on the error page |
| `Views/**` | Razor views, shared layout, validation scripts partial |
| `wwwroot/**` | Static assets and client libraries |
| `Dockerfile` | Multi-stage image definition; its folder is the Docker build context |
| `Properties/launchSettings.json` | Profiles `http` (5019), `https` (7055) and Visual Studio `Container (Dockerfile)` |
| `.github/workflows/**` | Pipeline definitions |
| `actions-runner/**` | Local self-hosted runner files |

---

## 6. Environments and ports

Deploy and rollback let Docker select an available host port by default. Set the Actions repository variable `APP_HOST_PORT` to an available port for a fixed URL; each workflow prints its resulting URL.

```mermaid
flowchart LR
    subgraph Dev["Developer machine (dotnet run)"]
        D1["http://localhost:5019"]
        D2["https://localhost:7055"]
    end
    subgraph Local["Local deployment (container)"]
        L1["Assigned or configured host port"] --> L2["Container port 8080"]
    end
    subgraph VS["Visual Studio container profile"]
        V1["ASPNETCORE_HTTP_PORTS 8080"]
        V2["ASPNETCORE_HTTPS_PORTS 8081"]
    end
```

| Environment | Entry point | Protocol |
|---|---|---|
| `dotnet run` (profile `http`) | `http://localhost:5019` | HTTP |
| `dotnet run` (profile `https`) | `https://localhost:7055` and `http://localhost:5019` | HTTPS and HTTP |
| Deployed container | `http://localhost:<host-port>` (printed by the workflow) | HTTP |
| Visual Studio container profile | ports 8080 (HTTP) and 8081 (HTTPS) inside the container | HTTP and HTTPS |

---

## 7. Trust boundaries

```mermaid
flowchart TB
    subgraph GitHubCloud["GitHub"]
        REPO["Repository and workflows"]
        SEC["GitHub Secrets"]
        HR["Hosted runner (ephemeral)"]
    end
    subgraph Registry["Docker Hub"]
        IMG[("Image repository")]
    end
    subgraph LocalMachine["Local machine"]
        SR["Self-hosted runner service"]
        DE["Docker engine"]
        APP["Container sampleapp"]
    end
    REPO --> HR
    SEC --> HR
    HR --> IMG
    REPO --> SR
    SR --> DE
    IMG --> DE
    DE --> APP
```

| Boundary | What crosses it | How it is controlled |
|---|---|---|
| GitHub to Docker Hub | Image push | Credentials held in GitHub Secrets, used by `docker/login-action` |
| Docker Hub to local machine | Image pull | Public image pull by the self-hosted runner |
| GitHub to local machine | Deploy and rollback jobs | Self-hosted runner registered to this repository |
| Browser to container | HTTP on the assigned or configured host port | Docker port mapping to container port 8080 |

---

## 8. Design characteristics

| Attribute | How the project addresses it |
|---|---|
| Automation | A push produces a running container with no manual steps |
| Reproducibility | The same image is built once and pulled by the deploy job |
| Separation of duties | Build runs on a hosted runner; deployment runs on the machine that owns the container |
| Recoverability | A manual rollback workflow restarts the `previous` image |
| Availability on reboot | `--restart unless-stopped` restarts the container with Docker |
| Portability | The Linux image runs anywhere Docker runs |
| Simplicity | One project, one image, three workflow files |

---

## 9. Architecture Decision Records (summary)

| ID | Decision | Reason | Trade-off |
|---|---|---|---|
| ADR-001 | ASP.NET Core MVC on .NET 9 in a single container | Simple, familiar sample application | Not split into services |
| ADR-002 | Multi-stage Dockerfile on Microsoft base images | Small runtime image, cached restore layer | Base tag `9.0` follows the latest 9.0 patch |
| ADR-003 | Docker Hub as the registry | Free, widely supported | Public namespace |
| ADR-004 | Hosted runner builds, self-hosted runner deploys | No cloud hosting cost, uses local Docker | Requires a machine that is on and running the runner |
| ADR-005 | Chain CD with `workflow_run` | Deploy only after a successful build | Deploy follows every build run |
| ADR-006 | Publish the `latest` tag, roll back with `previous` | Simplest possible flow | Tags are movable labels |
| ADR-007 | Publish container port 8080 on an available or configured host port with `--restart unless-stopped` | Avoids host-port conflicts; survives restarts | HTTP only; the default host port may change on redeployment |
