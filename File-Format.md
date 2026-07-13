# File Format

Every `.txt` file in this repo is a plain text list, one item per line, using [Kometa's text file syntax](https://kometa.wiki/en/latest/files/builders/textfile/text-file/).

```
# Last updated: 2026-07-11
# Scope: The complete Arrowverse: Arrow, The Flash, Supergirl, ...
# Based on community list: https://arrowverse.info/
tvdb_episode:257655_1_1  # Arrow S01E01 - Pilot
tvdb_episode:279121_1_1  # The Flash S01E01 - Pilot
```

## The header

The first two or three lines of every file are comments:

| Header line | Meaning |
| ----------- | ------- |
| `# Last updated:` | The date the list was last revised |
| `# Scope:` | Exactly which shows are in the list, and anything deliberately excluded |
| `# Based on…` / `# Ordered by…` | Where the ordering came from (a community watch order, or air date and time per TVmaze) |

If you only read one line of a file, read the `# Scope:` line. It tells you what you're actually getting.

## The entries

| Syntax | Targets |
| ------ | ------- |
| `tvdb_episode:<tvdb_id>_<season>_<episode>` | A single episode |

`<tvdb_id>` is the show's ID on [TheTVDB](https://thetvdb.com), which is why the same number repeats across every entry for a given show. For example `257655` is Arrow, so `257655_3_8` is Arrow season 3, episode 8.

## Comments

- A line starting with `#` is a comment and is ignored entirely
- A `#` **after** a value is also ignored. This is how each line is labelled with its show, season/episode and title

The trailing comments exist so the lists stay human-readable and reviewable. They have no effect on what Kometa builds.

## Order matters

The order of the lines **is** the collection order. That is the whole point of the file, and it's why the collections are configured with `collection_order: custom`. Reordering the lines reorders the collection.
