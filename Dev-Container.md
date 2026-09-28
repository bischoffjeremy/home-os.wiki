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
| Video and Audio | Kdenlive, Blender, Audacity, OBS Studio |
| CLI Tools | ffmpeg, ImageMagick, exiftool |

---

## dev-pentest

Kali Linux-based MCP server for penetration testing. The container exposes the MCP endpoint via HTTP (streamable-http transport) on port 8080.

```bash
podman run -d --name dev-pentest -p 8080:8080 ghcr.io/bischoffjeremy/dev-pentest:latest
```

---

## dev-citrix

Toolbox for Citrix Workspace App (ICAClient). Provides a fully automated installation of the official Citrix Workspace app for Linux without requiring manual EULA acceptance.

The container automatically fetches the latest tarball during build using the signed download URL embedded in the Citrix download page.

```bash
distrobox create --name dev-citrix --image ghcr.io/bischoffjeremy/dev-citrix:latest
distrobox enter dev-citrix
```

### Usage

Export the Citrix Workspace App to the host so it appears as a regular application:

```bash
distrobox enter dev-citrix -- distrobox-export --app wfica.sh
```

On first launch it will ask for your Citrix Gateway / StoreFront URL.

### Included Tools

- Citrix Workspace app 26.x (ICAClient)
- `wfica.sh` helper script to launch the selfservice UI
- All required runtime libraries (WebKit2GTK 4.0, X11, etc.)
- Automatic SSL certificate bundle fix for Citrix gateways

---

## dev-ccna

Ubuntu 22.04 box for Cisco Packet Tracer (CCNA practice). Packet Tracer is **not** in the image: it can only be downloaded with a NetAcad login and may not be redistributed. The box uses its own home (`~/.local/share/distrobox-homes/dev-ccna`), so Packet Tracer files stay out of your home.

1. Download Packet Tracer (**Ubuntu 64 bit, .deb**) from [netacad.com](https://www.netacad.com) to `~/Downloads`
2. Run `devcontainer/dev-ccna/setup.sh` in a normal terminal on the host. It creates the box, installs the newest .deb (accept the EULA in the terminal) and downloads the [PTBuilder](https://github.com/kimmknight/PTBuilder) script module into the box home
3. Start: `distrobox enter dev-ccna -- packettracer`, or export the app with DistroShelf. Multi-user: no
4. Login: the box has no browser. In the login window under *Advanced Settings*, check **Use internal web browser for Cisco Networking Academy login**
5. PTBuilder: *Extensions → Scripting → Configure PT Script Modules → Add...* → `Builder.pts`

New Packet Tracer version: download the new .deb and run `setup.sh` again.

---

Or with Compose:

```bash
cd devcontainer/dev-pentest
podman compose up -d
```

### VS Code

Add to `~/.config/Code/User/mcp.json`:

```json
{
  "servers": {
    "kali": {
      "url": "http://127.0.0.1:8080/mcp"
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
      "url": "http://127.0.0.1:8080/mcp"
    }
  }
}
```

> **Note:** Use `127.0.0.1` instead of `localhost`. On Linux, `localhost` resolves to `::1` (IPv6) but the container binds IPv4 only (`0.0.0.0`).

### Available MCP Tools

| Tool | Description |
|------|-------------|
| `nmap_scan` | Port and service scan |
| `gobuster_scan` | Directory brute-force |
| `nikto_scan` | Web server vulnerability scan |
| `sqlmap_scan` | SQL injection detection |
| `hydra_attack` | Password brute-force |
| `john_crack` | Hash cracking |
| `enum4linux_scan` | SMB/NetBIOS enumeration |
| `run_command` | Run arbitrary shell commands in the container |

---

## Creating a New Container

Add a new container under `devcontainer/<name>/`:

1. Create a `Containerfile` (base: `registry.fedoraproject.org/fedora-toolbox:latest`)
2. Add a GitHub Actions workflow at `.github/workflows/build-devcontainer-<name>.yml`
3. Push -- the build starts automatically
