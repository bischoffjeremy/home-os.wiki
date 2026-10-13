# Getting Started

This guide installs Ailurus OS (`ghcr.io/bischoffjeremy/os-base`) on bare metal: install Aurora, then switch to the signed Ailurus OS image.

---

## Before You Start

Ailurus OS is a personal image. Check that it fits your machine:

- **NVIDIA GPU required**: based on `ghcr.io/ublue-os/aurora-nvidia-open:stable`
- **User `fedora`** (UID 1000) is defined in the image, so name your user `fedora` in the installer (another name gives you a second, unused `fedora` account)
- **Swiss defaults**: German (Switzerland) keyboard, `de_CH` locale, `Europe/Zurich` timezone
- Kernel argument `video=eDP-1:2560x1600@120` for a 120 Hz internal display (falls back to 60 Hz if unsupported)
- **The root account is locked.** Administration works through `sudo` (your user is in `wheel`).

Images are built daily on GitHub Actions and **signed with cosign**. After [Step 3](#step-3-switch-to-the-signed-image) your system only accepts updates signed with [`cosign.pub`](https://github.com/bischoffjeremy/home-os/blob/master/cosign.pub).

---

## Step 1: Install Aurora

1. Download the **Aurora NVIDIA (open drivers)** ISO from [getaurora.dev](https://getaurora.dev) and compare its checksum:
   ```bash
   sha256sum aurora-*.iso
   ```
2. Write it to a USB drive (e.g. with Fedora Media Writer) and boot from it.
3. In the installer:
   - Keyboard: **German (Switzerland)**
   - Storage: select the disk and tick **Encrypt my data** (LUKS). Use a long passphrase (6+ random words) and store it safely: without it the data is gone.
   - User: create **`fedora`** as administrator.

---

## Step 2: Switch to Ailurus OS

Aurora does not know the Ailurus signing key yet, so the first switch is unverified. It installs the key and the signing policy:

```bash
sudo rpm-ostree rebase ostree-unverified-registry:ghcr.io/bischoffjeremy/os-base:latest
systemctl reboot
```

---

## Step 3: Switch to the Signed Image

```bash
sudo rpm-ostree rebase ostree-image-signed:docker://ghcr.io/bischoffjeremy/os-base:latest
systemctl reboot
```

Check it:

```bash
rpm-ostree status    # booted image: ostree-image-signed:docker://ghcr.io/bischoffjeremy/os-base:latest
```

From now on every update must be signed with the Ailurus key, otherwise it is rejected.

### Verify a Signature Yourself (Optional)

```bash
curl -fsSLO https://raw.githubusercontent.com/bischoffjeremy/home-os/master/cosign.pub
podman run --rm -v ./cosign.pub:/cosign.pub:Z,ro ghcr.io/sigstore/cosign/cosign:v2.4.1 \
  verify --key /cosign.pub ghcr.io/bischoffjeremy/os-base:latest
```

---

## Step 4: After the Installation

- **Updates** run automatically (`uupd`, daily): the system image, Flatpaks and Homebrew. A new image becomes active **after the next reboot**, so reboot about once a week. Run everything by hand with `ujust update`.
- **Rollback**: pick the previous entry in the boot menu, or run `rpm-ostree rollback` and reboot.
- **Included CLI tools**: `gh` and `claude` (Claude Code, stable channel). Run `gh auth login` once.
- **Secure Boot (recommended)**: enroll the Universal Blue key first, otherwise the NVIDIA driver will not load:
  ```bash
  ujust enroll-secure-boot-key    # reboot, MOK manager: "Enroll MOK", password: universalblue
  ```
  Then enable Secure Boot in the firmware and check with `mokutil --sb-state`.
- **Disk encryption**: keep the passphrase prompt at boot. Unlocking with the TPM alone (no PIN) boots to the login screen with the disk already decrypted.

Next: [Dev Containers](Dev-Container) for ready-to-use development environments.

---

## Testing in a VM (Advanced)

For testing, `bootc-image-builder` can turn the image into a VM disk. The image has no root password and `fedora` has no password, so create a login with a `config.toml`:

```toml
[[customizations.user]]
name = "fedora"
password = "change-me"
groups = ["wheel"]
```

```bash
sudo podman pull ghcr.io/bischoffjeremy/os-base:latest
sudo podman run --rm --privileged \
  -v .:/output \
  -v ./config.toml:/config.toml:ro \
  -v /var/lib/containers/storage:/var/lib/containers/storage \
  quay.io/centos-bootc/bootc-image-builder:latest \
  --type qcow2 \
  --rootfs btrfs \
  ghcr.io/bischoffjeremy/os-base:latest
```

```bash
sudo qemu-system-x86_64 \
  -machine q35,accel=kvm -cpu host -m 4096 -smp 4 \
  -drive file=qcow2/disk.qcow2,if=virtio,format=qcow2 \
  -device virtio-vga -display sdl \
  -netdev user,id=net0 -device virtio-net-pci,netdev=net0 \
  -bios /usr/share/ovmf/OVMF.fd
```

> `--type iso` from `bootc-image-builder` is an **unattended** installer: it erases the first disk without asking and has no encryption option. Use the Aurora ISO for real installations.

### Build the Image Yourself

```bash
git clone https://github.com/bischoffjeremy/home-os.git
cd home-os
podman run --pull always --rm ghcr.io/blue-build/cli:latest-installer | bash   # BlueBuild CLI
bluebuild generate recipe.yml -o Containerfile
sudo podman build -t localhost/os-base:latest .
```

Local builds are not signed. Use them for VM tests, not for `ostree-image-signed`.
