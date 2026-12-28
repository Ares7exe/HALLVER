# HALLVER — Horizon community builds

GitHub Releases in this repository hold community builds of the Horizon game client for
Windows x64, one release per build. The launcher reads `builds.json` on `main` and lists
these builds on its Versions page beside the official ones, grouped by their Minecraft
version; Install downloads the release archive, checks its SHA-256 and size, and unpacks it
as a game version. Nothing here installs or replaces the launcher itself.

## Builds

| Build | Minecraft | Release tag | Archive |
| --- | --- | --- | --- |
| Horizon 26.3 · Nightly 2026-12-20 | 26.3 | `nightly-2026-12-20-c666da0` | `horizon-windows-x64.zip` |
| Horizon 26.4 · Local build 2026-12-20 | 26.4 | `local-26-4-20261220-fdbb47cf` | `horizon-windows-x64.zip` |

Each archive contains the Horizon game files only (`horizon-client.exe`, `horizon-ctl.exe`,
`horizon-prepare.exe`, `horizon-server.exe`, `crates/`, `exporters/`, `mods/`, `tools/`,
`LICENSES/`, `LICENSE`, `PLAY.txt`, `research-lock.json`), under a top-level
`horizon-windows-x64/` folder. It holds none of Minecraft's files: the launcher prepares
those from the player's own copy of Minecraft Java Edition, and no Minecraft code,
textures or sounds are included. The `minecraft` version in `builds.json` is read from each
build's own `research-lock.json`.

## `builds.json`

`version` is `1`. Each entry in `builds` names the installed version tag, the Minecraft
version it plays, a title, date and notes, and `files`: the GitHub Release asset `name`,
its `url` in this repository's releases, `sha256` and `size` in bytes. Only assets of this
repository's own GitHub Releases (`https://github.com/Ares7exe/HALLVER/releases/download/`)
are accepted by the launcher.
