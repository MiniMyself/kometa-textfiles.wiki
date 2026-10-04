> [!TIP]
> Want every list? The **[Big List](Big-List)** sets up every collection and playlist in this repo with one file. This page is for picking individual lists and customising the settings.

## Requirements

- A working [Kometa](https://kometa.wiki) installation
- A **Show library** in Plex for episode collections, and/or a **Movie library** for movie collections, and/or **BOTH** for mixed-playlists

---

## 1. Reference a collection or playlist file from your `config.yml`

Point each library at whichever collection file it should build. Episode collections go in a Show library, movie collections in a Movie library.
Playlist files are different: they're not tied to one library, so `playlist_files:` sits at the top level of `config.yml`, alongside `libraries:`, not nested inside it.

```yaml
libraries:
  TV Shows:
    collection_files:
      - file: config/Episode-Collections.yml
  Movies:
    collection_files:
      - file: config/Movie-Collections.yml
playlist_files:
  - file: config/Playlists.yml
```

Adjust the paths and filenames to match wherever you store your collection files.

---

## 2. Create the collection file

The examples below use a shared template so that each list is a one-line addition. A template is not required, but it saves repeating the same settings for every collection.

**Episode collections** - `Episode-Collections.yml`:

```yaml
templates:
  Episode Collection:
    text_file: <<text_file>>
    collection_order: custom
    builder_level: episode
    collection_mode: hide
    sync_mode: sync
    summary: "Chronological viewing order of all <<collection_name>> episodes"
```

**Movie collections** - `Movie-Collections.yml`:

```yaml
templates:
  Movie Collection:
    text_file: <<text_file>>
    collection_order: custom
    collection_mode: hide
    sync_mode: sync
    summary: "Chronological viewing order of all <<collection_name>> movies"
```
**Mixed playlists** - `Playlists.yml`:

```yaml
templates:
  Mixed Playlist:
    text_file: <<text_file>>
    libraries: Movies, TV Shows
    sync_mode: sync
    summary: "Chronological viewing order of all <<playlist_name>> movies and episodes"
```



What each setting does:

| Setting | Why |
| ------- | --- |
| `text_file` | Pulls the list straight from this repo |
| `collection_order: custom` | Keeps Plex's sort identical to the order in the text file. **Collections only** — playlists always follow the text file's order |
| `builder_level: episode` | Builds a collection of **episodes**, not shows. **Episode collections only** |
| `libraries: Movies, TV Shows` | Tells Kometa which libraries to pull items from. **Playlists only**, since a playlist isn't tied to a single library |
| `collection_mode: hide` | Keeps the collection out of the library's main view. Reach the collection from the library's **Collections** tab. The items inside the collection stay visible in their own shows or movies as normal. **Collections only** — playlists have no equivalent setting |
| `sync_mode: sync` | Removes anything from the collection or playlist that is no longer in the text file |
| `summary` | A description using the collection or playlist name |

---

## 3. Add your collections and playlists

In `Episode-Collections.yml`:

```yaml
collections:
  Arrowverse:
    template: {name: Episode Collection, text_file: https://raw.githubusercontent.com/MiniMyself/kometa-textfiles/refs/heads/main/episode-collections/Arrowverse.txt}
  FBI:
    template: {name: Episode Collection, text_file: https://raw.githubusercontent.com/MiniMyself/kometa-textfiles/refs/heads/main/episode-collections/FBI.txt}
```

In `Movie-Collections.yml`:

```yaml
collections:
  Realer Than Real Universe:
    template: {name: Movie Collection, text_file: https://raw.githubusercontent.com/MiniMyself/kometa-textfiles/refs/heads/main/movie-collections/RealerThanRealUniverse.txt}
```

In `Playlists.yml`:

```yaml
playlists:
  Marvel Cinematic Universe:
    template: {name: Mixed Playlist, text_file: https://raw.githubusercontent.com/MiniMyself/kometa-textfiles/refs/heads/main/playlists/MCU.txt}
```

Adding another collection or playlist is a one-liner: copy a block, change the name and the filename in the URL. The raw URL for every file is listed on [Episode Collections](Episode-Collections), [Movie Collections](Movie-Collections), and [Mixed Playlists](Mixed-Playlists).

---

## 4. Run Kometa

Run Kometa as you normally would. Each collection or playlist appears in the library (or libraries) you configured, containing every item from the list that exists in your Plex library, in list order.

Because the files are fetched live from GitHub on each run, any correction or addition made in this repo reaches your server on your next run. You never have to update anything by hand.

## Notes & caveats

- **Only what you own shows up.** Anything you don't have in Plex, an episode or a movie, is simply skipped, so a partial library gives you a partial (but still correctly ordered) collection.
- Crossover-heavy franchises have no single "official" order. These lists reflect a sensible, widely-used chronological / crossover-aware order. If you disagree with a placement, see [Contributing](Contributing).
