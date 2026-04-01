# Ailurus OS

Custom Fedora Aurora NVIDIA image based on Universal Blue with KDE Plasma, NVIDIA Open drivers and immutable bootc/OSTree technology.

Built with BlueBuild, automatically deployed via GitHub Actions.

---

## Contents

- [Getting Started](Getting-Started) -- Step-by-step: pull or build the image, create a bootable disk, first login
- [Installed Apps](Installed-Apps) -- Pre-installed Flatpaks and tools
- [Dev Containers](Dev-Container) -- Open-source development environments (free for everyone)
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
