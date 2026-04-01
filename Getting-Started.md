# Getting Started

This guide walks you through installing Ailurus OS step by step -- from pulling the image to your first login.

---

## Prerequisites

- A Linux machine with `podman` and `qemu` (or bare-metal hardware for ISO install)
- sudo privileges

---

## Option A: Pull the Pre-Built Image

The image is automatically built via GitHub Actions. You can pull it directly:

```bash
sudo podman pull ghcr.io/bischoffjeremy/home-os:latest
```

Skip to [Step 3: Create a Bootable Image](#step-3-create-a-bootable-image).

---

## Option B: Build the Image Yourself

If you want to modify or build the image locally:

### Step 1: Install BlueBuild CLI

```bash
podman run --pull always --rm ghcr.io/blue-build/cli:latest-installer | bash
```

### Step 2: Build the Image

```bash
git clone https://github.com/bischoffjeremy/home-os.git
cd home-os
touch cosign.pub cosign.key
bluebuild template recipe.yml -o Containerfile
sudo podman build -t os-base:latest .
```

---

## Step 3: Create a Bootable Image

Choose between a VM image (QCOW2) or a bootable ISO for bare-metal installation.

### QCOW2 (for VMs)

```bash
sudo podman run --rm --privileged \
  -v .:/output \
  -v /var/lib/containers/storage:/var/lib/containers/storage \
  quay.io/centos-bootc/bootc-image-builder:latest \
  --type qcow2 \
  --rootfs btrfs \
  localhost/os-base:latest
```

### ISO (for bare-metal)

```bash
sudo podman run --rm --privileged \
  -v .:/output \
  -v /var/lib/containers/storage:/var/lib/containers/storage \
  quay.io/centos-bootc/bootc-image-builder:latest \
  --type iso \
  --rootfs btrfs \
  localhost/os-base:latest
```

---

## Step 4: Boot

### VM (QEMU)

```bash
sudo qemu-system-x86_64 \
  -machine q35,accel=kvm \
  -cpu host \
  -m 4096 \
  -smp 4 \
  -drive file=qcow2/disk.qcow2,if=virtio,format=qcow2 \
  -device virtio-vga \
  -display sdl \
  -netdev user,id=net0 -device virtio-net-pci,netdev=net0 \
  -bios /usr/share/ovmf/OVMF.fd
```

### Bare-Metal

Flash the ISO to a USB drive and boot from it.

---

## Step 5: First Login

Default credentials:

- **root** / `root`

The user `fedora` is created at boot time but has no password yet. Set it:

```bash
passwd -d fedora     # Remove requirement for current password
passwd fedora        # Set a new password
```

Log out and log back in as `fedora`.

---

## Step 6: Set Up Dev Containers (Optional)

See [Dev Containers](Dev-Container) for ready-to-use development environments.
