<p align="center">
  <img src="assets/icon.svg" alt="devshell logo" width="140">
</p>

<h1 align="center">devshell</h1>

<p align="center">
  Containerized development shell image — companion project to
  <a href="https://github.com/sebag90/paguro">Paguro</a>.
</p>

`devshell` builds and publishes [`ghcr.io/sebag90/devshell:latest`](https://github.com/sebag90/devshell/pkgs/container/devshell)
(`linux/amd64` and `linux/arm64`), the default container image used by
[Paguro](https://github.com/sebag90/paguro) (`paguro` / `pg`) to give each
project directory its own long-lived development container. It can also be run
standalone with Podman or Docker.

## Usage

### With Paguro

Paguro pulls `ghcr.io/sebag90/devshell:latest` automatically and configures
user mapping, mounts, credentials, and the container engine socket:

```sh
cd ~/src/my-project
paguro up
paguro shell
```

See the [Paguro README](https://github.com/sebag90/paguro/blob/main/README.md)
for installation, mounts, and available commands.

### Standalone with Podman

```sh
podman run -it --rm \
  --userns=keep-id \
  --user "$(id -u):$(id -g)" \
  --passwd-entry "dev:*:$(id -u):$(id -g)::/home/dev:/home/linuxbrew/.linuxbrew/bin/fish" \
  -v "$(pwd):/workspace:Z" \
  -w /workspace \
  ghcr.io/sebag90/devshell:latest
```

Pass `--passwd-entry` so `ssh` resolves `/home/dev` from `pw_dir` (not just
`$HOME`) and reads `/home/dev/.ssh/config`. To use the host Podman daemon from
inside the container, also pass:

```sh
-v "$XDG_RUNTIME_DIR/podman/podman.sock:/run/podman/podman.sock" \
-e CONTAINER_HOST=unix:///run/podman/podman.sock \
--security-opt label=disable
```

## What's inside

Assembled in [`devshell.containerfile`](devshell.containerfile) on Fedora and
preconfigured for arbitrary host UIDs (`HOME=/home/dev`,
`XDG_CONFIG_HOME=/home/dev/.config`, `ENTRYPOINT ["fish"]`):

- **Shell & CLI tools** ([`packages.brew`](packages.brew) + `dnf`): `fish`,
  `zellij`, `yazi`, `bat`, `lsd`, `btop`, `glow`, `ouch`, `gdu`, `git`,
  `git-delta`, `lazygit`, `jq`, `just`, `stow`, `wl-clipboard`,
  `openssh-clients`.
- **Editor & LSPs:** [Helix](https://helix-editor.com/) (`hx`, from
  [`helix.containerfile`](helix.containerfile)), `gopls`,
  `dockerfile-language-server`, `docker-compose-langserver`, `prettier`.
- **Runtimes & dev tools:** `go`, `nodejs`, `uv` (shared venv at
  `/home/dev/venv`), `ruff`, `pyrefly`, `ipython`, `cookiecutter`, `prek`,
  `podman` (symlinked as `docker`), `docker-compose`, AWS CLI v2,
  [goosebutils](https://github.com/sebag90/goosebutils), and the
  [pi](https://pi.dev) coding agent.
- **Dotfiles:** Cloned from [sebag90/dotfiles](https://github.com/sebag90/dotfiles)
  into `/home/dev/.config`.

## Published images

Built for `linux/amd64` and `linux/arm64` via GitHub Actions (scheduled and
manual `workflow_dispatch`):

| Image | Containerfile | Schedule (UTC) |
| --- | --- | --- |
| `ghcr.io/sebag90/devshell:latest` | [`devshell.containerfile`](devshell.containerfile) | Weekly, Sunday 15:00 |
| `ghcr.io/sebag90/pkgs:latest` | [`pkgs.containerfile`](pkgs.containerfile) | Weekly, Sunday 01:00 |
| `ghcr.io/sebag90/helix:latest` | [`helix.containerfile`](helix.containerfile) | Monthly, 1st at 04:00 |

## Building locally

Recipes live in [`justfile`](justfile):

```sh
just build                        # build devshell using ghcr.io/sebag90/pkgs:latest
just build_pkgs                   # build pkgs:latest locally from packages.brew
just build PKGS_IMAGE=pkgs:latest # build devshell using the local pkgs image
```
