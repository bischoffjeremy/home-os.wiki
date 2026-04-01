# Getting Started

## Prerequisites

- Linux with `podman` installed
- GitHub account
- sudo privileges

## Podman Login

Authenticate with the GitHub Container Registry:

```bash
echo "YOUR_GITHUB_TOKEN" | sudo podman login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
```

## Install BlueBuild CLI

```bash
podman run --pull always --rm ghcr.io/blue-build/cli:latest-installer | bash
```

## Build the Image

```bash
touch cosign.pub cosign.key
bluebuild template recipe.yml -o Containerfile
sudo podman build -t os-base:latest .
```

## First Login

After the first boot, the user `fedora` exists without a password. Set a password:

```bash
passwd -d fedora     # Remove requirement for current password
passwd fedora        # Set a new password
```

Then log out and log back in.
