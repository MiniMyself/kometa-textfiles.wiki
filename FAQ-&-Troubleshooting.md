### Why does this repo exist?

I started this because there weren't many **episode-level** builders for Kometa, and each existing route had a catch.

- Trakt was what I used first, until VIP pricing climbed and the UI changed. Without VIP, lists are too limited.
- Building in Plex directly felt overly complicated and could potentially give issues, since everyone's library differs.
- IMDb lists work but were slower to create and more difficult to maintain than I like.

Kometa's `text_file` builder finally offered a clean, quick way to define these lists. The repo has since grown to cover movie collections as well.

---

### Do I need to download the files?

No. Kometa fetches them over HTTPS every run. Put the raw URL in `text_file:` and you're done. See [Getting Started](Getting-Started).

### Episodes or movies are missing from my collection/playlist

Expected, if you don't own them. Kometa can only add what exists in your Plex library; anything else is skipped silently. The items you *do* have will still be in the right order.

If something you definitely own is missing, it's more likely a matching problem. Check that Plex has matched it to the correct entry.

### The collection is in the wrong order

Check that your collection (or template) sets `collection_order: custom`. Without it, Plex applies its own sort and the whole point of the list is lost.

### The collection contains shows, not episodes

*This applies to episode collections only.* Check for `builder_level: episode`. Without it, Kometa builds a collection of shows rather than individual episodes.

### Nothing appears at all

Work through these in order:

- Is the file listed under `collection_files:` (for movie/episode collections) or `playlist_files:` (for dedicated playlists) in `config.yml` for the right library?
- Is it the right library type: a **Show** library for episode collections, a **Movie** library for movie collections, or both libraries connected for dedicated playlists?
- Is the raw URL correct? It should start with `https://raw.githubusercontent.com/...`, not `https://github.com/...`. The second one returns a web page, not the file.
- Do the Kometa logs mention the collection or playlist? They will usually name the problem directly.

### How do I get updates?

You already do. The files are fetched live from GitHub on every run, so corrections and added entries reach your server on your next Kometa run with no action from you.

### I disagree with where something is placed

See [Contributing](Contributing).

### Can I add a different franchise?

If it's not in the repo yet, [open an issue](https://github.com/MiniMyself/kometa-textfiles/issues) or add it yourself: [Contributing](Contributing) covers the conventions.
