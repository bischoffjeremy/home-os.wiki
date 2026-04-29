# Dev Containers

This project includes open-source Distrobox dev containers, developed and maintained as part of Ailurus OS. They are free to use by anyone -- no Ailurus OS installation required. Just pull the image and create a Distrobox container.

All images are automatically built via GitHub Actions and published to `ghcr.io`.

---

## dev-general

General-purpose development environment with Python, Node.js (NVM), Podman/Docker CLI and VS Code.

```bash
distrobox create --name dev-general --image ghcr.io/bischoffjeremy/dev-general:latest
distrobox enter dev-general
```

Export VS Code as a host application:

```bash
distrobox enter dev-general -- distrobox-export --app code
```

### Included Tools

- Python 3, pip, UV
- Node.js (via NVM)
- Podman, Docker CLI
- git, curl, wget, jq
- ripgrep, fd, bat
- gh (GitHub CLI), ShellCheck
- VS Code

---

## dev-docs

Documentation environment with LaTeX, LibreOffice and Pandoc.

```bash
distrobox create --name dev-docs --image ghcr.io/bischoffjeremy/dev-docs:latest
distrobox enter dev-docs
```

### Included Tools

- TeX Live (Full)
- latexmk, biber
- Pandoc
- LibreOffice (Writer, Calc, Impress)
- poppler-utils

---

## dev-media

Creative environment for graphics, video and audio.

```bash
distrobox create --name dev-media --image ghcr.io/bischoffjeremy/dev-media:latest
distrobox enter dev-media
```

### Included Tools

| Category | Tools |
|----------|-------|
| Graphics and Design | GIMP, Inkscape, Krita, darktable |
| Video and Audio | Kdenlive, Blender, Audacity |
| CLI Tools | ffmpeg, ImageMagick, exiftool |

---

## dev-pentest

Kali Linux-based MCP server for penetration testing. The container runs the Kali REST API internally -- MCP clients connect via stdio using `podman exec`.

```bash
podman run -d --name dev-pentest ghcr.io/bischoffjeremy/dev-pentest:latest
```

Or with Compose:

```bash
cd devcontainer/dev-pentest
podman compose up -d
```

### VS Code

Add to your `mcp.json`:

```json
{
  "servers": {
    "kali": {
      "type": "stdio",
      "command": "podman",
      "args": ["exec", "-i", "dev-pentest", "mcp-server", "--server", "http://localhost:5000"]
    }
  }
}
```

### Claude Desktop

Use the included `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "kali": {
      "command": "podman",
      "args": ["exec", "-i", "dev-pentest", "mcp-server", "--server", "http://localhost:5000"]
    }
  }
}
```

### Included Tools

- `mcp-kali-server` (Kali Linux MCP toolset)
- nmap, nikto, sqlmap, hydra, john and more (via `mcp-kali-server` dependencies)

### Included Tools

- `mcp-kali-server` (Kali Linux MCP-Toolset)
- Nmap, Nikto, SQLMap, Hydra, John the Ripper u.v.m. (via `mcp-kali-server` Dependencies)

---

## Creating a New Container

Add a new container under `devcontainer/<name>/`:

1. Create a `Containerfile` (base: `registry.fedoraproject.org/fedora-toolbox:latest`)
2. Add a GitHub Actions workflow at `.github/workflows/build-devcontainer-<name>.yml`
3. Push -- the build starts automatically
