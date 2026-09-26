Every `.txt` file in this repo is a plain text list, one item per line, using [Kometa's text file syntax](https://kometa.wiki/en/latest/files/builders/textfile/text-file/).

An **episode collection** looks like this:

```
# Last updated: 2026-07-11
# Scope: The complete Arrowverse: Arrow, The Flash, Supergirl, ...
# Based on community list: https://arrowverse.info/
tvdb_episode:257655_1_1  # Arrow S01E01 - Pilot
tvdb_episode:279121_1_1  # The Flash S01E01 - Pilot
```

A **movie collection** looks like this:

```
# Last updated: 2026-08-02
# Scope: Quentin Tarantino's 'Realer Than Real Universe' ...
# Ordered by release date per TMDB
tmdb:500  # Reservoir Dogs (1992)
tmdb:680  # Pulp Fiction (1994)
```

A **mixed playlist** looks like this:

```
# Last updated: 2026-09-26
# Scope: Marvel Cinematic Universe
# Ordered chronologically per the MCU timeline
tmdb:1726 # Iron Man (2008)
tvdb_episode:361153_1_1 # Agent Carter S01E01 - Now Is Not the End
```

## The header

The first two or three lines of every file are comments:

| Header line | Meaning |
| ----------- | ------- |
| `# Last updated:` | The date the list was last revised |
| `# Scope:` | Exactly which shows and/or movies are in the list, and anything deliberately excluded |
| `# Based on…` / `# Ordered by…` | Where the ordering came from (a community watch order, or air/release date per TVmaze or TMDb) |

If you only read one line of a file, read the `# Scope:` line. It tells you what you're actually getting.

## The entries

| Syntax | Targets |
| ------ | ------- |
| `tvdb_episode:<tvdb_id>_<season>_<episode>` | A single episode |
| `tmdb:<tmdb_id>` | A single movie |

`<tvdb_id>` is the show's ID on [TheTVDB](https://thetvdb.com), which is why the same number repeats across every entry for a given show. For example `257655` is Arrow, so `257655_3_8` is Arrow season 3, episode 8.

`<tmdb_id>` is the movie's ID on [TheMovieDB](https://www.themoviedb.org). For example `680` is Pulp Fiction.

Each file uses one identifier type throughout: episode collections are built on TVDb IDs, movie collections on TMDb IDs.

## Comments

- A line starting with `#` is a comment and is ignored entirely
- A `#` **after** a value is also ignored. This is how each line is labelled with its show, season/episode and title, or its movie title and year

The trailing comments exist so the lists stay human-readable and reviewable. They have no effect on what Kometa builds.

## Order matters

The order of the lines **is** the collection order. That is the whole point of the file, and it's why the collections are configured with `collection_order: custom`. Reordering the lines reorders the collection.
