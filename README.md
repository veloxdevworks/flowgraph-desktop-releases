# flowgraph-desktop-releases
Public downloads and auto-update feed for Flowgraph Desktop

Get the latest build from [Releases](https://github.com/veloxdevworks/flowgraph-desktop-releases/releases/latest).

## macOS

Download the `.dmg` for your Mac (Apple silicon or Intel), open it, and drag **flowgraph** into
Applications. Requires macOS 12 or newer.

## Linux

x86_64 and arm64, glibc 2.35 or newer (Ubuntu 22.04+, Debian 12+, Fedora 36+).

- **AppImage** (any distribution, updates itself):
  ```bash
  chmod +x flowgraph_*_amd64.AppImage
  ./flowgraph_*_amd64.AppImage
  ```
- **.deb** (Debian, Ubuntu): `sudo apt install ./flowgraph_*_amd64.deb`, then start
  **flowgraph** from the app menu or run `flowgraph-desktop`. Install a newer `.deb` to update.

Saved provider keys go to your desktop keyring (GNOME Keyring or KWallet).

### Run graphs without a display

Both Linux packages (and the macOS app binary) run graphs headless, over SSH or in CI:

```bash
flowgraph-desktop run graph.yaml --input '{"topic":"x"}'   # or ./flowgraph_*.AppImage run …
flowgraph-desktop resume graph.yaml --thread <id> --answer '{"approved":true}'
flowgraph-desktop runs
```

Exit code `0` means completed, `1` failed, `3` waiting for an answer. Runs appear in the app's run
history. Headless runs read provider keys and secrets from environment variables, not from the
app's Settings.

## Auto-update feed

`latest.json` on the latest release is the updater feed for the macOS builds and the Linux
AppImages.
