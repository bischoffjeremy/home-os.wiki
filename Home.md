# Ailurus OS

Custom Fedora Aurora NVIDIA image based on Universal Blue with KDE Plasma, NVIDIA Open drivers and immutable bootc/OSTree technology.

Built with BlueBuild, automatically deployed via GitHub Actions.

---

## Contents

- [Getting Started](Getting-Started) -- Installation and first login
- [Installed Apps](Installed-Apps) -- Pre-installed Flatpaks and tools
- [Dev Containers](Dev-Container) -- Development environments via Distrobox
- [Immutable System](Immutable-System) -- OSTree management, updates, rollback
- [Building Images](Building-Images) -- Building ISO and QCOW2 locally
- [Troubleshooting](Troubleshooting) -- Common issues and solutions

---

## Features

- Swiss keyboard layout (console + X11/Wayland)
- systemd-sysusers user (`fedora`)
- Persistent `/var/home`
- System-wide Flatpaks (Brave, VS Code, Obsidian, etc.)
- Root login enabled
- bootc/Silverblue compliant
- Automatic image builds via GitHub Actions
