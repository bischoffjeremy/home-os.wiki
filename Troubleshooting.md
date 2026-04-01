# Troubleshooting

## Flatpaks Not Installing Automatically

```bash
# Check status
systemctl status system-flatpak-setup.timer

# Start manually
sudo systemctl restart system-flatpak-setup.timer

# Or via ujust
ujust install-flatpaks

# Show installed Flatpaks
flatpak list --system
```

Afterwards: log out and restart.

## Update Stuck in Staged State

```bash
rpm-ostree cleanup -m
```

## NVIDIA Driver Issues

Check if the NVIDIA modules are loaded:

```bash
lsmod | grep nvidia
```

If not, verify the kernel arguments:

```bash
rpm-ostree kargs
```

## No Network After Boot

Restart NetworkManager:

```bash
sudo systemctl restart NetworkManager
```
