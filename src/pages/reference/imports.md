# What you can import

Standard Gleam does not count against the Vocabulary: all of `gleam_stdlib` is available. On top of
it:

| Module                               | For                                                                                                                                         | Example         |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| `gleam/javascript/promise`           | The `Promise` a `Fetching` Script returns                                                                                                   | both fetchers   |
| `gleam/fetch`, `gleam/http/request`  | Reaching the network                                                                                                                        | `link.gleam`    |
| `gleam/json`, `gleam/dynamic/decode` | Reading a JSON answer back                                                                                                                  | `youtube.gleam` |
| `text`                               | `text.normalise`, which flattens typographic punctuation to what a keyboard types, so a pasted title is one you can find again by typing it | both pasters    |

## `text` is the one shared module

The Shelf owns `text` and replaces it on every install. When it changes, every Script that imports
it goes Stale. It is the one exception to Script isolation, which is why it holds only `normalise`.

## Adding a dependency

Adding a dependency is an _ask first_. `gleam.toml` is overwritten on every install, so an edit
there would not survive one anyway.

The bar for a new dependency is the same as for a new Effect: several Scripts have to need it. That
is why `link.gleam` scans HTML with `string.split_once` rather than parsing it, and pins the pages it
gets wrong in its test suite.

## The target is JavaScript

Scripts compile to JavaScript and run on `bun`, which measured roughly 5x faster than the Erlang
target to build and run for this workload. That rules out OTP, actors and any Erlang-only Hex package.
[`docs/adr/0001`](https://github.com/jcalixte/starkit/blob/main/docs/adr/0001-compile-gleam-to-javascript.md)
has the numbers, and
[`docs/adr/0003`](https://github.com/jcalixte/starkit/blob/main/docs/adr/0003-run-artefacts-on-bun.md)
covers why bun rather than node.
