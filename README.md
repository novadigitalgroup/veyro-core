# Veyro Core

Test releases for Apple Silicon Macs running macOS 13 or later.

[Download the prerelease](https://github.com/novadigitalgroup/veyro-core/releases/tag/test-8154.60.4) and drag Veyro Core into Applications, or use the terminal installer below.

```bash
curl -fsSL https://github.com/novadigitalgroup/veyro-core/releases/download/test-8154.60.4/install.sh | /bin/bash
```

The installer verifies the disk image against the embedded SHA-256 checksum, checks the app signature and installs into ~/Applications without administrator access. It stops if Veyro Core is already installed. Review install.sh before running it.

## Before testing

This is an experimental, ad-hoc signed build. Apple has not notarized it. macOS may prompt you before opening it. [Apple explains these messages here](https://support.apple.com/102445). Do not override warnings about malware or a damaged app.

Choose **Settings → About & Updates → Check for updates** or **Veyro Core → Veyro Update…** to check for signed updates. Automatic checks are disabled. Earlier builds without this menu item require a manual upgrade. Quit the old app and use Finder to replace it with the app from this disk image. Use a separate test account and avoid sensitive browsing. This repository distributes binaries only. For third-party credits, open veyro://credits.
