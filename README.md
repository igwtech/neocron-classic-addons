# Neocron Classic — Addon Catalog

The curated addon list shown in the [Neocron Classic Launcher](https://github.com/igwtech/Neocron-Classic-Launcher)
under **Play ▸ Addons ▸ Browse**.

The launcher fetches [`catalog.json`](catalog.json) from this repo's `main`
branch (raw). Each entry points at a GitHub addon repo the launcher installs
from — the catalog adds discovery, not a second install path (users can still
paste any addon repo URL directly).

## Adding an addon

Append an object to the `addons` array:

```json
{
  "id": "unique-addon-id",
  "name": "Display name",
  "description": "One or two sentences shown on the card.",
  "author": "Author",
  "category": "graphics | audio | ui | scripts | translation | effects | other",
  "repoUrl": "https://github.com/owner/repo",
  "version": "0.1.0"
}
```

`id` must match the `id` in that addon repo's `addon.json` (the launcher uses it
to mark already-installed entries). The client is a native **DirectX 11** engine,
so graphics addons are ReShade/RenoDX `dxgi` proxies — not dgVoodoo wrappers.
