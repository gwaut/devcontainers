# Dev container

This repository contains a Dev Container for development in a consistent Linux environment. The configuration is in
[`dev-container/.devcontainer/devcontainer.json`](dev-container/.devcontainer/devcontainer.json).

## What this dev container does

- Starts an Ubuntu 26.04 container based on `mcr.microsoft.com/devcontainers/base:ubuntu26.04`.
- Installs `libsecret-tools`, `ripgrep`, and `fd-find`, among other packages.
- Installs the following Dev Container Features:
  - common development tools (`common-utils`);
  - Docker-in-Docker, making Docker available from the container;
  - Java 25.0.4 (Temurin) and Maven 3.9.16;
  - Volta/Node.js 26;
  - Pi coding agent;
  - GitHub Copilot CLI;
  - `uv` for Python.
- Configures the VS Code extension `m4riok.pi-ide-bridge-vscode`.
- Uses the `vscode` user and attempts to match that user's UID/GID to the host user.
- Sets the timezone to `Europe/Brussels`.
- Connects the container to host gateway `host.docker.internal` and exposes the host DBus session bus to Secret Service/`secret-tool`.
- Stores the Pi agent configuration in the named volume `pi-agent-home`.
- Runs [`post-create.sh`](dev-container/.devcontainer/post-create.sh) after creation. If necessary, this script installs `bash-git-prompt`, enables it in `~/.bashrc`, and sets ownership on the Pi agent directory.

The configuration uses a host DBus mount. `XDG_RUNTIME_DIR/bus` must exist on the host for it to work correctly. If the bus is unavailable, Secret Service access through `secret-tool` on the host may not work.

## Requirements

### For Visual Studio Code

- Visual Studio Code;
- Docker Desktop or Docker Engine;
- the **Dev Containers** VS Code extension (Microsoft).

### For the Dev Container CLI

- Docker Desktop or Docker Engine;
- Node.js and npm;
- a global CLI installation or `npx`.

## Using with Visual Studio Code

1. Clone this repository.
2. Open the [`dev-container`](dev-container/) directory in VS Code, rather than necessarily opening the repository root.
3. Open the Command Palette (`Ctrl+Shift+P`/`Cmd+Shift+P`) and select **Dev Containers: Reopen in Container**.

VS Code detects [`dev-container/.devcontainer/devcontainer.json`](dev-container/.devcontainer/devcontainer.json), builds the image, creates the container, installs Features, and runs the post-create script. The first run may take longer while images and Features are downloaded.

When the container is running:

- VS Code terminal windows run inside the dev container;
- the Pi IDE Bridge extension is installed;
- workspace files are shared with the container;
- Docker-in-Docker is available;
- Pi agent data persists in the named volume `pi-agent-home`.

To return to the host environment, select **Dev Containers: Reopen Folder Locally** in the Command Palette.

### Useful VS Code commands

- **Dev Containers: Rebuild Container** — rebuild after changes to the Dockerfile or `devcontainer.json`.
- **Dev Containers: Rebuild Container Without Cache** — perform a full rebuild without the image cache.
- **Dev Containers: Reopen in Container** — open the current workspace in the container.
- **Dev Containers: Reopen Folder Locally** — return to the host.

## Using with the Dev Container CLI

The official CLI command is `devcontainer`, provided by the npm package `@devcontainers/cli`.

Run the following commands from the repository root.

### Install the CLI

Global installation:

```bash
npm install -g @devcontainers/cli
```

Alternatively, run the package with `npx`:

```bash
npx @devcontainers/cli --version
```

### Start the container

With a global CLI:

```bash
devcontainer up --workspace-folder dev-container
```

With `npx`:

```bash
npx @devcontainers/cli up --workspace-folder dev-container
```

The CLI looks for `.devcontainer/devcontainer.json` in `dev-container`, builds the image if needed, and runs the post-create actions.

### Run a command in the container

Open an interactive shell:

```bash
devcontainer exec --workspace-folder dev-container bash
```

Run a single command:

```bash
devcontainer exec --workspace-folder dev-container bash -lc 'echo "Container: $(hostname)"; java -version; node --version'
```

With `npx`, use the same form after `npx @devcontainers/cli`, for example:

```bash
npx @devcontainers/cli exec --workspace-folder dev-container bash
```

### Read or validate the configuration

```bash
devcontainer read-configuration --workspace-folder dev-container
```

### Build the container image

```bash
devcontainer build --workspace-folder dev-container
```

This CLI version does not provide a generally guaranteed `down` command. Use Docker to stop an active container:

```bash
docker ps
docker stop <container-id>
```

A stopped container can optionally be removed:

```bash
docker rm <container-id>
```

Use the actual ID shown by `docker ps` or `docker ps -a` for `<container-id>`, and avoid removing a container used by other workspaces.

## Customizing the configuration

- Change image tools and OS packages in [`dev-container/.devcontainer/Dockerfile`](dev-container/.devcontainer/Dockerfile).
- Change Features, mounts, environment variables, VS Code extensions, and post-create actions in [`dev-container/.devcontainer/devcontainer.json`](dev-container/.devcontainer/devcontainer.json).
- Change first-creation setup in [`dev-container/.devcontainer/post-create.sh`](dev-container/.devcontainer/post-create.sh).

After changing the Dockerfile, Features, or most container settings, select **Rebuild Container** in VS Code. For CLI use, rebuild the container with `devcontainer build`, then recreate it with:

```bash
devcontainer up --remove-existing-container --workspace-folder dev-container
```
