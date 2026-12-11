# flowgraph-desktop-releases
Public downloads and auto-update feed for Flowgraph Desktop

Get the latest build from [Releases](https://github.com/veloxdevworks/flowgraph-desktop-releases/releases/latest).

## macOS

Download the `.dmg` for your Mac (Apple silicon or Intel), open it, and drag **flowgraph** into
Applications. Requires macOS 12 or newer.

## Linux

x86_64 only for now (arm64 ships in 0.1.6). Needs glibc 2.35 or newer (Ubuntu 22.04+, Debian 12+,
Fedora 36+).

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

## Recommended models

`recommended-models.json` drives the **Recommended** section and the hidden models of Flowgraph Desktop's model
picker. The app downloads it from
`https://raw.githubusercontent.com/veloxdevworks/flowgraph-desktop-releases/main/recommended-models.json` at launch and
then about once a day, and keeps the last good copy. A copy bundled with the app is used until the first download
succeeds, or when the file can't be fetched or read. Changing the list needs no app release: merge a change here and
apps pick it up within a day.

- `schemaVersion`: `1`. The app ignores a file with a higher version than it understands, so a breaking change
  needs a new version.
- `recommended` and `hidden`: glob patterns (`*` matches anything) per provider key: `cursor`, `anthropic`, `openai`,
  `codex`, `xai`, `grok`, `google`, or `*` for every provider. A recommended model is never hidden. A key in this file
  replaces the bundled list for that provider.
- Patterns that match no model are ignored, so listing a model a provider doesn't offer is harmless.
- Keep it valid JSON. The app checks each field and drops any that aren't lists of strings.
