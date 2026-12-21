# Open Lang

[olang](https://github.com/open-lang/olang) is a general-purpose programming
language with a large standard library. Tables, charts, a database, a web
server and a test runner come with it. A project can limit what its code may
access, and you can record a run and replay it later.

```olang
type Shape = enum { Circle(Float), Rect(Float, Float) }

fn area(shape) = match shape {
    Circle(r) => 3.14159 * r * r,
    Rect(w, h) => w * h
}

let total = [Circle(1.0), Rect(2.0, 3.0), Circle(0.5)] |> map(area) |> sum
println(`total area: ${str.fixed(total, 2)}`)   // total area: 9.93
```

## Install

```bash
curl -fsSL https://olang.dev/install.sh | sh
```

olang is built and tested on macOS. Linux and Windows are unsupported
previews. You can also try it in the
[browser playground](https://olang.dev/playground/), or start with
[the book](https://olang.dev/book/).

## Libraries

| Library | What it does |
|---|---|
| [loom](https://github.com/open-lang/loom) | A desktop UI framework. The same program can also run in a terminal. |
| [heddle](https://github.com/open-lang/heddle) | A terminal UI framework, with accessible output and tests that need no terminal |
| [diff-merge](https://github.com/open-lang/diff-merge) | Diffs, patches and three-way merges of text, olang code and values |
| [incremental](https://github.com/open-lang/incremental) | Runs again only what a changed input reaches |
| [vector-graphics](https://github.com/open-lang/vector-graphics) | 2D paths, shapes, measuring and hit testing |
| [orm](https://github.com/open-lang/orm) | Typed records, queries and migrations on SQLite and PostgreSQL |
| [codec](https://github.com/open-lang/codec) | Checks JSON, TOML, YAML and `.env` against a shape you describe, and writes its JSON Schema |
| [fetch](https://github.com/open-lang/fetch) | An HTTP client with retries, rate limits, a cache and typed responses |
| [mcp](https://github.com/open-lang/mcp) | Servers and clients for the Model Context Protocol |

The libraries are all before 1.0, so their APIs can change. Add one to a
project with `otc add`:

```bash
otc add open-lang/heddle
```

Loom is set up by cloning it beside Heddle, as its README shows.

Questions and bug reports go to
[olang's issues](https://github.com/open-lang/olang/issues).
