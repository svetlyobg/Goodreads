# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A content repository, not a software project: there is nothing to build, lint or test. Each folder describes one book or magazine issue so that a Goodreads librarian can add it. The owner posts a request in the Goodreads group topic https://www.goodreads.com/topic/show/898703 with links to the files on GitHub, so those links only work after a push to `main`.

Content and commit messages are mostly in Bulgarian.

## Layout

| Folder | Content | Goodreads series |
|---|---|---|
| `WW2/` | Важни личности от Втората световна война | https://www.goodreads.com/series/409925 |
| `Planet-Metal/` | Planet Metal | https://www.goodreads.com/series/380276-planet-metal |
| `Norse-Myths/` | Скандинавска митология | https://www.goodreads.com/series/418571 |
| `Мagazine-8/` | Issues of списание 8 | none |
| `National-Geographic/`, `April-Uprising/` | Standalone books | none |

The `М` in `Мagazine-8` is Cyrillic, so a path typed with a Latin `M` does not match.

In the three series, recent issues sit directly in the series folder and older ones in its `Archive/`. Archiving is done in batches with `git mv` (e.g. `WW2/81-…` to `WW2/Archive/81-…`) in a separate commit.

## An issue folder

Series folders are named `NN-Name-With-Hyphens` (Latin letters) and contain:

- `<folder-name>.txt`: metadata as `* Field: value` lines
- `Distributor-Link.url`: Windows internet shortcut to the distributor's page
- `cover.jpg`

Older and standalone entries vary (`Series Link.url`, `Distributor-1-Link.url`, `Cover.jpg`, `cover.jpeg`, scans, saved HTML pages). Do not normalise them unless asked.

The `.txt` fields differ between series (translators, original idea, ISBN, genre), so base a new file on the latest issue of the **same** series. Within it:

- `Issue`, the folder name, the file name and `Link to book page` (`https://github.com/svetlyobg/Goodreads/tree/main/<series>/<folder>`) must agree.
- `Publication Date Month` is the English month name.
- The description is copied verbatim from the source: no editing, translating or shortening.
- Check the title against the text on the cover image; the distributor's wording can differ.
- Author names are written exactly as the owner gives them, not copied from an earlier issue.

## Commits

One commit per issue, containing only that folder, with the message `NN - Заглавие` (or `NN Name` for Planet Metal). Commit and push only when asked. Source images used to transcribe a description (`desc.JPG`, `IMG_*.jpg`) are not committed. The `LF will be replaced by CRLF` warning is expected.

## Helpers

- For a new WW2 issue, or its Obsidian note or librarian message, use the `goodreads-ww2-issue` skill.
- To transcribe a description from a photo into the `.txt`, the `goodreads-desc-extractor` agent can be used.
