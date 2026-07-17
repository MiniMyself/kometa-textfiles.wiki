## Requirements

- A working [Kometa](https://kometa.wiki) installation
- A **Show library** in Plex containing the shows in the franchise

---

## 1. Reference a collection file from your `config.yml`

In the library you want these collections to appear in:

```yaml
libraries:
  TV Shows:
    collection_files:
      - file: config/TV-Franchises.yml
```

Adjust the path and filename to match wherever you store your collection files.

---

## 2. Create the collection file

The example below uses a shared template so that each franchise is a one-line addition. A template is not required, but it saves repeating the same six settings for every collection.

`TV-Franchises.yml`:

```yaml
templates:
  TV Collection:
    text_file: <<text_file>>
    collection_order: custom
    builder_level: episode
    collection_mode: hide
    sync_mode: sync
    summary: "Chronological viewing order of all <<collection_name>> TV shows"
```

What each setting does:

| Setting | Why |
| ------- | --- |
| `text_file` | Pulls the episode list straight from this repo |
| `collection_order: custom` | Keeps Plex's sort identical to the order in the text file |
| `builder_level: episode` | Builds a collection of **episodes**, not shows |
| `collection_mode: hide` | Keeps the collection out of the library's main view. Reach the collection from the library's **Collections** tab. The episodes inside the collections stay visible in their own shows as normal |
| `sync_mode: sync` | Removes anything from the collection that is no longer in the text file |
| `summary` | Auto-generates a description using the collection name |

---

## 3. Add your collections

In the same file:

```yaml
collections:
  Arrowverse:
    template: {name: TV Collection, text_file: https://raw.githubusercontent.com/MiniMyself/kometa-textfiles/refs/heads/main/episode-collections/Arrowverse.txt}
  FBI:
    template: {name: TV Collection, text_file: https://raw.githubusercontent.com/MiniMyself/kometa-textfiles/refs/heads/main/episode-collections/FBI.txt}
```

Adding another franchise is a one-liner: copy a block, change the collection name and the filename in the URL. The raw URL for every file is listed on [Episode Collections](Episode-Collections).

---

## 4. Run Kometa

Run Kometa as you normally would. The collection appears in the library you configured, containing every episode from the list that exists in your Plex library, in list order.

Because the files are fetched live from GitHub on each run, any correction or addition made in this repo reaches your server on your next run — you never have to update anything by hand.

## Notes & caveats

- **Only what you own shows up.** Episodes you don't have in Plex are simply skipped, so a partial library gives you a partial (but still correctly ordered) collection.
- Crossover-heavy franchises have no single "official" order. These lists reflect a sensible, widely-used chronological / crossover-aware order. If you disagree with a placement, see [Contributing](Contributing).