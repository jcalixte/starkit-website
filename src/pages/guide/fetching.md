# Reaching the network

Network requests are the Script's job. The Shelf handles the machine and does not fetch for you.
HTTP on this target is asynchronous, so a Script that reads the network is built with `Fetching` and
returns a promise.

```gleam
import gleam/fetch
import gleam/http/request
import gleam/javascript/promise.{type Promise}
import starkit.{type Effect, type Script, Asks, Fetching, Notify, Paste}

pub fn script() -> Script {
  Fetching(
    keyword: "link",
    name: "Link from url",
    other_keywords: [],
    needs: [],
    asks: Asks(for: "URL"),
    run: fn(input, _context) { decide(input) },
  )
}

fn decide(input: String) -> Promise(List(Effect)) {
  case request.to(input) {
    Error(_) -> promise.resolve([Notify("Starkit could not read that as a URL.")])
    Ok(asked) -> {
      use sent <- promise.await(fetch.send(asked))
      // …
    }
  }
}
```

The Shelf awaits the promise, then performs the Effects as it would for any other Script, under the
same 5 s deadline. That deadline is what stops a fetch that never returns.

## Turn every failure into a sentence

A `Notify` in the bar is the only place a failure can be shown, so a status code and a decode error
both have to be turned into something a person can read. `link.gleam` and `youtube.gleam` both do
this end to end and are worth copying:

```gleam
fn decide(input: String) -> Promise(List(Effect)) {
  case string.trim(input) {
    "" -> promise.resolve([Notify("Paste a URL, or type one after the Keyword.")])
    typed ->
      case fetchable(typed) {
        Error(why) -> promise.resolve([Notify(why)])
        Ok(url) -> {
          use fetched <- promise.map(page_at(url))
          case fetched {
            Error(why) -> [Notify(why)]
            Ok(html) ->
              case title_in(html) {
                Ok(title) -> [Paste(markdown(title, url))]
                Error(_) -> [Notify("That page has no h1 for Starkit to read.")]
              }
          }
        }
      }
  }
}
```

The functions that can fail return `Result(_, String)`, and the error string is the message the bar
shows, so each failure is phrased once.

## Use https

`link.gleam` refuses plain http, and the reason applies to any Script. Over http, anything between
you and the server can rewrite the title. `link` pastes it into a note verbatim, and nothing
downstream can tell a page's own heading from one inserted on the way.

## Reading JSON back

`youtube.gleam` asks oEmbed instead of scraping the watch page. oEmbed is a documented endpoint that
answers JSON without an API key, so the title arrives decoded instead of extracted from HTML. `gleam/json` and
`gleam/dynamic/decode` are both available for that.

Prefer a documented endpoint when one exists. Scanning HTML gets some pages wrong, and the pages it
gets wrong are pinned in `link.gleam`'s test suite rather than fixed, because fixing them means an
HTML parser, which is a new dependency and an [ask first](/reference/imports#adding-a-dependency).
