# The Vocabulary

Everything `starkit.gleam` exports. A Script and the Shelf talk only through this module: the Script
returns Effects to say _what_ should happen, and the Shelf decides _how_. Each capability the Shelf
holds is a permission someone granted once, so a Script has no way around the module.

It is vendored into `~/.starkit` and overwritten on every install. Do not edit it there.

## `Effect`

Something a Script asks the Shelf to do. See [the Effects](/guide/effects).

```gleam
pub type Effect {
  Open(app: String)
  Browse(url: String)
  Kill(app: String)
  Copy(text: String)
  Paste(text: String)
  Notify(message: String)
}
```

`Browse` takes a whole URL, scheme and all. It Refuses a bare name rather than opening it as a
relative path; to bring up an application by name, use `Open`. `Copy` is the clipboard write a `Paste`
performs, without the keystroke, so it needs no Accessibility grant.

## `Need`

A slice of machine state a Script needs in order to decide. Scripts cannot read the machine
themselves, so anything they need has to be declared up front and gathered by the Shelf.

```gleam
pub type Need {
  RunningApps
}
```

## `Context`

What the Shelf gathered, for the Needs a Script declared.

```gleam
pub type Context {
  Context(running_apps: List(String))
}
```

Fields for undeclared Needs hold their empty value, so a Script that forgot to declare a Need still
compiles and sees nothing.

## `Asking`

Whether a Script asks the person for something before it can decide. It is declared rather than
inferred because the Shelf needs to know before the Script runs.

```gleam
pub type Asking {
  Decides
  Asks(for: String)
}
```

## `Script`

One Script: a Keyword to summon it by, the other Keywords it answers to, a name to show, the Needs
it declares, whether it Asks, and the decision itself.

```gleam
pub type Script {
  Script(
    keyword: String,
    name: String,
    other_keywords: List(String),
    needs: List(Need),
    asks: Asking,
    run: fn(String, Context) -> List(Effect),
  )

  Fetching(
    keyword: String,
    name: String,
    other_keywords: List(String),
    needs: List(Need),
    asks: Asking,
    run: fn(String, Context) -> Promise(List(Effect)),
  )
}
```

`run` receives the Input typed after the Keyword (empty when nothing was typed) and returns the
Effects to perform. It may reach the network on its own, but it never touches the machine.

There are two constructors because HTTP on this target is asynchronous. Write `Script` unless you
[reach the network](/guide/fetching).

## `empty_context`

The Context a Script sees when it declared no Needs. It exists for tests.

```gleam
pub fn empty_context() -> Context
```

## The one contract

```gleam
pub fn script() -> Script
```

The registry finds a Script by its file name alone and calls this function, so keep its name and
keep it public.
