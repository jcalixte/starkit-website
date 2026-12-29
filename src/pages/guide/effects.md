# The Effects

An **Effect** is something a Script asks the Shelf to do. The Shelf performs them in the order you
list them.

| Effect             | Does                                                                                                | Worth knowing                                                                                                                                                           |
| ------------------ | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Open(app:)`       | Brings an application to the front, launching it if needed                                          | Takes the displayed name or the bundle name: `Calculatrice` or `Calculator` both work                                                                                   |
| `Browse(url:)`     | Hands a URL to whatever registered its scheme                                                       | A whole URL, scheme and all: `https://…`, `obsidian://`, `mailto:`. An application by name is an `Open`, and a string without a scheme is a Refusal rather than a guess |
| `Kill(app:)`       | Terminates it immediately                                                                           | The application gets no chance to save. Both spellings work here too                                                                                                    |
| `Copy(text:)`      | Puts the text on the clipboard                                                                      | Leaves the frontmost application alone. Use it when the result is worth keeping and there is nowhere to put it                                                          |
| `Paste(text:)`     | Puts the text on the clipboard, restores focus to the application you came from, and synthesises ⌘V | The text stays on the clipboard afterwards, so it can be pasted again by hand                                                                                           |
| `Notify(message:)` | Shows a message in the bar while it is still on screen                                              | Appears in the bar, not as a system notification. It is how a Script reports anything, failures included                                                                |

`Paste` needs Accessibility because synthesising ⌘V does. macOS asks for it the first time a Script
uses `Paste`. `Copy` writes the same clipboard without it.

## Effects run in order

The Shelf performs the Effects only after `run` has returned the full list. Nothing goes back to the
Script, so a Script cannot pause halfway to offer you a choice. If the Shelf cannot perform an
Effect, the run stops there. The Effects before it stay done, and the ones after it are skipped,
because they were decided on the assumption that it happened.

That also means a Script must survive its own run. The seeded `clean` keeps Starkit on an
`untouchable` list for exactly this reason: a `Kill` aimed at Starkit would end the process partway
down its own list.

```gleam
/// Never Killed, whatever `keep` says.
const untouchable = ["Starkit"]
```

## Returning nothing

`[]` is a valid answer: the Shelf performs nothing and shows nothing. The seeded `work.gleam` ships
that way until you fill it in.

## Failure is a Notify

Scripts have no error channel. A Script that cannot do what it was asked reports it with a
`Notify`:

```gleam
case video_id(input) {
  Error(_) -> [Notify("Starkit could not read that as a YouTube link.")]
  Ok(id) -> [Paste(markdown(id))]
}
```

`panic`, `todo` and an unhandled crash all become a **Refusal** naming the Script, with the stack
trace as the detail, and no Effect is performed. That is a worse report than a sentence you wrote,
so write the sentence.

## When an Effect is missing

The six in the table are all there are, and a Script has no way around them. A new capability means
a new word in the Vocabulary, which is a design decision. Keeping the Vocabulary small is the point,
so a word gets added when several Scripts need it. See
[limits](/reference/limits#when-the-vocabulary-is-not-enough).
