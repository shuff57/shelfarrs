# shelfarrs

A self-hosted ebook hub. It keeps a library of your books, reads them in the browser, and can
search for and fetch new ones through plugins. It ships as a single static Rust binary with
SQLite for storage and no JavaScript framework.

Shelfarrs is a working name. It is a clean-room rewrite of the Rails app [Shelfarr](https://github.com/shuff57/shelfarr)
(this account's fork), built around a sandboxed plugin system, and its interface follows
[Listenarr](https://github.com/shuff57/Listenarr), the audiobook manager, remapped for ebooks.

## What it does

- **Library:** scans a folder of books and reads the title, author, description, cover and series
  from the files themselves (EPUB and CBZ). Online providers (Open Library, Google Books)
  can fill in what a file lacks. Series, a naming pattern and an organise preview are built in.
- **Reader:** read in the browser. Viewers are plugins too, with built-in ones for EPUB, CBZ and PDF.
  Books are served with range requests, and an OPDS feed works with ebook apps.
- **Plugins:** sources and viewers run as sandboxed WebAssembly ([Extism](https://extism.org)).
  A plugin gets no sockets. It asks the host for HTTP, key-value storage and logging, and the host
  decides. Plugins install and uninstall from a catalog without a restart, with a checksum check
  and a guarded unzip.
- **Getting books:** torznab and newznab indexers (Prowlarr import included), qBittorrent and
  SABnzbd as download clients, a download queue, and quality profiles that rank formats and sizes.
  Every six hours it searches for upgrades to monitored books below their profile's cutoff.
- **Accounts:** multiple users, with Argon2 password hashes and session cookies.
- **Interface:** server-rendered with [axum](https://github.com/tokio-rs/axum),
  [Maud](https://maud.lambda.xyz) and [HTMX](https://htmx.org). Library, Wanted, Activity,
  Calendar, System and tabbed Settings pages.

## Run it

You need a recent stable Rust toolchain.

```sh
cargo build
DATA_DIR=data BOOKS_DIR=books SEED_PLUGINS_DIR=plugins BIND=127.0.0.1:8080 \
  ./target/debug/shelfarrs
```

Then open <http://127.0.0.1:8080>. The first start creates an `admin` account. **Set
`SHELFARRS_ADMIN_PASSWORD` before you expose it to anything but your own machine.**

`cargo test` runs the tests. It does not rebuild the binary, so run `cargo build` before you
relaunch the server.

### Settings

| Variable | Meaning |
|---|---|
| `BIND` | Address to listen on. The container default is `0.0.0.0:8080`. |
| `DATA_DIR` | Where the database, installed plugins and settings live. |
| `BOOKS_DIR` | The library folder to scan and import into. |
| `SEED_PLUGINS_DIR` | Bundled default plugins, copied into the data folder on first run. |
| `SHELFARRS_ADMIN_PASSWORD` | Password for the first admin account. |

### Docker

The `Dockerfile` builds a fully static musl binary and ships it on `FROM scratch`. Everything that
changes lives under one volume:

```sh
docker build -t shelfarrs .
docker run -p 8080:8080 -v shelfarrs-data:/data shelfarrs
```

## Layout

| Path | What is in it |
|---|---|
| `src/` | The server: library, metadata, indexers, downloads, scoring, auto-search. |
| `crates/sdk/` | The SDK that plugin authors build against. |
| `plugins/` | Built-in plugins: `gutenberg` and `libgen` sources, and `cbz`, `pdf` and `reader` viewers. |
| `plugin-src/` | Source for the WebAssembly plugins. |
| `migrations/` | SQLite schema, embedded into the binary at compile time. |
| `docs/` | Design notes and a handoff with the current state and known pitfalls. |

## Status

Pre-release (version `0.0.0`). The features above work and are tested, but it has not been
deployed beyond the author's own use. See [`docs/HANDOFF.md`](docs/HANDOFF.md) for the current
state and the gotchas learned along the way.

Use it only to manage and read books you have the right to have.
