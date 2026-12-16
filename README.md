# MYOS

A custom x86_64 Linux desktop project with an original retro-futuristic visual identity.

## Initial target

- Base: Debian 13 (Trixie)
- Desktop: KDE Plasma
- Architecture: amd64 (Intel/AMD)
- Image: hybrid live ISO intended for legacy BIOS and UEFI
- Integrity: SHA-256 checksum
- Maximum ISO size: 6.89 GB

The project is at its initial build-foundation stage. A successful CI build and virtual-machine boot test are required before any ISO can be called working or install-ready.

## Design direction

Original retro-futurism: deep midnight surfaces, warm phosphor accents, geometric interface details, and distinctive MYOS branding.

## Build status

The automated build workflow will publish the ISO and checksum as a GitHub Actions artifact after a successful build. Installer configuration and end-to-end installation testing remain separate acceptance criteria.
