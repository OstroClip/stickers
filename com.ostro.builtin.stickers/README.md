# Creator Vector SVG Stickers

Resolution-independent vector .svg creator callouts, subscribe badges, and animated reaction stickers.

| Field | Value |
| :--- | :--- |
| **ID / Slug** | `com.ostro.builtin.stickers` |
| **Type** | `stickers` (`sticker`) |
| **Version** | `2.0.0` |
| **Category** | `stickers` |
| **Publisher** | Ostro Official |
| **Tier** | Tier 1 · SVG Stickers |
| **Platforms** | macos, windows, linux |
| **Signature** | `Ed25519+SHA-256` |

## Permissions

- `render:pass`
- `ui:slot`
- `timeline:write`

## Package Contents

- `manifest.json`
- `README.md`
- `ostroext.json`
- `assets/sticker-01.svg`

## Install in OstroClip

Deep link:

```text
ostroclip://install?type=stickers&slug=com.ostro.builtin.stickers
```

Or fetch directly from the local Studio Store registry:

```bash
curl -s http://127.0.0.1:4110/api/registry/stickers/com.ostro.builtin.stickers | jq .
```

## Republish

```bash
node scripts/publish-all-extensions.mjs stickers/com.ostro.builtin.stickers
```
