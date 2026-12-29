# Input and Context

A Script receives data through two channels. Both are declared in the Manifest rather than
discovered at run time, because the bar needs to know about them before your code runs.

## The Input

The **Input** is the text typed after the Keyword. The `asks` field decides how the bar collects it:

| `asks`                     | In the bar                                                                      | `run` receives                                             |
| -------------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| `Decides`                  | Runs on the first ↩, with no stage                                              | `""`, unless someone typed a line after the Keyword anyway |
| `Asks(for: "YouTube URL")` | A stage carrying that question, Seeded from the clipboard and arriving selected | What was in the field                                      |

Write an `Asks` label as the question the bar puts to you. The stage is seeded from the clipboard,
so accepting what you just copied takes one keystroke.

Typing the Input on the Keyword's own line (`youtube <url>`) skips the stage, so an `Asks` Script
must still handle an empty one:

```gleam
run: fn(input, _context) {
  case string.trim(input) {
    "" -> [Notify("Nothing to go on.")]
    url -> decide(url)
  }
}
```

## The Context

The **Context** is what the Shelf gathered for the **Needs** you declared. Scripts cannot read the
machine themselves. There is one slice:

| Need          | Field                  | Holds                                                                                                                 |
| ------------- | ---------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `RunningApps` | `context.running_apps` | The applications a person can see and switch to, as the names _this machine_ displays: `Calculatrice` on a French Mac |

An undeclared Need arrives as its empty value instead of failing to compile. Forgetting
`needs: [RunningApps]` therefore gives you an empty list and a Script that decides on nothing, which
is why the `clean` Kill list is [tested](/guide/testing).

```gleam
import starkit.{type Effect, type Script, Decides, Kill, RunningApps, Script}

pub fn script() -> Script {
  Script(
    keyword: "clean",
    name: "Clean",
    other_keywords: [],
    needs: [RunningApps],
    asks: Decides,
    run: fn(_input, context) { kills(context.running_apps, keep) },
  )
}
```

## Names are what the machine displays

`context.running_apps` holds what each application calls itself on _this_ machine. You can ignore
case and surrounding spaces, but not the language. A keep list saying `Calculator` spares
nothing on a French Mac, where the list says `Calculatrice`.

`clean` compares whole names after trimming and lowercasing them:

```gleam
fn same_application(one: String, other: String) -> Bool {
  normalise(one) == normalise(other)
}

fn normalise(name: String) -> String {
  name |> string.trim |> string.lowercase
}
```

Both allowances can only make `clean` keep more applications, and an irreversible Effect should be
forgiving in that direction alone. Prefix or substring matching would also make it impossible to say
in advance what a keep list keeps.
