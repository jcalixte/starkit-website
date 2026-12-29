# Limits

Every limit on this page is deliberate.

## What a Script cannot do

- Touch the machine. Filesystem access, process control, shelling out and AppleScript are all out
  of reach. A Script acts through [Effects](/guide/effects).
- Use `@external`. Starkit has no FFI by design, which keeps `starkit.gleam` the complete interface.
- Run another Script or import one. `import scripts/other` is not supported.
- Run longer than 5 seconds. A Script still running then is killed and the bar says so. The deadline
  is what stops a fetch that never returns.
- Write to stdout. `stdout` carries the protocol, so `io.println` lands in front of the JSON reply
  and earns you `Starkit could not read what "x" answered`. To print while debugging, use `echo` or
  `io.println_error`: both go to stderr.
- Keep anything between runs. Each run gets a fresh `bun` process, and caches or side files do not
  outlive it.
- Carry configuration outside its Manifest. Starkit has no config file and no per-Script key
  binding. Its one key binding summons the bar.
- Use OTP, actors or an Erlang-only Hex package, because the target is
  [JavaScript](/reference/imports#the-target-is-javascript).

## Crashing

`panic`, `todo` and an unhandled crash all become a **Refusal** naming the Script, with the stack
trace as the detail. No Effect is performed, because the Shelf only acts once `run` has returned the
full list.

After that, the Shelf performs the Effects in order and cannot take them back. `clean` guards against
Killing Starkit for that reason: a `Kill` aimed at Starkit would end the process partway down its own
list.

## Limits of the app itself

- The chord is ⌃⌘K and cannot be changed. If Script Kit, Raycast or Alfred holds the same chord,
  one of them fails to register it without any warning.
- Starkit has no preferences window or theming. A Script's only configuration is its own Manifest.
- A Script cannot pause to offer you a choice, because nothing goes back to it once its Effects go
  out.

## When the Vocabulary is not enough

Adding an Effect or a Context slice is a design decision. Keeping the Vocabulary small is the point,
so a new word needs several Scripts asking for it. The same goes for a permission beyond
Accessibility, and for a new dependency.

Ask before adding any of them, and update the Vocabulary in the Starkit repo's
[`CONTEXT.md`](https://github.com/jcalixte/starkit/blob/main/CONTEXT.md) in the same change that
adds to it.
