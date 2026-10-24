The **Big List** is a single Kometa file that contains every collection and playlist in this repo. Instead of adding each list one at a time, you reference one file and get all of them.

There are two versions. **Pick one**, not both:

| File | Use it if you want |
|---|---|
| `Big-List.yml` | Air-date / release order for every franchise |
| `Big-List-Timeline.yml` | In-universe chronological order, where a timeline variant exists |

---

## Reference the Big List from your `config.yml`

The same file is listed three times: once for each library, and once under `playlist_files:`. Kometa reads only the parts it needs each time.

Point straight at the file in this repo. New lists are then picked up automatically whenever the Big List is updated:

```yaml
libraries:
  TV Shows:
    collection_files:
      - url: https://raw.githubusercontent.com/MiniMyself/kometa-textfiles/refs/heads/main/Big-List.yml
  Movies:
    collection_files:
      - url: https://raw.githubusercontent.com/MiniMyself/kometa-textfiles/refs/heads/main/Big-List.yml
playlist_files:
  - url: https://raw.githubusercontent.com/MiniMyself/kometa-textfiles/refs/heads/main/Big-List.yml
```

> [!IMPORTANT]
> The mixed playlists expect your libraries to be named exactly `Movies` and `TV Shows`. If yours are named differently, the playlists won't build. Instead, download [`Big-List.yml`](https://github.com/MiniMyself/kometa-textfiles/blob/main/Big-List.yml) (or [`Big-List-Timeline.yml`](https://github.com/MiniMyself/kometa-textfiles/blob/main/Big-List-Timeline.yml)) into your Kometa `config` folder, change the `libraries:` line in the **Mixed Playlist** template to your own library names, and reference it with `file:` instead of `url:`:
>
> ```yaml
> libraries:
>   TV Shows:
>     collection_files:
>       - file: config/Big-List.yml
>   Movies:
>     collection_files:
>       - file: config/Big-List.yml
> playlist_files:
>   - file: config/Big-List.yml
> ```
>
> A local copy doesn't update automatically, so download it again when new lists are added.

---

## Timeline variants

Some franchises have both an air-date list and a timeline (in-universe chronological) list. To avoid the same franchise showing up twice, the timeline lists live in a separate Big List.

`Big-List-Timeline.yml` contains **everything** that `Big-List.yml` does, with these entries swapped for their timeline version:

| Big-List.yml | Big-List-Timeline.yml | Type |
|---|---|---|
| [Duttonverse](Duttonverse) | [Duttonverse Timeline](Duttonverse-Timeline) | Episode Collection |
| [Game of Thrones Universe](Game-of-Thrones-Universe) | [Game of Thrones Universe Timeline](Game-of-Thrones-Universe-Timeline) | Episode Collection |
| [Stargate](Stargate) | [Stargate Timeline](Stargate-Timeline) | Episode Collection |
| [Star Trek](Star-Trek) | [Star Trek Timeline](Star-Trek-Timeline) | Episode Collection |
| [Yellowstone Universe](Yellowstone-Universe) | [Yellowstone Universe Timeline](Yellowstone-Universe-Timeline) | Episode Collection |
| [Star Trek](Star-Trek) | [Star Trek Timeline](Star-Trek-Timeline) | Mixed Playlist |

To use it, replace `Big-List.yml` with `Big-List-Timeline.yml` in all three places:

```yaml
libraries:
  TV Shows:
    collection_files:
      - url: https://raw.githubusercontent.com/MiniMyself/kometa-textfiles/refs/heads/main/Big-List-Timeline.yml
  Movies:
    collection_files:
      - url: https://raw.githubusercontent.com/MiniMyself/kometa-textfiles/refs/heads/main/Big-List-Timeline.yml
playlist_files:
  - url: https://raw.githubusercontent.com/MiniMyself/kometa-textfiles/refs/heads/main/Big-List-Timeline.yml
```

---

## Big List Playlist

The **Big List Playlist** builds every list in this repo as a **playlist** instead of a collection. Plex plays a playlist straight through and remembers where you are. You can use it alongside the Big List or instead of it, because collections and playlists don't conflict.

There are two versions here as well. **Pick one**, not both:

| File | Use it if you want |
|---|---|
| `Big-List-Playlist.yml` | Air-date / release order for every franchise |
| `Big-List-Playlist-Timeline.yml` | In-universe chronological order, with the same timeline swaps as `Big-List-Timeline.yml` |

Everything in this file is a playlist, so it goes under `playlist_files:` only. Don't add it to a library's `collection_files:`:

```yaml
playlist_files:
  - url: https://raw.githubusercontent.com/MiniMyself/kometa-textfiles/refs/heads/main/Big-List-Playlist.yml
```

For the timeline version, use `Big-List-Playlist-Timeline.yml` in that line instead.

Each list uses the playlist example from its own page. Episode lists use the `TV Shows` library, movie lists use `Movies`, and the mixed playlists use both. The same library-name note from above applies here. If your libraries are named differently, download the file, change the `libraries:` line in the **Episode Playlist**, **Movie Playlist** and **Mixed Playlist** templates, and reference it with `file: config/Big-List-Playlist.yml`.

---

## Picking and choosing

The Big Lists are all-or-nothing. If you only want some of the lists, follow [Getting Started](Getting-Started) and add only the lists you want to your own files.
