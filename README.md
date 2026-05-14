# Affluency Plugins

Official Affluency AB Claude Code plugin marketplace.

## Plugins

| Plugin | Version | Description |
| --- | --- | --- |
| `trader-os` | `0.3.0-all-skills` | AI-driven beteendebaserad trading-OS för Pro-traders |

## Install

Add the marketplace from Claude Code:

```text
/plugin marketplace add Affluency-AB/affluency-plugin-marketplace
/plugin install trader-os@affluency-plugins
```

For local development from this checkout:

```text
/plugin marketplace add .
/plugin install trader-os@affluency-plugins
```

## Development Source

The current marketplace manifest uses a local relative source:

```json
"source": "./plugins/trader-os"
```

Claude Code resolves relative plugin paths from the marketplace root, not from
`.claude-plugin/`.

## Production SHA Pinning

For production, replace the local path with a pinned git source.

If `trader-os` lives in its own repository:

```json
"source": {
  "source": "github",
  "repo": "Affluency-AB/trader-os",
  "ref": "v2.0.0",
  "sha": "<40-character-commit-sha>"
}
```

If `trader-os` lives inside a development monorepo:

```json
"source": {
  "source": "git-subdir",
  "url": "Affluency-AB/<dev-repo>",
  "path": "plugins/trader-os",
  "ref": "main",
  "sha": "<40-character-commit-sha>"
}
```

Get the SHA from the plugin source repo:

```sh
git rev-parse HEAD
```

Keep `version` aligned with release tags. With an explicit `version`, users only
receive updates when the version changes.

## Repository Strategy

Recommended: keep this as a separate marketplace repo and keep `trader-os` in
its own plugin repo or in the existing development monorepo. The marketplace then
points to a pinned SHA for stable releases.

Use branches only for channels, for example `main` for stable and
`early-access` for pre-release marketplace entries. Avoid using branches as the
only production pin because branch tips move.
