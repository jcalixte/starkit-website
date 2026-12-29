# Keywords and the loop

## What a Keyword is

A **Keyword** is the word you type in the bar to pick a Script: press ⌃⌘K, type `youtube`, press ↩.
Each Script has one canonical Keyword, set in its `keyword` field, and may answer to shorter ones
listed in `other_keywords`. The canonical Keyword also names the Script outside the bar: its file is
`src/scripts/<keyword>.gleam`, its tests are `test/<keyword>_test.gleam`, and the CLI takes it, as
in `Starkit run <keyword>`.

## What a Keyword may be

The canonical Keyword is a Gleam module name, so `src/scripts/daily_notes.gleam` answers to
`daily_notes`: lowercase letters, digits and underscores, starting with a letter.

`other_keywords` are shorthand typed in the same field (`yt` for `youtube`). They are not file
names, so they may be anything you would type.

For an invalid Keyword the bar offers no `Create` row instead of fixing the name for you, because a
Keyword that silently differs from what you typed is hard to find again.

## How a match is picked

What you type is matched in four bands, best first:

1. The canonical Keyword, exactly
2. One of the `other_keywords`, exactly
3. The canonical Keyword, by prefix
4. One of the `other_keywords`, by prefix

A Keyword spelled in full always wins, so `link` cannot run `linkedin`, and a two-letter shorthand
cannot be shadowed by a Script that merely starts with those letters.

## The loop

Save the file. The Watcher rewrites `src/registry.gleam` and rebuilds within about 200 ms, so a new
Script is in the bar by the next Summon and a Summon never waits on a build. A failing build turns
the menu bar icon red right away and names the error.

```sh
Starkit create <keyword>   # writes src/scripts/<keyword>.gleam if absent, then opens it
Starkit edit <keyword>     # opens it, and fails if it does not exist yet
Starkit delete <keyword>   # moves it and its test suite to the Trash
```

## One broken Script does not break the rest

All Scripts share one Gleam project, but each is checked for freshness on its own. A Script whose **Artefact** was built from the source on disk
always runs, even while the project as a whole does not compile. A Script whose source has changed
since its last successful build is **Stale** and is Refused by name.

Breaking `youtube.gleam` does not stop `work` from running.

The reasoning is in
[`docs/adr/0002`](https://github.com/jcalixte/starkit/blob/main/docs/adr/0002-one-project-with-per-script-staleness.md)
in the Starkit repo.
