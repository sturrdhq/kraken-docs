# kraken-docs

Zero-account Git package index and auto-generated static HTML documentation generator for Kraken, written in pure Kraken using `std/docs`, `std/markdown`, `std/template`, `std/toml`, `std/http`, and `std/sqlite`.

No accounts, no package tarball hosting, and no compiler changes required. Libraries stay on GitHub, GitLab, or any Git host, and `kraken-docs` scans `kraken.toml`, `README.md`, and `src/**/*.kr` (`///` doc comments, ` ```kraken ` examples, and all `pub` items) to build a central searchable directory and static HTML reference site.

## Build static HTML docs

```sh
kraken run -- build
```

This reads `packages.toml`, generates clean Markdown plus `SUMMARY.md` in `generated-md/`, and renders a complete offline static HTML site in `dist/index.html` with:

- Light and dark Kraken styling
- Sidebar navigation and per-page table of contents
- Syntax-highlighted `api` signatures and `kraken` code examples
- Clickable type and function cross-reference links directly inside signatures and examples
- Instant `/` or `Cmd+K` search across every package, function, struct, enum, trait, method, and constant (works both over HTTP and directly via `file://`)

## Index any public Git package (no account needed)

```sh
kraken run -- index github.com/sturrdhq/kraken-colors --category "CLI & Logging"
```

## Run the live zero-account package index server

```sh
kraken run -- serve --port 8090
```

- Browse the directory at `http://127.0.0.1:8090/`
- Paste any public Git repository URL at `http://127.0.0.1:8090/add` (or `POST /api/index`) to clone, parse, generate static HTML docs, and add it to the searchable SQLite directory immediately
- Query `GET /api/packages` and `GET /api/search?q=query`

## License

MIT, see [LICENSE](LICENSE).
