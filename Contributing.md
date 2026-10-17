Corrections, missing entries, ordering fixes and brand-new lists are all welcome.

## Two ways to contribute

1. **Open an [issue](https://github.com/MiniMyself/kometa-textfiles/issues)** describing the change or the new list. Best if you've spotted a problem but don't want to edit files yourself.
2. **Open a pull request.** Fork the repo, edit or add the `.txt` file, and submit it. Best if you already know exactly what the fix is.

## Conventions for a new list

### Episode collections

- Name the file after the franchise or universe (e.g. `Arrowverse.txt`), in the `episode-collections/` folder
- Use TVDb IDs, via `tvdb_episode:`
- Start the file with the standard header comments: `# Last updated:`, `# Scope:`, and the ordering source
- Add a trailing comment on every line with the show, season/episode and title, so the list stays reviewable
- One item per line, in viewing order

### Movie collections

- Name the file after the franchise or universe (e.g. `RealerThanRealUniverse.txt`), in the `movie-collections/` folder
- Use TMDb IDs, via `tmdb:`
- Start the file with the standard header comments: `# Last updated:`, `# Scope:`, and the ordering source
- Add a trailing comment on every line with the movie title and year, so the list stays reviewable
- One item per line, in viewing order

### Mixed playlists

- Name the file after the franchise or universe (e.g. `MCU.txt`), in the `mixed-playlists/` folder
- Use TMDb IDs for movies (`tmdb:`) and TVDb IDs for episodes (`tvdb_episode:`), mixed in the same file
- Start the file with the standard header comments: `# Last updated:`, `# Scope:`, and the ordering source
- Add a trailing comment on every line with the movie title/year or show, season/episode and title, so the list stays reviewable
- One item per line, in viewing order

See [File Format](File-Format) for the syntax, and any existing file for a working example.

## A note on ordering disputes

Crossover-heavy franchises have no single "official" order, and reasonable people place entries differently. If you're proposing a re-order, say **why**.
A link to the source you're following is far more persuasive than a bare list, and it can be recorded in the file's header for whoever comes next.

## How changes get made

Many of the lists, wiki pages and commits in this project are made with [Claude](https://claude.ai), Anthropic's AI assistant, which pushes changes directly under the maintainer's direction. Issues and pull requests from anyone are still the way to suggest a change, and they are reviewed the same way.

## Credits

- [Kometa](https://kometa.wiki) the tool that makes this possible
- Ordering references come from community-maintained watch orders and franchise wikis. The specific source used for each list is credited in a comment at the top of the corresponding `.txt` file.

## License

Released under the [MIT License](https://github.com/MiniMyself/kometa-textfiles/blob/main/LICENSE).
