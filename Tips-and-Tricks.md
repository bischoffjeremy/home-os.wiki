# Tips and Tricks

Ailurus OS is an immutable system based on OSTree. The system image (`/usr`) is read-only and local changes are stored as a delta. Here are useful commands for day-to-day management.

---

## Show Local Configuration Changes

Lists all locally modified (M) or added (A) files in `/etc`:

```bash
sudo ostree admin config-diff
```

## Show Kernel Arguments

Displays active boot parameters (e.g. for hardware workarounds):

```bash
rpm-ostree kargs
```

## Current Deployment and Rollback Targets

```bash
rpm-ostree status
```

## Rollback to Previous Deployment

```bash
sudo rpm-ostree rollback
reboot
```

## Show Layered Packages

Manually installed packages that are not part of the base image:

```bash
rpm-ostree status | grep LayeredPackages -A 5
```

## Temporarily Layer a Package

Installs an RPM on top of the immutable image (not recommended long-term):

```bash
sudo rpm-ostree install <package>
reboot
```

## Remove a Layered Package

```bash
sudo rpm-ostree uninstall <package>
reboot
```

## Clean Up Old Deployments

Removes old images and frees disk space:

```bash
rpm-ostree cleanup -p
```

## Rebase to a New Image

Switch back to the signed Ailurus OS image (e.g. after testing another image):

```bash
sudo rpm-ostree rebase ostree-image-signed:docker://ghcr.io/bischoffjeremy/os-base:latest
reboot
```

Coming from a system without the Ailurus signing key (e.g. plain Aurora), rebase to `ostree-unverified-registry:ghcr.io/bischoffjeremy/os-base:latest` first, see [Getting Started](Getting-Started#step-2-switch-to-ailurus-os).

## Clear a Stuck Update

If an update is stuck in staged state:

```bash
rpm-ostree cleanup -m
```
