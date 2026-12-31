# Submitting a map or mod

The CB Servers Launcher lists every entry in this repository on its Mods page and installs it for players. Your
files stay where you host them; this repository only holds the list.

1. Upload your files to a release on your own GitHub repository.
2. Fork this repository.
3. Add a folder `items/<game>/<id>/` with an `entry.json` and your images.
4. Open a pull request. The checks download your files and tell you if anything is wrong.

Once a maintainer merges it, the hashes are filled in automatically and the entry shows up in the launcher a few
minutes later.

Want a map or mod someone else made? [Request it](https://github.com/CBServers/mods-index/issues/new?template=mod-request.yml) instead.

## Someone else's work

You can submit a map or mod you did not make when one of these is true:

- The creator agreed, or its license or readme allows sharing.
- It was released publicly for free with no sharing restriction, and the creator has not said no. This includes
  old releases whose creator can no longer be reached.

Either way:

- Put the creator in `author`.
- In the pull request, link the original release and say how you have permission or how you tried to reach the
  creator.
- A modified version must say it is modified in its `description` and credit the original.

Not accepted: work the creator has asked not to be shared, readmes that forbid re-uploading, paid, Patreon-only or
early access releases, and leaked or private builds.

## Removal

If your work is listed and you want it removed, [open an issue](https://github.com/CBServers/mods-index/issues/new/choose)
and we will remove the entry. You do not need to give a reason.

## Games

| Folder | Game |
|---|---|
| `cod1` | Call of Duty |
| `coduo` | Call of Duty: United Offensive |
| `cod2` | Call of Duty 2 |
| `cod4` | Call of Duty 4: Modern Warfare |
| `mw2` | Call of Duty: Modern Warfare 2 |
| `mw3` | Call of Duty: Modern Warfare 3 (Plutonium) |
| `ghosts` | Call of Duty: Ghosts (mods only) |
| `aw` | Call of Duty: Advanced Warfare (mods only) |
| `mw2r` | Call of Duty: Modern Warfare 2 Campaign Remastered (mods only) |
| `mwr` | Call of Duty: Modern Warfare Remastered |
| `iw` | Call of Duty: Infinite Warfare |
| `waw` | Call of Duty: World at War (Plutonium) |
| `bo1` | Call of Duty: Black Ops (Plutonium) |
| `bo2` | Call of Duty: Black Ops II (Plutonium) |

Black Ops III uses the Steam Workshop and is not listed here.

## The entry

```json
{
    "id": "zm_example",
    "type": "map",
    "name": "Example",
    "author": "you",
    "version": "1.0",
    "description": "One or two sentences about the map.",
    "images": ["main.jpg", "spawn.jpg", "boss.png"],
    "requires": [],
    "files": [
        {
            "path": "usermaps/zm_example/zm_example.ff",
            "size": 640057512,
            "url": "https://github.com/you/your-repo/releases/download/v1.0/zm_example.ff"
        }
    ]
}
```

- `id`: lowercase letters, numbers, `_` and `-`, up to 64 characters. It must match the folder name and be unique
  for the game.
- `type`: `map`, `mod` or `script`. `map` and `mod` only decide where the entry is filtered in the launcher. For
  `script`, see Scripts.
- `name`: the title on the card, up to 64 characters.
- `author`: whoever made it, up to 64 characters.
- `version`: any text. Change it every time you update your files.
- `description`: shown on the card and in the details panel. Keep it short.
- `images`: file names in your entry folder, in order. See below.
- `requires`: ids of other entries for the same game that must be installed first, up to 16.
- `files`: every file the launcher installs. See below.
- `archives`: zips the launcher extracts files from, instead of or as well as `files`. See Zip archives.

Leave out `hash` (and `contents` on archives). They are filled in after merge.

## Files

Each file says where it goes and where to download it from:

- `path`: where the file goes, relative to the root, with forward slashes. Subfolders are fine.
- `root`: `storage` or `game`. Optional.
  - `storage` is Plutonium's folder for the game (`%LOCALAPPDATA%\Plutonium\storage\<game>`). It is the default
    for `waw`, `bo1`, `mw3` and `bo2`, and is not available for the other games.
  - `game` is the player's game install folder. It is the default for every other game.
- `size`: the size of the file in bytes.
- `url`: a direct download link (see Links).

Most maps and mods only need `mods/<name>/...` or `usermaps/<name>/...`. Files may go elsewhere under the root
when they have to (for example `zone/all/` or `raw/`), with these limits:

- A file must not replace a file that belongs to the game or to the game's client.
- On Modern Warfare Remastered, Infinite Warfare and MW2 Campaign Remastered, nothing may go in `cdata/`. The
  client deletes anything there it did not ship.
- Two entries cannot list the same file.

The launcher shows a "Changes game files" tag on entries with files outside `mods/` and `usermaps/`.

Call of Duty, United Offensive and Call of Duty 2 have no `usermaps/` folder, and their installs do not come
with `mods/`. Give the path the game loads the file from, such as `main/` for an archive (`.pk3` on Call of Duty
and United Offensive, `.iwd` on Call of Duty 2). A full mod for Call of Duty 2 can go in `mods/<name>/`, and
players load it with `+set fs_game mods/<name>`. These games never show the tag.

Ghosts, Advanced Warfare and Modern Warfare 2 Campaign Remastered do not load `usermaps/`, so those paths fail
the check. Mods go in `mods/<name>/`. On Ghosts and Advanced Warfare they need a `mod.ff` and load in multiplayer
only, from the mods menu on Ghosts and with the `loadmod` console command on Advanced Warfare.

The file name in `path` does not have to match the name in the link, so flat release asset names can land in
nested folders.

## Links

Every link must be a direct download that works without logging in. Allowed at the moment:

- GitHub release assets: `https://github.com/<you>/<repo>/releases/download/<tag>/<file>`

Google Drive, Mega, MediaFire, Dropbox, OneDrive, ModDB and Nexus links are rejected, because they put a page,
a login or a changing link in front of the file. If you need another host, open an issue.

Files hosted on the CB Servers CDN use `cdn:mods/<game>/<id>/<file>` links. Only maintainers upload there.

## Files of 2 GB or more

GitHub releases do not allow files of 2 GB or more. Split the file and list the parts in order under `parts`
instead of `url`:

```json
{
    "path": "usermaps/zm_example/zm_example.pak",
    "size": 6442450944,
    "parts": [
        "https://github.com/you/your-repo/releases/download/v1.0/zm_example.pak.001",
        "https://github.com/you/your-repo/releases/download/v1.0/zm_example.pak.002",
        "https://github.com/you/your-repo/releases/download/v1.0/zm_example.pak.003",
        "https://github.com/you/your-repo/releases/download/v1.0/zm_example.pak.004"
    ]
}
```

`size` is the size of the whole file, not of a part. The launcher downloads the parts and joins them back
into one file.

To split a file with 7-Zip (https://www.7-zip.org): right click the file, choose Split file, type `1900M` in
"Split to volumes, bytes", and click OK. Upload every `.001`, `.002`, ... part as it is. Do not zip or rename them.

## Zip archives

If your release is a `.zip`, you can list it under `archives` instead of listing every file. The launcher
downloads the zip and extracts the files from it.

```json
"archives": [
    {
        "url": "https://github.com/you/your-repo/releases/download/v1.0/zm_example.zip",
        "size": 757002069,
        "into": "usermaps"
    }
]
```

- `url` (or `parts` for a zip of 2 GB or more, as for files), `size` of the whole zip and an optional `root`, as
  for files.
- `into`: the folder under the root the zip's contents go into. Leave it out to extract into the root itself.
- `from`: a folder inside the zip to take, for zips that wrap everything in a folder like `MyMod-v1.2/`. Only
  what is inside it is installed, without the folder itself. Leave it out to take the whole zip.
- `exclude`: names of files in the zip to skip, exactly as the zip lists them (for example `readme.txt`). No
  wildcards. Folders, `__MACOSX/`, `.DS_Store` and `Thumbs.db` are always skipped.

Each file installs to `into` plus its name in the zip, with `from` taken off the front. A zip holding
`zm_example/zm_example.ff` with `"into": "usermaps"` installs `usermaps/zm_example/zm_example.ff`. The checks
on your pull request list every file in the zip and where it installs, so you can see the result before merge.

The same rules apply to every file in the zip as to a listed file: allowed paths, no game or client files, no
file another entry lists. A top-level `readme.txt` would install into the root and clash with other entries, so
add files like that to `exclude`. On top of that:

- Only zip. `.7z` and `.rar` are not supported.
- Files must be stored or deflate compressed (what Windows, 7-Zip's zip format and most tools write), not
  encrypted, and not symbolic links.
- Names inside the zip must use forward slashes and relative folders. Names with accents must be stored as
  UTF-8. Rezip with 7-Zip if the checks say otherwise.
- At most 4000 files per entry.

Loose files and archives can be mixed in one entry. Prefer loose files for big packs where only a few files
change between versions: when any file in a zip changes, players download the whole zip again.

Leave out `hash` and `contents` on archives. They are filled in after merge, with the hash of every file in the
zip.

## Scripts

Use `"type": "script"` for loose `.gsc` files the game loads by itself, such as a mod menu that is active in every
private match. Players turn each script on or off on the Mods page. A mod that players pick in the game's Mods menu
is a `mod`, even when it holds scripts.

All of the entry's files must be scripts, with lowercase endings (`.gsc`, `.csc`, `.gsh`), inside a folder the
game loads scripts from:

| Game | Folders |
|---|---|
| `mw2` | `userraw/scripts/` |
| `ghosts` | `iw6/scripts/` |
| `aw` | `s1/scripts/` |
| `mwr` | `h1-mod/scripts/` |
| `iw` | `iw7-mod/custom_scripts/` |
| `mw2r` | `h2-mod/scripts/`, `scripts/` |
| `waw` | `raw/scripts/` |
| `mw3` | `scripts/` |
| `bo1`, `bo2` | `scripts/`, `raw/scripts/` |

Scripts for one mode go in its subfolder when the game has one, for example `raw/scripts/zm/` on Black Ops II.

If some files are only there because other scripts of the entry include them, mark them as helpers. They get no
switch of their own and turn on and off with the entry. At least one script must not be a helper.

- In `files`, add `"helper": true` to the file.
- In an archive, list their names in the zip under `helpers`, as for `exclude`.

```json
"archives": [
    {
        "url": "https://github.com/you/your-repo/releases/download/v1.0/my_menu.zip",
        "size": 130781,
        "into": "raw/scripts/zm",
        "helpers": ["functions.gsc", "weapons.gsc"]
    }
]
```

Only launcher 4 and newer lists scripts.

## Images

Put up to 10 PNG or JPG images in your entry folder and list them in `images`:

- The first image is the main one: it is shown on the card and first in the details panel. 16:9 (1920x1080
  or 1280x720) fills the card; other shapes are shown whole over a blurred copy of themselves.
- The rest show up as the scrolling screenshot list in the details panel.
- Any shape is fine for every image.
- Each image is at most 8 MB and at most 3840 pixels on its longest side.

Only `entry.json` and the images you list belong in the folder.

## Coming soon

Leave out `files` (and `version` if you like) and the launcher shows the entry with a COMING SOON tag that
cannot be installed yet. Add `files` in a later pull request.

## Updates

Make a new release with the new files, then open a pull request that changes your entry: a new `version`, new
links and new sizes. Remove the `hash` of every file you changed, and the `hash` and `contents` of every archive
you changed; the checks tell you if you missed one.
Players see Update in the launcher and only download the files that changed. Files your new version no longer
lists are removed from their game.

## Changing files after merge

Do not replace a file in a release after your entry is merged. Every file has a hash, and a file that no longer
matches fails to install. Publish an update instead.

## What gets a submission rejected

- Links that are not direct downloads or not on an allowed host.
- Files that would replace game or client files, or that another entry already lists.
- An id that is already taken for the game.
- Images that break the rules above.
- A map or mod that does not load.
- Work the creator has asked not to be shared, or paid or private releases.
