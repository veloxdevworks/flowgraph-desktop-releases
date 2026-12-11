# flowgraph-desktop-releases
Public downloads and auto-update feed for Flowgraph Desktop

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
