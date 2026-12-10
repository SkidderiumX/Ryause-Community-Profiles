# Ryause Community Profiles

Community-submitted profiles for the **Ryause** 1.8.9 Forge client.

This repository uses the same static layout as
[Ryause-Official-Profiles](https://github.com/SkidderiumX/Ryause-Official-Profiles), so the
client can browse it with the same loader.

## Layout

```
index.json
profiles/
    Starter.json
```

## index.json

| Field | Type | Meaning |
| --- | --- | --- |
| `schema` | int | Index format version. Currently `1`. |
| `name` | string | Display name of the repository. |
| `client` | string | Client build the profiles were made for. |
| `mc` | string | Target Minecraft version. |
| `updated` | string | Last update date (`YYYY-MM-DD`). |
| `profiles[]` | array | One entry per downloadable profile. |

Each entry in `profiles[]`:

| Field | Type | Meaning |
| --- | --- | --- |
| `file` | string | File name inside `profiles/` **without** `.json`. 1–14 chars, letters/digits/space/`_`/`-` only. |
| `title` | string | Name shown in the client UI. |
| `author` | string | Your name or handle. |
| `description` | string | Short description shown before applying. |
| `mc` | string | Target Minecraft version. |
| `sha1` | string | Lowercase SHA-1 of the profile file, used for integrity checks. |

The `file` value becomes the local profile name, so it must stay unique and within the
client's 14-character limit. Use `title` for anything longer.

## Submitting a profile

1. Export your profile in-game (`Manager` → `Create profile`).
2. Copy it to `profiles/<name>.json`, keeping the file name at 14 characters or fewer.
3. Add an entry to `index.json` and fill in the SHA-1:

   ```powershell
   Get-FileHash profiles\<name>.json -Algorithm SHA1
   ```

4. Update the top-level `updated` field and open a pull request.

A starter profile is included as `profiles/Starter.json` — duplicate it as a base and
change the modules/settings in-game before exporting your own.

## Using it in-game

`Manager` → **Browse user profiles** opens this catalogue in the client. The first click
installs a profile into `keystrokes/profiles/`, the second one applies it. **Refresh**
re-fetches `index.json`.

The client downloads from `raw.githubusercontent.com` and falls back to jsDelivr. Every
download is checked against the `sha1` in `index.json` before it is written to disk.

## Rules

- Only export profiles you made or have permission to share.
- No scripts, executables or external links inside a profile — profiles only contain module
  states, settings, keybinds and HUD positions.
- Keep descriptions short and free of advertising.
- By opening a pull request you agree that the profile may be redistributed with the client.

Submissions may be edited or removed at the maintainers' discretion.
